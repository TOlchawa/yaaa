# YAAA — Yet Another AI Arena

A Java learning project exploring bots, AI decisions, arenas, resources, and user interfaces. The repository contains a domain model, a simple implementation, engine and UI modules, and a small set of unit tests.

**Status:** early architectural prototype, not a playable or deployable application yet. Last code update: September 2024.

## Modules

| Module | Purpose |
|---|---|
| `yaaa-model` | bot, action, arena, map, field, and resource models |
| `yaaa-simple` | simple map, vector, bot, and AI implementations |
| `yaaa-engine` | engine module scaffold |
| `yaaa-ui` | UI contracts and a text UI scaffold |
| `yaaa-app` | application module scaffold |

The application and engine entry points currently print `Hello world!`; they do not start a complete arena simulation.

## Build and test

Requirements: JDK 21 and Maven 3.8+.

```bash
git clone https://github.com/TOlchawa/yaaa.git
cd yaaa
mvn test
```

The existing tests cover the simple map and vector implementations. No runnable release is published.

## License

Licensed under [GNU GPL v3](LICENSE).
