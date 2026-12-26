# Innowise-Task-Gym

Веб-приложение на Java для управления пользователями фитнес-клуба (регистрация, аутентификация и работа с профилем).

## Стек технологий
- **Java**
- **Jakarta Servlets / JSP / JSTL**
- **JDBC** + **MySQL** (`mysql-connector-java 8.0.33`)
- **Apache Maven** (сборка `war`)
- **Log4j2** — логирование
- **jBCrypt** — хеширование паролей
- **JUnit 5** — подключён для тестирования

## Архитектура
Проект построен с разделением ответственности по слоям:
- `controller` — единая точка входа (`Controller`), обработка HTTP-запросов и маршрутизация.
- `command` — реализация паттерна **Command** (`Command`, `CommandFactory`, `CommandName`, `LoginCommand`, `RegisterCommand`, `LogoutCommand`, `DefaultCommand`).
- `service` — бизнес-логика (`UserService` / `UserServiceImpl`).
- `dao` — слой доступа к данным (`BaseDao`, `UserDao`, `UserDaoImpl`).
- `pool` — собственный пул соединений с БД (`ConnectionPool`, `ProxyConnection`).
- `entity` — доменные сущности (`User`, `Coach`, `AbstractEntity`).
- `manager` — загрузка параметров подключения (`PropertyManager`, `DBParameter`).
- `util` — вспомогательные утилиты (`PasswordHasher`).
- `exception` — пользовательские исключения (`DaoException`, `ServiceException`).

## Основной функционал
- Регистрация и авторизация пользователей с хешированием паролей (`jBCrypt`).
- Выход из системы (завершение сессии).
- Обработка ошибок с перенаправлением на страницу ошибок (`errorpage.jsp`).
- Логирование событий и исключений через Log4j2.

## Структура веб-страниц
- `index.jsp` — страница входа / стартовая страница.
- `register.jsp` — регистрация пользователя.
- `homepage.jsp` — личный кабинет / главная страница.
- `errorpage.jsp` — страница отображения ошибок.

## Сборка и запуск
1. Настройте параметры подключения к MySQL в `src/main/resources/db.properties`.
2. Соберите `war`-архив:
   ```bash
   mvn clean package
   ```
3. Разверните полученный файл из папки `target/` в сервлет-контейнер (например, **Apache Tomcat**).
