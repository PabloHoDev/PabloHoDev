# LinkedIn: título e "Sobre"

Texto do perfil (30/11/2026). Parte do "Sobre" que o Pablo já usava, com a lista de projetos
ajustada ao plano de ação da transição para fullstack: cada projeto aparece com a situação real,
igual ao README, e o que ainda não começou fica em "Próximos projetos".

O LinkedIn não interpreta Markdown: o texto abaixo não usa `**negrito**`.

## Título (headline)

```text
Desenvolvedor Fullstack em transição | BI, dados e automação | TypeScript · Next.js · Node.js · PostgreSQL · Python
```

## Sobre

```text
Transformo dados e processos complexos em sistemas que funcionam.

Minha base é em Business Intelligence, automação e análise de dados: criei processos do zero, indicadores, dashboards e integrações que deram eficiência operacional e apoiaram decisões do negócio. Agora estou levando essa experiência para o desenvolvimento fullstack, construindo na prática os projetos que sustentam essa transição.

🚀 Em desenvolvimento no meu GitHub
• Crowslot: SaaS multi-tenant de agenda para salões e barbearias, com Next.js, Prisma, PostgreSQL e Auth.js. O isolamento entre empresas é garantido pelo próprio banco, e a agenda não aceita horários sobrepostos. Próximo passo: deploy com login de demonstração.
• Conciliação diária de pendências: motor idempotente e transacional para um extrato de cerca de 40 mil registros por dia, com histórico e auditoria, rodando só com dados sintéticos.

✅ Funcionando
• Enterprise Workflow Engine: fluxos de aprovação versionados e auditáveis em Java e Spring Boot, com as decisões registradas em 10 ADRs.
• excel-sync-tool: uma conferência de planilha que levava cerca de 55 minutos passa a rodar em menos de 1 segundo, com demo online.

🗺️ Próximos projetos
• Citara: app com IA (RAG) para conversar com documentos, citando o trecho e a página da fonte e medindo a qualidade das respostas
• Crowslot em tempo real: agenda ao vivo com WebSockets
• Crowslot mobile: app com modo offline usando a mesma API da web
• Orvalia Commerce: e-commerce em microsserviços com mensageria

💡 Por que dados + desenvolvimento?
Quem vem de BI entende o negócio, modela dados com cuidado e escreve consultas eficientes. Isso me permite construir sistemas que não só funcionam, mas usam bem a informação.

🧭 Como trabalho
Branch, Pull Request e CI verde antes de qualquer coisa entrar na main; regra de negócio com teste; decisões importantes documentadas; demos sempre com dados fictícios.

🛠️ Stack
Dados: SQL, PostgreSQL, Oracle, Python, PySpark, Power BI, DAX, ETL
Dev: TypeScript, React/Next.js, Node.js, Python, Java, C#
Infra: Docker, Git, CI/CD com GitHub Actions, APIs REST

🎓 Graduando em Ciência da Computação (conclusão em 2027)
📍 Fortaleza, CE | Aberto a oportunidades em Desenvolvimento Fullstack e Engenharia de Dados
🔗 Portfólio: https://pablohodev.github.io/PabloHoDev/
🔗 GitHub: https://github.com/PabloHoDev
```

## O que mudou em relação ao texto anterior

- Abertura, "Por que dados + desenvolvimento?", stack, formação e localização foram mantidos.
- "Em desenvolvimento" agora tem os dois projetos que existem e estão em construção, com o que já está pronto em cada um.
- Nova seção "Funcionando", com os dois projetos que já rodam. Antes eles não apareciam.
- "Próximos projetos" segue o plano de ação: o RAG ganhou nome (Citara) e o diferencial (avaliação das respostas); tempo real e mobile viraram evoluções do Crowslot; o e-commerce ganhou nome (Orvalia Commerce) e ficou por último.
- Nova seção "Como trabalho", com o processo que o portfólio mostra.
- PostgreSQL entrou em "Dados" e GitHub Actions em "Infra", porque aparecem nos projetos.
- Link da página "sobre mim" ao lado do GitHub.
- Sem `**`: o LinkedIn mostraria os asteriscos.
- Em 06/12/2026, "Graduado" virou "Graduando (conclusão em 2027)", igual ao currículo: a conclusão está prevista para o 1º semestre de 2027.

## Quando atualizar

| Quando | O que mudar |
|---|---|
| Crowslot no ar (#11) | Vai para "Funcionando", com o link da demo |
| Conciliação v0.1 publicada (#12) | Vai para "Funcionando", com o link |
| `citara` começar de verdade (#15) | Sai de "Próximos" e entra em "Em desenvolvimento" |
| Tempo real (#16) ou mobile (#17) prontos | Sai de "Próximos" e vira funcionalidade descrita no Crowslot |
| `orvalia-commerce` começar de verdade (#18) | Sai de "Próximos" e entra em "Em desenvolvimento" |
