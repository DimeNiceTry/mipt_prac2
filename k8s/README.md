# Лаба 4. Оркестрация контейнеров

Проект Docker Compose из Лабы 2.2 перенесён в Kubernetes. Запросы проходят по цепочке Nginx → FastAPI → PostgreSQL. Исходники API и Dockerfile остались в корне репозитория.

| Компонент | Ресурсы Kubernetes |
| --- | --- |
| Nginx | Deployment, ConfigMap из `nginx/default.conf`, Service `NodePort` на `30080` |
| FastAPI | Deployment с HTTP-проверкой `/health`, внутренний Service `app:8080` |
| PostgreSQL | StatefulSet, внутренний Service `postgres:5432`, headless Service `db`, PVC `pgdata-db-0` |

`NetworkPolicy` разрешают вход в Nginx, соединение Nginx с API и соединение API с PostgreSQL. Для Nginx и API также разрешён DNS. Учётные данные PostgreSQL поступают из Secret `postgres-credentials`.

## Запуск на другой машине

Установите Docker с Linux-контейнерами, [k3d 5.8.3](https://github.com/k3d-io/k3d/releases/tag/v5.8.3) и `kubectl` 1.31.x. Выполняйте команды из корня репозитория. Кластер K3s создаёт класс хранилища `local-path` и поддерживает `NetworkPolicy`.

```sh
git clone --branch lab4 https://github.com/DimeNiceTry/mipt_prac2.git
cd mipt_prac2
k3d cluster create mipt-lab4 --image rancher/k3s:v1.31.5-k3s1 --api-port 127.0.0.1:6554 --port '127.0.0.1:8080:30080@server:0' --k3s-arg '--disable=traefik@server:0' --wait
kubectl config use-context k3d-mipt-lab4
docker build --target runtime -t notes-app:lab4 .
k3d image import notes-app:lab4 --cluster mipt-lab4
cp k8s/postgres.env.example k8s/postgres.env
```

Задайте свой `POSTGRES_PASSWORD` в `k8s/postgres.env`. Этот файл исключён из Git. Затем примените манифесты.

```sh
kubectl apply -f k8s/namespace.yaml
kubectl -n notes-lab4 create secret generic postgres-credentials --from-env-file=k8s/postgres.env
kubectl apply -k .
kubectl -n notes-lab4 rollout status statefulset/db --timeout=180s
kubectl -n notes-lab4 rollout status deployment/app --timeout=180s
kubectl -n notes-lab4 rollout status deployment/nginx --timeout=180s
```

При повторном применении используйте существующий Secret и начните с `kubectl apply -k .`. PostgreSQL использует переменные из Secret при первой инициализации тома. Поменять пароль у существующей базы можно командой `ALTER ROLE` с последующим обновлением Secret и перезапуском API.

Вместо этого блока можно запустить плейбук Ansible. Ему нужны доступ к контексту `k3d-mipt-lab4`, импортированный образ и заполненный env-файл для первого запуска.

```sh
ansible-playbook -i localhost, k8s/deploy.yml
```

В WSL с кластером, созданным из Windows, можно передать `-e kubectl_binary=kubectl.exe`.

## Проверка

Выполните команды на машине с k3d.

```sh
curl -fsSi http://127.0.0.1:8080/health
kubectl -n notes-lab4 get pods,svc,pvc,networkpolicy
```

В Windows PowerShell используйте `curl.exe`. Ожидаемый ответ — `HTTP/1.1 200 OK` и `{"status":"ok"}`. Эндпоинт выполняет `SELECT 1` в PostgreSQL.

Выполните запрос через Service `nginx` из временного pod внутри Kubernetes.

```sh
kubectl -n notes-lab4 run lab4-curl --image=curlimages/curl:8.12.1 --restart=Never --rm -i --command -- curl -fsSi http://nginx/health
```

Чтобы убедиться в сохранности данных, создайте заметку через [Swagger UI](http://127.0.0.1:8080/docs), запишите её `id` и пересоздайте pod базы.

```sh
kubectl -n notes-lab4 delete pod db-0
kubectl -n notes-lab4 rollout status statefulset/db --timeout=180s
kubectl -n notes-lab4 wait --for=condition=Ready pod -l app=nginx --timeout=120s
curl -fsS --retry 6 --retry-all-errors --retry-delay 2 http://127.0.0.1:8080/notes
```

В ответе будет заметка с тем же `id`. PVC остаётся привязан к тому же тому при пересоздании pod.

Скриншоты из Windows PowerShell после запуска в k3d.

![Состояние pod, сервисов и тома](../docs/lab4/kubernetes.png)

![HTTP 200 на запрос из pod внутри Kubernetes](../docs/lab4/verification.png)

[Текстовый вывод проверки, включая сохранность заметки после пересоздания pod PostgreSQL](../docs/lab4/verification.txt).

## Диагностика

```sh
kubectl -n notes-lab4 get events --sort-by=.lastTimestamp
kubectl -n notes-lab4 logs deployment/app -c wait-for-postgres
kubectl -n notes-lab4 logs deployment/app -c app
```

Если у узла k3d нет прямого доступа к Docker Hub, скачайте образы через Docker на хосте и импортируйте их через `k3d image import`. Имена образов системных компонентов видны в `kubectl -n kube-system get pods -o wide` и `kubectl -n kube-system describe pod <имя>`.

После проверки `k3d cluster stop mipt-lab4` останавливает кластер с сохранением данных. `k3d cluster delete mipt-lab4` удаляет кластер вместе с локальным томом PostgreSQL.
