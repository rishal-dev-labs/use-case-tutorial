# jpa-specification

Build one search endpoint that accepts any combination of filters, using **Spring Data JPA Specifications** and the **Criteria API**.

## The problem

A search screen usually starts with one filter and ends up with ten. Writing a repository method for every combination (`findByFirstNameAndEmailAndGender...`) quickly gets out of hand, and building SQL strings by hand is error-prone and unsafe.

![Wireframe of the search screen](WireFrame.jpg)

*The wireframe is the original idea. The operators available today are listed below.*

## The solution

The client sends a list of criteria. Each one becomes a type-safe predicate, and all of them are combined with `AND`.

```mermaid
flowchart LR
    A[POST /advance-search<br/>list of criteria] --> B[AdvanceSearchService]
    B --> C[SearchSpecification]
    C --> D[Operator<br/>LIKE, EQUALS, IN]
    D --> E[CriteriaAttributeBuilder<br/>which column]
    E --> F[(Customer table)]
```

| Class | Role |
|---|---|
| `SearchSpecification` | Turns the list of criteria into one JPA `Specification` |
| `Operator` | An enum where each operator builds its own predicate, so no `if` or `switch` is needed |
| `CriteriaAttributeBuilder` | Maps a search key to an entity field through the generated `Customer_` metamodel |
| `CustomerRepository` | Extends `JpaSpecificationExecutor` to run the specification |

## Run it

You need Java 17+ and Maven.

```bash
mvn spring-boot:run
```

The app starts on port 8080. Flyway creates an in-memory H2 table and loads 1,000 sample customers. The data is generated, not real.

## Try it

`POST http://localhost:8080/demo-service/advance-search`

```json
{
  "searchCriteria": [
    { "searchKey": "EMAIL",      "operator": "LIKE", "searchValue": "google" },
    { "searchKey": "GENDER",     "operator": "IN",   "searchValue": "Male,Female" }
  ]
}
```

```bash
curl -X POST http://localhost:8080/demo-service/advance-search \
  -H "Content-Type: application/json" \
  -d '{"searchCriteria":[{"searchKey":"LAST_NAME","operator":"EQUALS","searchValue":"Scrimshire"}]}'
```

```json
[
  {
    "firstName": "Faun",
    "lastName": "Scrimshire",
    "email": "fscrimshire2@tripod.com",
    "gender": "Female",
    "accountNumber": "tz1YuGM5tZp9gdeRaaM9DfcDzXCg9wo4BssP"
  }
]
```

### Search keys

`FIRST_NAME`, `LAST_NAME`, `EMAIL`, `GENDER`

### Operators

| Operator | Meaning | `searchValue` |
|---|---|---|
| `EQUALS` | Exact match | `Scrimshire` |
| `LIKE` | Contains the text | `google` |
| `IN` | Matches any value in the list | `Male,Female` (commas, no spaces) |

Text matching is case-sensitive.

## Extend it

- **New filter:** add a constant to `CriteriaAttributeBuilder` that returns the right `Customer_` field.
- **New operator:** add a constant to `Operator` and build its predicate.

Nothing else has to change.

## Good to know

- Results are not paged. For large tables, use `findAll(specification, pageable)`.
- `LIKE '%text%'` can't use a normal index, so it gets slow on big tables.

## Licence

[Apache License 2.0](LICENSE)
