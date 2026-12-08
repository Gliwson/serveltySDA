# serveltySDA

Szkoleniowa aplikacja "Tweeter" (kurs SDA): servlety + JSP + Hibernate + MySQL, pakowana do WAR.
Status: ćwiczenie szkoleniowe, nie do użycia produkcyjnego (hasła użytkowników są porównywane jawnym tekstem).

## Wymagania
Java 8+ (sprawdzone na 21), Maven, MySQL, kontener servletów (Tomcat 9 / Jetty).

## Konfiguracja
Połączenie z bazą pochodzi ze zmiennych środowiskowych (kropki w nazwach zamieniane na `_`):
`hibernate_connection_username`, `hibernate_connection_password`, `hibernate_connection_url`
(adres bazy bez nazwy; nazwa bazy = nazwa użytkownika). Schemat: `src/main/SQL/create.sql`.

## Budowanie
```bash
mvn -B package   # target/*.war
```
