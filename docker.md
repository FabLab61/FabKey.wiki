Новый контейнер

```
docker run -e "FOO=bar"
```

Существующий контейнер, после dd:

```
docker exec -i CONTAINER_ID /bin/bash -c "export VAR1=VAL1 && export VAR2=VAL2 && run_cmd"
```

Запуск:

https://github.com/pavelsr/FabKey/#running


Пины rpi по умолчанию




