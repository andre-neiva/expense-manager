# Expense Manager

API REST para gerenciar **despesas e metas compartilhadas** entre grupos de pessoas (casal, república, viagem). Projeto de aprendizado de backend com Java e Spring Boot, construído em fases, do CRUD ao deploy em nuvem.

> **Status:** Fase 0 concluída (ambiente e estrutura). Em andamento: Fase 1 (base do domínio).

## Stack

- Java 21, Spring Boot, Gradle (Kotlin DSL)
- PostgreSQL 17, Spring Data JPA, Flyway
- Spring Boot Actuator

Previsto nas próximas fases: JUnit e Testcontainers, Spring Security com JWT, Redis, RabbitMQ (ou Kafka), Prometheus e Grafana, GitHub Actions e deploy na AWS.

## Pré-requisitos

- JDK 21
- Docker com Docker Compose
- Git

## Como rodar

```bash
# 1. Subir o banco
docker compose up -d

# 2. Subir a aplicação
./gradlew bootRun

# 3. Verificar
curl http://localhost:8080/actuator/health
```

Resposta esperada: `{"status":"UP", ...}`

## Comandos úteis

```bash
./gradlew test          # roda os testes
./gradlew build         # compila, testa e empacota
docker compose down     # para o banco (mantém os dados)
docker compose down -v  # para o banco e apaga os dados
```

## Documentação

- [Escopo](docs/01-escopo.md)
- [Requisitos](docs/02-requisitos.md)
- [Etapas e conteúdos](docs/03-etapas.md)
- [Decisões de arquitetura (ADRs)](docs/adr/)

## Roadmap

- [x] Fase 0: Preparação
- [ ] Fase 1: Base sólida (domínio, JPA, Flyway)
- [ ] Fase 2: Testes
- [ ] Fase 3: Autenticação e segurança
- [ ] Fase 4: Performance e cache
- [ ] Fase 5: Mensageria e serviço de notificações
- [ ] Fase 5.5: Comunicação e consistência entre serviços
- [ ] Fase 6: Observabilidade
- [ ] Fase 7: CI/CD e deploy em nuvem
