# MANIFESTO DE UPLOAD — mktbrasilg1-ctrl-Olhos_Contatos_IAs (árvore organizada)

**Repositório:** https://github.com/mktbrasilg1-ctrl/mktbrasilg1-ctrl-Olhos_Contatos_IAs
(branch `main`)
**Data da organização:** 2026-12-05
**Versão do programa:** Contato Visual v1.2 (R-C9)

Este é o upload da **árvore organizada**. O upload anterior
(2026-12-05 ~14:15, 124 arquivos, 11,74 MB) subiu os arquivos
nas pastas antigas (`programa/`, `indicadores/`, etc.) — o Silvio
achou uma bagunça e mandou organizar primeiro e subir de novo.
Esta árvore é a organizada. Ver o `README.md` da raiz.

## Total

| | Arquivos | Tamanho |
|---|---|---|
| **Total a subir** | **180** | **18.866.186 B (~18,0 MB)** |
| programa/ | 13 | 242.629 B |
| docs/ | 10 | 132.965 B |
| inspecao-aicontact/ | 30 | 4.670.296 B |
| inspecao-nvidia-broadcast/ | 20 | 1.966.796 B |
| testes/ | 93 | 11.744.493 B |
| teste-ao-vivo/ | 4 | 27.505 B |
| camera-virtual/ | 8 | 58.098 B |
| raiz (README.md + este manifesto) | 2 | 23.404 B |

**Tudo UTF-8, nenhum binário.** Verificado por leitura de todos
os arquivos (nenhum byte NUL, nenhum arquivo fora do UTF-8).

## Os 3 arquivos grandes (sozinhos)

| Arquivo | Tamanho | Observação |
|---|---|---|
| `testes/experimentos-v12/litert_lb.json` | 4.754.320 B (~4,5 MB) | Dump do experimento full-range v1.2. Já subiu arquivo de 4,53 MB antes; este é 0,2 MB maior — se o snapshot falhar com 413, é o primeiro candidato a ficar de fora (é só um dump; as conclusões estão em `testes/RELATORIO_TESTE12.md`). |
| `testes/experimentos-v12/litert_full.json` | 4.749.388 B (~4,5 MB) | Idem ao anterior. |
| `inspecao-aicontact/evidencias/rodadaA2/Assembly-CSharp.il` | 4.439.061 B (~4,2 MB) | O código do AICONTACT em IL (90.506 linhas). Abaixo dos 4,53 MB que já subiram bem. |

## Plano de upload (8 snapshots)

O `push_files` aceita no máximo 16 MiB e 2000 arquivos por
snapshot, só texto UTF-8. Um snapshot único de 11,74 MB já
falhou com HTTP 413 — por isso, dividir assim (cada um ≤ ~4,8 MB):

| # | Conteúdo | Tamanho |
|---|---|---|
| 1 | Raiz (`README.md` + este manifesto) + `programa/` + `docs/` + `camera-virtual/` + `teste-ao-vivo/` | ~0,48 MB |
| 2 | `inspecao-nvidia-broadcast/` | ~1,9 MB |
| 3 | `inspecao-aicontact/` **sem** o `.il` | ~0,23 MB |
| 4 | `inspecao-aicontact/evidencias/rodadaA2/Assembly-CSharp.il` (sozinho) | ~4,2 MB |
| 5 | `testes/` sem `experimentos-v12/` e sem `versoes-anteriores/` | ~1,3 MB |
| 6 | `testes/versoes-anteriores/` | ~0,87 MB |
| 7 | `testes/experimentos-v12/litert_lb.json` (sozinho) | ~4,5 MB |
| 8 | `testes/experimentos-v12/litert_full.json` + `task_dump.json` | ~4,5 MB |

## O que ficou de fora (e por quê)

| Item | Motivo |
|---|---|
| `programa/modelos/` (`face_landmarker.task`, `warp.onnx`) | Pesos — regra A9: nada de pesos no GitHub. Baixar pelos links da `programa/INSTALACAO.md` §5. |
| `quadros*/` (~800 MB de PNGs antes/depois) | Volume. Os números estão nos JSONs e relatórios em `testes/`. |
| Vídeos de teste (7 vídeos Pexels, 7,8 MB) | Não precisam estar no repo; o teste de verdade é com a webcam (E7). |
| `inspecao-aicontact/evidencias/rodadaA2/Mediapipe.Runtime.il` (20.040.039 B, ~20 MB) | Sozinho, maior que o limite de transporte (~4,5 MB já subiu bem; acima de ~10 MB não se tenta). As conclusões estão nos relatórios A2. Fica no servidor (`~/workspace/icontact/rodadaA2/`). |
| `.venv/`, `__pycache__/`, `*.log`, `config.json`, `*.deb` | Ambiente instalado e arquivos do PC de quem usa. |
| `.venv-v12-exp/` (314 MB), `.scratch-v12/debs/` | Ambiente e pacotes do experimento full-range da v1.2. Os dumps JSON do experimento vão em `testes/experimentos-v12/`. |
| Qualquer `.exe` | Nunca. |
| Instalador do Broadcast (198 MB) e zip do AICONTACT (117 MB / 270 MB extraído) | Só os relatórios da inspeção entram. |
| Rodadas 1–32 do Broadcast | Ficam no repositório original (`tonnyrox/Nvidia_Broadcast_XingLing`). Aqui só as rodadas 33–40. |
| `teste-01` (v0.4, base Broadcast, congelado) | Fica no servidor (`~/workspace/prototipo-teste/teste-01/`). |
| `coletar.py` / `treinar.py` + `requirements-treino.txt` | Ficam no repositório original. |
| `print_v11.png` / `print_v11_unica.png` | PNGs (binário). O conteúdo está descrito nos relatórios. |

## O que mudou em relação ao upload anterior (pasta antiga → nova)

| Antes | Agora |
|---|---|
| `programa/` | `programa/` (igual) |
| `indicadores/` (documentos) | `docs/` |
| `indicadores/` (relatórios e JSONs) | `testes/` |
| `testar_*.py` (raiz de teste-02) | `testes/testar_*.py` |
| `teste_ao_vivo/` | `teste-ao-vivo/` |
| `camera-virtual/` | `camera-virtual/` (igual) |
| — (não tinha) | `inspecao-aicontact/` (novo — A1–A5 + evidências) |
| — (não tinha) | `inspecao-nvidia-broadcast/` (novo — rodadas 33–40 + mestres) |
| — (não tinha) | `README.md` na raiz + READMEs em cada pasta |
| `resultados_*.json` em `indicadores/` | `testes/resultados_*.json` |
| `litert_*.json` soltos | `testes/experimentos-v12/` |

## Caminhos corrigidos na reorganização

- Scripts de teste (`testes/testar_*.py`): `AQUI / "programa"` →
  `RAIZ / "programa"` (`RAIZ = <pasta testes>/..`); resultados
  agora na própria pasta `testes/`. Todos compilam (`py_compile`
  OK, 17/17).
- `teste-ao-vivo/medir_e7.py`: `TESTE02` → `RAIZ`.
- `teste-ao-vivo/rodar_e7.bat`: reescrito (`.venv` em
  `programa/`, pasta `teste-ao-vivo/`).
- `programa/instalar.bat`: "PROJETO.md, passo 1" → `INSTALACAO.md` §1.
- `programa/COMO_LIGAR_JANELA.md`: título + caminho do JSON.
- `programa/contato_visual.py` e `janela_controle.py`: 8
  referências em comentários (`../indicadores/RELATORIO_*.md` →
  `../testes/…`; `../indicadores/LAYOUT_AICONTACT.md` →
  `../docs/…`; `../indicadores/PESQUISA_CAMERA_VIRTUAL.md` →
  `../camera-virtual/…`). Só comentários — o comportamento não
  mudou.
- `programa/INSTALACAO.md`: URL do repositório → novo repo (+
  original); modelos **não estão neste repo** (a versão antiga
  dizia que já estavam — errado para este repo); §6 reescrita
  para a árvore nova; `teste_ao_vivo` → `teste-ao-vivo`;
  `licencas\` → `programa\licencas\`; §8(a)/(b)/(c), §9 e rodapé.
- `teste-ao-vivo/ROTEIRO_E7.md`: copiar o repositório (não a
  pasta `teste-02`); `../docs/EQUIVALENCIA_AMBIENTE.md`;
  `teste-ao-vivo/`; `testes/resultados_janela_v12_*.json`.
- `camera-virtual/ContatoVisualVirtualCamera.iss`: URL → novo repo.
- `camera-virtual/README.md` e `PESQUISA_CAMERA_VIRTUAL.md`:
  projeto → novo repo; `teste_ao_vivo` → `teste-ao-vivo`.
- `docs/ROTEIRO_CONSTRUCAO.md` e `docs/README_TESTE02.md`:
  nota no topo explicando o mapa antigo → novo (conteúdo
  histórico não reescrito).
- `testes/versoes-anteriores/*.py`: **congelados, sem correção**
  (os caminhos internos apontam para a pasta antiga — ver o
  README de lá).

## Verificação final (2026-12-05)

- `py_compile` OK: `programa/contato_visual.py`,
  `programa/janela_controle.py`, `programa/verificar.py` e os
  17 `testes/testar_*.py`.
- `--help` (`.venv` pinado, mediapipe 0.10.32) mostra
  **"Contato Visual 1.2"**; `VERSAO = "1.2"`.
- `__pycache__`, `*.log` e `config.json` gerados pela verificação
  foram removidos da staging — a árvore está limpa.
- md5 conferido: `docs/LISTA_PRIORIDADES.md` (`f06073b3…`),
  `docs/CHECKLIST_NOSSO.md` (`524fc34d…`), relatórios A1–A5 —
  idênticos às fontes.
- Nenhum caminho errado restante nos arquivos vivos
  (`INSTALACAO.md`, `ROTEIRO_E7.md`, `.bat`, scripts de teste,
  `camera-virtual/`). Os documentos históricos ainda citam os
  caminhos antigos — é o registro da época, com a nota de mapa
  no topo.

## O REPOSITÓRIO ANTIGO FOI APAGADO — ESTE É NOVO E VAZIO

O upload anterior (2026-12-05 ~14:15) colocou os arquivos nas
pastas antigas (`programa/`, `indicadores/`, etc.) no repositório
`mktbrasilg1-ctrl/Olhos_Contatos_IA`. O Silvio apagou esse
repositório (confirmado 2026-12-05 ~14:42: a API devolve 404) e
criou este repositório novo, vazio, com o nome
`mktbrasilg1-ctrl-Olhos_Contatos_IAs` (confirmado: a API devolve
409 "Git Repository is empty"). Portanto esta árvore organizada
sobe limpa, sem duplicata — não há arquivos antigos neste
repositório para apagar. O `push_files` não apaga arquivos, mas
aqui não há nada para apagar.
