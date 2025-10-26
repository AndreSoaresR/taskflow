# 3. Escolha da ferramenta de integração e entrega contínua

Data: 26/10/2025

## Status
Aceito

## Contexto
Queremos automatizar testes e implantação a cada push no GitHub.  
A ferramenta deve ser integrada facilmente ao repositório.

## Decisão
Utilizaremos **GitHub Actions** como ferramenta de CI/CD.

## Consequências
- Integração nativa com o GitHub.
- Configuração simples via arquivo `.github/workflows/`.
- Reduz necessidade de servidores externos (como Jenkins).
- Custo zero para projetos públicos.
