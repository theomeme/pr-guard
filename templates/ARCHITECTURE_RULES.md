# Regras de arquitetura

Cada regra tem um ID estável e um nível. `MUST` quebrado bloqueia o merge. `SHOULD` quebrado vira aviso.
Escreva regras verificáveis olhando o diff: o que é proibido, onde, e um exemplo. Substitua os exemplos abaixo pelas regras reais do projeto.

## Camadas

- **ARQ-001 (MUST)** `domain/` não importa nada de `infra/`, `api/` nem de bibliotecas de I/O (ORM, HTTP, filas).
  Errado: `from infra.db import session` dentro de `domain/orders.py`.
- **ARQ-002 (MUST)** Controllers em `api/` só chamam casos de uso em `application/`. Nunca acessam repositórios diretamente.
- **ARQ-003 (SHOULD)** Um caso de uso por arquivo em `application/use_cases/`.

## Fronteiras e dados

- **ARQ-010 (MUST)** Toda entrada externa é validada por um schema na borda (`api/schemas/`) antes de chegar ao domínio.
- **ARQ-011 (MUST)** SQL só via repositórios em `infra/repositories/`. Nada de SQL montado com string fora dali.
- **ARQ-012 (MUST)** Migrações têm `down` funcional.

## Segurança

- **ARQ-020 (MUST)** Todo endpoint novo declara a política de autorização (`@requires(...)`). Endpoint público precisa de `@public` explícito.
- **ARQ-021 (MUST)** Nenhum segredo no código. Configuração sensível vem de variáveis de ambiente.

## Dependências e testes

- **ARQ-030 (SHOULD)** Dependência nova precisa de justificativa na descrição do PR.
- **ARQ-031 (MUST)** Comportamento novo em `domain/` ou `application/` vem com teste.
