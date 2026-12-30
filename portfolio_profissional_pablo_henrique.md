# Portfólio Profissional --- Pablo Henrique Oliveira

> Documento inicial de concepção do projeto.\
> Objetivo: transformar o perfil do GitHub em uma apresentação
> profissional, autêntica, organizada e tecnicamente relevante.

## 1. Visão do projeto

Criar um repositório especial do GitHub que funcione como uma **central
de identidade profissional**.

A página deve permitir que recrutadores, desenvolvedores e possíveis
colaboradores entendam rapidamente:

-   Quem sou e como me posiciono profissionalmente.
-   Quais áreas da engenharia de software são meu foco.
-   Quais tecnologias utilizo e como as organizo.
-   Que tipo de problema consigo resolver.
-   Quais projetos demonstram minhas habilidades.
-   Onde acompanhar meu trabalho e entrar em contato.

A proposta não é reproduzir um catálogo genérico de tecnologias ou
copiar outro perfil. O objetivo é construir uma apresentação com
identidade própria, conteúdo verdadeiro e evidências concretas de
capacidade técnica.

## 2. Posicionamento profissional

### Mensagem central

~~Transformando problemas complexos em soluções de software.~~ A frase
era genérica e servia para qualquer perfil.

A mensagem passa a vir do que os projetos de fato têm em comum. Quase
todos nascem de operação baseada em planilhas e bases diárias:
conciliação de extratos, sincronização de planilhas de controle,
automação de fluxos com arquivos. A apresentação conta essa origem
(análise de dados e operação) e o foco atual (backend).

### Apresentação adotada no README

> Transformo dados e processos complexos em sistemas que funcionam.
>
> Venho de Business Intelligence, automação e análise de dados.
> Estruturei do zero dois processos nacionais, com mais de 10 regionais.
> Trabalhando com dados, aprendi a entender o negócio antes de abrir o
> editor. Agora levo isso para o desenvolvimento fullstack, com o pé mais
> firme no backend.

Trecho resumido. O texto completo está no `README.md` e acompanha a
abertura do "Sobre" do LinkedIn (`divulgacao/perfil-linkedin/sobre.md`):
ao mudar um, mude o outro.

### Título profissional (decidido em 27/11/2026)

Usa o que está na bio do GitHub: **Fullstack Developer in transition \|
Data Scientist background**. No README, em português: "fullstack em
transição · background em ciência de dados", com o backend como ponto
mais forte. A proposta anterior, "Software Engineer \| Backend", foi
descartada.

### Princípio de comunicação

O perfil deve transmitir que não se trata apenas de alguém que conhece
várias linguagens, mas de alguém que utiliza engenharia de software para
transformar problemas em soluções.

## 3. Direção visual

### Conceito recomendado

**Terminal / Engineering**

Uma identidade visual técnica, minimalista e moderna, inspirada em
ambientes de desenvolvimento, terminais, arquitetura de software e
ferramentas de engenharia.

### Características visuais

-   Fundo escuro, preferencialmente grafite ou azul muito fechado.
-   Cores de destaque em verde, ciano ou turquesa.
-   Tipografia e elementos que remetam ao universo técnico.
-   Ícones consistentes para tecnologias e áreas de atuação.
-   Badges personalizados, sem excesso de informação.
-   Seções bem delimitadas e leitura rápida.
-   Elementos dinâmicos usados com propósito, não apenas como decoração.

### O que evitar

-   Excesso de badges e tecnologias sem contexto.
-   Estatísticas que não acrescentem informação relevante.
-   Animações exageradas ou que prejudiquem a leitura.
-   Aparência de template genérico.
-   Afirmar domínio de ferramentas ou competências sem evidências.

## 4. Estrutura proposta para o README

### 4.1. Identidade --- Sobre mim

Apresentar nome, especialidade, resumo profissional e links de contato.

Conteúdo previsto:

-   Nome: Pablo Henrique Oliveira.
-   Título profissional: o decidido na seção 2.
-   Mensagem central do portfólio.
-   Links para GitHub e LinkedIn.

### 4.2. Stack tecnológica

Organizar as tecnologias por área, em vez de apresentar uma sequência
única de badges.

Revisada em 27/11/2026 contra os repositórios públicos. Regra: só entra
o que aparece em algum projeto.

  Área            Tecnologias                                   Evidência
  --------------- --------------------------------------------- ------------------------------------------
  Linguagens      TypeScript, Java, Python, PHP, C#             destaques; C# só no dungeon crawler (outros)
  Backend         Node.js, Spring Boot, Laravel, Next.js        pending-reconciliation, gestao-comercio, crowslot, workflow engine
  Arquitetura     REST, domínio isolado, ADRs                   workflow engine (12 ADRs), dungeon crawler
  Dados           PostgreSQL, MySQL, Prisma, Drizzle, pandas,   pending-reconciliation, gestao-comercio, crowslot,
                  openpyxl                                      excel-sync-tool
  Qualidade       Vitest, Playwright, Pest, pytest, xUnit,      CI nos 5 projetos em destaque
                  CodeQL
  Infra           Docker Compose, GitHub Actions, Vercel, Neon  workflow engine, excel-sync-tool

Saíram da lista por falta de evidência pública: **Redis, RabbitMQ,
SQLite, SQL Server**. Se forem usados no trabalho, entram quando houver
um projeto que mostre isso, ou numa seção de experiência profissional,
sem dados da empresa.

TypeScript e Next.js deixaram de ser "frontend complementar". Eles estão
no centro de três projetos principais.

### 4.3. Projetos em destaque

Apresentar projetos como estudos de caso curtos. Cada cartão ou seção
deve explicar:

1.  Qual problema ou objetivo o projeto aborda.
2.  Qual solução foi construída.
3.  Quais decisões técnicas merecem destaque.
4.  Quais tecnologias foram utilizadas.
5.  Onde acessar o repositório.

Projetos em destaque (revisado em 30/12/2026, na ordem do README):

#### pending-reconciliation (demo no ar, em construção)

-   TypeScript, Node.js, Next.js, Drizzle, PostgreSQL, Vitest,
    Playwright.
-   Motor de conciliação diária de um extrato com cerca de 40 mil
    repasses. É idempotente e transacional, usa Postgres em camadas com
    SCD2 e auditoria, e roda só com dados sintéticos.
-   Volume: cerca de 40 mil num dia comum. Pode chegar a 150 mil, e a
    400 mil só raramente, fora da rotina. No README: "cerca de 40 mil,
    bem mais nos picos".
-   Etapas 0 a 6 de 8 prontas (release `v0.5.0`), com a camada analítica
    e a interface web. A demo está no ar desde 28/12/2026
    (<https://orvalia-crp.vercel.app>). Falta fechar as etapas 7 e 8.

#### gestao-comercio + vitrine-loja (em construção)

-   PHP 8.4, Laravel 13, MySQL 5.7, Alpine.js, Pest; vitrine em Next.js,
    TypeScript e Vitest.
-   Versão aberta, com a marca fictícia Ateliê Lume, de um app que roda
    em produção numa loja real (sem o nome da loja).
    Nada é apagado (trigger anti-DELETE, estorno com auditoria), dois
    usuários de banco, dinheiro em centavos, deploy sem SSH.
-   Entrou em 03/12/2026, quando os dois repositórios ficaram públicos.
    A vitrine está no ar (v0.5.0). A gestão já tem os dados e o modo
    demonstração no código; faltam publicar a demo, os prints e a
    integração vitrine ↔ gestão. A vitrine não entra no `ls projetos/`
    por espaço: aparece na seção da gestão.

#### crowslot-saas (em desenvolvimento)

-   Next.js, Prisma, PostgreSQL, Auth.js, Zod.
-   SaaS multi-tenant com isolamento reforçado pelo banco, RBAC, limites
    por plano e agenda sem sobreposição garantida pelo Postgres.
-   Equipe, clientes e serviços prontos. Faltam as telas da agenda, a
    cobrança com Stripe, os testes de integração e o deploy.

#### excel-sync-tool (funcionando, com demo online)

-   CLI em Python (openpyxl, pytest) e demo web em Next.js.
-   Na demo, a conferência de 160 processos em 4 abas cai de cerca de
    55 min para menos de 1 s.

#### Enterprise Workflow Engine (em desenvolvimento)

-   Java 25, Spring Boot, PostgreSQL, Docker. API REST, console web, 12
    ADRs, CI e CodeQL.
-   Etapas 00 a 02 prontas (versão 0.1.0): núcleo do motor, segurança e
    console web. Ainda não há demo no ar.
-   Domínio em Java puro, sem Spring nem JPA.

#### Fora do destaque

-   **Dungeon Crawler** (C#, .NET 10, xUnit): saiu do destaque em
    30/11/2026 e foi para "outros projetos". É um bom laboratório de
    arquitetura, mas é C# e é jogo, e dispersa a mensagem de transição
    para fullstack. Roda no terminal, ainda sem Unity e sem CI.
-   **CorporateFlow Automation** (Python): vai para "outros projetos".
    Tem um tema parecido com o do excel-sync-tool, que está mais
    completo e tem demo.
-   **elt-pipeline**, **file-organizer**: estudos.
-   **Darkbound / Duel Academy**: é um fan game de uma franquia
    registrada. Não entra no portfólio profissional.

Os projetos devem ser apresentados de acordo com seu estado real:
concluído, em desenvolvimento ou estudo. Não apresentar funcionalidades
planejadas como se já estivessem implementadas.

### 4.4. Experiência prática --- Engineering in Practice

Destacar experiências de construção de soluções para problemas reais,
respeitando confidencialidade e sem divulgar dados internos.

Possíveis frentes de apresentação:

-   Automação de processos.
-   Engenharia e tratamento de dados.
-   Desenvolvimento de ferramentas internas.
-   Indicadores e dashboards.
-   Padronização e controle operacional.
-   Integração e consolidação de informações.

Indicadores que podem ser avaliados para inclusão, desde que possam ser
divulgados e contextualizados:

-   Processos com abrangência em 13 unidades federativas.
-   Operações envolvendo mais de 27 profissionais.

Os números precisam ser apresentados com contexto e sem expor
informações confidenciais da organização.

### 4.5. Atualmente construindo --- Currently Building

Uma seção curta para mostrar evolução e projetos em andamento.

Decisão: a lista genérica de áreas foi trocada por projetos reais. O
cabeçalho do README (`ls projetos/`) e as etiquetas de situação de cada
projeto (`em construção`, `em desenvolvimento`) cumprem esse papel. Ao
mudar o que está ativo, atualize os dois.

### 4.6. Contato

Manter links objetivos para:

-   GitHub.
-   LinkedIn.
-   Outros canais profissionais que sejam definidos posteriormente.

## 5. Elementos dinâmicos

A inspiração é criar uma página visualmente interessante, com recursos
dinâmicos que funcionem bem dentro das limitações do GitHub.

Possibilidades:

-   Animação de texto para apresentar especialidades.
-   Badges tecnológicos com ícones.
-   Estatísticas de contribuições do GitHub.
-   Gráfico de atividade.
-   Cards dos principais repositórios.
-   Indicadores de projetos em desenvolvimento.
-   Links para redes profissionais.

### Decisão (27/11/2026)

-   O único elemento dinâmico é o cabeçalho `assets/header.svg`. É um
    terminal próprio, animado com CSS dentro do SVG e hospedado no
    próprio repositório. Não depende de serviço externo, a animação roda
    uma única vez e respeita `prefers-reduced-motion`. Sem animação, o
    estado final aparece completo.
-   Sem widgets de estatística de terceiros e sem parede de badges. As
    tecnologias aparecem numa tabela que aponta onde cada uma é usada.

### Restrições técnicas

O README do GitHub utiliza Markdown e oferece suporte limitado a HTML.
Não possui a mesma liberdade de interação de um site convencional.

Recursos dinâmicos poderão depender de SVGs, imagens hospedadas e
serviços externos de estatísticas. É importante avaliar disponibilidade,
manutenção, privacidade e confiabilidade de cada serviço antes de
adotá-lo.

O conteúdo essencial deve continuar compreensível mesmo se uma imagem
externa ou animação deixar de carregar.

## 6. Princípios de qualidade

O portfólio deverá seguir estes princípios:

-   **Autenticidade:** apresentar experiências e competências reais.
-   **Clareza:** permitir que o visitante compreenda o perfil
    rapidamente.
-   **Evidência:** associar habilidades a projetos, entregas ou
    experiências.
-   **Consistência:** manter uma identidade visual e textual uniforme.
-   **Manutenibilidade:** facilitar atualizações do README.
-   **Responsividade:** funcionar bem em telas menores.
-   **Acessibilidade:** não depender exclusivamente de cores, animações
    ou imagens.
-   **Confidencialidade:** não publicar dados, nomes ou informações
    internas de empresas sem autorização.

## 7. Plano de execução

Situação em 27/11/2026, no fechamento da v1.0.0.

### Fase 01 --- Identidade e posicionamento

-   [x] Definir a mensagem principal: origem em dados e operação, foco
    atual em backend.
-   [x] Confirmar o título profissional: o mesmo da bio do GitHub.
-   [x] Revisar o texto de apresentação.
-   [x] Definir as áreas de atuação prioritárias.
-   [x] Confirmar links profissionais: LinkedIn, GitHub e página "sobre
    mim".

### Fase 02 --- Arquitetura do README

-   [x] Definir a ordem das seções.
-   [x] Organizar a stack por especialidade, com evidência.
-   [x] Selecionar os projetos em destaque.
-   [x] Escrever descrições curtas e objetivas.
-   [ ] Definir a seção de experiência prática. **Adiada:** a abertura
    do README já conta a origem. Uma seção própria fica para quando
    houver resultados que possam ser divulgados sem dados da empresa.
-   [x] Definir a seção de projetos em andamento: etiquetas de situação
    em cada projeto.

### Fase 03 --- Identidade visual

-   [x] Definir paleta de cores: fundo `#0b0f14` / `#0f1419`, destaque
    `#3ddbb5`.
-   [x] Escolher estilo de ícones e badges: nenhum badge, só tabela com
    evidência.
-   [x] Criar cabeçalho visual (`assets/header.svg`).
-   [x] Definir padrões para cards e divisórias.
-   [x] Testar leitura em desktop e dispositivos móveis (1280, 375 e 320
    px).

### Fase 04 --- Recursos dinâmicos

-   [x] Avaliar animação de apresentação: terminal animado uma vez, com
    `prefers-reduced-motion`.
-   [x] Integrar estatísticas do GitHub, se agregarem valor.
    **Decidido não usar.**
-   [x] Avaliar cards de repositórios. **Substituídos pelos repositórios
    fixados no perfil.**
-   [x] Testar recursos externos e definir alternativas: nenhum recurso
    externo é usado.
-   [x] Garantir que o README continue útil sem esses recursos.

### Fase 05 --- Publicação e manutenção

-   [x] Criar o repositório especial com o mesmo nome de usuário do
    GitHub (`PabloHoDev/PabloHoDev`).
-   [x] Publicar o README.md.
-   [x] Publicar a página "sobre mim":
    <https://pablohodev.github.io/PabloHoDev/>.
-   [x] Conferir links, imagens e badges.
-   [x] Revisar a apresentação em diferentes tamanhos de tela.
-   [x] Estabelecer uma rotina de atualização (abaixo).

### Rotina de atualização

Ao começar, terminar ou mudar de fase um projeto em destaque, atualize
estes lugares:

1.  `README.md`: a etiqueta de situação e a descrição do projeto.
2.  `docs/index.html`: a lista de `ls projetos/`.
3.  `assets/header.svg`: a lista de `ls projetos/`.
4.  `assets/og.svg`: depois de mudar, gere o `docs/og.png` de novo.
5.  Os repositórios fixados no perfil do GitHub.

Uma vez por trimestre, confira se a tabela de tecnologias ainda só
mostra o que os projetos comprovam.

## 8. Decisões iniciais recomendadas

A direção sugerida para começar é:

  -----------------------------------------------------------------------
  Decisão                             Proposta inicial
  ----------------------------------- -----------------------------------
  Identidade visual                   Terminal / Engineering

  Posicionamento                      Backend e Engenharia de Software

  Primeiro produto                    README profissional e dinâmico

  Estilo                              Escuro, minimalista e técnico

  Diferencial                         Projetos e experiências
                                      apresentados como evidências de
                                      capacidade
  -----------------------------------------------------------------------

Essas escolhas são uma hipótese inicial de trabalho, não decisões
irreversíveis. Devem ser confirmadas antes da implementação.

## 9. Critério de sucesso

O projeto estará cumprindo seu objetivo quando uma pessoa que acessar o
perfil conseguir, em poucos minutos:

1.  Entender quem é Pablo Henrique Oliveira.
2.  Identificar seu foco profissional.
3.  Reconhecer suas principais áreas técnicas.
4.  Encontrar projetos que demonstrem suas habilidades.
5.  Compreender sua experiência prática sem exposição de informações
    confidenciais.
6.  Encontrar facilmente seus canais profissionais.

------------------------------------------------------------------------

**Essência do projeto:** um portfólio que não apenas diz quais
tecnologias o desenvolvedor conhece, mas demonstra como ele pensa,
constrói e resolve problemas.
