<img src="assets/header.svg" width="100%" alt="Terminal com os comandos whoami, cat foco.txt e ls projetos: Pablo Henrique Oliveira, engenheiro e cientista de dados em transição para fullstack.">

**Transformo dados e processos complexos em sistemas que funcionam.**

Sou engenheiro e cientista de dados, em transição para o desenvolvimento fullstack. Estruturei do zero dois
processos nacionais, com mais de 10 regionais: um passa de R$ 1 milhão analisados por mês e o outro chega a
R$ 700 mil. Na engenharia, construí as integrações. Na análise, criei os indicadores e os dashboards que
acompanham os dois processos. Também montei a operação da equipe.

Na ciência de dados, meu projeto de conciliação detecta anomalias de volume e prevê o backlog. Comparei 41
modelos de previsão e fiquei com o mais simples, porque nenhum o superou.

Trabalhando com dados, aprendi a entender o negócio antes de abrir o editor. Agora levo isso para o
**desenvolvimento fullstack**, com o pé mais firme no backend: regras
de negócio que precisam estar certas, dados que não podem se perder e sistemas que registram o que
fizeram. Um desses sistemas concilia cerca de 40 mil registros num dia comum; outro está em uso numa loja
de verdade.

---

## Projetos

Cada projeto mostra a situação real dele. O que ainda não existe aparece como pendente.

### Conciliação diária de pendências · [`pending-reconciliation`](https://github.com/PabloHoDev/pending-reconciliation) · [demo](https://orvalia-crp.vercel.app)

`demo no ar, em construção` · TypeScript · Node.js · Next.js · Drizzle · PostgreSQL · Vitest · Playwright

**O problema:** todo dia um ERP exporta um extrato de repasses. Num dia comum são cerca de 40 mil, e
nos picos são bem mais. Esse extrato precisa virar a lista de
pendências de cada parceiro. É preciso atualizar as que já estão em acompanhamento, arquivar as concluídas
e separar as devolvidas, sem perder nenhum protocolo. Antes, isso era feito com planilhas e macros.<br>
**O que construí:** um motor de conciliação idempotente e transacional, com regras versionadas. O
Postgres é organizado em camadas (`raw → staging → crp → analytics`), com histórico SCD2 e auditoria de
antes e depois. Uma aplicação web opera o processo, com permissões conferidas no servidor e no banco.
Tudo roda com dados sintéticos de uma empresa fictícia.<br>
**Onde está:** as etapas 0 a 6 de um roteiro que vai da 0 à 8 estão prontas, até a release
[`v0.5.0`](https://github.com/PabloHoDev/pending-reconciliation/releases/tag/v0.5.0), com a camada
analítica e a interface web. A [demo](https://orvalia-crp.vercel.app) está no ar desde 28/12/2026 e avança
um dia útil por dia. Falta fechar as etapas 7 (operação da demo) e 8 (versão 1.0.0).

### Gestão para pequeno comércio · [`gestao-comercio`](https://github.com/PabloHoDev/gestao-comercio) · [`vitrine-loja`](https://github.com/PabloHoDev/vitrine-loja)

`em construção` · PHP · Laravel · MySQL · Alpine.js · Pest · Next.js · TypeScript · Vitest

**O problema:** uma loja pequena que vende bem pelo WhatsApp, mas controla vendas, crediário, estoque e
caixa em planilha e caderninho.<br>
**O que construí:** um app de gestão em Laravel, instalável no celular, que roda em produção numa loja
real. O repositório é a versão aberta, com marca e dados fictícios. Nada é apagado: o banco bloqueia
`DELETE`, e corrigir uma venda vira um estorno com motivo e auditoria gravada por trigger. O app usa um
usuário de banco sem `DROP` nem `ALTER`, calcula dinheiro em centavos e roda numa hospedagem
compartilhada sem SSH, com o pacote de deploy montado pela CI. A vitrine é um site estático em Next.js:
o carrinho vira um pedido no WhatsApp, com um link que recalcula os valores pelo catálogo, e já está
[no ar](https://vitrine-loja-crowstack.vercel.app). A gestão já tem o modo demonstração, com dados
fictícios, mas falta publicá-lo. Também falta a integração entre os dois.

### Crowslot · [`crowslot-saas`](https://github.com/PabloHoDev/crowslot-saas)

`em desenvolvimento` · Next.js · TypeScript · Prisma · PostgreSQL · Auth.js · Zod

**O problema:** um SaaS de agenda para salões e barbearias, em que várias empresas dividem o mesmo
banco e nenhuma pode ver os dados de outra.<br>
**O que construí:** o isolamento por organização é resolvido no servidor e reforçado pelo próprio
Postgres. Se algum código esquecer um filtro, o banco recusa a escrita. Também fiz papéis
`OWNER/ADMIN/MEMBER`, limites por plano, convites com expiração e log de auditoria. Uma restrição no
banco impede horários sobrepostos.<br>
**Onde está:** equipe, clientes e serviços estão prontos. A agenda é a etapa atual: o banco está modelado
e faltam as telas. A cobrança com Stripe e a demo no ar ainda estão planejadas.

### excel-sync-tool · [repositório](https://github.com/PabloHoDev/excel-sync-tool) · [demo](https://excel-sync-tool.vercel.app)

`funcionando` · Python · openpyxl · pytest · Next.js

**O problema:** sincronizar a exportação diária de um sistema com uma planilha de controle de várias
abas, sem quebrar a formatação, a proteção das abas nem o que foi preenchido à mão.<br>
**O que construí:** um índice `chave → (aba, linha)` montado uma única vez, para que cada busca seja
O(1). A ferramenta escreve só nas células que mudaram e gera um log auditável. No cenário da demo,
são 160 processos em 4 abas: a conferência manual leva cerca de 55 minutos e a ferramenta faz o mesmo
em menos de 1 segundo.

### Enterprise Workflow Engine · [`enterprise-workflow-engine`](https://github.com/PabloHoDev/enterprise-workflow-engine)

`em desenvolvimento` · Java 25 · Spring Boot · PostgreSQL · Docker · API REST + console web

Um motor que transforma processos de aprovação em fluxos versionados e auditáveis. Ele recusa
definições com estados inalcançáveis ou becos sem saída e só permite as transições previstas, com
autorização por papel e regras como `amount > 10000`. O domínio é Java puro, sem Spring, JPA nem HTTP,
e é testado sem infraestrutura. As decisões estão registradas em 12 ADRs. O núcleo do motor, a segurança
e o console web, que formam a versão 0.1.0, estão prontos. Ainda não há demo no ar.

<details>
<summary>Outros projetos</summary>

- [`dotnet-dungeon-crawler`](https://github.com/PabloHoDev/dotnet-dungeon-crawler): jogo em C#
  (.NET 10, xUnit) que uso como laboratório de arquitetura. As regras ficam num núcleo em C# puro, e a
  direção das dependências é verificada por testes. Roda no terminal.
- [`corporateflow-automation`](https://github.com/PabloHoDev/corporateflow-automation): automação de
  fluxos baseados em planilhas, em Python, com backup, validação, logs e pytest.
- [`elt-pipeline`](https://github.com/PabloHoDev/elt-pipeline): estudo de pipeline de dados com pandas.
- [`file-organizer`](https://github.com/PabloHoDev/file-organizer): organizador de arquivos em Python.

</details>

---

## Com o que trabalho

Só entra aqui o que está em algum projeto acima.

| Área               | Tecnologias                                                       | Onde ver                                  |
| ------------------ | ----------------------------------------------------------------- | ----------------------------------------- |
| Linguagens         | TypeScript, Java, Python, PHP, C#                                 | todos os projetos acima                   |
| Backend            | Node.js, Spring Boot, Laravel, Next.js (App Router, Server Actions) | conciliação, gestão, Crowslot, workflow engine |
| Dados              | PostgreSQL, MySQL, Prisma, Drizzle, pandas, openpyxl              | conciliação, gestão, Crowslot, excel-sync-tool |
| Qualidade          | Vitest, Playwright, Pest, pytest, xUnit, GitHub Actions, CodeQL   | conciliação, gestão, Crowslot, excel-sync-tool, workflow engine |
| Infra              | Docker Compose, Vercel, Neon                                      | workflow engine, demos da conciliação e do excel-sync-tool |

## Como trabalho

Se você abrir o histórico dos meus repositórios mais antigos, vai encontrar commits como
`Update arquivo.ts` feitos direto na `main`. Eu não escondo isso, porque é o ponto de partida. Desde
então, mudei a forma de trabalhar, e os projetos recentes já mostram a diferença: Pull Requests, CI e
decisões documentadas. Ainda erro, mas cada projeto sai mais bem feito que o anterior. Hoje sigo isto:

- **Branch, Pull Request e CI verde antes de entrar na `main`,** com commits no padrão Conventional
  Commits.
- **Decisões grandes ficam escritas** em ADRs, com o contexto, a escolha e o que ela custa.
- **Regra de negócio tem teste.** Quando corrijo um bug, ele ganha um teste que o reproduz.
- **Demos usam dados fictícios.** Os problemas vêm do mundo real, mas nenhum dado real sai dele.

## Formação

**Bacharelado em Ciência da Computação**, com conclusão prevista para o 1º semestre de 2027.
A partir de 2027, duas pós-graduações: **Cibersegurança** e **Engenharia de IA**.

Somando as cargas dos meus 15 certificados, são 1.529,5 horas: 5 certificações de competência da
graduação e 10 cursos livres.

<details>
<summary>Certificações e cursos</summary>

| Certificação de competência | Disciplinas | Horas |
| --- | --- | ---: |
| Gerência, Organização e Recuperação das Informações | Desenvolvimento Web (HTML5, CSS, JavaScript, PHP), Banco de Dados, Programação em C, Protocolos de Redes | 360 |
| Programação para Internet | Introdução à Programação, Desenvolvimento Web (HTML5, CSS, JavaScript, PHP), Paradigmas de Programação em Python | 280 |
| Programação de Sistemas de Informação | Introdução à Programação, Orientação a Objetos em Java, Modelagem de Sistemas em UML | 240 |
| Concepção de Algoritmos Eficientes, Estáveis e Escaláveis | Estrutura de Dados, Algoritmos e Complexidade, Algoritmos em Grafos | 220 |
| Conexão Comunitária e Prática Transformadora | Programação de Microcontroladores | 80 |

| Curso livre | Horas |
| --- | ---: |
| Python 3 do Básico ao Avançado, com Projetos Reais | 141,5 |
| Formação Plena em Análise e Ciência de Dados | 38 |
| Power BI + SQL Server | 36,5 |
| Banco de Dados Oracle Completo: SQL + PL/SQL + Modelagem | 32 |
| Excel Completo do Básico ao Avançado | 28,5 |
| Oracle SQL Especialista: do Básico ao Avançado | 24,5 |
| Oracle PL/SQL Especialista: do Básico ao Avançado | 23,5 |
| Power BI Completo: do Básico ao Avançado | 10 |
| Banco de Dados SQL do Zero ao Avançado + Projetos Reais | 8 |
| SQL Server para BI | 7 |

Desenvolvimento Web (120 h) e Introdução à Programação (80 h) fazem parte de duas certificações cada,
e por isso entram duas vezes na soma. Sem repetir, são 1.329,5 horas.

</details>

---

[Sobre mim](https://pablohodev.github.io/PabloHoDev/) · [LinkedIn](https://www.linkedin.com/in/pablohodev/) · [GitHub](https://github.com/PabloHoDev)
