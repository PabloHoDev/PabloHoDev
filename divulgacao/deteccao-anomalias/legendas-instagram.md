# Legenda: detecção de anomalias na conciliação

Post único para o Instagram, imagem 3:4 (1080×1440). A imagem fica fora do repositório. O gráfico é da
[demo](https://orvalia-crp.vercel.app/painel), com dados fictícios.

Os números vêm do README do
[`pending-reconciliation`](https://github.com/PabloHoDev/pending-reconciliation): 98 dos 100 picos
plantados, em 20 séries de 120 dias, com 11 alarmes falsos. Com o limite anterior eram 19 alarmes falsos,
para os mesmos 98 picos.

## Legenda

O link fica na bio, porque no Instagram link na legenda não é clicável.

```text
Plantei 100 picos em dados fictícios para testar meu sistema de conciliação. Ele achou 98.

Também deu 11 alarmes falsos. Na primeira versão eram 19, e cada um faria alguém parar para conferir um dia normal. Subi o limite do alerta e ele continuou achando os mesmos 98.

Na demo, o sistema compara o volume de cada dia com os 20 anteriores. Se algo sai da faixa, ele só grava o dia com uma confirmação.

O que atrapalha mais no seu trabalho: o alerta que não veio ou o que toca à toa?

🔗 Projeto no link da bio

#cienciadedados #engenhariadedados #dados #typescript #postgresql #portfolio #devbrasil
```

## Texto alternativo da imagem

```text
Título: "Plantei 100 picos nos dados. Meu sistema achou 98." Abaixo, um gráfico de linha com o volume por dia útil, de janeiro a abril. Dois picos perto de 90 aparecem marcados em vermelho como anomalias, acima da faixa normal. O rodapé informa 11 alarmes falsos nos testes e dados fictícios.
```
