<div align="center">

![AziendaJava — illustrazione editoriale](assets/portfolio-cover.svg)

# AziendaJava

**Backend gestionale aziendale con API REST, identità, ruoli e persistenza relazionale.**

![Java](https://img.shields.io/badge/Java-21-A45C43)
![Spring_Boot](https://img.shields.io/badge/Spring_Boot-3.5.0-5B7760)
![Maven](https://img.shields.io/badge/Maven-Build-6D5C50)
![Status](https://img.shields.io/badge/Stato-Progetto_dimostrativo-B18C62)

[**Case study nel portfolio**](https://ilmuratore.github.io/portfolio/projects/azienda-java/) · [**API e controller**](src/main/java/com/example/demo/controllers) · [**Roadmap**](ROADMAP.md) · [**Changelog**](CHANGELOG.md)

</div>

## Panoramica

AziendaJava è un progetto dimostrativo per studiare un **backend aziendale basato su Java 21 e Spring Boot**. Il codice include entità JPA, repository, servizi, controller REST, DTO e componenti di sicurezza.

Non è un prodotto HR pronto per la produzione. La copertina è un'illustrazione concettuale, **non uno screenshot dell'interfaccia**.

## Funzionalità documentabili

| Area | Componenti presenti nel codice |
| --- | --- |
| **Anagrafica** | Persone, account e ruoli |
| **Organizzazione** | Dipartimenti, posizioni, team e permessi |
| **Attività** | Progetti, task e relative informazioni |
| **Autenticazione** | Spring Security, filtro JWT e gestione dell'accesso |
| **Persistenza** | Entità JPA, repository Spring Data e Hibernate |
| **API** | Controller REST, DTO e integrazione OpenAPI |
| **Supporto operativo** | Setup wizard e utilità per generare dati dimostrativi |
| **Audit** | Entità e componenti per i log di audit |

Le funzionalità e i permessi effettivi vanno verificati sugli endpoint: **la presenza di un controller non equivale a un contratto API stabile**.

## Stack

- **Runtime:** Java 21
- **Backend:** Spring Boot 3.5.0, Spring Web, Spring Data JPA e Spring Security
- **Persistenza:** Hibernate/JPA; configurazione con dialetto MariaDB e driver MySQL nel `pom.xml`
- **Autenticazione:** JWT
- **Documentazione:** springdoc OpenAPI
- **Build:** Maven (wrapper incluso)
- **Altri moduli:** MapStruct, Lombok e JavaFX come dipendenze; la UI JavaFX non è presentata come interfaccia completa

## Struttura

```text
src/main/java/com/example/demo/
├── config/               # Sicurezza, setup, eccezioni e validazione
├── controllers/          # Endpoint HTTP
├── dto/                  # Oggetti per request/response
├── entities/             # Modello JPA
├── repositories/         # Accesso ai dati
├── services/             # Logica applicativa
├── MainApp.java          # Sperimentazione JavaFX non completata
└── SpringBootApp.java    # Bootstrap Spring Boot
```

## Avvio locale

### Prerequisiti

- JDK 21
- Database relazionale compatibile con la configurazione JDBC
- Maven oppure il wrapper `mvnw` / `mvnw.cmd`

### Configurazione

Il file `src/main/resources/application.properties` richiede variabili d'ambiente, tra cui:

| Variabile | Uso |
| --- | --- |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | Connessione JDBC |
| `SERVER_PORT` | Porta HTTP |
| `AES_KEY` | Chiave di configurazione del modulo AES |
| `JWT_SECRET` | Firma dei token |
| `JWT_EXPIRATION` | Durata dei token in millisecondi |

**Non caricare credenziali o chiavi reali nel repository.** Usa valori locali sicuri e verifica il dialetto/driver con il database scelto.

### Esecuzione

```bash
git clone https://github.com/ilmuratore/AziendaJava.git
cd AziendaJava
./mvnw spring-boot:run
```

Su Windows usa `mvnw.cmd spring-boot:run`.

Per compilare e lanciare i test:

```bash
./mvnw test
./mvnw package
```

Se l'applicazione parte correttamente, la documentazione interattiva OpenAPI è generalmente raggiungibile a `http://localhost:<SERVER_PORT>/swagger-ui/index.html`; verifica il percorso e le autorizzazioni nella configurazione locale.

## Limiti e verifica

- **JavaFX non è una GUI gestionale completata:** `MainApp.java` contiene codice sperimentale con il bootstrap JavaFX disattivato.
- Il README precedente elencava versioni di componenti e istruzioni non sempre coerenti con il `pom.xml`; questa versione usa **file e dipendenze effettivamente dichiarati**.
- Non sono fornite metriche di carico, prove di sicurezza indipendenti o evidenze di un deployment di produzione.
- Prima di impiegare il progetto con dati reali verifica controlli di accesso, gestione delle password, chiavi e policy di migrazione dello schema.

## Autore e licenza

[Simone Iengo](https://github.com/ilmuratore) · [Portfolio](https://ilmuratore.github.io/portfolio/)

Licenza: [MIT](LICENSE).
