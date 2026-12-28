# document-service

Generate **PDF bills**, **Code 39 barcodes** and **Excel files** from a Spring Boot REST API.

## The problem

Business applications need documents: invoices, labels, exports. Drawing a PDF in Java code is slow to write and hard to change. This project keeps the layout in templates and the data in Java.

## How it works

```mermaid
flowchart LR
    R[REST request] --> T[Thymeleaf<br/>fills an XSL-FO template]
    T --> F[Apache FOP<br/>renders the layout]
    B[Barcode4J] --> F
    F --> P[PDF]
    D[(Oracle<br/>customers)] --> X[Apache POI]
    X --> E[Excel file]
```

| Output | How |
|---|---|
| **PDF** | Thymeleaf fills an XSL-FO template, and Apache FOP turns it into a PDF |
| **Barcode** | Barcode4J draws a Code 39 barcode inside the same template |
| **Excel, simple** | `CustomerXLSUsualDocumentService` writes each column by hand |
| **Excel, generic** | `XLSDocumentWriter` works for any class with `@XLSColumn` on its fields |

The two Excel versions do the same job on purpose, so you can compare them.

### Generic Excel export

Annotate a class and the writer does the rest:

```java
@Data
public class CustomerData {

    @XLSColumn(columnIndex = 0, headerName = "Customer Id")
    private long customerId;

    @XLSColumn(columnIndex = 1, headerName = "Email Address")
    private String emailAddress;
}
```

Each data type has its own formatter (strategy pattern), picked at runtime with Spring Plugin. To support a new type, add a formatter.

## Run it

You need **Java 21+**, **Maven** and an **Oracle database** with a `CUSTOMERS` table in the `CO` schema (`customer_id`, `email_address`, `full_name`).

1. Set your own database URL, user and password in `src/main/resources/application.yml`.
2. Start the app:

```bash
mvn spring-boot:run
```

3. Open Swagger UI: http://localhost:8080/document-service/swagger-ui/index.html

## Endpoints

Base path: `/document-service`

| Method | Path | Returns |
|---|---|---|
| `GET` | `/barcodes` | PDF with a random Code 39 barcode |
| `POST` | `/bills` | PDF bill with item prices, discount and total |
| `GET` | `/documents?docName=Customers` | Excel file, simple version |
| `GET` | `/documents/generic?docName=Customers` | Excel file, generic version |

### Example: create a bill

```bash
curl -X POST http://localhost:8080/document-service/bills \
  -H "Content-Type: application/json" \
  -d @src/test/resources/data/test-bill-template-request.json \
  -o bill.pdf
```

The service calculates each item's price, the total and the discount.

## Sample output

![PDF with a Code 39 barcode](Code39_Barcode_Example_Image.png)

## Video

[Generating PDF files with Apache FOP, Thymeleaf and Spring Boot](https://www.youtube.com/watch?v=DMH0VUH8r1U)

## References

- [Apache FOP](https://xmlgraphics.apache.org/fop/)
- [Barcode4J](http://barcode4j.sourceforge.net/)
- [XSL-FO tutorial](https://w3schools.sinsixx.com/xslfo/xslfo_xslt.asp.htm)

## Licence

[Apache License 2.0](LICENSE.md)
