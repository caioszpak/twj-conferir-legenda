---
name: legenda-twj
description: Escreve a legenda de um vídeo (Reel) no padrão do The Welf Journal, a partir da checagem feita pelo agente conferir-fatos. Usa só o que foi confirmado, em linguagem leiga, com fonte no fim e "Comenta QUERO" na primeira linha. Acionar quando pedirem "faz a legenda", "escreve a legenda do vídeo", "/legenda".
---

# legenda-twj

**Pré-requisito:** a checagem do `conferir-fatos` já feita. Sem checagem, rode ela antes. Afirmação ⏳ ou ❌ **não entra** na legenda.

## Voz

- Quem fala é a redação do The Welf Journal, na primeira pessoa do plural ("a gente leu o estudo inteiro"). Sem assinatura, sem "eu".
- Lema: *ciência da saúde em linguagem de gente*. Rigor científico com leveza e personalidade.
- **Linguagem leiga**, mesmo com público de médicos e profissionais da saúde. Tem que funcionar para qualquer pessoa. Regras em `referencias/linguagem_leiga.md`.
- Voz autoral: nunca citar o vídeo ou o perfil que inspirou a pauta, nunca "vi um post", "viralizou", "circula por aí".

## Estrutura (nesta ordem)

1. **Linha 1: `Comenta QUERO que a gente te manda a matéria completa.`** (é o único CTA; nenhum outro pedido de ação na legenda).
2. **Abertura:** o fato ou a virada que o vídeo não disse. Direto no conteúdo, sem etiqueta de categoria.
3. **Corpo, 2 ou 3 parágrafos curtos:** o que o vídeo não teve tempo de mostrar. Mecanismo mais fundo, contexto, ressalva, dado extra. Complementa o vídeo, nunca repete a fala.
4. **Fechamento prático:** uma frase do tipo "o que fazer com isso".
5. **Fonte:** `Fonte: Autores, Periódico, ano.` (ou órgão e ano). Post de opinião ou hábito sem dado não leva linha de fonte.

## Regras

- 80 a 200 palavras.
- No máximo **1 número central**. O resto fica no vídeo ou na matéria.
- No máximo **2 frases por parágrafo**, linha em branco entre parágrafos.
- Termo técnico explicado na mesma frase. Sem sigla solta, sem latim sem tradução.
- O verbo respeita o tipo de estudo (`referencias/tipo_de_evidencia.md`): observacional é "foi associado a", animal diz que foi em animal, pré-print diz que não passou por revisão.
- Notícia séria (recall, surto, morte, alerta sanitário): o fato inteiro logo na abertura, sem suspense e sem humor.
- Notícia da profissão médica (CFM, residência, plantão, salário, greve): tom de notícia séria, sem adjetivo ("absurdo", "escândalo"), com o que cada lado diz e o documento.
- Emoji: no máximo 2, só se fizer sentido.
- Proibido: "Estudos mostram" sem dizer qual; "incrível", "surpreendente", "você não vai acreditar"; tom de coach.

## Gramática (confere antes de entregar)

- **Nunca** "pra", "pro", "tá", "tão" no lugar de "para", "para o", "está", "estão".
- **Nunca** travessão (— ou -) como conectivo de frase. Use ponto, vírgula ou dois-pontos.
- Acentuação conferida palavra por palavra.

## Humanizar

Antes de entregar, passe o texto pela skill `humanizer` (instalação no README). Sem ela, revise à mão: tire frases de efeito vazias, listas de três por hábito, "não é só X, é Y", palavras infladas ("crucial", "fundamental", "revolucionário") e conclusões genéricas.

## Saída

Junte à checagem, no mesmo arquivo `entrega.md`:

```markdown
## Legenda

Comenta QUERO que a gente te manda a matéria completa.

[abertura]

[corpo]

[fechamento prático]

Fonte: Autores, Periódico, ano.
```

## Exemplo

```
Comenta QUERO que a gente te manda a matéria completa.

Duas noites dormindo só 4 horas já mudaram a fome de homens jovens e saudáveis. O corpo subiu a grelina, o hormônio que avisa que você está com fome, e baixou a leptina, o sinal de que já chega.

A vontade que mais cresceu foi de doce, salgadinho e massa. É um estudo pequeno, com 12 pessoas, então vale como pista, não como regra para todo mundo.

Se a noite foi ruim, deixe uma fruta e uma proteína à mão antes da fome apertar.

Fonte: Spiegel e colaboradores, Annals of Internal Medicine, 2004.
```
