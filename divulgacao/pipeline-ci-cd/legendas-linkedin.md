# Legendas: LinkedIn

Post técnico sobre o pipeline de CI/CD, com a imagem 4:5 (1080×1350) no visual da CrowStack. A imagem fica
fora do repositório, em `Portfolio Dev Fullstack\Pipeline CI-CD\pipeline-ci-cd-1080x1350.png`. O link vai no
primeiro comentário, não no texto.

## Post

```text
Se a IA escreve o código, o trabalho de quem desenvolve passa a ser ler.

E é aí que vejo muita gente nova tropeçar. Pede o código, cola, funciona na própria máquina e sobe direto. Não abre Pull Request, não lê o diff, não sabe dizer o que mudou. Está mais fácil empilhar código, e essa facilidade virou desculpa para o desleixo.

Eu também uso IA para programar. Por isso mesmo levo a sério o caminho da imagem:

1. Desenvolvimento: a mudança nasce numa branch separada. A main fica estável.
2. Pull Request: a mudança é proposta, com contexto e diff, para ser lida antes de entrar.
3. Integração Contínua (CI): a cada envio, uma máquina limpa roda lint, checagem de tipos, testes e build. Quebrou, não entra. Passou e foi revisado, vem o merge na main.
4. Preparação da versão: o build aprovado vira um artefato, o pacote pronto para publicar.
5. CD: a entrega, que tem duas faces.
6. Produção: a versão chega a quem usa. Daí em diante, é monitorar e saber voltar atrás (rollback).

As duas faces do CD confundem porque a sigla é a mesma:

→ Continuous Delivery: a versão fica sempre pronta, e uma pessoa decide quando publicar.
→ Continuous Deployment: passou em todos os critérios, vai para produção sem aprovação manual.

Para memorizar: o CI verifica, o Delivery deixa pronto, o Deployment publica sozinho. E o Deployment só é seguro quando os testes merecem confiança. Sem isso, ele automatiza a entrega do bug.

Esse é o caminho básico. Ambiente de homologação (staging), feature flags, deploy gradual e o dia a dia de monitoramento e rollback também fazem parte, mas isso fica para outro post.

O pipeline também tem limite. Ele pega o erro que alguém previu num teste. Não avisa que a regra de negócio foi mal entendida, nem que a IA escreveu um teste que só confirma o próprio erro. Isso aparece quando alguém lê.

Por isso acho que gostar de ler virou requisito para quem está começando. Ler o diff, a documentação, a mensagem de erro inteira, o código dos outros. Ler até conseguir explicar com as próprias palavras.

Quem publica o que não leu e não saberia explicar está se enganando ao achar que sabe programar. A boa notícia é que isso se corrige: abra um PR no seu próprio projeto, mesmo trabalhando sozinho, e revise como se o código fosse de outra pessoa.

A identidade visual da imagem é da CrowStack, marca que criei para desenvolver software de forma autônoma e com a qual já atendo clientes reais.

Qual foi o último código gerado por IA que você recusou depois de ler?

#DesenvolvimentoDeSoftware #CICD #DevOps #PullRequest #CodeReview #InteligenciaArtificial #Fullstack #CarreiraDev
```

## Primeiro comentário

Publicar logo depois do post.

```text
Um projeto meu com esse fluxo aberto para ler, com PRs, CI e deploy: https://github.com/PabloHoDev/pending-reconciliation
```

## Texto alternativo da imagem

```text
Fluxo de um pipeline CI/CD em seis etapas: desenvolvimento, Pull Request, integração contínua (CI), preparação da versão, CD e aplicação em produção. Entre a CI e a preparação da versão acontece o merge na main. O CD se divide em dois caminhos: Continuous Delivery, com aprovação de uma pessoa, e Continuous Deployment, automático. Identidade visual da CrowStack.
```
