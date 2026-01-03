# architecture-bionicpro

C4 для Задания1 и Задания2 - [BionicPro_C4.drawio](BionicPro_C4.drawio)

Запуск проектов:  
Запускаем сначала airflow, чтобы появились данные для основного приложения.

Логин/Пароль - admin/admin

```
cd airflow
docker-compose up -d

// Если airflow-init не выполняется, выполните команду
chmod +x scripts/init_connections.sh
```

Запуск основного приложения с Keycloak

```
# из основного каталога
docker-compose up -d
```

Для сброса всего
```
docker-compose down
```
