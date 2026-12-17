# Etapas e Conteúdos: Gerenciador de Metas e Despesas Compartilhadas

Documento 3 de 4 · Roadmap por fase, com conteúdos de estudo, entregas e definição de pronto

## 1. Como ler este roadmap

Cada fase segue a mesma estrutura:

- **Objetivo**: o que você passa a saber fazer.
- **Estudar antes**: conceitos para entender antes de codar.
- **Construir**: entregas concretas no projeto.
- **Definição de pronto**: checklist objetivo para encerrar a fase.
- **Pergunta de entrevista**: se você não consegue responder, a fase não terminou.

As estimativas assumem cerca de **6 a 8 horas por semana**. Se o seu ritmo for diferente, ajuste o prazo, mas não pule a definição de pronto. Total aproximado: **8 a 10 meses**.

## 2. Fase 0: Preparação (1 semana)

**Objetivo:** ambiente pronto e projeto organizado desde o primeiro commit.

**Estudar antes**

- Git: branches, commits semânticos, pull requests (mesmo trabalhando sozinho)
- Docker e Docker Compose básicos
- O que é uma API REST: verbos, status codes, recursos, idempotência

**Construir**

- Repositório no GitHub com README inicial, `.gitignore` e licença
- Projeto Spring Boot 3 (Java 21) gerado no Spring Initializr
- `docker-compose.yml` com PostgreSQL
- Pasta `docs/` com os 4 documentos deste guia e a pasta `docs/adr/`

**Definição de pronto**

- Aplicação sobe e responde em `/actuator/health`
- Banco sobe com `docker compose up`
- Primeiro ADR escrito (ex.: "Por que monólito modular")

## 3. Fase 1: Base sólida (5 a 6 semanas)

**Objetivo:** construir o núcleo do domínio com código limpo e banco bem modelado.

**Estudar antes**

- Arquitetura em camadas (controller, service, repository) e injeção de dependência
- JPA/Hibernate: entidades, relacionamentos, lazy vs eager, ciclo de vida
- DTOs e mapeamento (record + MapStruct ou manual)
- Bean Validation e tratamento de erros com `ProblemDetail` (RFC 7807)
- Modelagem relacional, chaves, índices e migrations
- Padrão Strategy (para as divisões de despesa)

**Construir** (RF-04 a RF-05, RF-08 a RF-13, RF-15 a RF-20, RF-22)

- Migrations Flyway versionadas para todo o modelo
- CRUD de grupos, membros, categorias, despesas, metas e aportes
- Divisão de despesas com Strategy (igual, percentual, valor fixo)
- Cálculo de saldo e settlements
- Paginação, ordenação e filtros (Specifications ou Querydsl)
- Tratamento global de exceções e documentação OpenAPI

**Definição de pronto**

- Todos os RF da fase funcionando via Swagger
- Nenhuma entidade JPA exposta diretamente na API
- Soma das parcelas sempre igual ao total (RN-02)
- ADR sobre representação de dinheiro e regra do centavo
- Diagrama ER no repositório

**Pergunta de entrevista:** qual a diferença entre `LAZY` e `EAGER`, e que problema cada um pode causar?

## 4. Fase 2: Testes (3 a 4 semanas)

**Objetivo:** ter confiança para mudar o código sem medo.

**Estudar antes**

- Pirâmide de testes: unitário, integração e ponta a ponta
- Mockito: mocks, stubs, spies e quando não mockar
- Test slices do Spring: `@WebMvcTest`, `@DataJpaTest`
- Testcontainers com PostgreSQL
- Cobertura (JaCoCo) e o que ela não mede
- Testes parametrizados e *test data builders*

**Construir**

- Testes unitários para todas as strategies de divisão, cálculo de saldo e regras de meta
- Testes de controller com `MockMvc`
- Testes de integração de repositório com Testcontainers
- Testes de integração ponta a ponta de um fluxo completo (criar grupo, lançar despesa, consultar saldo)
- Relatório JaCoCo com meta de 80% na camada de serviço

**Definição de pronto**

- Cada RN (RN-01 a RN-10) possui teste que a referencia
- Suite roda em menos de 2 minutos
- Matriz de rastreabilidade atualizada
- Pelo menos um bug encontrado e corrigido graças a um teste (registre no diário)

**Pergunta de entrevista:** quando você usa mock e quando usa um banco real nos testes?

## 5. Fase 3: Autenticação e segurança (4 semanas)

**Objetivo:** proteger a API e entender o modelo de ameaças básico.

**Estudar antes**

- Autenticação vs autorização
- Arquitetura do Spring Security (filter chain, `SecurityContext`)
- JWT: estrutura, assinatura, expiração, e por que não guardar dados sensíveis
- Refresh token com rotação e revogação
- Hash de senhas (BCrypt) e por que não usar SHA simples
- OWASP Top 10 (foco em Broken Access Control e Injection)
- CORS, CSRF e quando cada um importa

**Construir** (RF-01 a RF-03, RF-06, RF-07)

- Registro, login e refresh
- Filtro JWT e autorização por papel (`OWNER`/`MEMBER`)
- Autorização por recurso (só membros acessam dados do grupo)
- Convites com token aleatório, validade e uso único
- Rate limiting no login (Bucket4j ou similar)
- Segredos via variáveis de ambiente

**Definição de pronto**

- Testes provando que usuário de fora do grupo recebe `403`/`404` em todos os endpoints do grupo
- Testes de token expirado, adulterado e refresh reutilizado
- Checklist OWASP revisado e documentado
- ADR sobre estratégia de tokens

**Pergunta de entrevista:** como você invalida um JWT antes do fim da validade?

## 6. Fase 4: Performance e cache (3 a 4 semanas)

**Objetivo:** medir antes de otimizar, e cachear com consciência.

**Estudar antes**

- Problema N+1 e soluções (`JOIN FETCH`, `@EntityGraph`, projeções)
- Índices, `EXPLAIN ANALYZE` e custo de leitura vs escrita
- Estratégias de cache: cache-aside, write-through, TTL e invalidação
- Redis: estruturas de dados, expiração e persistência
- Optimistic vs pessimistic locking
- Idempotência em APIs

**Construir** (RF-13 audit, RF-14, RF-24)

- Medir a listagem de despesas com e sem N+1 (log do Hibernate)
- Índices nas queries mais usadas, comprovados com `EXPLAIN ANALYZE`
- Cache do saldo e do dashboard mensal com Redis
- Invalidação ao criar, editar ou excluir despesa
- `@Version` nos aportes de meta e teste de concorrência
- `Idempotency-Key` em `POST /expenses`
- Auditoria de despesas

**Definição de pronto**

- Número de queries por requisição documentado antes e depois
- Teste de concorrência provando que nenhum aporte é perdido
- Cache nunca retorna saldo desatualizado após uma escrita (teste)
- ADR sobre estratégia de cache e invalidação

**Pergunta de entrevista:** qual o maior risco de usar cache e como você o mitiga?

## 7. Fase 5: Mensageria e primeiro serviço extraído (4 a 5 semanas)

**Objetivo:** comunicação assíncrona e a primeira divisão em dois serviços.

**Estudar antes**

- Filas vs tópicos, produtor e consumidor, ack e nack
- RabbitMQ (exchanges, queues, bindings) e/ou Kafka (tópicos, partições, consumer groups)
- Entrega *at-least-once* e por que consumidores precisam ser idempotentes
- Retry, backoff e dead-letter queue
- Eventos de domínio e contratos de mensagem (versionamento)
- Quando extrair um serviço e como definir sua fronteira

**Construir** (RF-21, RF-23, RF-25 a RF-27)

- Publicação de `ExpenseCreated`, `GoalReached`, `BudgetExceeded`
- Novo projeto Spring Boot: **serviço de notificações**, com seu próprio banco
- Consumidores idempotentes com retry e DLQ
- Job agendado (`@Scheduled`) que dispara a geração do relatório mensal via fila
- ADR: RabbitMQ vs Kafka para este projeto

**Definição de pronto**

- Criar despesa gera notificação sem acoplar os serviços
- Mensagem que falha vai para a DLQ e pode ser reprocessada
- Mesma mensagem entregue duas vezes não gera notificação duplicada
- Os dois serviços sobem juntos no Docker Compose

**Pergunta de entrevista:** o que significa at-least-once delivery e como isso afeta seu consumidor?

## 8. Fase 5.5: Comunicação e consistência entre serviços (3 a 4 semanas)

**Objetivo:** lidar com falhas parciais, o maior desafio de microsserviços.

**Estudar antes**

- Falácias da computação distribuída
- Timeout, retry com backoff, circuit breaker e bulkhead (Resilience4j)
- Dual write problem e padrão Outbox
- Consistência eventual e noções de saga
- Testes de contrato (Pact ou Spring Cloud Contract)

**Construir** (RNF-14 a RNF-16)

- Tabela `outbox` no serviço principal e *relay* que publica eventos pendentes
- Chamada síncrona de um serviço ao outro (ex.: consulta de preferências de notificação) com timeout, retry e circuit breaker
- Teste de contrato entre os dois serviços
- Simular falha do broker e do serviço de notificações para observar o comportamento

**Definição de pronto**

- Derrubar o broker no meio de uma criação de despesa não perde evento nem gera inconsistência
- Circuit breaker abre e fecha conforme esperado (teste ou demonstração documentada)
- ADR sobre Outbox

**Pergunta de entrevista:** o que é o problema do dual write e como o Outbox o resolve?

## 9. Fase 6: Observabilidade (3 semanas)

**Objetivo:** enxergar o sistema funcionando, e quebrando.

**Estudar antes**

- Três pilares: logs, métricas e traces
- Métricas RED (rate, errors, duration) e USE
- Cardinalidade de métricas e seus riscos
- Correlation ID e propagação de contexto
- OpenTelemetry: spans, traces e exporters

**Construir** (RNF-17 a RNF-20)

- Actuator e Micrometer expondo métricas em formato Prometheus
- Prometheus e Grafana no Compose, com dashboard técnico (latência, erros, JVM) e de negócio (despesas por minuto)
- Logs JSON com correlation ID entre os dois serviços
- Tracing distribuído (OpenTelemetry com Jaeger ou Tempo)
- Alertas simples (erro acima de X%)

**Definição de pronto**

- Um único trace mostra despesa criada, evento publicado e notificação enviada
- Dado um erro, você acha a causa usando só logs, métricas e traces
- Dashboard exportado e versionado no repositório

**Pergunta de entrevista:** como você investigaria uma lentidão relatada em produção?

## 10. Fase 7: CI/CD e deploy em nuvem (4 semanas)

**Objetivo:** automatizar a entrega e rodar fora da sua máquina.

**Estudar antes**

- Integração e entrega contínuas, *trunk-based* vs GitFlow
- GitHub Actions: workflows, jobs, cache, secrets
- Dockerfile multi-stage, camadas e imagens enxutas
- Fundamentos de AWS: IAM, VPC, ECR, ECS/Fargate ou EC2, RDS, Secrets Manager
- Infra como código (Terraform) e 12-factor app
- Estratégias de deploy: rolling, blue/green

**Construir** (RNF-21 a RNF-24)

- Pipeline de CI: build, testes, JaCoCo e análise estática
- Pipeline de CD: build e push da imagem, deploy automático
- Dois serviços implantados, com banco gerenciado
- Health checks (liveness e readiness) configurados
- Opcional: infraestrutura criada com Terraform

**Definição de pronto**

- Merge na branch principal publica nova versão sem intervenção manual
- Rollback documentado e testado
- Custos monitorados (use limites de orçamento na conta AWS)
- README final com URL, diagrama de arquitetura e instruções

**Pergunta de entrevista:** descreva o caminho de um commit até a produção.

## 11. Fase 8 (extra): Polimento e aprofundamento

- Testes de carga com k6 e análise de gargalos (RNF-12)
- Refatoração para arquitetura hexagonal em um módulo
- Migrar a mensageria para Kafka e comparar (ou o inverso)
- Spring Cloud Gateway na frente dos serviços
- Gravar um vídeo curto de apresentação do projeto

## 12. Tabela-resumo

- **Fase 0** Preparação: 1 semana
- **Fase 1** Base sólida: 5 a 6 semanas
- **Fase 2** Testes: 3 a 4 semanas
- **Fase 3** Segurança: 4 semanas
- **Fase 4** Performance e cache: 3 a 4 semanas
- **Fase 5** Mensageria e extração: 4 a 5 semanas
- **Fase 5.5** Entre serviços: 3 a 4 semanas
- **Fase 6** Observabilidade: 3 semanas
- **Fase 7** CI/CD e nuvem: 4 semanas
- **Fase 8** Extra: livre
