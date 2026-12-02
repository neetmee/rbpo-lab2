# Лабораторная работа №6 — цепочка сертификатов и HTTPS

REST API аукциона коллекционных предметов на Java 21, Spring Boot и PostgreSQL. В этой работе для приложения настроен HTTPS с собственной цепочкой сертификатов. JWT-аутентификация и сценарии аукциона описаны в [README лабораторной работы №5](https://github.com/neetmee/rbpo-lab2/blob/lab5/README.md).

## Цепочка сертификатов

| Сертификат | Назначение |
|---|---|
| `RBPO Root CA` | Доверенный корень, предоставленный преподавателем |
| `RBPO Issuing CA` | Учебный промежуточный CA, который подписал сертификат `RBPO Auction CA` |
| `RBPO Auction CA` | Собственный промежуточный CA, который подписал сертификат сервера |
| `RBPO Auction Server` | Серверный сертификат с `SAN=DNS:localhost` и назначением `serverAuth` |

В имена собственного CA и серверного сертификата включён полный номер студенческого билета. Серверный ключ и цепочка из четырёх сертификатов хранятся в `auction-server.p12` под alias `auction-server`.

## Запуск приложения

1. Запустить PostgreSQL с базой `auction_db`.
2. Поместить подготовленное серверное хранилище `auction-server.p12` в папку `rbpo-lab6-pki` в домашнем каталоге пользователя. В Windows это `%USERPROFILE%\rbpo-lab6-pki\auction-server.p12`.
3. В IntelliJ IDEA добавить переменные в **Run → Edit Configurations → Environment variables**.

| Переменная | Значение |
|---|---|
| `DB_URL` | `jdbc:postgresql://localhost:5432/auction_db` |
| `DB_USER` | Пользователь PostgreSQL, например `auction_app` |
| `DB_PASSWORD` | Пароль пользователя PostgreSQL |
| `JWT_SECRET` | Секрет подписи JWT в Base64 |
| `TLS_KEYSTORE_PASSWORD` | Пароль серверного хранилища `auction-server.p12` |

`ADMIN_PASSWORD` задаёт пароль учебного администратора при создании его учётной записи в БД.

Запустить `RbpoLab2Application`. Ожидаемая строка в журнале — `Tomcat started on port 8443 (https)`. Настройки HTTPS находятся в `src/main/resources/application.yaml`. Хранилища `.p12` с закрытыми ключами и их пароли хранятся локально.

## Проверка в браузере

1. Сверить SHA-256 публичного сертификата `RBPO Root CA` с отпечатком из задания и добавить сертификат в доверенные корневые центры сертификации текущего пользователя Windows.
2. Открыть `https://localhost:8443/api/auth/me`. Страница открывается без предупреждения о сертификате. Без токена API возвращает `401 Unauthorized`.
3. Открыть сведения о сертификате в браузере и проверить, что в цепочке видны все четыре сертификата.

## Проверка в Postman

Импортировать [коллекцию ЛР6](postman/auction_lab6.postman_collection.json). Проверить `baseUrl` (`https://localhost:8443`) и задать `adminPass` локально во вкладке **Variables**. Добавить публичный `RBPO Root CA` в **Settings → Certificates → CA Certificates** и включить **SSL certificate verification**.

В папке **«0.1 Сценарий ротации и сессий»** выполнить первые два запроса:

1. `POST /api/auth/login` — `200 OK`, в ответе выдаются `accessToken` и `refreshToken`.
2. `GET /api/auth/me` — `200 OK` с профилем администратора при передаче полученного `accessToken` как Bearer-токена.