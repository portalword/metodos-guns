---
name: metodos-guns
description: 'Métodos Guns — Pipeline automatizado completo para pesquisar, medir (CAD-Trace), modelar em 3D com peças separadas (prontas para Roblox Studio / Motor6D), texturizar em PBR, sintetizar efeitos sonoros (SFX) em WAV e gerar prévia HTML 3D WebGL2 interativa de qualquer arma de fogo (pistola, revólver, fuzil, escopeta, submetralhadora). Use quando o usuário pedir para criar/modelar uma arma em 3D (ex.: "gera uma Taurus 368", "faz uma AK-47", "modela uma Glock/Desert Eagle/M4A1 em 3D para Roblox").'
---
# Métodos Guns — Pipeline Automatizado de Armas 3D

Transforma o nome de qualquer arma (ex.: *"Taurus 368"*, *"Glock 17 Gen 5"*, *"AK-47"*, *"M4A1"*) em um pacote 3D completo, fiel às medidas reais, em peças separadas prontas para Roblox Studio (`Motor6D` + `SurfaceAppearance`), com efeitos sonoros (SFX) limpos em `.wav` e prévia HTML 3D WebGL2 interativa.

## 0. Como esta skill conversa com a `metodo-projeto` e a `design-sistema`

| Assunto | Dono | As outras só… |
|---|---|---|
| Plano (trava de código), `ROADMAP.md`, `PLANOS-FUTUROS.md`, ritmo, aprovação, `/goal-checklist`, git | **metodo-projeto** | seguem |
| Visual da interface da prévia HTML (`design/REGRAS.md`, cores, fontes, cantos, botões, acessibilidade) | **design-sistema** | seguem |
| Pesquisa técnica, 4 ângulos, medição CAD-Trace, modelagem 3D em peças separadas, PBR, SFX `.wav`, trava visual 3D | **metodos-guns** | registram como passos no ROADMAP |

- **Dentro de um projeto de jogo (com `metodo-projeto` ativa):**
  - A **trava de código** da `metodo-projeto` vale normalmente: primeiro fecha o Contrato e o `ROADMAP.md` (antes de modelar).
  - Cada arma do jogo entra no `ROADMAP.md` como um bloco padronizado de subpassos:
    - `X.1` Pesquisa técnica + 4 ângulos + medição CAD-Trace
    - `X.2` Modelagem 3D em peças separadas (pivôs `Motor6D`, normais externas, AO)
    - `X.3` Texturas PBR 1024×1024 + exportação `.glb` (completa + peças) + guia `Motor6D`
    - `X.4` Efeitos sonoros (SFX) limpos em `.wav`
    - `X.5` Prévia HTML 3D + Trava de Qualidade Visual (§8)
  - Ideias de skins, miras extras ou outras armas para depois vão para `PLANOS-FUTUROS.md`.
- **Ordem de prioridade quando duas regras falarem da mesma coisa:**
  1. pedido do usuário nesta conversa → 2. `ROADMAP.md` e `design/REGRAS.md` do projeto → 3. `metodo-projeto` e `design-sistema` → 4. `metodos-guns` → 5. padrão da IA.
- **Uso direto (fora de um jogo maior):** quando o usuário pedir direto *"usa Métodos Guns e gera uma Taurus 368"* (ou usar `/arma <nome>`), execute as 8 etapas em sequência com foco total na arma e entregue após a Trava Visual (§8).

## Comandos no chat

Quando o usuário digitar um destes comandos (em português ou inglês), execute a ação correspondente:

```
/arma <nome>       — inicia o pipeline completo da arma (/gun <name>)
/ficha <nome>      — pesquisa medidas reais em mm, calibre e lista de peças (/specs)
/angulos           — gera/organiza as 4 vistas de referência (/angles)
/medir             — roda o CAD-Trace em Python e mostra a tabela Y/Z em mm (/measure)
/pecas             — lista todas as peças 3D, triângulos e pivôs Motor6D (/parts)
/sfx               — gera ou reajusta os efeitos sonoros limpos em .wav (/audio)
/previa            — gera/abre a prévia HTML 3D WebGL2 interativa (/preview)
/revisar-arma      — roda a Trava Visual no navegador e manda print (/review-gun)
/exportar-roblox   — exporta GLB completo, peças individuais, PBR e guia Motor6D (/export-roblox)
/pacote-zip        — empacota tudo num .zip pronto para baixar ou subir no OneDrive (/zip)
```

## 1. Pesquisa Técnica & Ficha Mecânica

Antes de criar qualquer geometria, pesquise (via `google_search`) e registre a ficha técnica real da arma:
- **Dimensões reais em mm:** comprimento total, comprimento do cano, altura total, largura do ferrolho/tambor, largura e profundidade do punho, ângulo da empunhadura.
- **Calibre e capacidade:** ex. `9×19mm (17+1)`, `.38 SPL (6 tiros)`, `5.56×45mm (30+1)`.
- **Acabamento real:** polímero fosco, aço oxidado/nDLC, inox escovado, madeira/coronha, miras (3 pontos, U-notch, fibra óptica, ferro/alça).
- **Classe mecânica e peças móveis obrigatórias:**
  - **Pistola (striker / cão):** `Frame`, `FrameGripPanels`, `Slide`, `Backplate`, `Extractor`, `RearSight`, `FrontSight`, `Barrel` (inclinação Browning), `RecoilSpring`, `InternalMechanism`, `Trigger`, `TriggerSafety` (ou `Hammer`), `SlideStop`, `MagRelease`, `TakedownLever`, `Magazine`, `MagFollower`, `AmmoStackBrass/Bullets`, `ChamberRound`, `EjectCasing`, `MuzzleFlash`.
  - **Revólver:** `Frame`, `Grip`, `Barrel`, `Cylinder` (tambor vazado com câmaras reais), `Crane/Yoke` (braço basculante), `EjectorRod`, `Hammer`, `Trigger`, `CylinderRelease`, `RearSight`, `FrontSight`, `AmmoRounds`, `SpentCasings`, `MuzzleFlash`.
  - **Fuzil / Submetralhadora:** `LowerReceiver`, `UpperReceiver`, `Handguard/Rail`, `Stock`, `PistolGrip`, `Barrel`, `MuzzleDevice`, `BoltCarrier`, `ChargingHandle`, `DustCover`, `Trigger`, `SafetySelector`, `MagRelease`, `BoltCatch`, `Magazine`, `AmmoStack`, `EjectCasing`, `MuzzleFlash`.
  - **Escopeta (pump / semi):** `Receiver`, `Barrel`, `MagTube`, `Forend/Pump`, `Stock`, `Bolt`, `Lifter/Carrier`, `Trigger`, `Safety`, `Shells`, `EjectShell`, `MuzzleFlash`.

## 2. Referências dos 4 Ângulos

- Se o usuário enviar foto(s) real(is), use-as como referência principal.
- Se não houver foto, gere/busque vistas ortográficas limpas dos **4 ângulos**:
  1. Perfil direito (lado da janela de ejeção / alavanca do tambor)
  2. Perfil esquerdo (marcações/gravações, controles, retém)
  3. Vista superior (largura, miras, janela de ejeção, chanfros)
  4. Vista traseira/frontal (alinhamento de miras ADS, boca do cano e guia de mola)
- Sempre cruze as imagens com as medidas reais em mm da Etapa 1 para corrigir qualquer distorção.

## 3. Medição Automática (CAD-Trace em Python) — PROIBIDO CHUTAR SILHUETA

Nunca modele proporções "de cabeça". Antes de escrever o código 3D:
1. Carregue a vista lateral de referência em Python (`Pillow`).
2. Encontre o bounding box da arma, calibre a escala `mm/pixel` usando o comprimento real do ferrolho ou total (Etapa 1).
3. Extraia de 15 a 25 fatias horizontais (`Y`) com as faixas exatas `Z` (frente e verso) de:
   - Ferrolho / cano / tambor
   - Arco côncavo do *beavertail* / transição do punho
   - Profundidade real frente-verso do punho (ex.: pistola ~50–56 mm, nunca um bloco largo)
   - Guarda-mato (espessura fina 4–5 mm, altura e comprimento exatos)
   - Posição e curvatura do gatilho e projeção da base do carregador
4. Use essas coordenadas medidas diretamente na modelagem da Etapa 4.

## 4. Modelagem 3D em Peças Separadas (Pronta para Roblox Studio)

- **Ferramenta preferida:**
  - **Blender CLI (`blender --background --python build.py`)** quando disponível (ou instale via `sudo apt-get install -y blender` se necessário) para operações reais de *Boolean* (tambores vazados, janelas de ejeção, trilhos Picatinny, cortes ergonômicos), *Bevel* orgânico e *Auto-UV*.
  - Alternativa leve e rápida: motor procedural em Python (`mesh_core.py`) com curvas Bezier, extrusões chanfradas, revolução e exportador glTF 2.0 `.glb`.
- **Padrão técnico obrigatório (glTF 2.0 / Roblox Studio):**
  - **Eixos:** `+X` Direita · `+Y` Cima · `-Z` Frente (cano/LookVector do Roblox).
  - **Unidades:** metros reais (`0.202 m` = 202 mm).
  - **Orçamento de triângulos:** `8.000` a `16.000` triângulos totais (folga abaixo do limite de 20.000 do Roblox, alta definição para 1ª pessoa).
  - **Pivôs (`Motor6D`):** cada peça móvel exportada com translação no seu pivô mecânico real (pino do gatilho, eixo do tambor, pivô Browning do cano, centro do ferrolho, eixo do carregador).
  - **Normais 100% para fora:** rodar script de verificação automática em todas as peças antes de exportar (nenhuma peça com faces invertidas).
  - **Normais suaves por ângulo de vinco (`crease_deg ~ 35–42°`):** superfícies curvas (punho, guarda-mato, gatilho, cano, tambor) ficam lisas; chanfros e sulcos mecânicos ficam nítidos.
  - **Sulcos CNC fechados:** ranhuras no ferrolho/coronha devem parar antes dos chanfros superiores e bordas inferiores (nunca "dentar" a silhueta).
  - **Ambient Occlusion (AO) de cavidade:** gravar AO por vértice (ou textura AO) nas frestas: fundo dos sulcos, junção ferrolho/armação, canal lateral, interior do guarda-mato, fresta do carregador e interior do tambor/mola.
- **Saídas 3D obrigatórias:**
  - `export/<Arma>_Completa.glb` (montada, todas as peças nomeadas na hierarquia + PBR embutido)
  - `export/pecas/<Peca>.glb` (cada peça separada no seu pivô)
  - `export/GUIA_ROBLOX_MOTOR6D.md` (tabela de peças, triângulos, pivôs e cursos de animação)

## 5. Texturas PBR (1024×1024) + Gravações a Laser

- Gerar mapas PNG 1024×1024 em `export/texturas/` prontos para `SurfaceAppearance` no Roblox:
  - `ColorMap`, `NormalMap`, `RoughnessMap`, `MetalnessMap` para cada material principal (polímero/madeira, empunhadura granulada/serrilhada, metal acetinado/oxidado/inox).
- Incluir **gravações autênticas** (modelo, calibre, país/série) no ferrolho/armação/cano.

## 6. Efeitos Sonoros (SFX) Limpos em `.wav` (quando pedido)

- Sintetizar em Python (`44.1 kHz`, 16-bit mono PCM, normalizados a -1 dB, sem clipping) em `export/sfx/`:
  - Pegada **limpa e seca** (estampido nítido + cliques mecânicos metálicos/polímero sem distorção lamacenta).
  - Adaptar o conjunto de áudios ao tipo da arma (ex.: disparo, último tiro com trava aberta, clique seco, carregador saindo/entrando, ferrolho puxando/soltando, estojo quicando, equipar — ou em revólver: clique do cão, tambor abrindo/girando/fechando, ejetor de estojos).

## 7. Prévia HTML 3D WebGL2 Interativa (Estilo Blueprint / Malha Azul)

- Arquivo único autocontido (`preview/<arma>-preview.html`) sem CDNs externos bloqueados (WebGL2 próprio + Tailwind allowlisted opcional).
- Seguir as regras visuais da `design-sistema` (`design/REGRAS.md`, sem emojis, sem texto explicativo, cantos concêntricos).
- **Shader PBR GGX de estúdio obrigatório:**
  - **Reflexão de estúdio IBL** (softbox superior + key + rim) para que metais escuros (nDLC/oxidado/aço) tenham brilho acetinado real e nunca fiquem "preto chapado".
  - **AO de cavidade** aplicado na iluminação ambiente e direta.
  - **Textura de gravações a laser** projetada nas laterais.
  - **Sombra de contato suave** no piso da malha azul.
- **Animações e controles completos:**
  - Botões para todas as animações daquela arma (tiro, último tiro/trava aberta, tiro seco, recarga tática, recarga vazia, checar câmara/tambor, inspecionar, equipar/guardar).
  - Contador real de munição, câmera lenta (`0.1x`, `0.25x`, `0.5x`, `1x`), modo malha wireframe, vista explodida com slider `0–100%`, presets de câmera (`Livre`, `1ª Pessoa`, `Mirar ADS`, `Direita`, `Esquerda`), atalhos de teclado e SFX sincronizados via Web Audio API.

## 8. Trava de Qualidade Visual (OBRIGATÓRIA antes de entregar)

Antes de mostrar o resultado final ao usuário:
1. Suba um servidor HTTP local temporário e abra a prévia HTML no navegador (`browser` subagent).
2. Confirme **zero erros** no console (JS, WebGL, favicon) e todos os botões visíveis sem corte.
3. Capture prints do **perfil direito**, **perfil esquerdo**, **arma aberta/travada** e **vista explodida**, e abra os prints com `view_file`.
4. **Compare lado a lado com a referência real:** verifique se a silhueta, proporção do punho, guarda-mato, sulcos, cor do polímero/metal e brilho estão fiéis. Se algo parecer quadrado, fora de escala, azulado ou escuro demais → **corrija e revalide antes de entregar**.
5. Empacote tudo (`.glb` completo, `pecas/`, `texturas/`, `sfx/`, guia Roblox e prévia HTML) em `dist/<Arma>_Roblox.zip` e mostre o print final para o usuário.
