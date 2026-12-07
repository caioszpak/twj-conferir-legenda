# TWJ · Conferir fatos e escrever legenda

Dois agentes do **The Welf Journal** para quem produz vídeo para o perfil:

| Agente | O que faz | Arquivo |
|---|---|---|
| **conferir-fatos** | Confere se tudo o que o vídeo diz é real e está certo, com fonte primária e link, e diz o que corrigir e em que segundo | [`skills/conferir-fatos/SKILL.md`](skills/conferir-fatos/SKILL.md) |
| **legenda-twj** | Escreve a legenda do Reel no padrão TWJ, só com o que passou na checagem | [`skills/legenda-twj/SKILL.md`](skills/legenda-twj/SKILL.md) |

Material de apoio em [`referencias/`](referencias/): tipo de estudo e verbo permitido, linguagem leiga e lista de fontes confiáveis.

## Fluxo

```
vídeo pronto
   → conferir-fatos   (corrige o que estiver errado e regrava/edita se precisar)
   → legenda-twj
   → manda para o TWJ: o vídeo + o arquivo entrega.md (checagem + legenda)
```

Vídeo com afirmação ❌ não sai. Afirmação ⏳ (sem fonte) sai sem número ou sai do vídeo.

## Como usar

### Opção 1 · Claude Code (recomendado)

```bash
git clone https://github.com/caioszpak/twj-conferir-legenda.git
cd twj-conferir-legenda
```

Copie as duas pastas de `skills/` para `~/.claude/skills/` (ou para `.claude/skills/` do seu projeto). Depois é só pedir:

> Confere esse vídeo e faz a legenda. [cole a transcrição, o texto da tela e a legenda que você escreveu]

O agente grava `entrega.md` com a checagem e a legenda.

Humanizador (opcional, deixa o texto menos com cara de IA):

```bash
npx skills add blader/humanizer
```

### Opção 2 · Claude.ai, ChatGPT ou outra IA de chat

Abra [`PROMPT_UNICO.md`](PROMPT_UNICO.md), copie tudo e cole como primeira mensagem (ou como instrução de um Projeto / GPT). Depois mande a transcrição do vídeo. A IA precisa ter **busca na web ligada**, senão não consegue conferir fonte.

## O que mandar de volta

Para cada vídeo, um par:

- `Reel <nome curto>.mp4`
- `entrega.md` (ou o texto colado), com a tabela de checagem, as fontes com link e a legenda.

As fontes com link são o que permite escrever a matéria do blog que acompanha o vídeo.
