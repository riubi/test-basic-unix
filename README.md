# Linux: пользователи, права и веб-сервер

Ruslan Papina

Два задания по администрированию Linux. Каждое собрано в Docker: `setup.sh` выполняет команды по заданию и сохраняет вывод для проверки.

## Что где

- `task1/setup.sh` - группы team и curators, пять пользователей и общая папка `/dir-M2551076` с setgid и ACL
- `task1/Dockerfile` - образ на debian:bookworm-slim, `setup.sh` запускается при сборке
- `task1/report.txt` - выполненные команды, `/etc/passwd`, `/etc/group` и результат проверки доступа
- `task2/setup.sh` - Fedora 43: hostname, статический IP, tcpdump из rpm, образ диска на 120M с ext4 для сайта (смонтирован в `/data/mephi-web` и прописан в fstab), пользователь mephi-admin и группа mephi-devs, контекст SELinux, nginx, capabilities для tcpdump вместо SUID, запрет входа root через pam_listfile
- `task2/Dockerfile` - образ на fedora:43
- `task2/artifacts/` - что собрал скрипт: fstab, права на папку, пользователь и группа, capabilities tcpdump, ответ nginx, пинги и скачанный `tcpdump.rpm`
- `task2/artifacts/project_history.txt` - список команд, его пишет сам `setup.sh`
- `task2/image.png` - страница nginx в браузере

Артефакты остались от прошлого запуска, поэтому в списке команд есть несколько шагов, которых в скрипте уже нет.

## Результаты

В task1 прошли все четыре проверки из `report.txt`. Куратор читает файлы и подпапку, писать не может, у остальных доступа нет.

В task2 nginx отдает `Hello from Student: M2551076`, у tcpdump стоит `cap_net_admin,cap_net_raw=ep`, у `/data/mephi-web` права 2775 и владелец mephi-admin:mephi-devs.

Это контейнер, поэтому часть шагов в нем не проверить. SELinux выключен, и контекст в `file_contexts.txt` показан как `?`. Журнала systemd нет, так что `nginx_recent_logs.txt` пустой. Шлюз 192.168.1.1 не отвечает, 8.8.8.8 пингуется.

## Как запустить

Нужен Docker. Команды из корня репы.

```bash
cd task1
docker build -t task1 .
docker run --rm task1
```

Отчет собирается при сборке образа, контейнер просто печатает его.

```bash
cd task2
docker build -t mephi-task2 .
docker run --rm -p 8080:80 --privileged -e STUDENT_ID=M2551076 -v "$PWD/artifacts:/artifacts" mephi-task2
```

`--privileged` нужен для loop-устройства и mount. Скрипт перезапишет `artifacts/`, страница будет на http://127.0.0.1:8080.
