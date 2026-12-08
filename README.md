# serveltySDA

Projekt szkoleniowy (SDA): prosty „tweeter” na Servletach/JSP + Hibernate + MySQL, budowany do WAR.
Dane dostępowe do bazy czytane są ze zmiennych środowiskowych (`HibernateUtil`), skrypty SQL w `src/main/SQL`.

```bash
mvn package   # target/serveltySDA-1.0-SNAPSHOT.war -> wdrożenie na Tomcat
```

Uwaga: hasła użytkowników są przechowywane i porównywane jawnym tekstem — kod tylko do nauki.
