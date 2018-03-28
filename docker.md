# Пошаговая инструкция настройки Raspberry Pi

## Включаем ssh в rpi

`sudo touch ssh` в разделе boot

## Меняем пароль по умолчанию

`passwd`

## Меняем имя хоста

```
sudo nano /etc/hostname
sudo nano /etc/hosts
```

## Ставим docker

`curl -sSL https://get.docker.com | sh -`

## Скачиваем контейнер

```
docker pull pavelsr/fabkey
```

## Деплоим

docker run -v ${PWD}:/fabkey/data pavelsr/fabkey:armhf perl db.pl -a deploy_db -d data/skud.db

## Запускаем



## Изменяем тестовый токен на продакшн

Новый контейнер

```
docker run -e "FOO=bar"
```

Существующий контейнер, после dd:

```
docker exec -i CONTAINER_ID /bin/bash -c "export VAR1=VAL1 && export VAR2=VAL2 && run_cmd"
```

Запуск:

Пины rpi по умолчанию


## Подробности

https://github.com/pavelsr/FabKey/#running


## Разработчикам

