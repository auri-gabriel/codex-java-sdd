# Project structure

Adapt this Spring Boot default to the repository when its existing layout differs.

```text
.
├── src/main/java/<base-package>/
│   ├── config/       # Spring beans, security, CORS, serialization
│   ├── controller/   # HTTP endpoints and response mapping
│   ├── dto/          # API input/output records
│   ├── exception/    # Domain exceptions and global HTTP handler
│   ├── mapper/       # Entity/DTO conversion
│   ├── model/        # Persistence entities
│   ├── repository/   # Data access
│   ├── service/      # Business rules
│   └── client/       # External API clients
├── src/main/resources/application.yml
├── src/test/java/<base-package>/
├── pom.xml or build.gradle
└── .env.example
```

Prefer `controller → service → repository`. Controllers should not expose persistence entities directly. Keep secrets out of `application.yml`; use environment variables and document them in `.env.example`.

