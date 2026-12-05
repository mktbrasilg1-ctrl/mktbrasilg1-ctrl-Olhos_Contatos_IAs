> **NOTA — REORGANIZAÇÃO (2026-12-05):** este documento é o registro
> histórico do trabalho feito na pasta de trabalho `teste-02`
> (2026-12-05). Os caminhos citados abaixo (`teste-02/`,
> `indicadores/`, `teste_ao_vivo/`) são os da época. Na árvore
> organizada deste repositório eles correspondem a:
> `teste-02/` → raiz do repositório; `indicadores/` → `docs/`
> (documentos) e `testes/` (relatórios e JSONs);
> `teste_ao_vivo/` → `teste-ao-vivo/`. O conteúdo NÃO foi
> reescrito — só o mapa mudou. Ver o `README.md` da raiz.
>
# ROTEIRO DE CONSTRUÇÃO — teste-02 (nosso programa, base AICONTACT)

O fluxo é o mesmo das rodadas de inspeção, só que para construir:
cada versão passa por **criar → testar → verificar a qualidade**
(igual ou melhor que a dele e que a nossa versão anterior), e tudo
fica registrado aqui, por rodada. Nada avança sem medir.

## Fluxograma (como tudo anda)

```
Inspeção do dele (rodadas A1, A2, A3, A4, A5...)
  → telas, entrada, botões, layout, parâmetros, configurações
  → ÍNDICE (~/workspace/icontact/INDICE_ITENS_AICONTACT.md)
  → LISTA DE PRIORIDADES (o que falta no nosso, com a referência A)
  → Construção do nosso (rodadas R-C1, R-C2, R-C3...: criar → testar
    nos 7 vídeos → verificar a qualidade, igual ou melhor; o que
    piorar, reverte)
  → próxima versão (v0.5 → v0.6 → v0.7 → v0.8 → ...)
  → E7: teste ao vivo no PC do Tony (fecha a versão)
```

Na dúvida sobre o programa: ir no dele, consultar o que ele fez e
aplicar no nosso. Telas, botões e layout muito similares ao dele —
só a parte de pagamento fica fora (trial, assinatura PayPal, IAP,
Termos/assinatura). O nosso é para nós: aberto, livre, sem pagamento.

## O que cada rodada de construção tem que ter

1. **Criar** — implementar os itens da lista de prioridades, pegando
   os parâmetros dele (inspeção A1/A2).
2. **Testar** — rodar nos 7 vídeos, antes e depois, com os mesmos
   números da v0.5.
3. **Verificar a qualidade** — comparar: corrigindo % (warp e
   overlay), diferença no olho (luminância), tempo por quadro
   (meta < 33 ms), sliders e temporização funcionando. O que
   piorar, reverte. O que ficar igual ou melhor, fica.

## Rodadas

| Rodada | Versão | Estado | O que foi feito |
|---|---|---|---|
| R-C1 | v0.5 | CONCLUÍDA (2026-12-05) | Overlay AR + sliders de brilho + temporização 4,0/1,2 s + plano B. Relatório: `RELATORIO_TESTE02.md` + `resultados_teste02.json`. Overlay corrigindo: v02 81%, v04 83%, v05 71,6%, v06 70,3%; todos os modos 9–19 ms/quadro. |
| R-C2 | v0.6 | CONCLUÍDA (2026-12-05) | Os 7 itens [N] da lista de prioridades: temporização real 5–10/3–5 s aleatória (contato 66,6–86,3%), pupila respirando 0,55–1,2×, ângulo ±20° (volta ±18°), deslocamento da íris (ângulo × 0,25), máscara de 9 pontos, `brilho_auto` como aviso, seleção de resolução (2/3/4 MP). Warp corrigindo idêntico à v0.5 nos 7 vídeos; todos os modos 7,3–13,6 ms/quadro. Revertido: trava dura de rolagem (cortava 10,8 pp no v04). Custo: overlay em luz fraca não clareia mais sozinho (v06 +1,18 → −0,07). Relatório: `RELATORIO_TESTE06.md` + `resultados_teste06.json` + `quadros_v06/`. |
| R-C3 | v0.6 UI | CONCLUÍDA (2026-12-05) | Layout dele mapeado (`LAYOUT_AICONTACT.md`: janela única, vídeo à esquerda, painel Settings à direita, 4 cores de olho, 3 sliders de brilho, tela dividida, aviso de pouca luz, filtro de resolução) + `janela_controle.py` criada (tkinter, só stdlib): contato, brilho por camada, temporização, calibração, proteções, prévia/saída, estado (ms/quadro). 8/8 testes passando, py_compile OK. **LIGAÇÃO APLICADA em 2026-12-05** (depois da medição da v0.6): os 4 passos de `programa/COMO_LIGAR_JANELA.md` estão no `main()` do `contato_visual.py`; `py_compile` OK, `--help` sai 0; o pipeline de correção não foi tocado, então os números da v0.6 continuam valendo. **Medição fim a fim FEITA em 2026-12-05** (`testar_janela.py`, X virtual, câmera = vídeo v04, 277 quadros): SEM janela média 12,48 ms (p90 32,27); COM janela média 13,09 ms (p90 34,36) — custo da janela +0,61 ms/quadro. O p90 passa 1,4 ms da meta, mas sem janela já é 32,27 ms: é dominado pelos quadros de detecção, não pela janela. Registrado como observação, não bloqueio. Conhecido: com a janela aberta, a tecla G é sobrescrita a cada quadro pelo estado da janela. |
| R-C4 | v0.7 | CONCLUÍDA (2026-12-05) | O que veio da Rodada A3 (A63): (1) gravação da sessão — tecla R (a mesma dele; apagar calibração passou para X), vídeo com o efeito + áudio silencioso, pasta Vídeos, nome data-hora + 5 aleatórios, mux final, intermediários apagados (C-A10); custo de enfileirar 0,08–0,22 ms (thread + fila, 120/120 escritos, 0 descartes), final verificado com ffprobe (h264 + aac, 4,0 s); (2) fade de 0,5 s no overlay (alfa linear, passo 0,2/0,1 s; olho fecha some na hora, alinhamento some devagar; entrada gradual medida 0,4 s). O painel de debug `ModalButton` NÃO entra (resto de exemplo). A64 RESOLVIDO pela A4 durante a versão: o áudio dele é silêncio — o nosso já estava igual. Nada piorou: corrigindo idêntico à v0.6 nos 7 vídeos; todos os modos 7,3–14,4 ms/quadro. Relatório: `RELATORIO_TESTE07.md` + `resultados_teste07.json` + `quadros_v07/` + `resultados_janela.json`. Regra do Silvio (2026-12-05): seguir sempre tudo igual ao dele — mesmos parâmetros, mesma coisa; na dúvida, pesquisar no dele e aplicar igual. `brilho_auto_ajusta` descartado (fica o aviso, como o dele). PARIDADE (2026-12-05): tudo que o dele tiver, o nosso tem que ter também — todas as telas, tudo — só que sem a parte de pagamento (trial, assinatura PayPal, IAP, Termos/assinatura ficam fora). A Rodada A5 está levantando o que falta para entrar na lista da próxima versão. |
| R-C5 | v0.8 | CONCLUÍDA (2026-12-05) | Os 6 itens [N] da Rodada A4 (A67): cor da íris / lentes 1–4 (tint preservando luminância; unitário marrom R/B 1,81, verde 1,67, azul 2,27), tela dividida (prévia real\|efeito, 1,34 ms/quadro, 18 quadros lado a lado), modo arquivo de vídeo (`--video`, loop, troca sem reiniciar), mensagem de centro (limite calibrado 60 px — o `distanceBuffer = 15` dele não é 15 px a 640), botões de câmera na janela (0–3), expandir ao olhar para baixo (máscara +15%; íris no terço de baixo 0% nos 7 vídeos — provado por landmarks sintéticos). NÃO FEITO (como mandado): debug `ModalButton`, IAP, PayPal/conta/trial. Observação da R-C3 medida de novo: piso do `pular` em 1; p90 com janela 29,73–33,06 ms (era 34,36). Bug achado no caminho: na v0.7, `pular = 0` fazia o detector parar após o aquecimento (landmarks congelavam) — corrigido (`pular == 0` agora é "detectar em todo quadro" de verdade). Nada piorou: corrigindo idêntico à v0.7 nos 7 vídeos; todos os modos 7,3–13,8 ms/quadro. Relatório: `RELATORIO_TESTE08.md` + `resultados_teste08.json` + `resultados_v08_testes.json` (33/33) + `quadros_v08/` + `resultados_janela.json` (re-medido). |
| R-C6 | v0.9 | CONCLUÍDA (2026-12-05) | Os 5 itens [N] da Rodada A5: tela de splash (A72, 2,5 s), contorno do rosto (A75, ligado por padrão, 36 pontos, 0,034 ms), countdown 5:00 (A73 — **com o corte, igual ao dele**: visor MM:SS + botão desabilitado + no zero o contato forçado desliga; decisão do Silvio 2026-12-05 ~04:11; corte medido aos 5,03 s no teste de 5 s), indicador de baixa resolução (A74, Low → True nos 5 s, some depois), botão de estado do contato Semi/No/Full (A72/A40, ciclo Semi → Full → No, tecla E). Candidato: detecção em quadro reduzido — tentada e NÃO ADOTADA (precisão mantida 72,0% → 71,2%, erro 1,75 px; tempo só 0,89–0,91×, precisa < 0,8×; o resize come o ganho). Nada piorou: corrigindo idêntico à v0.8 nos 7 vídeos; todos os modos 7,3–13,4 ms/quadro; p90 fim a fim com janela 32,13–35,63 ms em 2 corridas (v0.8: 29,73–33,06) — no limite, varia entre corridas. Paridade A72: 26 de 33. **Adendo do Silvio (~04:38): seção "ONDE O DELE AINDA É MELHOR QUE O NOSSO" (§5 do relatório)** — p90 no limite vs 30 fps dele, overlay mais sutil que o warp, detecção 0% em perfil, overlay fraco em luz fraca; cada ponto com o número dele, o nosso medido e o que falta (itens [N] da v1.0). Testes 48/49 (o 1 que "falha" é o critério de tempo do experimento — o veredicto "não adotar"). Relatório: `RELATORIO_TESTE09.md` + `resultados_teste09.json` + `resultados_v09_testes.json` + `quadros_v09/` + `resultados_janela.json` (re-medido, 2 corridas). NÃO FEITO: debug `ModalButton`, IAP, PayPal/conta/trial. |
| R-C7 | v1.0 | CONCLUÍDA (2026-12-05) | Os 24 itens [N]: 13 da §5 do `RELATORIO_TESTE09.md` + 11 da auditoria de parâmetros (`PARAMETROS_VERIFICADOS.md`). Adotados: brilhos padrão 0,5/1,0/0,5 e lente marrom (A68); straightFace 10° (A41); delineador + sombra (A12); luz igual à dele (A38 — fórmula simples, 1×/s, aviso some após 5 s); rótulo "Alta — 3,7 MP" (A46); gravação 1920×990 como opção (A61, `gravacao_1920`, padrão False); atalhos X/A/S/Esc (A44/A52, apagar calibração X → K); claro automático em luz fraca (além dele — registrado como diferença de decisão) + reforço contorno/pupila. Medidos e NÃO adotados: métrica do olho aberto dele (E-V10-1 — falso fechado 9–12%), centragem em 3 (E-V10-7 — sem diferença, fica o cru do ao vivo dele), íris ×0,35 (E-V10-8 — fica o 0,25 dele), pular=2 (p90 não cai: 30,76 vs 30,07 ms com janela; custa até 2,5 pp), detecção em dois passos (E-V10-5), overlay em perfil (E-V10-9 — check visual: glint flutuando no olho de perfil), separar os modelos (A32 — o bundle já tem o detector dele). Métrica de naturalidade v1 definida (desloc_rel + borda; teto 0,35 confirmado após corrigir o `desloc_ultimo` velho). Medidos: resize barato (LINEAR 0,125 ms, E-V10-2), claro no máximo (E-V10-10 — sem mudança de código), ms a 720p (13,7–21,9 ms, OK) e 1080p (v06 35,9 ms — estoura em luz fraca, E-V10-4), câmera virtual própria pesquisada (UnityCapture, MIT — `PESQUISA_CAMERA_VIRTUAL.md`). Nada piorou: corrigindo idêntico à v0.9 nos 7 vídeos e modos; overlay mais forte (diff v02 1,50→1,99; v04 1,16→2,15; v06 2,55→3,26); todos os modos 7,8–14,7 ms/quadro; p90 fim a fim com janela 30,07 ms (sem janela 31,40 ms) — dentro da meta (v0.9: 32,13–35,63 ms). Testes unitários 35/35 (`resultados_v10_testes.json`). Relatório: `RELATORIO_TESTE10.md` + `resultados_teste10.json` + `resultados_teste10_pular2.json` + `resultados_v10_*.json` + `quadros_v10/` + `resultados_janela_v10.json` + `resultados_janela_v10_pular2.json`. NÃO FEITO: debug `ModalButton`, IAP, PayPal/conta/trial. |
| R-C8 | v1.1 | CONCLUÍDA (2026-12-05) | Os 5 itens [N] da v1.0 + o adendo da janela única (Silvio, ~06:12). (1) Câmera virtual própria: pacote pronto em `camera-virtual/` (patch CLSID+nome, build.bat, instalar/desinstalar.bat, Inno Setup, validar_camera.py; licença MIT confirmada nos cabeçalhos; correção: os objetos `UnityCapture_*` SÃO o protocolo — o patch só muda CLSID+nome); v1.1 mantém OBS + pyvirtualcam, a câmera própria vem depois do E7. (2) Naturalidade v2: **olhar ×1,5 adotado, teto 0,35** (E-V11-1, 6 variantes; diff +3–6%, corrigindo igual, visual natural; fator 2,0 e teto 0,50/0,70 rejeitados — olho âmbar assimétrico em close-up). (3) Detector de perfil: investigado, **nada adotado** (E-V11-2 — o gargalo é o landmarker, não o detector; BlazeFace curto acha a caixa em 89,5–100% mas o landmarker devolve 0–22%; Haar 308–531 ms/quadro; full-range bloqueado no mediapipe 0.10.32 — v1.2+). (4) Gravação 1920: **`gravacao_1920` fica False** (E-V11-3 — loop p90 37,14→72,79 ms; fim a fim com janela 52,88→77,62 ms). (5) E7: preparação pronta (`teste_ao_vivo/`: roteiro, medir_e7.py — fase 2 atualizada para a janela única — rodar_e7.bat; teste seco 5 s: 122 quadros, p90 43,91 ms). (6) **Janela única**: uma janela só, vídeo à esquerda, painel Settings à direita, na ordem dele (Fonte → Cor → Brilho → Resolução → Tela dividida → Contorno → Contato com a contagem 5:00 → resto); prévia via PhotoImage (Pillow; PPM sem ele), teclas pela janela, pulo adaptativo; print `print_v11_unica.png`; custo médio +0,75–1,04 ms/quadro, **p90 fim a fim 39,97–47,93 ms nesta VM (duas janelas: 30,20 ms)** — investigado (PPM pior que Pillow; mesmo sem prévia +5 ms na cauda; contenção Tk+Xvfb em 1,5 CPU) — o E7 decide no PC do Tony; modo antigo atrás de `--duas-janelas`. Nada piorou: corrigindo idêntico à v1.0 nos 7 vídeos e modos; overlay mais forte (diff v02 2,09; v04 2,22; v06 3,43); todos os modos 8,0–14,5 ms/quadro; testes 35/35 (v1.0) e 33/33 (v1.1). Relatório: `RELATORIO_TESTE11.md` + `resultados_teste11.json` + `resultados_v11_*.json` + `resultados_janela_unica*.json` + `quadros_v11/` + `print_v11_unica.png`. NÃO FEITO: debug `ModalButton`, IAP, PayPal/conta/trial. |
| R-C9 | v1.2 | CONCLUÍDA (2026-12-05) | Os 5 itens [N] da v1.1 + o adendo da documentação (Silvio, ~06:37). (1) Detector de perfil full-range (E-V12-1): **REJEITADO** — piora no perfil (caixas v07 0% vs 81% do curto; landmarks no recorte v03 8–13,5% vs 25–38,5% do curto); os dois caminhos funcionam (mediapipe 1.3.0 aceita o full-range; TFLite direto via ai_edge_litert 2.4.1, IoU 0,88) — o problema é o modelo; aceitar o limite (igual ao AICONTACT). Correções metodológicas: a "detecção %" do harness é cobertura com reuso (taxa direta: v03 8,0%, v07 28,5%); o braço VIDEO subconta landmarks no recorte (o IMAGE é a medida direta). (2) p90 da janela única — contingência (E-V12-2): **`previa_largura` + `previa_intervalo_ms`** no config e nas flags `--previa-largura`/`--previa-intervalo-ms`; medido (v04, 300 quadros): base 640/33 p90 46,76 ms; 480/33 38,24; 640/66 39,86; 480/66 37,57; 320/66 36,84 ms — economia de ~7–10 ms, nenhuma variante chega a 33 ms nesta VM; padrão continua 640/33. (3) E7 documentado: ROTEIRO_E7.md 47 → 173 linhas (§2.1 gravação 1920, §3 contingência do p90, §4 câmera própria pós-E7); limite: medir_e7.py não repassa flags de prévia — contingência no E7 pelo config.json. (4) INSTALACAO.md: documento completo em `programa/INSTALACAO.md` + cópia idêntica no repositório; face_landmarker.task byte-idêntico ao download oficial (md5 conferido); warp.onnx do Icontact (MIT); modelos já estão no repositório desde o commit original — o upload não acrescenta peso nenhum; verificar.py resgatado e testado com a v1.2. Nada piorou: corrigindo idêntico à v1.1 nos 7 vídeos e modos; todos os modos 7,8–14,0 ms/quadro; testes 35/35 (v1.0), 33/33 (v1.1) e 26/26 (v1.2). Relatório: `RELATORIO_TESTE12.md` + `resultados_teste12.json` + `resultados_v12_*.json` + `resultados_janela_v12_*.json` + `quadros_v12/`. NÃO FEITO: debug `ModalButton`, IAP, PayPal/conta/trial. |
| R-C10 | v1.3 | A FAZER | E7 (teste ao vivo no PC do Tony — único item que fecha v0.4 até v1.2); câmera virtual própria no PC do Tony (depois do E7); gravação 1920 por padrão (só depois do E7); harness: registrar as duas taxas de detecção (cobertura com reuso + taxa direta); medir_e7.py: flags --previa-largura/--previa-intervalo-ms. NÃO FAZER: debug `ModalButton`, IAP, PayPal/conta/trial. |

## O que falta para fechar

- **E7 — teste ao vivo no PC do Tony** (único item que falta para
  fechar v0.4, v0.5, v0.6, v0.7, v0.8, v0.9, v1.0 e v1.1). Não
  executável aqui (regra A16) — é o teste real, com webcam de verdade
  e câmera virtual do OBS. Preparação pronta em `teste_ao_vivo/`; a
  fase 2 do medir_e7.py já mede a janela única. A pergunta 1 do
  roteiro E7 (p90 com a janela única no Xeon) decide o §6 do
  relatório v1.1.
- A qualidade que vale: a pessoa do outro lado ver a gente olhando
  para a câmera. Tecnologia é de cada um; o resultado é o mesmo.
- O nosso NÃO tem pagamento (Silvio, 2026-12-05): mesma interface
  (o layout dele como base) e mesma função, sem camada de
  pagamento — nasceu sem ela; o mapeado do pagamento diz o que
  NÃO construir.

## Arquivos desta pasta

- `RELATORIO_TESTE02.md` + `resultados_teste02.json` — v0.5 medida
- `RELATORIO_TESTE06.md` + `resultados_teste06.json` + `quadros_v06/` — v0.6 medida
- `RELATORIO_TESTE07.md` + `resultados_teste07.json` + `quadros_v07/` + `resultados_janela.json` — v0.7 medida + R-C3
- `RELATORIO_TESTE08.md` + `resultados_teste08.json` + `resultados_v08_testes.json` + `quadros_v08/` — v0.8 medida (R-C5) + janela re-medida
- `RELATORIO_TESTE09.md` + `resultados_teste09.json` + `resultados_v09_testes.json` + `quadros_v09/` + `resultados_janela.json` — v0.9 medida (R-C6) + janela re-medida (2 corridas) + seção "ONDE O DELE AINDA É MELHOR QUE O NOSSO" (§5)
- `LAYOUT_AICONTACT.md` — layout dele mapeado
- `INSPECAO_AICONTACT_RODADA_A1.md` / `..._A2.md` / `..._A3.md` / `..._A4.md` / `..._A5.md` — a base de onde saem os parâmetros
- `PARAMETROS_VERIFICADOS.md` — auditoria de parâmetros (72 parâmetros: 46 IGUAL, 12 DIFERENTE, 2 FALTA, 1 DESCONHECIDO +2 DIF/+2 DESC secundários, 11 NÃO APLICÁVEL)
- `CERTIFICACAO_INSTALACAO.md` — certificação da instalação (32 itens: 26 OK, 5 DIVERGENTE, 0 FALTA, 1 NÃO VERIFICÁVEL)
- `EQUIVALENCIA_AMBIENTE.md` + `resultados_teste09_venv-pinado.json` + `quadros_v09_pinned/` — v0.9 re-medida com o `.venv` pinado (mediapipe 0.10.32), equivalência com o harness (mediapipe 1.3.0)
- `RELATORIO_TESTE10.md` + `resultados_teste10.json` + `resultados_teste10_pular2.json` + `resultados_v10_*.json` + `resultados_v10_testes.json` + `quadros_v10/` + `resultados_janela_v10.json` + `resultados_janela_v10_pular2.json` — v1.0 medida (R-C7): 24 itens (13 da §5 do v0.9 + 11 da auditoria) + experimentos E-V10-1 a E-V10-10 + janela re-medida (pular=1 e pular=2)
- `PESQUISA_CAMERA_VIRTUAL.md` — pesquisa de câmera virtual própria no Windows (UnityCapture, MIT — implementação na v1.1)
- `RELATORIO_TESTE11.md` + `resultados_teste11.json` + `resultados_v11_*.json` + `resultados_v11_testes.json` + `quadros_v11/` + `resultados_janela_unica*.json` + `resultados_janela_v11_duas.json` — v1.1 medida (R-C8): câmera virtual própria (pacote pronto), naturalidade v2 (olhar ×1,5), detector de perfil (nada adotado), gravação 1920 (fica False), E7 preparado, janela única igual à dele (print `../print_v11_unica.png`)
- `RELATORIO_TESTE12.md` + `resultados_teste12.json` + `resultados_v12_testes.json` + `resultados_v12_perfil.json` + `resultados_v12_perfil_fullrange.json` + `resultados_janela_v12_*.json` + `quadros_v12/` — v1.2 medida (R-C9): detector de perfil full-range REJEITADO (piora no perfil; aceitar o limite), contingência do p90 da janela única (`previa_largura`/`previa_intervalo_ms`, 5 variantes medidas), E7 documentado (roteiro 47 → 173 linhas), INSTALACAO.md (replicação)
