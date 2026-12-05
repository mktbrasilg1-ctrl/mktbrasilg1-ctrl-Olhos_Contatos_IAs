# Olhos Contatos IA — Contato Visual (v1.2)

**Contato ocular ao vivo na CPU, no Windows, sem pagar nada.**

Este repositório guarda o **Contato Visual v1.2**: um programa que
pega a imagem da webcam, corrige o olhar para a câmera e entrega
a imagem corrigida numa câmera virtual — para a pessoa do outro
lado ver você olhando para ela, no Zoom, no Meet e no Teams.
Funciona num PC comum, sem placa de vídeo cara, sem NPU, sem
assinatura, sem cartão de crédito, sem trial.

O objetivo é um só: **a pessoa do outro lado vê você olhando
para a câmera.** A tecnologia que faz isso é a nossa — a CPU
diretamente.

---

## QUAL É O PROGRAMA

**`programa/` — Contato Visual v1.2** (Python + OpenCV + MediaPipe).

- **O que faz:** corrige o olhar ao vivo (webcam → correção →
  câmera virtual → Zoom/Meet/Teams). Três modos: **warp** (desloca
  os olhos para o centro), **geométrico** e **overlay** (redesenha
  os olhos em camadas, como o AICONTACT faz).
- **Onde roda:** Windows 10 e 11, PC sem GPU — o alvo é o PC do
  Tony: CPU Xeon E5-2630 v3, 16 GB de RAM, AMD RX 580, webcam USB.
- **Meta de desempenho:** menos de **33 ms por quadro** (30 fps).
- **O que NÃO tem:** pagamento. Nada de trial, nada de assinatura,
  nada de conta, nada de PayPal. O programa simplesmente funciona.
- **Como instalar e usar:** ver `programa/INSTALACAO.md`
  (passo a passo completo).

## O QUE NÃO É O PROGRAMA

As outras duas pastas grandes **não são o programa** — são as
**inspeções** dos dois programas que serviram de referência para
construir o nosso. Elas estão aqui separadas, com o nome de cada
um bem visível, para ninguém confundir.

### `inspecao-aicontact/` — a inspeção do AICONTACT (FaceStream)

O **AICONTACT** (https://aicontact.ai/) é o programa que virou a
**base raiz** do nosso. Ele faz contato ocular ao vivo **sem
placa de vídeo** — usa MediaPipe na CPU e redesenha os olhos em
camadas (técnica AR overlay). Foi inspecionado sem instalar e sem
rodar: só análise do pacote (v1.0.1, Unity, Windows).

O que ele nos ensinou de mais importante:

1. **Contato ocular na CPU é possível num produto de verdade** —
   a trava de RTX do NVIDIA Broadcast é um **bloqueio, não uma
   necessidade técnica**.
2. Os modelos podem vir **dentro do pacote** (os 3 modelos
   MediaPipe dele, 3.975.097 B no total).
3. Existe uma terceira técnica além do warp: o **overlay AR**,
   mais barato na CPU.
4. A câmera virtual pode ser um filtro DirectShow simples.

**75 itens mapeados (A1–A75), 0 desconhecidos.** A inspeção está
fechada. O pagamento dele (trial de 13 dias + PayPal) foi só
**mapeado** — nunca contornado, desativado ou removido. O nosso
programa nasceu sem nenhuma camada de pagamento.

### `inspecao-nvidia-broadcast/` — a inspeção do NVIDIA Broadcast v2.3.0

O **NVIDIA Broadcast** foi a primeira referência (o nosso v0.4
nasceu da base dele). A inspeção dele está **pausada desde
2026-12-05** — o foco passou para o AICONTACT, que funciona sem
placa de vídeo. Os resultados estão guardados aqui, separados.

O que ele nos ensinou de mais importante: o pipeline de Eye
Contact dele (gaze warp), a estrutura do instalador (283 entradas,
**nenhum modelo dentro** — os pesos chegam por OTA) e o mapa
completo de como o programa dele pensa.

**8 desconhecidos originais: 3 resolvidos, 5 parciais, 0 sem
resposta.** Os 5 parciais vivem dentro do modelo OTA (que não
está no instalador e não é baixado sem decisão do Tony).

> **Resumo da diferença:** o AICONTACT montou tecnologia aberta
> (MediaPipe, do Google) e pôs o pagamento depois; a NVIDIA
> construiu tecnologia própria (modelos Maxine, trava de RTX).
> O nosso programa é feito com tecnologia aberta e parâmetros
> mapeados — **nada de código, DLL, modelo ou asset copiado
> de nenhum dos dois**.

---

## O QUE FUNCIONOU

Versões v0.5 a v1.2, todas medidas nos mesmos 7 vídeos de teste,
sempre comparando antes/depois — **nada piorou de uma versão
para a outra**. Números da **v1.2** (harness, 7 vídeos,
`.venv` pinado, mediapipe 0.10.32):

| Medida | Resultado |
|---|---|
| Corrigindo — modo warp | v02 100%, v04 95,3%, v05 90,6%, v06 86,7% (v01/v03/v07 0% — cabeça de perfil, ver abaixo) |
| Corrigindo — modo overlay | v02 67,3%, v04 82,3%, v05 67,2%, v06 54,0% (mais sutil por desenho, como o dele) |
| Detecção (cobertura com reuso) | 0 / 100 / 37,3 / 100 / 96 / 99,3 / 65,7% (v01–v07) |
| Tempo por quadro (todos os modos) | 7,8–14,0 ms |
| p90 fim a fim com janela | 30,07 ms na v1.0 (duas janelas); 39,97–47,93 ms na v1.1 (janela única, nesta VM — o E7 decide no PC do Tony) |
| Gravação (FFmpeg, H.264 CRF 18) | 120/120 quadros, 0 descartes; 1920 também 120/120, 4,96 ms |
| Testes de unidade | v1.0: 35/35; v1.1: 33/33; v1.2: 26/26 |

**O que cada versão trouxe:**

- **v0.5** — modo overlay (AR), sliders de brilho por camada,
  temporização de contato, plano B quando o warp não aplica.
- **v0.6** — timing real dele (5–10 s de contato / 3–5 s de
  pausa, aleatório), pupila que respira (0,5–1,2×), compensação
  do ângulo da cabeça (±20°), brilho automático só como aviso.
- **v0.7** — fade de 0,5 s no overlay, gravação da sessão
  (tecla R, vídeo + áudio silencioso, mux final).
- **v0.8** — cor de íris / lentes 1–4, tela dividida, modo
  arquivo de vídeo, mensagem de centralização, botões de
  câmera, expansão ao olhar para baixo.
- **v0.9** — splash de 2,5 s, contorno do rosto, contagem
  regressiva de 5:00 **com o corte** (como o dele), botão
  Semi/No/Full, indicador de baixa resolução.
- **v1.0** — 24 itens da auditoria de parâmetros (brilhos
  padrão dele, lente marrom, delineador + sombra, luz como a
  dele, atalhos X/A/S/Esc, gravação 1920 como opção) + overlay
  mais forte e natural. **p90 dentro dos 33 ms.**
- **v1.1** — **janela única** (vídeo à esquerda, painel Settings
  à direita, como a dele), câmera virtual própria (pacote
  pronto), naturalidade v2 (olhar ×1,5, teto 0,35).
- **v1.2** — detector de perfil investigado (rejeitado, ver
  abaixo), contingência de p90 pronta, E7 documentado,
  `INSTALACAO.md` completo.

Detalhes de cada versão: `testes/RELATORIO_TESTE02.md` …
`testes/RELATORIO_TESTE12.md`. Lista de trabalho:
`docs/LISTA_PRIORIDADES.md`.

---

## O QUE NÃO FUNCIONOU

Tudo abaixo foi **tentado, medido e rejeitado** — com o motivo
registrado. Nada foi escondido: o que não funciona está aqui
para ninguém tentar de novo à toa.

| Item | Por que não funcionou |
|---|---|
| Detector de perfil full-range (v1.2) | O modelo piora em perfil: v07 acha 0% das caixas (short-range acha 81%); landmarks no crop full 8,0/13,5/6,5% contra 25,0/38,5/5,5% do short. O problema é o modelo, não a encanação. Limite aceito, como o AICONTACT (trava de cabeça + plano B). |
| Pular detecção a cada 3 quadros (`pular=2`, v1.0) | Corrigindo cai até 2,5 pp e o p90 **não** cai. Fica `pular=1`. |
| Íris ×0,35 (v1.0) | Não muda nem corrigindo nem a diferença no olho. Fica o 0,25 dele. |
| Centralização em 3 (v1.0) | Sem diferença clara. Fica o valor bruto, como o dele ao vivo. |
| Métrica de olho aberto dele (v1.0) | Diz "fechado" em 9–12% dos quadros com o olho aberto e "aberto" durante piscadas. Fica a nossa razão de abertura. |
| Detecção em dois passos (v1.0) | Piora (v03/v07: 0,3%) e custa ~24 ms. |
| Overlay em perfil (v1.0) | O brilho branco flutua sobre o olho fechado da cabeça de lado. Fica `overlay_perfil = False`. |
| Separar os modelos (v1.0) | O pacote único já tem o detector dele (229.746 B contra 222.634 B). |
| Naturalidade fator 2,0 / teto 0,50–0,70 (v1.1) | Olho âmbar assimétrico em close-up (v02, quadro 181). Fica fator 1,5 / teto 0,35. |
| 1080p com luz fraca (v1.0) | v06: 35,9 ms — estoura os 33 ms. **720p é o teto seguro em tempo real.** |
| Detecção em quadro reduzido (v0.9) | Tempo só 0,89–0,91× (precisava < 0,8×); o resize come quase todo o ganho. |
| Trava dura de cabeça >20° (v0.6) | Cortou o v04 de 95,3% para 84,5%. Ele não desliga com a cabeça torta — compensa e avisa. Revertido. |
| Espelho / rotação / Haar para perfil (v1.1) | 308–531 ms/quadro. Inviável. |
| Gravação 1920 como padrão (v1.1/v1.2) | p90 do loop 37,14 → 72,79 ms. Fica desligada; só vira padrão se o E7 medir p90 < 33 ms com ela ligada. |
| Contingência de p90 (v1.2) | Prévia menor / 15 fps economiza 7–10 ms, mas **nenhuma** variante chega a 33 ms nesta VM. Pronta, desligada por padrão. |

**Limites aceitos (não são defeitos a corrigir):** cabeça de
perfil (v01/v03/v07 corrigem 0% — o landmarker não acha
landmarks com a cabeça virada, igual ao AICONTACT, que também
tem o limite); detecção direta por quadro é mais baixa que a
cobertura com reuso (v03: 8,0%, v07: 28,5% — o harness registra
as duas a partir da v1.3).

---

## QUAL É O TESTE

O teste é sempre o mesmo, para toda versão provar que não piorou:

- **7 vídeos** (Pexels, 960×540, até 20 s): v01 videoconferência,
  v02 olhando a tela, v03 fone olhando a tela, v04 telefone
  olhando a tela, v05 óculos olhando a tela, v06 óculos com luz
  fraca, v07 de lado com óculos.
- **O harness** (`testes/testar_teste02.py`) roda os três modos
  nos 7 vídeos e mede detecção %, corrigindo %, diferença no
  olho e ms/quadro — sempre nos mesmos quadros e landmarks.
- **Os vídeos não estão neste repositório** (licença Pexels,
  7,8 MB). Os números estão nos JSONs e relatórios em `testes/`.

**O único item pendente é o E7 — o teste ao vivo no PC do Tony.**
Tudo o que dá para fazer neste servidor está feito. O E7
(`teste-ao-vivo/ROTEIRO_E7.md`) roda no PC dele, com webcam de
verdade e OBS Virtual Camera, e decide: p90 com a janela única
no Xeon (dentro dos 33 ms?), ms a 1280×720, gravação 1920 ao
vivo e a câmera virtual (primeiro OBS, depois a nossa).

---

## COMO INSTALAR E USAR

Resumo — o passo a passo completo está em
**`programa/INSTALACAO.md`**:

1. Duplo clique em `programa\instalar.bat` (cria o `.venv` e
   instala as dependências pinadas).
2. Baixar os dois modelos para `programa\modelos\`:
   `face_landmarker.task` (link oficial do Google, na
   `INSTALACAO.md` §5) e `warp.onnx` (repositório original —
   ver `INSTALACAO.md` §5 e §8). **Os modelos não estão neste
   repositório** (regra: nada de pesos no GitHub).
3. Duplo clique em `programa\iniciar.bat`.
4. Conferir com `programa\verificar.bat`.

Uso: escolher a fonte (webcam ou vídeo), o modo (warp,
geométrico ou overlay), a força e a cor da íris na janela única;
a saída vai para a câmera virtual do OBS (ou, depois do E7,
para a nossa câmera própria — ver `camera-virtual/`).

---

## MAPA DO REPOSITÓRIO

| Pasta | O que tem dentro |
|---|---|
| `programa/` | **O programa** (v1.2): código, janela, instaladores `.bat`, `INSTALACAO.md`, licenças. |
| `docs/` | Lista de prioridades, checklist, comparativo, layout, roteiro de construção, auditorias. |
| `inspecao-aicontact/` | Inspeção do **AICONTACT** (rodadas A1–A5, 75 itens, 0 desconhecidos) + evidências. |
| `inspecao-nvidia-broadcast/` | Inspeção do **NVIDIA Broadcast v2.3.0** (rodadas 33–40 + mestres) — pausada. |
| `testes/` | Scripts de teste, JSONs de resultados, relatórios v0.5–v1.2, versões antigas, experimentos v1.2. |
| `teste-ao-vivo/` | O teste ao vivo no PC do Tony (E7) — único item pendente. |
| `camera-virtual/` | O pacote da câmera virtual própria (UnityCapture, MIT) — pronto, entra depois do E7. |
| `README.md` (este arquivo) | O mapa geral. |
| `MANIFESTO_UPLOAD.md` | A lista exata do que sobe ao GitHub, com tamanhos e exclusões. |

Cada pasta tem um `README.md` curto explicando o que tem ali.

## O QUE NÃO ESTÁ NESTE REPOSITÓRIO (E POR QUÊ)

- **`programa/modelos/`** — os dois modelos (pesos). Não subimos
  pesos ao GitHub (regra A9). Baixar pelos links da
  `INSTALACAO.md` §5.
- **`quadros*/`** — os PNGs de antes/depois dos testes (~800 MB).
  Ficam no servidor; os números estão nos JSONs e relatórios.
- **Vídeos de teste** (7,8 MB, Pexels) — não precisam estar aqui;
  o teste de verdade é com a webcam (E7).
- **`.venv/`, `__pycache__/`, `*.log`, `config.json`, `.deb`** —
  ambiente instalado e arquivos do PC de quem usa.
- **Qualquer `.exe`** — nunca.
- **O instalador do Broadcast e o zip do AICONTACT** — só os
  relatórios da inspeção entram; os pacotes originais não.

## ORIGENS

- **O programa** é nosso, escrito do zero em Python (OpenCV +
  MediaPipe do Google + modelo warp ONNX). Nada de código, DLL,
  modelo ou asset copiado de nenhum dos dois programas
  inspecionados — só parâmetros e metodologia mapeados.
- **AICONTACT** (FaceStream, https://aicontact.ai/) — base raiz.
  Inspeção em `inspecao-aicontact/`.
- **NVIDIA Broadcast v2.3.0** — primeira referência. Inspeção em
  `inspecao-nvidia-broadcast/`.
- **MediaPipe** (Google) — detecção de rosto e landmarks
  (`face_landmarker.task`, link oficial na `INSTALACAO.md` §5).
- **warp.onnx** — do projeto Icontact (MIT); o arquivo que usamos
  está no repositório original (ver `INSTALACAO.md` §5 e §8).
- **Câmera virtual própria** — UnityCapture (MIT), compilado por
  nós com CLSID e nome próprios (ver `camera-virtual/`).

## HISTÓRICO (DE ONDE VEIO CADA PASTA)

Este repositório foi reorganizado em 2026-12-05 a partir da pasta
de trabalho `teste-02` (onde o programa foi construído) e do
repositório original (`tonnyrox/Nvidia_Broadcast_XingLing`, onde
estão a inspeção do Broadcast e as listas atuais). Mapa antigo →
novo:

| Antes (pasta de trabalho) | Agora (neste repositório) |
|---|---|
| `teste-02/programa/` | `programa/` |
| `teste-02/indicadores/` (documentos) | `docs/` |
| `teste-02/indicadores/` (relatórios e JSONs) | `testes/` |
| `teste-02/teste_ao_vivo/` | `teste-ao-vivo/` |
| `teste-02/camera-virtual/` | `camera-virtual/` |
| `teste-02/testar_*.py` | `testes/testar_*.py` |
| `~/workspace/icontact/` (A1–A5) | `inspecao-aicontact/` |
| clone `inspecao-broadcast/` (rodadas 33–40 + mestres) | `inspecao-nvidia-broadcast/` |
| clone `projeto-contato-visual/` (LISTA, CHECKLIST, COMPARATIVO) | `docs/` |

Os documentos históricos (`docs/LISTA_PRIORIDADES.md`,
`docs/ROTEIRO_CONSTRUCAO.md`, `docs/README_TESTE02.md` e os
relatórios em `testes/`) ainda citam os caminhos antigos — são
registros da época, não foram reescritos; a nota no topo de cada
um explica o mapa. Os arquivos vivos (programa, scripts de
teste, `INSTALACAO.md`, `ROTEIRO_E7.md`) já usam os caminhos
novos.

---

*Contato Visual v1.2 (R-C9) — 2026-12-05. Próxima versão: v1.3
(R-C10): câmera virtual própria (depois do E7); gravação 1920
como padrão (só depois do E7); harness registra as duas taxas
de detecção; `medir_e7.py` aceita `--previa-largura` /
`--previa-intervalo-ms`. Único item pendente: **E7, o teste ao
vivo no PC do Tony**.*
