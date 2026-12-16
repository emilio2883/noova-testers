# Piloto: mobile-agent-testers para Noova Finance

Configuración preparada para probar **Noova Finance** con agentes-persona en emuladores Android sobre GitHub Actions.

## App objetivo
- **Repo:** `emilio2883/Noova-Finance`
- **Package Android:** `com.noova.noova_finance`
- **Framework:** Flutter (autodetectado; el workflow hace `flutter build apk --debug`)
- **Canal recomendado:** builds beta (`v2.0.0-beta.x`)

## Personas recomendadas (Android)
| Persona | Perfil | Por qué |
|---|---|---|
| `grace` | 74 años, visión reducida, **fuente 200%**, alto contraste | Accesibilidad y legibilidad (donde más falla una fintech) |
| `lucia` | 47 años, **español**, tablet | Layout en pantalla grande + idioma principal |
| `malik` | 21 años, **dark mode**, toca rápido | Flujo principal y tema oscuro |

Más adelante: `layla` (árabe RTL), `olga` (ruso, etiquetas cortadas), `kenji` (red flaky).

## Setup único (lo que falta)
El workflow necesita un modelo con visión. Elige **una** vía:

### Opción A — Claude (recomendada por el autor)
1. Instala GitHub CLI y autentica: `winget install GitHub.cli` → `gh auth login`.
2. En la raíz de este repo: `./setup.sh` (Windows: `./setup.ps1`).
   - Genera el par de llaves (la privada queda en `~/.mobile-agent-testers`, nunca se commitea).
   - Setea `ARTIFACT_PASSPHRASE`.
   - Pide `CLAUDE_CODE_OAUTH_TOKEN` (suscripción) o `ANTHROPIC_API_KEY`.
3. Commitea `results_public.pem` (lo hace el script).

### Opción B — modelo Anthropic-compatible (más barato)
1. Crea una API key en el proveedor (con **soporte de imágenes**):
   - OpenRouter: `https://openrouter.ai/api`
   - DeepSeek: `https://api.deepseek.com/anthropic`
   - Z.ai (GLM): `https://api.z.ai/api/anthropic`
   - Alibaba Qwen: `https://dashscope-intl.aliyuncs.com/apps/anthropic`

> **DeepSeek V4.1 Flash (1017): SÍ sirve** — configurar `llm_base_url=https://api.deepseek.com/anthropic` y `model=deepseek-flash` (alias del V4.1-Flash-1017, **soporta imágenes**). **NO usar `deepseek-v4-pro`** (no procesa imágenes; devuelve `[Unsupported Image]`).
2. Agrega el secret `LLM_API_KEY` (GitHub → Settings → Secrets → Actions, o `gh secret set LLM_API_KEY`).
3. Asegura también `ARTIFACT_PASSPHRASE` (lo crea `setup.sh`) y el `results_public.pem` commiteado.

> ⚠️ El repo es **público** y los runners de GitHub son de terceros: usa **datos sintéticos**, nunca datos financieros reales.

## Ejecutar el piloto
```bash
gh workflow run agent-testers.yml \
  -f source_repo=emilio2883/Noova-Finance \
  -f ref=main \
  -f app_id=com.noova.noova_finance \
  -f android_personas=grace,lucia,malik \
  -f ios_personas=none
```
Con modelo barato (OpenRouter, ejemplo):
```bash
gh workflow run agent-testers.yml \
  -f source_repo=emilio2883/Noova-Finance -f ref=main \
  -f app_id=com.noova.noova_finance \
  -f android_personas=grace,lucia,malik -f ios_personas=none \
  -f llm_base_url=https://openrouter.ai/api -f model=<modelo-con-visión>
```

## Recoger reportes
```bash
bash scripts/collect.sh <run-id>
```
Genera `runs/<id>/SUMMARY.md` con hallazgos + capturas. Abre el dashboard local:
```bash
python3 scripts/dashboard.py runs/
```

## Costo orientativo
- 3 personas Android con Sonnet: **~$0.4–1.7** por corrida.
- Con Haiku: ~5× menos. Con OpenRouter/modelos baratos: aún menos (verificar que lean imágenes).
- Tiempo: **~20–30 min** por corrida (build + 3 agentes).

## Notas
- El piloto corre sobre `main` (Flutter 3.50.3). Si prefieres probar el APK publicado, usa `android_build` + `apk_path` con la descarga del release.
- Los agentes leen la pantalla por screenshots + **accessibility tree**: las etiquetas `Semantics` de Flutter mejoran sus taps (y la accesibilidad real).
- Empezar con **1 persona** (`grace`) para validar el setup; luego escalar a 3.
