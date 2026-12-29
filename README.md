# Métodos Guns (`metodos-guns`)

Skill automatizada para agentes de IA criarem modelos 3D detalhados de armas de fogo em peças separadas — prontos para **Roblox Studio (`Motor6D` + `SurfaceAppearance`)** — com medição real por referência (**CAD-Trace**), texturas PBR 1024×1024, efeitos sonoros (SFX) limpos em `.wav` e prévia HTML 3D WebGL2 interativa.

## O que ela faz

1. **Pesquisa técnica:** medidas reais em mm, calibre, capacidade e lista de peças móveis.
2. **Referências dos 4 ângulos:** perfil direito, esquerdo, topo e traseira/frente.
3. **Medição CAD-Trace (Python):** mede a silhueta real em milímetros antes de modelar (zero chute).
4. **Modelagem 3D em peças separadas:** Blender CLI (`bpy`) ou motor Python com normais 100% para fora, sulcos CNC fechados, Ambient Occlusion (AO) de cavidade e pivôs `Motor6D`.
5. **PBR 1024×1024 + gravações a laser:** `ColorMap`, `NormalMap`, `RoughnessMap`, `MetalnessMap`.
6. **Efeitos sonoros (SFX) limpos em `.wav`:** síntese a 44.1 kHz 16-bit pronta para Roblox Audio.
7. **Prévia HTML 3D WebGL2 Blueprint:** animações completas, contador real de munição, câmera lenta, vista explodida e SFX sincronizados.
8. **Trava de Qualidade Visual:** abre no navegador, compara prints com a referência e corrige antes de entregar.

---

## Como instalar nas suas IAs

### 1. Google Antigravity (Global — vale em todos os projetos)
```bash
mkdir -p ~/.gemini/config/skills/metodos-guns
curl -fsSL https://raw.githubusercontent.com/portalword/metodos-guns/main/SKILL.md -o ~/.gemini/config/skills/metodos-guns/SKILL.md
```
**Ou só no projeto atual:**
```bash
mkdir -p .agents/skills/metodos-guns
curl -fsSL https://raw.githubusercontent.com/portalword/metodos-guns/main/SKILL.md -o .agents/skills/metodos-guns/SKILL.md
```

### 2. Claude Code
```bash
mkdir -p ~/.claude/skills/metodos-guns
curl -fsSL https://raw.githubusercontent.com/portalword/metodos-guns/main/SKILL.md -o ~/.claude/skills/metodos-guns/SKILL.md
```
*(No Windows PowerShell, troque `~/.claude/skills/metodos-guns` por `$HOME\.claude\skills\metodos-guns`.)*

### 3. OpenAI Codex CLI
```bash
mkdir -p ~/.codex/skills/metodos-guns
curl -fsSL https://raw.githubusercontent.com/portalword/metodos-guns/main/SKILL.md -o ~/.codex/skills/metodos-guns/SKILL.md
```

### 4. Cursor / Windsurf / VS Code (projeto local)
```bash
mkdir -p .agents/skills/metodos-guns
curl -fsSL https://raw.githubusercontent.com/portalword/metodos-guns/main/SKILL.md -o .agents/skills/metodos-guns/SKILL.md
```
*(No Cursor, você também pode copiar o conteúdo de `SKILL.md` para `.cursor/rules/metodos-guns.mdc`.)*

### 5. Clonar o repositório inteiro (qualquer sistema)
```bash
git clone https://github.com/portalword/metodos-guns.git
```

### 6. Gemini Web, ChatGPT, DeepSeek ou qualquer IA no navegador
1. Abra o arquivo [SKILL.md](https://raw.githubusercontent.com/portalword/metodos-guns/main/SKILL.md).
2. Baixe o arquivo (ou copie o texto todo) e cole nas **Instruções Personalizadas / Gem / Projeto** da sua IA — ou anexe `SKILL.md` direto na primeira mensagem do chat.

---

## Comandos no chat

| Comando (PT) | Equivalente (EN) | O que faz |
|---|---|---|
| `/arma <nome>` | `/gun <name>` | Executa o pipeline completo da arma |
| `/ficha <nome>` | `/specs <name>` | Pesquisa medidas reais em mm e lista de peças |
| `/angulos` | `/angles` | Gera/organiza as 4 vistas de referência |
| `/medir` | `/measure` | Roda o CAD-Trace em mm sobre a referência |
| `/pecas` | `/parts` | Lista peças 3D, triângulos e pivôs `Motor6D` |
| `/sfx` | `/audio` | Sintetiza os efeitos sonoros limpos em `.wav` |
| `/previa` | `/preview` | Gera/abre a prévia HTML 3D WebGL2 |
| `/revisar-arma` | `/review-gun` | Roda a Trava Visual no navegador e manda print |
| `/exportar-roblox` | `/export-roblox` | Exporta `.glb` completo, peças, PBR e guia |
| `/pacote-zip` | `/zip` | Empacota tudo num `.zip` pronto |

### Exemplo de uso
```text
/arma Taurus 368
```
ou:
```text
Usa a skill Métodos Guns e cria uma AK-47 em 3D com peças separadas para Roblox, efeitos sonoros e prévia HTML.
```

---

## Integração com `metodo-projeto` e `design-sistema`

Funciona em conjunto com as skills `metodo-projeto` (respeitando trava de plano, `ROADMAP.md` e `PLANOS-FUTUROS.md` em projetos de jogos) e `design-sistema` (visual da interface da prévia HTML).
