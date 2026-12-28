# use-case-tutorial

Small, focused Spring Boot projects. Each one solves a problem that keeps coming up in real applications, with code you can run, read and reuse.

## Projects

| Project | Problem it solves | Main tools | Status |
|---|---|---|---|
| [**jpa-specification**](jpa-specification) | Search with any mix of filters, without a new query for each combination | Spring Data JPA, Criteria API, H2, Flyway | Ready |
| [**document-service**](document-service) | Generate PDF bills, Code 39 barcodes and Excel files from a REST API | Thymeleaf, Apache FOP, Barcode4J, Apache POI | Ready |
| [jackson-internationalisation](jackson-internationalisation) | Translate JSON responses by language with Jackson | Spring Boot, Jackson | Planned |
| [jpa-convertor](jpa-convertor) | Map custom Java types to database columns with JPA converters | JPA | Planned |

New here? Start with **jpa-specification**. It uses an in-memory database, so there is nothing to install besides Java and Maven.

## Quick start

```bash
git clone https://github.com/rishal-dev-labs/use-case-tutorial.git
cd use-case-tutorial/jpa-specification
mvn spring-boot:run
```

Then search for customers:

```bash
curl -X POST http://localhost:8080/demo-service/advance-search \
  -H "Content-Type: application/json" \
  -d '{"searchCriteria":[{"searchKey":"LAST_NAME","operator":"EQUALS","searchValue":"Scrimshire"}]}'
```

## Requirements

| Project | Java | Database |
|---|---|---|
| jpa-specification | 17+ | None (H2 in memory) |
| document-service | 21+ | Oracle |

Both need Maven 3.6 or later. Each project is independent, so build it from its own folder.

## Contributing

Found a bug, or have a use case worth adding? Open an issue or a pull request. Keep each project small, and explain the problem before the solution.

## Licence

[Apache License 2.0](LICENSE)

---

Built by [Rishal Dev Singh](https://www.linkedin.com/in/rishal-dev-singh/), part of [rishal-dev-labs](https://github.com/rishal-dev-labs).
