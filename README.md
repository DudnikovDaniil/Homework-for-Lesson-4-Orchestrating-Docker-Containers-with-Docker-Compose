# Домашнее задание к занятию 4 «Оркестрация группой Docker контейнеров на примере Docker Compose»

**Выполнил:** Даниил Дудников

---

## Задание 1

Создан образ `custom-nginx:1.0.0` на основе `nginx:1.29.0` с кастомной страницей.

```bash
docker pull nginx:1.29.0
docker build -t custom-nginx:1.0.0 .
docker images | grep custom-nginx
```

---

## Задание 2

Запущен контейнер `custom-nginx-t2` с пробросом порта `127.0.0.1:8080:80`.

```bash
docker run -d --name "DudnikovDaniil-custom-nginx-t2" -p 127.0.0.1:8080:80 custom-nginx:1.0.0
docker rename DudnikovDaniil-custom-nginx-t2 custom-nginx-t2
curl http://127.0.0.1:8080
```

![Задача 2](task2_result.png)

---

## Задание 3

**Почему контейнер остановился после Ctrl+C?**

Сигнал SIGINT (Ctrl+C) был передан процессу nginx (PID 1). В Docker, когда главный процесс завершается, контейнер останавливается.

**Суть проблемы после изменения порта с 80 на 81:**

Хост пробрасывает порт `8080 → 80`, а nginx внутри контейнера после изменения конфига слушает порт `81`. Маппинг портов нарушен, поэтому `curl http://127.0.0.1:8080` перестал работать.

---

## Задание 4

Общий volume между контейнерами `centos` и `debian`.

```bash
docker run -d --name centos-container -v $(pwd):/data centos:7 tail -f /dev/null
docker run -d --name debian-container -v $(pwd):/data debian tail -f /dev/null
docker exec centos-container bash -c "echo 'Hello from CentOS' > /data/file1.txt"
echo "Hello from host" > file2.txt
docker exec debian-container cat /data/file1.txt /data/file2.txt
```

![Задача 4](task4_result.png)

---

## Задание 5

**Итоговый compose.yaml:**

```bash
version: "3"
include:
  - docker-compose.yaml
services:
  portainer:
    image: portainer/portainer-ce:latest
    ports:
      - "9000:9000"
      - "9443:9443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data
volumes:
  portainer_data:
```

**Результаты:**
- nginx доступен на `http://127.0.0.1:9090`
- Portainer доступен на `https://127.0.0.1:9443`
- Образ в registry: `{"repositories":["custom-nginx"]}`

![Задача 5 - nginx](task5_nginx_result.png)
![Задача 5 - Inspect](task5_portainer_inspect.png)
![Задача 5 - Warning](task5_warning.png)

---


