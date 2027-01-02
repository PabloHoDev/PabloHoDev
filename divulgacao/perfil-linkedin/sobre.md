# LinkedIn: título e "Sobre"

Texto do perfil (01/01/2027). Cada projeto aparece com a situação que o repositório dele mostra, e o que
ainda não começou fica em "Próximos projetos". Antes da lista, um parágrafo diz onde os projetos estão e
o que dá para abrir. "Funcionando" vem primeiro: quem lê vê antes o que já pode testar.

O LinkedIn não interpreta Markdown: o texto abaixo não usa `**negrito**`. O "Sobre" aceita até 2.600
caracteres. Este fica bem abaixo de propósito, para não cansar: cada projeto tem uma ideia só, e o
detalhe fica no README dele.

## Título (headline)

```text
Engenheiro de Dados e Cientista de Dados | Em transição para Desenvolvimento Fullstack | Python · SQL · ETL · Power BI | TypeScript · React · Node.js · PostgreSQL
```

Em inglês, para o perfil em segundo idioma:

```text
Data Engineer & Data Scientist | Transitioning to Fullstack Development | Python · SQL · ETL · Power BI | TypeScript · React · Node.js · PostgreSQL
```

Sem emojis no título (até 220 caracteres). No "Sobre", eles marcam as seções.

## Sobre

```text
Transformo dados e processos complexos em sistemas que funcionam.

Sou engenheiro e cientista de dados, com experiência em Business Intelligence e automação. Estruturei do zero dois processos nacionais, com mais de 10 regionais: um passa de R$ 1 milhão e o outro chega a R$ 700 mil analisados por mês. Criei a operação da equipe, os indicadores, os dashboards e as integrações.

💡 Por que dados + desenvolvimento?
Trabalhando com dados, aprendi a entender o negócio antes de abrir o editor. Agora levo isso para o desenvolvimento fullstack.

📂 Meus projetos
Eles partem de problemas reais e estão abertos no meu GitHub, com código, testes e decisões documentadas. As demos usam dados fictícios, e você pode testar sem instalar nada.

✅ Funcionando, com demo no ar
• Conciliação de pendências: processa cerca de 40 mil registros por dia, com histórico e auditoria.
orvalia-crp.vercel.app
• Vitrine online: catálogo e carrinho que viram um pedido pronto no WhatsApp.
vitrine-loja-crowstack.vercel.app
• excel-sync-tool: uma conferência de planilha de cerca de 55 minutos cai para menos de 1 segundo.
excel-sync-tool.vercel.app

🚀 Em desenvolvimento
• Gestão para pequeno comércio: vendas, crediário, estoque e caixa. Já em uso numa loja real.
• Crowslot: agenda para salões e barbearias, com os dados de cada empresa isolados.
• Enterprise Workflow Engine: fluxos de aprovação auditáveis, em Java e Spring Boot.

🗺️ Próximos projetos
• Citara: IA que responde perguntas sobre documentos e cita a fonte.
• Orvalia Commerce: e-commerce em microsserviços.

🧭 Como trabalho
Branch, Pull Request e CI verde antes de entrar na main. Regra de negócio tem teste.

🛠️ Stack
Back-end: Node.js, Java/Spring Boot, PHP/Laravel, Python, C#/.NET
Front-end: TypeScript, React, Next.js, Tailwind CSS
Bancos: PostgreSQL, MySQL, Oracle, Prisma, Drizzle
Dados e BI: SQL, pandas, PySpark, Power BI, DAX, ETL
Testes e infra: Vitest, Playwright, pytest, JUnit, Docker, GitHub Actions

🎓 Formação
Ciência da Computação, com conclusão no 1º semestre de 2027
A partir de 2027, duas pós-graduações: Cibersegurança e Engenharia de IA

📍 Fortaleza, CE | Aberto a vagas remotas em Desenvolvimento Fullstack

🔗 Portfólio: https://pablohodev.github.io/PabloHoDev/
🔗 GitHub: https://github.com/PabloHoDev
🔗 CrowStack: https://crowstack.com.br
```

## Bios do GitHub e do Instagram

Dizem o mesmo que o título do LinkedIn. Ao mudar um, mude os outros.

GitHub (até 160 caracteres):

```text
📊 Data Engineer & Data Scientist | 💻 Transitioning to Fullstack Development | 🐍 Python & SQL | TypeScript · React · Node.js
```

Instagram (até 150 caracteres):

```text
📊 Engenheiro e cientista de dados
💻 Em transição para dev fullstack
🐍 Python · SQL · TypeScript · React
👇 Meus projetos
```

## O que mudou em relação ao texto anterior

Em 01/01/2027, o título e a abertura passaram a dizer primeiro a experiência em engenharia e ciência de
dados, e a transição para fullstack vem depois. As pós-graduações ficam só em "Formação" até começarem.

Em 30/12/2026, conferido com o repositório de cada projeto:

- Entrou o bloco "Meus projetos", que apresenta a lista: de onde vêm os problemas, que o código está no
  GitHub e que as demos podem ser testadas.
- O "Por que dados + desenvolvimento?" subiu para antes dos projetos e faz a ponte entre a experiência e eles.
- A Conciliação passou para "Funcionando": a demo está no ar desde 28/12/2026. O README dela ainda diz "em
  construção", porque faltam partes das etapas 7 e 8 do roteiro.
- Cada demo ganhou o endereço logo abaixo do projeto.
- Descrições mais curtas. Saíram os detalhes de implementação, que estão nos READMEs, e o número de ADRs do
  Workflow Engine, que já tinha ficado velho (eram 9, são 12).
- O Crowslot em tempo real e mobile saiu de "Próximos projetos", que ficou só com projetos novos.
- Formação: são duas pós-graduações a partir de 2027, em Cibersegurança e em Engenharia de IA.

Decisões que continuam valendo:

- Os volumes dos processos (R$ 1 milhão e R$ 700 mil por mês) aparecem sem nome de empresa.
- A gestão para pequeno comércio só vai para "Funcionando" quando a demo pública estiver no ar.
- A stack só tem o que aparece nos projetos ou no trabalho com dados.
- O site da CrowStack fica só no rodapé, porque o código (`crowstack-site`) é privado.

## Quando atualizar

| Quando | O que mudar |
|---|---|
| Demo da gestão no ar | Gestão vai para "Funcionando", com o link |
| Crowslot no ar (#11) | Vai para "Funcionando", com o link da demo |
| Demo do Workflow Engine no ar | Vai para "Funcionando", com o link |
| `citara` começar de verdade (#15) | Sai de "Próximos" e entra em "Em desenvolvimento" |
| Tempo real (#16) ou mobile (#17) prontos | Entra na descrição do Crowslot |
| `orvalia-commerce` começar de verdade (#18) | Sai de "Próximos" e entra em "Em desenvolvimento" |
| Início das pós-graduações | Trocar "a partir de 2027" pela situação de cada uma e pôr "Pós em Engenharia de IA (em curso)" no título |
