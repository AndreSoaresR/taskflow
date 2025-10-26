# 2. Escolha do banco de dados

Data: 26/10/2025

## Status
Aceito

## Contexto
Precisamos armazenar tarefas, usuários e projetos com relacionamentos claros entre eles.  
O sistema exige integridade referencial e consultas complexas.

## Decisão
Escolheremos um **banco de dados relacional: PostgreSQL**.

## Consequências
- Facilita consultas relacionais e uso de joins.
- Suporte maduro e amplamente compatível com ORMs.
- Menor flexibilidade para dados altamente não estruturados.

## Relacionamentos
Este ADR depende do [ADR 0001 - Escolha do estilo arquitetural](0001-escolha-do-estilo-arquitetural.md),
que define o uso de uma camada de persistência via ORM.
