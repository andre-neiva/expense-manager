# Escopo do Projeto: Gerenciador de Metas e Despesas Compartilhadas

Documento 1 de 4 · Projeto de aprendizado backend com Java e Spring Boot

## 1. Visão geral

Uma API REST para grupos de pessoas (casal, república, viagem, amigos) registrarem despesas compartilhadas, saberem quem deve quanto a quem e acompanharem metas financeiras coletivas.

O produto em si é secundário. **O objetivo real é aprender**: cada funcionalidade existe para forçar o contato com uma competência de backend usada no mercado (modelagem, testes, segurança, cache, mensageria, observabilidade, CI/CD e comunicação entre serviços).

## 2. Objetivos de aprendizado

- Construir uma API REST completa, do zero ao deploy, com qualidade de produção.
- Dominar o ciclo de uma feature: modelagem, implementação, teste, segurança, observação e entrega.
- Entender na prática a diferença entre monólito modular e microsserviços, partindo de um e extraindo o outro.
- Criar um portfólio técnico documentado (README, ADRs, diagramas, pipeline) que possa ser mostrado em entrevistas.
- Ganhar repertório para sair de trainee para júnior com segurança técnica.

## 3. Público-alvo do produto (fictício)

Pessoas que dividem gastos e querem juntar dinheiro para um objetivo comum. Os usuários criam grupos, convidam membros, lançam despesas, acompanham saldos e aportam em metas.

## 4. Dentro do escopo

- Cadastro, autenticação e autorização de usuários.
- Grupos com membros e papéis (`OWNER` e `MEMBER`), com convite por link.
- Despesas com categoria, data e divisão entre membros (igual, percentual ou valor fixo).
- Saldo do grupo (quem deve a quem) e acertos de contas (settlements).
- Metas do grupo com valor-alvo, prazo e aportes.
- Orçamento mensal por categoria.
- Relatório mensal gerado de forma assíncrona.
- Notificações por evento (despesa criada, meta atingida), em serviço separado.
- Observabilidade, pipeline de CI/CD e deploy em nuvem.

## 5. Fora do escopo

- Interface front-end (a API é testada via Swagger, Postman ou testes automatizados).
- Integração com bancos reais, Open Finance ou meios de pagamento.
- Múltiplas moedas e conversão cambial.
- Aplicativo mobile.
- Microsserviços além do serviço de notificações (evita dispersão do foco).

## 6. Modelo de domínio

- **User**: conta do usuário.
- **Group**: grupo com nome, descrição e membros.
- **GroupMember**: vínculo entre usuário e grupo, com papel.
- **Invite**: convite com token e data de expiração.
- **Category**: categoria de despesa (alimentação, moradia, lazer).
- **Expense**: despesa paga por um membro.
- **ExpenseSplit**: parcela devida por cada membro numa despesa.
- **Settlement**: pagamento entre dois membros para quitar dívida.
- **Goal**: meta do grupo com valor-alvo e prazo.
- **Contribution**: aporte de um membro numa meta.
- **Budget**: limite mensal por categoria e grupo.
- **AuditLog**: histórico de alterações em despesas.

## 7. Regras de negócio centrais

- Valores monetários usam `BigDecimal` (ou centavos em `long`). Nunca `double`.
- A soma das parcelas de uma despesa deve ser exatamente igual ao valor total. O centavo que sobra é distribuído por regra documentada.
- Só membros do grupo enxergam e alteram seus dados.
- Uma meta concluída ou vencida não aceita novos aportes.
- Um settlement não pode exceder a dívida existente entre as duas pessoas.
- Alterações de despesa geram registro de auditoria e a exclusão é lógica (soft delete).

## 8. Arquitetura

**Estratégia: monólito modular primeiro, extração de serviço depois.**

- **Serviço principal** (monólito modular): módulos `identity`, `groups`, `expenses`, `goals`, `reports`, com fronteiras claras entre pacotes e comunicação por interfaces.
- **Serviço de notificações**: extraído na fase de mensageria. Consome eventos do broker e envia notificações (e-mail simulado, log, webhook).
- **Infraestrutura**: PostgreSQL, Redis, RabbitMQ (ou Kafka), Prometheus e Grafana, todos via Docker Compose localmente.

## 9. Stack tecnológica

- **Linguagem e framework**: Java 21, Spring Boot 3, Spring Web, Spring Data JPA, Spring Security.
- **Banco**: PostgreSQL com migrations Flyway.
- **Cache**: Redis com Spring Cache.
- **Mensageria**: RabbitMQ (ou Kafka, a decidir na Fase 5 via ADR).
- **Testes**: JUnit 5, Mockito, Testcontainers, JaCoCo, REST Assured.
- **Observabilidade**: Actuator, Micrometer, Prometheus, Grafana, OpenTelemetry.
- **Resiliência**: Resilience4j.
- **DevOps**: Docker (multi-stage), GitHub Actions, AWS (ECS ou EC2), Terraform opcional.
- **Documentação**: OpenAPI/Swagger, README, ADRs, diagramas (Mermaid ou draw.io).

## 10. Endpoints principais (esboço)

- `POST /auth/register`, `/auth/login`, `/auth/refresh`
- `POST /groups`, `GET /groups/{id}`
- `POST /groups/{id}/invites`, `POST /invites/{token}/accept`
- `POST /groups/{id}/expenses`, `GET /groups/{id}/expenses?from=&to=&category=`
- `GET /groups/{id}/balances`, `POST /groups/{id}/settlements`
- `POST /groups/{id}/goals`, `POST /goals/{id}/contributions`
- `GET /groups/{id}/reports/monthly?month=2026-12`

## 11. Desafios técnicos propositais

- **Concorrência**: aportes simultâneos na mesma meta (optimistic locking com `@Version`).
- **Idempotência**: `POST /expenses` repetido não pode duplicar a despesa (`Idempotency-Key`).
- **Consistência entre serviços**: padrão Outbox para salvar e publicar evento sem inconsistência.
- **Performance**: eliminar N+1 na listagem de despesas e cachear saldo e dashboard.
- **Resiliência**: retry, circuit breaker e dead-letter queue.

## 12. Critérios de sucesso do projeto

- Todas as fases concluídas com a definição de pronto atendida.
- Cobertura de testes acima de 80% na camada de serviço e regras de negócio.
- Pipeline verde no GitHub Actions e aplicação rodando na nuvem.
- README claro, com diagrama de arquitetura e instruções para subir tudo com um comando.
- Pelo menos um ADR por decisão relevante (ex.: RabbitMQ vs Kafka, estratégia de split, modelo de autenticação).
- Capacidade de explicar em voz alta cada decisão técnica do projeto.
