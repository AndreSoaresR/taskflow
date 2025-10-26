# 1. Escolha do estilo arquitetural

Data: 26/10/2025

## Status
Aceito

## Contexto
O sistema TaskFlow é uma aplicação web para gerenciar tarefas pessoais e de equipe.  
Precisamos de uma arquitetura que facilite a manutenção, a escalabilidade e a separação de responsabilidades.

## Decisão
Adotaremos a **arquitetura em camadas (Layered Architecture)** com as seguintes divisões:
- **Apresentação (Front-end)**: interface web em React.
- **Negócio (Back-end)**: API REST em Node.js.
- **Persistência (Banco de Dados)**: acesso via ORM Sequelize.

## Consequências
- Maior organização e clareza no código.
- Facilidade de troca futura da camada de persistência ou de front-end.
- Um pouco mais de complexidade inicial na estrutura do projeto.
