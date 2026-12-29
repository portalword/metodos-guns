# Métodos Guns (`metodos-guns`)

Skill automatizada para agentes de IA (Antigravity, Claude Code, Cursor, Codex) criarem modelos 3D detalhados de armas de fogo em peças separadas — prontos para **Roblox Studio (`Motor6D` + `SurfaceAppearance`)** — com medição real por referência (**CAD-Trace**), texturas PBR, efeitos sonoros (SFX) em `.wav` e prévia HTML 3D WebGL2 interativa.

## Como funciona

1. **Pesquisa técnica:** medidas reais em mm, calibre, capacidade e lista de peças móveis.
2. **Referências dos 4 ângulos:** perfil direito, esquerdo, topo e traseira/frente.
3. **Medição CAD-Trace (Python):** mede a silhueta real em milímetros antes de modelar (zero chute).
4. **Modelagem 3D em peças separadas:** Blender CLI (`bpy`) ou motor Python com normais externas, sulcos CNC fechados, AO de cavidade e pivôs `Motor6D`.
5. **PBR 1024×1024 + gravações a laser:** `ColorMap`, `NormalMap`, `RoughnessMap`, `MetalnessMap`.
6. **Efeitos sonoros (SFX) em `.wav`:** síntese limpa a 44.1 kHz 16-bit pronta para Roblox Audio.
7. **Prévia HTML 3D WebGL2 Blueprint:** animações completas, `17+1`/contador real, câmera lenta, vista explodida e SFX sincronizados.
8. **Trava de Qualidade Visual:** revisão automática no navegador comparando prints com a referência antes de entregar.

## Comandos no chat

- `/arma <nome>` (`/gun <name>`) — executa o pipeline completo da arma
- `/ficha <nome>` (`/specs`) — pesquisa medidas reais e lista de peças
- `/angulos` (`/angles`) — gera/organiza as 4 vistas de referência
- `/medir` (`/measure`) — roda o CAD-Trace em mm sobre a referência
- `/pecas` (`/parts`) — lista peças, triângulos e pivôs `Motor6D`
- `/sfx` (`/audio`) — sintetiza os efeitos sonoros limpos em `.wav`
- `/previa` (`/preview`) — gera/abre a prévia HTML 3D WebGL2
- `/revisar-arma` (`/review-gun`) — roda a Trava Visual no navegador e gera prints
- `/exportar-roblox` (`/export-roblox`) — exporta `.glb` completo, peças individuais, PBR e guia
- `/pacote-zip` (`/zip`) — empacota tudo num `.zip`

## Integração com `metodo-projeto` e `design-sistema`

Funciona em conjunto com as skills `metodo-projeto` (respeitando trava de plano, `ROADMAP.md` e `PLANOS-FUTUROS.md` em projetos de jogos) e `design-sistema` (visual da interface da prévia HTML).

## Instalação

Copie `SKILL.md` para a pasta de skills do seu agente (ex.: `.agents/skills/metodos-guns/SKILL.md` ou `~/.claude/skills/metodos-guns/SKILL.md`).
