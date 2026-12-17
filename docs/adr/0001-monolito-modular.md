# ADR 0001: Monólito modular antes de microsserviços

- **Status:** Aceita
- **Data:** 2026-12-17

## Contexto

Este é um projeto de aprendizado de backend com Java e Spring Boot. Quero dominar a base (modelagem, testes, segurança, cache) antes de adicionar a
complexidade de sistemas distribuídos. No trabalho já uso microsserviços, mas
o que quero treinar aqui é decidir *quando e como* dividir um sistema.

## Decisão

Iniciar como **monólito modular**, com pacotes separados por domínio
(`identity`, `groups`, `expenses`, `goals`, `reports`) e comunicação entre
módulos por interfaces. Na Fase 5, extrair o **serviço de notificações** como
um segundo serviço, comunicando-se por mensageria.

## Alternativas consideradas

- **Microsserviços desde o início:** mais fiel ao trabalho, mas multiplica
  infraestrutura, pipelines e configuração antes de dominar o básico.
- **Monólito sem módulos:** mais simples, mas dificulta a extração futura.

## Consequências

- Menos infraestrutura nas primeiras fases.
- As fronteiras entre módulos precisam ser respeitadas desde já (um módulo não
  acessa as tabelas ou repositórios de outro diretamente), para facilitar a
  extração depois.
- A extração do serviço de notificações permitirá comparar na prática os dois
  modelos.
