# Домашнее задание к занятию "`Оркестрация группой Docker контейнеров на примере Docker Compose`" - `Бибарцев В.Т.`

### Задание 1

https://hub.docker.com/repository/docker/barsszz/custom-nginx/general

---

### Задание 2

![Контейнер vyacheslav-bibatsev--custom-nginx-t2](./img/task-one-1.png)
![Контейнер custom-nginx-t2](./img/task-one-2.png)
![Проверка](./img/task-one-3.png)
![Результат](./img/task-one-4.png)

---

### Задание 3

![Сигнал остановки](./img/task-three-1.png)

Поскольку контейнер не является полноценной ОС, он держится за счет главного процесса, в нашем случае - nginx. Ctrl-C отправляет сигнал процессу, за счет которого держится контейнер, о его завершении (SIGINT).
На скриншоте ниже видно master процесс (nginx) и его воркеров.

![Процессы](./img/task-three-2.png)

---

![Ошибка nginx](./img/task-three-3.png)
Эта ошибка возникла из-за смены порта nginx. На порту 8080 слушается сам контейнер, не nginx. После смены порта nginx начал слушатся на порту 81, в то время как контейнер на порту 8080.

![Удаление](./img/task-three-4.png)

---

### Задание 4

![Создание centos](./img/task-four-cent.png)
![Создание debian](./img/task-four-deb.png)
![Создание файла](./img/task-four-create-file.png)
![Результат](./img/task-four-1.png)
