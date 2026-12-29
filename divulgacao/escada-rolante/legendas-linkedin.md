# Legendas: LinkedIn

Post sobre fundamentos na era da IA, com a imagem 4:5 (1080×1350) no visual da CrowStack. A imagem fica fora do
repositório, em `Portfolio Dev Fullstack\Escada rolante\escada-rolante-1080x1350.png`. O link vai no primeiro
comentário, não no texto. Publicar alguns dias depois do post de `pipeline-ci-cd/`, que ele retoma.

As horas são a soma das cargas dos 15 certificados, na formação do `README.md`: 1.529,5 h (1.329,5 h sem contar duas
vezes as disciplinas repetidas). O caso dos valores em reais é o PR #244 do `pending-reconciliation`.

## Post

```text
Pular etapa, hoje, é publicar um código que você não sabe explicar.

Vi uma imagem de um homem tentando subir uma escada sem pisar nos degraus da base. Cada degrau era uma etapa da carreira em desenvolvimento de software. Lembrei na hora de quem está começando agora, já com a IA do lado. Então decidi fazer a minha versão da escada.

Essa pessoa passa a impressão de ter pulado etapas só porque não digita tudo à mão. Acho injusto. Eu sei programar do jeito antigo e quase não programo mais assim. Tirando um ajuste simples, a IA escreve, e eu leio, corrijo e decido.

A dúvida também bate em mim. Somo mais de 1.500 horas em certificados técnicos e já me perguntei se pulei etapas. Imagina quem está no começo.

Para mim, a IA virou uma escada rolante: a subida ficou mais rápida. O código sai pronto em minutos, até para quem não entendeu o que pediu. Mas é a base que mostra se ele está certo e o que fazer quando quebra. Por isso, os degraus continuam lá. Estes são os que considero essenciais para um dev iniciante:

1. Lógica: acompanhar o código e prever o resultado antes de rodar.
2. Leitura: entender o código, o diff (o que mudou) e a mensagem de erro inteira.
3. Banco de dados e web: saber por onde o dado passa, da tela até a tabela.
4. Git, testes e depuração: achar a falha e conseguir voltar atrás.
5. Regra de negócio: saber o que o sistema deveria fazer.

Um caso meu, de um projeto que concilia dados de uma empresa fictícia. Abri o resumo de uma execução, já no ar, e li: duração, R$ 786,00. Eram 786 milissegundos. O código tratava como dinheiro toda coluna chamada "valor", e a do resumo também se chamava assim. Nada quebrou e nenhum teste reclamou. Quem pegou o erro foram os degraus 2 e 3: ler a tela com atenção e saber de onde vinha aquele número. Corrigi, e agora existe um teste para isso.

Esse foi fácil de notar, porque duração não é dinheiro. Difícil é quando a IA entende errado a regra de negócio e entrega um número que parece certo. Aí nem o pipeline de testes, que expliquei em outro post, avisa. Para desconfiar, você precisa da base.

Se você está começando e usa IA, não precisa se sentir uma fraude. Pegue o último código que ela gerou para você e explique em voz alta, linha por linha. Onde você travar está o degrau que falta, e dá para voltar nele hoje.

Qual degrau você descobriu que tinha pulado?

#DesenvolvimentoDeSoftware #InteligenciaArtificial #CarreiraDev #DevIniciante #Programacao #RegraDeNegocio #Fullstack
```

## Primeiro comentário

Publicar logo depois do post.

```text
O caso dos R$ 786,00 está aberto para quem quiser analisar: https://github.com/PabloHoDev/pending-reconciliation/pull/244

Se você nunca leu um Pull Request, comece pela tabela "No ar | Agora", que mostra o antes e o depois. Depois abra a aba "Files changed" e tente explicar o que mudou. Se travar em alguma parte, pergunte aqui.
```

## Texto alternativo da imagem

```text
Pessoa subindo uma escada rolante, vista de lado, com cinco degraus numerados e a legenda "IA: sobe mais rápido". De baixo para cima: lógica; leitura; banco de dados e web; Git, testes e depuração; regra de negócio. Título: "A IA acelera a subida. Os degraus continuam lá." Identidade visual da CrowStack.
```
