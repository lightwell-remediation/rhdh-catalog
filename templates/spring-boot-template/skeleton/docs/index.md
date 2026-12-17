# 🏠 ${{ values.name }}

Spring Boot proof of concept on Java 17 and Maven. Public REST APIs follow an API-first
contract in `openapi/openapi.yaml`.

Repository: <https://github.com/${{ values.organization }}/${{ values.name }}>

| Component | Version |
| --- | --- |
| Java | 17 |
| Spring Boot | 2.7.18 |
| Build tool | Maven |

## 📚 Documentation

| Document | What it covers |
| --- | --- |
| [Architecture](ARCHITECTURE.md) | Layered design, API-first flow, and Lightwell integration |
| [REST API](API.md) | API-first workflow, samples, and the contract checklist |
| [Build and run](BUILD-AND-RUN.md) | Credentials, Maven goals, packaging, and local startup |
| [Testing](TESTING.md) | Test strategy, layout, and commands |
| [Documentation](DOCUMENTATION.md) | How to write and maintain project docs |
| [Conventions](CONVENTIONS.md) | Code and documentation conventions for any change |

## 🚀 Quick start

Build and run details are in [Build and run](BUILD-AND-RUN.md). From the repository root:

```bash
export LW_USERNAME="REPLACE_WITH_YOUR_LW_USERNAME"
export LW_PASSWORD="REPLACE_WITH_YOUR_LW_PASSWORD"
mvn -s settings.xml spring-boot:run
```

The greetings API listens on port 8080: `GET /api/greetings`.
