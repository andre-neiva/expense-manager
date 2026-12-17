# Requisitos do Projeto: Gerenciador de Metas e Despesas Compartilhadas

Documento 2 de 4 · Requisitos funcionais, não funcionais e regras de negócio

## 1. Como usar este documento

Cada requisito tem um código (RF, RN ou RNF) para você referenciar em commits, branches, issues e testes. Exemplo: `feat(RF-12): cria despesa com divisão igualitária`. Isso treina rastreabilidade, algo comum em times profissionais.

Cada requisito funcional tem uma **fase** de implementação, definida no documento de Etapas e Conteúdos.

## 2. Requisitos funcionais (RF)

### Identidade e acesso

- **RF-01** O usuário pode se cadastrar com nome, e-mail e senha. (Fase 3)
- **RF-02** O usuário pode fazer login e receber access token e refresh token. (Fase 3)
- **RF-03** O usuário pode renovar o access token com o refresh token. (Fase 3)
- **RF-04** O usuário pode consultar e atualizar o próprio perfil. (Fase 1)

### Grupos

- **RF-05** O usuário pode criar um grupo e se torna seu `OWNER`. (Fase 1)
- **RF-06** O `OWNER` pode gerar um convite com token e validade. (Fase 3)
- **RF-07** Um usuário autenticado pode aceitar um convite válido e entrar no grupo. (Fase 3)
- **RF-08** O `OWNER` pode remover membros, e qualquer membro pode sair do grupo. (Fase 1)
- **RF-09** O usuário pode listar os grupos de que participa. (Fase 1)

### Despesas

- **RF-10** Qualquer membro pode registrar uma despesa informando valor, descrição, data, categoria e quem pagou. (Fase 1)
- **RF-11** A despesa pode ser dividida de três formas: igual entre participantes, por percentual ou por valor fixo. (Fase 1)
- **RF-12** O usuário pode listar despesas com paginação, ordenação e filtros por período, categoria e pagador. (Fase 1)
- **RF-13** O autor pode editar ou excluir (soft delete) uma despesa, gerando registro de auditoria. (Fase 1 e 4)
- **RF-14** O sistema deve aceitar `Idempotency-Key` em `POST /expenses` para evitar duplicidade. (Fase 4)

### Saldos e acertos

- **RF-15** O usuário pode consultar o saldo do grupo: quanto cada membro deve ou tem a receber. (Fase 1)
- **RF-16** O usuário pode registrar um acerto (settlement) entre dois membros. (Fase 1)
- **RF-17** O sistema sugere o menor conjunto de transferências para quitar todas as dívidas (simplificação de dívidas). (Fase 1, desafio extra)

### Metas

- **RF-18** O `OWNER` pode criar uma meta com nome, valor-alvo e prazo. (Fase 1)
- **RF-19** Qualquer membro pode registrar um aporte em uma meta ativa. (Fase 1)
- **RF-20** O sistema calcula e exibe o progresso da meta (valor acumulado e percentual). (Fase 1)
- **RF-21** Ao atingir o valor-alvo, a meta é marcada como concluída e um evento é publicado. (Fase 5)

### Orçamento e relatórios

- **RF-22** O `OWNER` pode definir orçamento mensal por categoria. (Fase 1)
- **RF-23** O sistema alerta (evento) quando o gasto da categoria ultrapassa 80% e 100% do orçamento. (Fase 5)
- **RF-24** O usuário pode consultar um dashboard mensal com total gasto por categoria e por membro. (Fase 4)
- **RF-25** O sistema gera um relatório mensal de forma assíncrona e notifica o grupo quando estiver pronto. (Fase 5)

### Notificações (serviço separado)

- **RF-26** O serviço de notificações consome os eventos `ExpenseCreated`, `GoalReached`, `BudgetExceeded` e `ReportReady`. (Fase 5)
- **RF-27** Cada notificação é registrada com status (`PENDING`, `SENT`, `FAILED`) e consultável por API. (Fase 5)

## 3. Regras de negócio (RN)

- **RN-01** Valores monetários usam `BigDecimal` com escala 2 e `RoundingMode.HALF_EVEN`, ou centavos em `long`.
- **RN-02** A soma das parcelas (`ExpenseSplit`) deve ser exatamente igual ao valor total da despesa.
- **RN-03** Em divisão igualitária, o centavo restante vai para o pagador (ou segue outra regra documentada em ADR).
- **RN-04** Percentuais de uma divisão devem somar exatamente 100%.
- **RN-05** Só membros ativos do grupo veem ou alteram dados do grupo. Acesso indevido retorna `403` (ou `404`, conforme decisão registrada em ADR).
- **RN-06** Meta concluída, cancelada ou vencida não aceita aportes.
- **RN-07** Um settlement não pode ser maior que a dívida atual entre os dois membros.
- **RN-08** Convite expirado ou já utilizado é rejeitado.
- **RN-09** Exclusão de despesa é lógica, e o saldo é recalculado desconsiderando despesas excluídas.
- **RN-10** Todo membro que sai do grupo mantém seu histórico, e o saldo pendente impede a saída até ser quitado.

## 4. Requisitos não funcionais (RNF)

### Qualidade de código e testes

- **RNF-01** Cobertura mínima de 80% na camada de serviço, medida com JaCoCo.
- **RNF-02** Toda regra de negócio (RN) tem ao menos um teste automatizado que a referencia.
- **RNF-03** Testes de integração usam Testcontainers (Postgres real), não H2.

### Segurança

- **RNF-04** Senhas armazenadas com BCrypt. Nenhum segredo versionado no repositório.
- **RNF-05** Autenticação stateless com JWT. Access token curto (15 min) e refresh token com rotação.
- **RNF-06** Rate limiting nos endpoints de autenticação.
- **RNF-07** Entradas validadas com Bean Validation. Respostas de erro não vazam detalhes internos.
- **RNF-08** Checklist do OWASP Top 10 revisado ao fim da Fase 3, com notas.

### Performance e escalabilidade

- **RNF-09** Listagens sempre paginadas, com tamanho máximo de página.
- **RNF-10** Sem problema N+1 nos endpoints principais (verificado por teste ou log de queries).
- **RNF-11** Saldo e dashboard servidos do cache quando possível, com invalidação correta.
- **RNF-12** p95 abaixo de 300 ms nos endpoints de leitura sob carga moderada (teste com k6).

### Confiabilidade e consistência

- **RNF-13** Aportes concorrentes na mesma meta não perdem atualizações (optimistic locking).
- **RNF-14** Publicação de eventos usa padrão Outbox para não divergir do banco.
- **RNF-15** Consumidores são idempotentes, com retry e dead-letter queue.
- **RNF-16** Chamadas síncronas entre serviços têm timeout, retry limitado e circuit breaker.

### Observabilidade

- **RNF-17** Logs estruturados (JSON) com correlation ID propagado entre serviços.
- **RNF-18** Métricas técnicas e de negócio expostas via Actuator/Micrometer e visíveis em dashboard Grafana.
- **RNF-19** Tracing distribuído com OpenTelemetry cobrindo o fluxo despesa → evento → notificação.
- **RNF-20** Endpoints de health check (liveness e readiness).

### Entrega e operação

- **RNF-21** Todo o ambiente local sobe com `docker compose up`.
- **RNF-22** Pipeline de CI executa build, testes e análise a cada push e pull request.
- **RNF-23** Imagens Docker multi-stage, rodando com usuário não root.
- **RNF-24** Deploy automatizado para ambiente de nuvem a partir da branch principal.

### Documentação

- **RNF-25** API documentada com OpenAPI, com exemplos de request e response.
- **RNF-26** README com visão geral, diagrama de arquitetura e passo a passo para rodar.
- **RNF-27** Decisões relevantes registradas em ADRs numerados.

## 5. Exemplo de critério de aceite

Use este formato (Dado/Quando/Então) para cada RF antes de implementá-lo.

**RF-11, divisão igualitária**

- **Dado** um grupo com três membros e uma despesa de R$ 100,00 paga por Ana
- **Quando** a despesa é criada com divisão igualitária entre os três
- **Então** as parcelas somam exatamente R$ 100,00 (R$ 33,34 para Ana e R$ 33,33 para cada um dos outros)
- **E** o saldo do grupo mostra que cada um dos outros deve R$ 33,33 a Ana

## 6. Matriz de rastreabilidade (modelo)

Mantenha uma tabela simples no repositório (`docs/rastreabilidade.md`) ligando cada requisito ao código e ao teste que o cobre:

- **RF-11** → `SplitStrategy`, `ExpenseService` → `EqualSplitStrategyTest`, `ExpenseIntegrationTest`
- **RN-02** → `ExpenseService.validateSplits` → `ExpenseServiceTest.shouldRejectSplitsNotMatchingTotal`

Atualize a matriz ao concluir cada fase.
