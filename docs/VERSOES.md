# As versões do PING!

O projeto manda mensagens de um computador para outro **só com som**: um lado
transforma o texto numa sequência de bipes, o outro escuta pelo microfone e
monta o texto de volta. Cada versão fica numa pasta própria e resolve um
problema que a anterior mostrou.

## Resumo

| Versão | Pasta | Som | Principal novidade | Situação |
| --- | --- | --- | --- | --- |
| Protótipo | raiz | 19–21,5 kHz (quase inaudível) | Primeira transmissão de um arquivo de texto | Histórico |
| v2 | `v2/` | 19–21,5 kHz | O mesmo protocolo, revisado e documentado | Histórico |
| v3 | `v3/` | 19–21,5 kHz | Vira jogo (Batalha Naval) e ganha testes sem hardware | Histórico |
| v4 | `v4/` | 1–3,5 kHz (audível) | Receptor que funciona com barulho de sala, janela pixel art | **Funcionou entre dois PCs** |
| v5 | `v5/` | 5–8 kHz (agudo) | Correção de erros e marcadores que acham a mensagem no meio do ruído | **Funcionou entre dois PCs** (2026-12-02) |

Duas ferramentas acompanham as versões:

- **`web/batalha-naval/`**: a Batalha Naval da v4 no navegador (PC ou celular).
- **`diagnostico/`**: mede, etapa por etapa, por que uma transmissão entre dois
  PCs deu certo ou errado. Cobre até a v4.

## A ideia que todas as versões compartilham

1. O texto vira **hexadecimal**: cada letra vira dois dígitos de `0` a `f`.
   `"B3"` vira `42 33`.
2. Cada dígito vira **uma nota**, numa frequência só dele. São 16 notas
   possíveis.
3. Antes das notas vai um **marcador de início**, para o receptor saber que uma
   mensagem está chegando.
4. O receptor escuta, descobre qual nota tocou em cada momento e faz o caminho
   de volta.

O que muda de uma versão para outra é **onde ficam as notas** (a faixa de
frequência), **como o receptor acha o começo e o fim** e **o que acontece quando
uma nota chega errada**.

## Protótipo (raiz do repositório)

**O que faz:** transforma um arquivo de texto em som e o recebe do outro lado.

- As notas ficam entre **20.000 e 21.500 Hz**, perto do limite da audição. A
  ideia era transmitir sem ninguém perceber.
- O marcador de início é um **tom de 19.000 Hz** por 1,5 s, que começa bem
  devagar para não dar um estalo.
- Cada nota dura 0,25 s, com 0,15 s de silêncio entre uma e outra.

**Limitações:**

- O receptor achava o começo dos dados contando um **tempo fixo** depois do
  marcador. Se o marcador fosse percebido um pouco atrasado, todas as notas
  saíam desalinhadas.
- Muitos alto-falantes e microfones de notebook mal reproduzem acima de 18 kHz.
- Um erro numa nota estragava a letra, sem nenhum aviso.

## v2: o mesmo protocolo, organizado

**O que mudou:** quase nada no som. O código foi revisado e ganhou um README
explicando cada etapa e cada parâmetro.

Ela deixou as limitações escritas de forma clara: cerca de **1,25 byte por
segundo** e no máximo uns **30 bytes** por transmissão, porque a gravação parava
em 30 s.

## v3: vira jogo

**O que mudou:**

- **Batalha Naval por som.** Tabuleiro 6×6 e três navios. O tiro vai como texto
  (`"B3"`) e a resposta volta como uma letra só: `A` (água), `X` (acerto),
  `D` (afundou) e `V` (venceu).
- **Modo loopback.** O som é gerado e decodificado dentro do computador, sem
  microfone nem alto-falante. Testar uma mudança passou de "dois computadores e
  cinco minutos" para dois segundos, e deu para criar uma suíte de testes.
- **Alinhamento automático.** Em vez de contar um tempo fixo, o receptor procura
  onde as notas começam e lê só o meio de cada uma, deixando folga nas pontas.

**Limitações:**

- Cada jogada leva uns 7 s, e a maior parte disso é preparação: silêncios e o
  marcador de início.
- Continua sem correção de erros. Uma nota errada perde a jogada.
- Continua no limite do que o hardware consegue tocar.

## v4: audível e resistente a barulho

**O que mudou no som:** tudo desceu 18 kHz.

- O marcador agora é um **bipe grave de 1.000 Hz**, e as notas ficam entre
  **2.000 e 3.500 Hz**.
- Dá para **ouvir a transmissão**: se o som está saindo, se o volume está bom,
  se houve corte. Isso facilitou muito o teste em hardware de verdade.
- Em troca, deixou de ser discreta: todos na sala ouvem os bipes.

**O que mudou no receptor:** ele foi reescrito depois de um teste real entre
dois PCs que falhou. A ferramenta `diagnostico/` mostrou três problemas:

- o barulho da sala era confundido com o marcador de início em 61% das vezes;
- o receptor esperava o silêncio para encerrar a gravação, mas o barulho da sala
  nunca ficava abaixo do limite, então cada gravação engolia a seguinte;
- uma vibração grave, mais forte que as notas, fazia o receptor ler dígitos
  errados.

A solução foi parar de usar limites fixos de volume. Agora uma nota só conta se
**se destacar das frequências vizinhas**, qualquer que seja o volume. Na mesma
gravação que tinha falhado, o receptor novo acertou as duas mensagens.

**Extras:**

- **Janela pixel art** (`batalha_naval_gui.py`), com espectro ao vivo e os
  botões **Repetir tiro**, **Repetir resposta** e **Parar de ouvir** para quando
  uma mensagem se perde no ar.
- **Versão para navegador** em `web/batalha-naval/`, que conversa com a versão
  em Python.

**Situação:** é a única versão que **funcionou entre dois computadores de
verdade**.

**Limitação:** ainda não corrige erros. Uma nota errada estraga a letra.

## v5: feita para sala barulhenta

A v5 refez o som do zero, mirando as fragilidades que a v4 mostrou.

**Notas mais agudas: 5.000 a 8.000 Hz.** O barulho comum de uma sala (voz,
ventoinha, TV) fica quase todo abaixo de 4.000 Hz. Na gravação real da sala,
o ruído nessa faixa nova era de 20 a 27 dB mais baixo. As notas também ficaram
mais afastadas entre si (200 Hz em vez de 100 Hz).

**Marcadores em forma de "varredura" (chirp).** Em vez de um bipe fixo, o
começo é um som que sobe rapidamente de 4.400 a 8.600 Hz, e o fim é um que
desce. O receptor reconhece esse desenho mesmo no meio de muito barulho e sabe
exatamente onde a mensagem começa e termina. O barulho da sala não prende mais
a gravação aberta.

**Correção de erros (Reed-Solomon).** Cada mensagem leva bytes extras de
conferência. Se algumas notas chegarem erradas, o receptor conserta sozinho.
Quando o estrago é grande demais, ele **devolve vazio em vez de texto errado**.

**Notas embaralhadas.** Antes de virar som, os dados são misturados com uma
sequência fixa. Isso evita que uma nota que a sala abafa falhe sempre no mesmo
lugar. Por isso um `"B3"` não soa como o hex `4233`: com a correção de erros,
ele vira 12 notas.

**Mais rápida em mensagens curtas.** As notas são mais curtas (0,20 s) e os
silêncios menores:

| Mensagem | v4 | v5 padrão | v5 perfil jogo |
| --- | ---: | ---: | ---: |
| Tiro `"B3"` | 7,1 s | 6,0 s | 3,7 s |
| Resposta `"X"` | 6,3 s | 5,5 s | 3,4 s |

**Resistência ao ruído (medida em simulação):**

| Situação | v4 | v5 |
| --- | ---: | ---: |
| Sala em silêncio | 100% | 100% |
| Ruído tão forte quanto o sinal | 70% | 100% |
| Barulho da sala gravada, 20 dB mais alto | 45% | 100% |
| Barulho da sala gravada, 30 dB mais alto | 0% | 100% |
| Apito mais forte que o sinal | 0% | 100% |
| Eco de 2 segundos | 0% | 90% |

**Extras:**

- `calibrar.py` mede o que o seu alto-falante e o seu microfone conseguem tocar
  em cada frequência. Alguns notebooks cortam agudos, e a v5 depende deles.
- A mesma janela pixel art da v4, adaptada ao modem novo.

**Situação:** a resistência ao ruído foi medida em **simulação**. Em hardware, uma
partida entre dois computadores de verdade, com o executável da janela pixel art,
funcionou perfeitamente (2026-12-02). Ainda falta medir a taxa de acerto em sala
barulhenta e em outros equipamentos.

## Qual usar

- **Para jogar hoje, com som de verdade:** a **v5** (recomendada) ou a **v4**.
  As duas já funcionaram em hardware entre dois PCs. Na v5, use o mesmo perfil
  dos dois lados.
- **Para testar numa sala barulhenta:** a **v5**. Rode `python calibrar.py` nas
  duas máquinas antes.
- **Para jogar no celular:** `web/batalha-naval/`, que usa o protocolo da v4.
- **Para entender por que uma transmissão falhou:** `diagnostico/`, para a v4,
  ou `calibrar.py` e `receptor.py`, para a v5.

Em todas as versões, emissor e receptor precisam usar **a mesma versão**. O
receptor também precisa estar escutando **antes** de o outro lado tocar, porque
nenhuma versão tem um aperto de mão entre os dois.
