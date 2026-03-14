Для запуска и корректной работы скрипта необходимо выполнить следующие этапы
<h4> Установка пакетов:</h4>
```
pip install -r requirements.txt`
```

<h4> Создание БД:</h4>

```
docker-compose up
```
в качестве настройки возможно менять данные **[docker-compose.yml](docker-compose.yml)**
Необходимо так же внести изменения в настройках url для Базы данных
```buildoutcfg
PG_DSN = 'postgresql+asyncpg://postgres:1234@127.0.0.1:8080/aiohttp'
```
переменная находится в **[models.py](models.py)**

<h4>Запуск приложения</h4>
```
python app.py run
```

<h4>Запуск запросов</h4>
```
python client.py run
```