```
CREATE DATABASE miot;
CREATE EXTENSION postgis;
GRANT ALL PRVILEGES ON DATABASE miot TO miotuser;
```

```
python manage.py migrate
python manage.py makemigrations miot
python manage.py migrate
```