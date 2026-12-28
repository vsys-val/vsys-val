<a href="https://vsys-val.github.io/"><img src="./assets/valerio.svg" width="100%" alt="Valério — Crio produtos digitais com visão de negócio."></a>

Sou **Valério**, empreendedor e consultor de tecnologia no Rio de Janeiro. Estudo Ciência da Computação na UERJ e desenvolvo produtos digitais. Começo cada projeto com uma pergunta. **Quanto custa continuar fazendo isso do jeito atual?**

<a href="https://vsys-val.github.io/"><img src="./assets/portfolio.svg" width="101" alt="Portfólio"></a>
<a href="https://www.linkedin.com/in/valeriotech/"><img src="./assets/linkedin.svg" width="98" alt="LinkedIn"></a>
<a href="mailto:versys.reggentia@gmail.com"><img src="./assets/contato.svg" width="85" alt="E-mail"></a>

## Projetos por dentro

### <img src="./assets/vagas.svg" width="32" align="absmiddle" alt=""> [Job Market Monitor](https://github.com/vsys-val/job-market-monitor)

Na minha busca por trabalho, a mesma vaga aparecia em dois sites. Criei um coletor que reúne os anúncios em uma lista e elimina URLs repetidas antes da análise.

<details>
<summary>Como evito contar a mesma vaga duas vezes</summary>

Consulto duas APIs, padronizo os campos e verifico a URL ao gravar no SQLite. Assim, uma nova coleta também considera os registros das anteriores. O resultado pode ser exportado em CSV.

O limite é a própria URL. Se os sites usarem endereços diferentes para a mesma vaga, ela ainda pode aparecer duas vezes.

`Python` · `SQLite` · `Pytest` · [Ver código](https://github.com/vsys-val/job-market-monitor)

</details>

### <img src="./assets/loja.svg" width="32" align="absmiddle" alt=""> [Merchant API](https://github.com/vsys-val/fastapi-merchant-app)

Uma falha no catálogo pode interromper uma venda. Para a API de produtos e avaliações, combinei **127 testes automatizados** com uma verificação diária do serviço publicado.

<details>
<summary>Como limitei o acesso ao banco em produção</summary>

Separei as permissões de migração das permissões usadas pela aplicação. A API opera com acesso restrito e políticas de segurança por linha no PostgreSQL. O próprio banco controla o limite de tentativas de login.

`Python` · `FastAPI` · `PostgreSQL` · `GitHub Actions` · [Ver código](https://github.com/vsys-val/fastapi-merchant-app)

</details>

### <img src="./assets/casa.svg" width="32" align="absmiddle" alt=""> ForHouse

Como agendar um serviço doméstico sem trocar uma sequência de mensagens? Na UERJ, minha equipe criou um protótipo navegável de **18 telas** e uma API para conectar clientes e prestadores.

<details>
<summary>Como representamos cada etapa do agendamento</summary>

Guardamos a situação do agendamento em uma coluna. Ao ler o registro, a aplicação reconstrói o objeto que define quais mudanças são permitidas a partir daquela etapa.

Eu testaria o protótipo observando quantas pessoas conseguem concluir a reserva sem ajuda e em qual tela as demais param.

`Java` · `Spring Boot` · [Experimentar a seleção de horários no portfólio](https://vsys-val.github.io/#projetos)

</details>

## Como posso ajudar

- **Validar uma ideia.** Definimos quem pagaria, o que oferecer e qual sinal de demanda justificaria investir na primeira versão.
- **Lançar um produto.** Escolhemos uma ação importante, como fechar um pedido. Desenvolvo o fluxo e definimos como medir a conversão.
- **Automatizar uma operação.** Mapeio o trabalho repetitivo e comparo o valor das horas poupadas com o custo de integrar e manter os sistemas.

<a href="https://vsys-val.github.io/#simulador"><img src="./assets/simulador.svg" width="100%" alt="Vale a pena automatizar? Simule o prazo de retorno no portfólio."></a>

<details>
<summary>Exemplo de cálculo com 30 horas poupadas por mês</summary>

A R$ 50 por hora, essas 30 horas valem R$ 1.500. Descontando R$ 300 de manutenção mensal, sobra um benefício estimado de R$ 1.200 por mês. Nesse cenário, um investimento de R$ 6.000 se paga em **5 meses**.

É uma simulação. O tempo liberado só se traduz em retorno financeiro se reduzir gastos ou gerar receita.

</details>

## Vamos conversar?

Escreva para [versys.reggentia@gmail.com](mailto:versys.reggentia@gmail.com) e conte o que você quer vender ou qual tarefa mais toma tempo da sua equipe.

**Outros repositórios** · [Visão computacional](https://github.com/vsys-val/computer-vision-fundamentals) · [Java e Docker](https://github.com/vsys-val/spring-park-api) · [Linux](https://github.com/vsys-val/linux-cli-survival-kit)

<sub>**EN** · I’m a technology consultant and entrepreneur in Rio de Janeiro. I build digital products and automate manual work. [Explore my portfolio in English](https://vsys-val.github.io/?lang=en)</sub>
