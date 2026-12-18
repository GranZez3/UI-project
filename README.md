# UI-project

Автоматизированное тестирование веб-интерфейса, API и работа с базой данных на Java 17 + Maven.

## Стек и зависимости

Проект настроен через Maven (`pom.xml`, `groupId: org.example`, `artifactId: UI-project`, версия `1.0-SNAPSHOT`), кодировка исходников — `UTF-8`, целевая версия Java — `17`.

| Библиотека | Артефакт | Версия | Scope | Назначение |
| :--- | :--- | :--- | :--- | :--- |
| Selenium WebDriver | `org.seleniumhq.selenium:selenium-java` | `4.44.0` | `compile` | Автоматизация браузерных UI-сценариев |
| TestNG | `org.testng:testng` | `7.12.0` | `test` / `compile` | Запуск тестов, аннотации, data providers |
| WebDriverManager | `io.github.bonigarcia:webdrivermanager` | `6.3.4` | `compile` | Управление драйверами браузеров |
| REST Assured | `io.rest-assured:rest-assured` | `6.0.0` | `test` | Тестирование REST API |
| PostgreSQL JDBC | `org.postgresql:postgresql` | `42.7.13` | `compile` | Подключение и запросы к PostgreSQL |

## Требования

* JDK **17** (`JAVA_HOME` настроен)
* Apache **Maven** (или Maven Wrapper)
* Доступ к PostgreSQL (если тесты обращаются к БД)

## Быстрый старт

```bash
# Проверка зависимостей и компиляция
mvn clean test-compile

# Запуск всех тестов
mvn test

# Запуск конкретного тестового класса
mvn test -Dtest=ExampleTest
