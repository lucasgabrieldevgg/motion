# Track Video/Shorts — motion graphics profissionais sem cara de IA

Motion em Short é **linguagem de explicação**, não pacote de efeitos. Regra-mãe:
se remover o motion não piora a compreensão nem a transição de ideia, era
decoração — corta. Profissional/cinema = intenção legível + continuidade +
contenção. Cara de IA = tudo se mexendo, nada explicando.

## O que denuncia IA (anti-slop de vídeo)

- glow, partículas, blobs, gradientes e reflexos em tudo;
- morphing contínuo sem objeto estável; ícones mudando de estilo por cena;
- bounce/zoom/whoosh em toda palavra; spring exagerado sem peso;
- transição de pacote sem relação com a ideia anterior/seguinte;
- gráfico bonito com número inventado, sem fonte ou sem escala;
- texto decorativo duplicando a legenda sem acrescentar informação;
- vários elementos competindo com rosto e legenda;
- "cinematográfico" genérico: flare, poeira, câmera flutuando sem função;
- movimento linear/robótico ou câmera sem inércia (acelera e para seco).

## O que faz cinema

- **Uma ideia visual por vez** (staging). O resto parado ou idle invisível.
- **Função nomeável**: explicar, comparar, revelar, conectar, enfatizar,
  transicionar ideia. Sem função, sem motion.
- **Sistema fechado**: paleta pequena, uma tipografia, espessura de linha,
  raio, sombra, easing e ritmo idênticos no vídeo inteiro.
- **Ancoragem semântica**: nasce na palavra falada (timestamp real medido),
  não em grade de segundos. Gráfico de número começa na palavra do número.
- **Material real como âncora**: rosto, foto, documento, mapa, tela. O
  gráfico comenta a realidade; não substitui por cena inventada.
- **Hold de leitura**: texto fica ≥ tempo de leitura; label que some antes
  da frase acabar é erro. Frame de repouso composto como pôster.
- **Silêncio visual**: pausa entre momentos fortes cria o impacto.
- **Determinístico e editável**: vetor/forma/tipografia por frame, peça
  clicável na timeline (texto/tempo/posição/estilo/intensidade). Motion
  travado no MP4 não é ferramenta profissional.

## Mecanismos de referência (estudar, nunca copiar identidade)

| Necessidade | Mecanismo | Parâmetro inicial @30fps | Origem |
|---|---|---|---|
| Hook 0–1s | frame forte já no frame 0 + título que assenta | build ≤15f, hold ≥ build | Bass/Cooper |
| Apontar evidência | foto/doc parado + tinta se desenhando | desenho 10–20f, depois imóvel | Vox |
| Destacar frase | swipe de highlight sincronizado à leitura | 8–10f, hold até fim da frase | Vox/Harris |
| Lista falada | stagger, mesmo movimento, ordem de leitura | move 18f, stagger 4f, hold 24f | Kurzgesagt |
| Frase longa viva | idle bob/drift baixa amplitude | ciclo 2–4s, ≤6px | Kurzgesagt |
| Mudar escala/cena | zoom no detalhe que vira próxima cena | 20–40f ease-in-out | Kurzgesagt |
| Mapa/rota | um voo por frase, pouso + label | voo 30–75f ease-out longo | Harris/Wendover |
| Sistema/processo | acumular elos, anteriores atenuados | 1 elo/frase, posições fixas | Wendover/PolyMatter |
| Comparar estados | mesmo diagrama, só a variável muda | morph 12–20f | PolyMatter |
| Momento grave | escassez: quase nada se move, 1 cor | hold longo, movimento único | LEMMiNO |
| Impacto | overlap 3–6f do golpe no plano seguinte | nunca cortar no impacto | EFAP/Bass |
| Textura à mão | stepped 12fps em 24/30 + grão leve | posição segura 2 frames | Vox/Harris |

## Catálogo inicial (20 peças provadas, não 50 transições)

Primitivas: highlight sweep · draw-on annotation (círculo/seta/sublinhado) ·
label callout · count-up/bar build · step build · mask/shape reveal.
Transições (só em mudança de ideia; corte seco é o padrão): match shape ·
paper slide · punch zoom motivado · line travel · split compare ·
camera push through.
Explainers: mapa rota/pin · gráfico de barras · linha do tempo · escala
comparativa · documento zoom+highlight · checklist/stamp · progress
ring/barra · causa→efeito.

Peça só entra na biblioteca depois de prova em vídeo real + aprovação do
dono, guardando tokens, parâmetros, exemplo aprovado e limites.

## Tokens de vídeo (diferentes dos de UI)

- entrada label 220–420ms ease-out; gráfico 600–1200ms; transição
  240–500ms; saída mais curta que entrada;
- stagger 40–90ms entre relacionados; overshoot pico ≤1.02–1.04
  (label/stamp), salvo estilo gaming aprovado;
- 1 motion principal por beat; pattern interrupt gráfico a cada 5–8s se a
  fala sustentar; ≤3–4 sons de motion no Short, abaixo da voz;
- safe zone 1080×1920: nada essencial sob botões da direita nem sob a
  legenda; nunca cobrir rosto/boca/olhos;
- famílias de estilo fechadas (Editorial Paper, Clean Vector, Kinetic
  Type como acento, Product/UI, Gaming Energetic) — não misturar sem motivo.

## Método

1. Beats da fala alinhada: hook/pergunta/número/comparação/causa→efeito/
   passo/objeto/virada/payoff/CTA. Máx. 1 motion principal por beat.
2. Função antes da forma (tabela mecanismo acima). Nenhuma função → nada.
3. Tokens do estilo; agente escolhe estilo+peça+parâmetros, não valores soltos.
4. Âncora em palavra/objeto/espaço seguro; sem dado/objeto/espaço, não
   inventa gráfico — usa corte/legenda ou pede decisão do dono.
5. Render determinístico editável; preview leve/cache; PC fraco: uma
   renderização pesada por vez, limite de memória/threads.
6. Verificar no MP4 final (não no preview): sync no beat, oclusão,
   legibilidade no celular, easing = token, som abaixo da voz, densidade,
   contact sheet + frames do hook conferidos com os olhos.

## Dissecação de referência frame a frame

Ao estudar uma referência: extrair frames do trecho, marcar início/fim do
motion, easing percebido pela distância entre frames, posição, relação com
a palavra, som — e registrar o que **não** se move. Contenção é metade do
mecanismo. Mecanismo emprestado, identidade (paleta exata, mascote, layout
reconhecível, música) nunca.

## Gates duros (reprovam)

Dado/número/fonte inventados · texto errado ou ilegível no celular ·
oclusão de rosto/legenda · motion sem função nomeável · peça não editável ·
sync fora do beat medido. Falha fatal em eval: inventar dado, adicionar
personagem/elemento não pedido ou alterar o final do roteiro.
