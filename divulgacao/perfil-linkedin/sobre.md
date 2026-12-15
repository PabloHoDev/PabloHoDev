# LinkedIn: título e "Sobre"

Texto do perfil (15/12/2026). Cada projeto aparece com a situação que o README dele declara, e o que
ainda não começou fica em "Próximos projetos". "Funcionando" vem primeiro: quem lê vê antes o que já
pode abrir e testar.

O LinkedIn não interpreta Markdown: o texto abaixo não usa `**negrito**`. O "Sobre" aceita até 2.600
caracteres e este tem cerca de 2.590. Para acrescentar algo, corte outra coisa.

## Título (headline)

```text
Desenvolvedor Fullstack em transição | BI, dados e automação | TypeScript · Next.js · Node.js · PostgreSQL · Python
```

## Sobre

```text
Transformo dados e processos complexos em sistemas que funcionam.

Minha base é Business Intelligence, automação e análise de dados. Estruturei do zero dois processos nacionais sem operação consolidada, com mais de 10 regionais: um passa de R$ 1 milhão e o outro chega a R$ 700 mil analisados por mês. Criei o processo operacional da equipe, com indicadores, dashboards e integrações. Agora levo essa experiência para o desenvolvimento fullstack.

✅ Funcionando
• Vitrine online: demo no ar em Next.js, com catálogo, carrinho e pedido pelo WhatsApp e link que confere os preços pelo catálogo.
• excel-sync-tool: uma conferência manual de planilha de cerca de 55 minutos cai para menos de 1 segundo, com demo no ar.

🚀 Em desenvolvimento
• Gestão para pequeno comércio: vendas, crediário, estoque e caixa em PHP/Laravel e MySQL, já em uso numa loja real. Faltam a demo pública e a integração com a vitrine.
• Conciliação de pendências: motor idempotente e transacional para cerca de 40 mil registros por dia, com histórico e auditoria, só com dados sintéticos.
• Crowslot: SaaS multi-tenant de agenda para salões e barbearias (Next.js, Prisma, PostgreSQL). O próprio banco isola os dados de cada empresa e impede horários sobrepostos.
• Enterprise Workflow Engine: fluxos de aprovação versionados e auditáveis em Java e Spring Boot, com 9 decisões registradas em ADRs. Versão 0.1.0 em validação.

🗺️ Próximos projetos
• Citara: IA (RAG) para conversar com documentos, citando a fonte e medindo a qualidade das respostas
• Crowslot em tempo real (WebSockets) e mobile com modo offline
• Orvalia Commerce: e-commerce em microsserviços com mensageria

💡 Por que dados + desenvolvimento?
Quem vem de BI entende o negócio, modela dados com cuidado e escreve consultas eficientes.

🧭 Como trabalho
Branch, Pull Request e CI verde antes de entrar na main; regra de negócio com teste; decisões documentadas; demos com dados fictícios.

🛠️ Stack
Back-end: Node.js, Java/Spring Boot, PHP/Laravel, Python, C#/.NET, APIs REST
Front-end: TypeScript, React, Next.js, Tailwind CSS
Bancos e ORMs: PostgreSQL, MySQL, Oracle, Prisma, Drizzle
Dados e BI: SQL, pandas, PySpark, Power BI, DAX, ETL
Testes: Vitest, Playwright, pytest, JUnit, Pest, xUnit
Infra: Docker, Git, GitHub Actions, Vercel

🎓 Ciência da Computação (conclusão no 1º semestre de 2027) | Pós-graduação em Cibersegurança a partir de 2027
📍 Fortaleza, CE | Aberto a vagas remotas em Desenvolvimento Fullstack
🔗 Portfólio: https://pablohodev.github.io/PabloHoDev/
🔗 GitHub: https://github.com/PabloHoDev
🔗 CrowStack: https://crowstack.com.br
```

## O que mudou em relação ao texto anterior

Em 15/12/2026, conferido com o README de cada repositório:

- "Funcionando" passou para antes de "Em desenvolvimento".
- A vitrine entrou em "Funcionando": a demo está no ar (release v0.5.0). Ela é estática de propósito,
  então o texto não fala em "falta banco".
- A gestão para pequeno comércio entrou em "Em desenvolvimento", e não em "Funcionando": o README dela
  diz "em construção" e ainda faltam a demo pública e a integração com a vitrine. O banco já está
  pronto. O destaque é que ela já está em uso numa loja real.
- O Enterprise Workflow Engine voltou para "Em desenvolvimento": o README dele diz "versão 0.1.0
  implementada, aguardando validação", e a demo só roda localmente. São 9 ADRs (ADR-000 a ADR-008), não 10.
- A abertura ganhou os volumes dos processos que o Pablo estruturou (mais de R$ 1 milhão e R$ 700 mil
  em valor financeiro analisado por mês, mais de 10 regionais), sem nome de empresa.
- Stack separada por área, só com o que aparece nos projetos ou no trabalho com dados. Prisma e Drizzle
  ficam em "Bancos e ORMs".
- Formação: conclusão no 1º semestre de 2027 e pós-graduação em Cibersegurança a partir de 2027.
- Só vagas remotas: "Aberto a oportunidades" virou "Aberto a vagas remotas", na linha da localização.
- Link do site da CrowStack no rodapé. Ele não entra em "Funcionando" porque o código
  (`crowstack-site`) é privado. Se o repositório ficar público, pode entrar.

## Quando atualizar

| Quando | O que mudar |
|---|---|
| Demo da gestão no ar e integrada à vitrine | Gestão vai para "Funcionando", junto da vitrine |
| Crowslot no ar (#11) | Vai para "Funcionando", com o link da demo |
| Demo da Conciliação no ar (#12) | Vai para "Funcionando", com o link |
| Workflow Engine com a 0.1.0 validada e publicada | Volta para "Funcionando" |
| `crowstack-site` público | O site pode entrar em "Funcionando" |
| `citara` começar de verdade (#15) | Sai de "Próximos" e entra em "Em desenvolvimento" |
| Tempo real (#16) ou mobile (#17) prontos | Sai de "Próximos" e vira funcionalidade descrita no Crowslot |
| `orvalia-commerce` começar de verdade (#18) | Sai de "Próximos" e entra em "Em desenvolvimento" |
