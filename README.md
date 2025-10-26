# 🕊️ TaskFlow – Sistema de Gerenciamento de Tarefas

## 📘 Sobre o projeto
O TaskFlow é um sistema web que permite aos usuários criar, organizar e acompanhar tarefas pessoais e de equipe de forma prática.

---

## 🧠 O que são ADRs?

**ADRs (Architecture Decision Records)** são **registros formais das decisões de arquitetura** tomadas durante o desenvolvimento de um sistema.

Eles documentam:
- **Contexto** (por que a decisão é necessária),
- **Decisão tomada**, e
- **Consequências** (impactos da escolha).

---

## 🧾 Como foram registrados

As decisões foram registradas usando a ferramenta **adr-tools**, que automatiza a criação e numeração dos arquivos.

Passos realizados:
```bash
sudo apt install adr-tools
adr init doc/adr
adr new "Escolha do estilo arquitetural"
adr new "Escolha do banco de dados"
adr new "Escolha da ferramenta de integração contínua"
```

Cada ADR foi versionado no GitHub dentro da pasta `doc/adr`.

---

## 🧩 Decisões tomadas

1. **Estilo Arquitetural:** Arquitetura em camadas (separação entre front-end, back-end e banco de dados).  
2. **Banco de Dados:** PostgreSQL, por sua robustez e suporte a relacionamentos complexos.  
3. **CI/CD:** GitHub Actions, pela integração direta e facilidade de automação.

---

## 📂 Estrutura de diretórios

```
taskflow/
├── doc/
│   └── adr/
│       ├── 0001-escolha-do-estilo-arquitetural.md
│       ├── 0002-escolha-do-banco-de-dados.md
│       └── 0003-escolha-da-ferramenta-de-ci-cd.md
├── src/
│   └── ...
├── README.md
└── .gitignore
```


