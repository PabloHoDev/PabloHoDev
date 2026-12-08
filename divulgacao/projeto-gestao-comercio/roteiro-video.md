# Roteiro do vídeo: novo projeto no portfólio (gestao-comercio)

Vídeo curto que mostra o caminho real de uma mudança no portfólio: branch, commits, PR, CI, merge e a
[página](https://pablohodev.github.io/PabloHoDev/) atualizada com o `gestao-comercio`.
Tudo o que aparece saiu do [PR #21](https://github.com/PabloHoDev/PabloHoDev/pull/21).

| | |
|---|---|
| Duração | 32,5 s, 30 fps |
| Formatos | 9:16 (1080×1920) para Reels e story · 4:5 (1080×1350) para o LinkedIn |
| Narração | Nenhuma: o vídeo se entende sem som |
| Trilha | Sem trilha no arquivo; escolher uma música da biblioteca da própria rede ao postar |
| Visual | O mesmo da página: fundo `#0b0f14`, destaque `#3ddbb5`, fonte mono e sans do sistema |

## Cenas

| Tempo | Cena | Texto na tela | Animação |
|---|---|---|---|
| 0,0–3,4 s | Gancho | `~ $ novo projeto no portfólio` · **Adicionar um projeto levou 3 commits.** · **E nenhum direto na main.** | As duas frases entram subindo |
| 3,4–9,6 s | 1 · branch e commits por assunto | Terminal | Digita `git switch -c docs/projeto-gestao-comercio`, `git log --oneline` (os três commits reais do PR) e `gh pr create --fill` → `Pull Request #21 aberto` |
| 9,6–15,2 s | 2 · CI e 3 · merge | Cartão do PR #21 | Os checks `Gitleaks`, `HTML da página` e `Links quebrados` giram e ficam verdes um a um; "Squash and merge" é clicado e o PR vira `Merged` |
| 15,2–23,2 s | 4 · no ar | Réplica da página | O terminal digita `whoami`, `cat foco.txt` e `ls projetos/`; os quatro projetos aparecem e o `gestao-comercio` entra por último, com brilho e o selo `novo` |
| 23,2–28,6 s | O projeto | `~ $ cat gestao-comercio/README.md` | Cartão com o selo `em construção` e três pontos (abaixo), mais a stack |
| 28,6–32,5 s | Chamada | **Veja os projetos →** · `pablohodev.github.io/PabloHoDev` | Endereço em destaque |

Pontos do cartão do projeto, tirados do README do perfil:

- Roda em produção numa **loja real** (o repositório usa marca e dados fictícios)
- **Nada é apagado:** corrigir uma venda vira estorno com motivo e auditoria
- Dinheiro calculado **em centavos**
- Stack: PHP · Laravel · MySQL · Alpine.js · Pest

## Regras usadas

- Hashes, mensagens de commit, número do PR e nomes dos checks são os reais do PR #21.
- A situação do projeto é a real: `em construção`.
- Nenhum dado da loja aparece: só o que já está no README público.
- O endereço aparece escrito no fim porque, no Instagram, link na legenda não é clicável.

## Como foi gerado

Uma página HTML com a animação controlada por tempo (`render(t)`), capturada quadro a quadro pelo
Playwright e codificada em H.264 pelo ffmpeg. Os arquivos de vídeo ficam fora do repositório.
As legendas estão em [legendas.md](legendas.md).
