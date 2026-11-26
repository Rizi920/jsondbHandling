# jsondbHandling

A small Spring Boot REST service (2019) that stores employee records in a **JSON file** instead of a database,
with endpoints to create, update, delete and filter records.

## Endpoints

| Endpoint | Description |
|---|---|
| `/` | Create the JSON storage file if it does not exist |
| `/create` | Add an employee (JSON body) |
| `/update` | Update an employee (JSON body) |
| `/delete` | Delete an employee |
| `/filterByAge` | Filter employees by age (JSON body) |

## Tech stack

Java 8 · Spring Boot 2 · Maven · JSON file storage

## Getting started

```bash
./mvnw spring-boot:run
```

## Status

Archived: an early learning project. See [Ecommerce-app](https://github.com/Rizi920/Ecommerce-app)
for a more complete Spring Boot API.

## License

[MIT](LICENSE)
