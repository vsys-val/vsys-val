# Valério

**Backend em Python e engenharia de dados.** Sétimo período de Ciência da Computação na UERJ, procurando estágio ou primeira vaga.

Escrevo backend. Antes disso, escrevo a pergunta que o código precisa responder.

→ **[vsys-val.github.io](https://vsys-val.github.io)**

---

## Como eu trabalho

Seis linhas, nessa ordem. Cada uma só faz sentido depois da anterior.

1. **Problema antes da solução.** Se ninguém sabe qual dor está sendo resolvida, o projeto começou torto.
2. **Risco antes do documento.** Documento que não muda uma decisão é decoração com frontmatter.
3. **Métrica antes do MVP.** Entregar rápido é fácil. Entregar algo mensurável é o que separa protótipo de produto.
4. **Simples o bastante para aguentar.** Abstração que ninguém pediu é dívida técnica com boas intenções.
5. **Honestidade cedo.** A conversa desconfortável no dia 3 custa menos que a surpresa no dia 30.
6. **Produção exige operação.** Deploy não é entrega: precisa de rollback, log e um jeito de perceber que quebrou.

---

## Projetos

Descritos pela decisão que tomei, não pela lista de tecnologia.

| Projeto | O que é | Decisão que importa |
|---|---|---|
| **[fastapi-merchant-app](https://github.com/vsys-val/fastapi-merchant-app)** | API de catálogo e avaliações, **em produção** (Render + Supabase) | Credencial administrativa só para migração e papel de privilégio mínimo no runtime, com RLS ligado. 127 testes e smoke test diário contra a API publicada. |
| **[job-market-monitor](https://github.com/vsys-val/job-market-monitor)** | Coletor de vagas remotas de dados, de duas APIs para um modelo só | Deduplicação por URL na persistência, não no consumo. As duas fontes publicam a mesma vaga. |
| **ForHouse** *(UERJ, em grupo)* | Plataforma de serviços domésticos em Spring Boot | Enum de situação como coluna persistida *e* fábrica do objeto de estado (`@Transient`, reconstruído no `@PostLoad`), em vez de cinco entidades só para satisfazer um padrão. |

Também: [spring-park-api](https://github.com/vsys-val/spring-park-api) · [computer-vision-fundamentals](https://github.com/vsys-val/computer-vision-fundamentals) · [linux-cli-survival-kit](https://github.com/vsys-val/linux-cli-survival-kit)

---

## Ferramentas

Sem barrinha de proficiência. Ninguém sabe o que "Python 85%" significa.

**Foi para produção** · Python · FastAPI · PostgreSQL · SQLAlchemy · Alembic · Pytest · GitHub Actions · Render · Supabase

**Uso com conforto** · Java · Spring Boot · SQL · Pandas · SQLite · Linux/CLI · REST/OpenAPI · JWT/Argon2/BCrypt · Docker

**Estudando agora** · Polars · orquestração de pipelines · visão computacional · MLOps · modelagem dimensional

---

## Contato

[versys.reggentia@gmail.com](mailto:versys.reggentia@gmail.com) · [linkedin.com/in/valeriotech](https://www.linkedin.com/in/valeriotech/) · [vsys-val.github.io](https://vsys-val.github.io)

<sub>**EN** · CS student at UERJ (Rio de Janeiro), 7th semester, looking for an internship or a first role in Python backend or data. Everything above, in English, at [vsys-val.github.io](https://vsys-val.github.io).</sub>
