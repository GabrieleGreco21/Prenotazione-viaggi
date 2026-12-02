# ProgettoFinale

Applicazione web per cercare e prenotare viaggi. Gli utenti possono registrarsi, filtrare i viaggi per destinazione, formula o data di partenza e consultare le proprie prenotazioni. Gli amministratori possono aggiungere, modificare ed eliminare i viaggi.

Il backend usa Java 21, Spring Boot, Spring Security con JWT e PostgreSQL. Il frontend è scritto in HTML, CSS e JavaScript ed è servito dalla stessa applicazione.

![Pagina iniziale dell’applicazione Agenzia Viaggi](docs/home.png)

## Avvio locale

1. Avvia PostgreSQL su `localhost:5432` e crea il database con `CREATE DATABASE "ProgettoFinale";`. L'utente predefinito è `postgres`; puoi cambiarlo con `SPRING_DATASOURCE_USERNAME`.
2. Nella radice del progetto crea `config/application.properties` con queste proprietà. Git ignora questo file.

   ```properties
   spring.datasource.password=<password del tuo utente PostgreSQL>
   token.secret=<chiave casuale di almeno 32 byte>
   ```

   Puoi anche impostare direttamente le variabili d'ambiente `SPRING_DATASOURCE_PASSWORD` e `TOKEN_SECRET` nel processo che avvia l'app. Per generare una chiave in PowerShell, usa `[Convert]::ToBase64String([System.Security.Cryptography.RandomNumberGenerator]::GetBytes(32))`.

3. Apri la cartella del progetto in VS Code con **Extension Pack for Java**. Apri [ProgettoFinaleApplication.java](src/main/java/com/accenture/ProgettoFinale/ProgettoFinaleApplication.java) e seleziona **Run** sopra il metodo `main`. Da PowerShell puoi avviare la stessa applicazione con `.\mvnw.cmd spring-boot:run`.
4. Quando compare `Started ProgettoFinaleApplication`, apri [la home](http://localhost:8080/html/home.html). Hibernate crea le tabelle nel database al primo avvio. Dalla home puoi registrarti e accedere.
