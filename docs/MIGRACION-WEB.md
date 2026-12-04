# Migración a otra máquina — versión **web** (Linux o macOS)

Guía para reproducir **idéntico** el entorno de Odoo Compuser: plugin, extensión,
política del agente, conocimiento y memoria.

## La idea, en una línea

No se migra un **agente conversacional**: se migra un **paquete reproducible**
(código + configuración + conocimiento + datos de memoria) y se lo instala con un
procedimiento escrito. El "agente" no es el artefacto: es lo que el plugin produce en
cada sesión.

### Qué SÍ viaja

| Pieza | Dónde está | Cómo viaja |
| --- | --- | --- |
| Plugin (herramienta, política, rutas, API) | `admin-plugins/odoo-compuser-v2/` (repo) | git clone del repo |
| Extensión de Chrome | `admin-plugins/odoo-compuser-extension/` (repo) o `dist/*.zip` | ZIP → `chrome://extensions` (modo desarrollador) |
| Configuración del plugin | `admin-plugins/odoo-compuser-v2/cordis.patch.yml` | viene en el repo |
| Configuración del perfil (modelo) | `~/.dsh/profiles/<perfil>/cordis.patch.yml` | copiar el bloque `agent-default-model` |
| Canon + playbooks del agente | `admin-plugins/odoo-compuser-v2/docs/*.md` | viene en el repo |
| Set de evaluación | `eval/odoo-eval.jsonl` + `scripts/eval-odoo.mjs` | viene en el repo |
| Base de conocimiento (Odoo 20) | `odoo20_kb/` (39 MB, aparte) | copiar la carpeta o su zip |
| **Memoria de casos** | `<dataDir>/casos/*.jsonl` | copiar la carpeta (¡es el aprendizaje!) |

### Qué NO viaja (y por qué)

| No viaja | Motivo | En la máquina nueva |
| --- | --- | --- |
| Tokens de pareo | son **por usuario** en `~/.dsh` (credenciales) | se genera uno nuevo y se pega en la extensión |
| Sesión de Odoo del navegador | vive en el perfil de Chrome | el usuario inicia sesión ahí |
| Cookie/credenciales de DeepSeek | cuenta por usuario | login en la máquina nueva (`deepseek-account`) |
| Un "hilo de conversación" con el agente | no es configuración, no es reproducible ni auditable | — |

## Camino corto (recomendado): paquete + instalador

En la máquina de origen:

```sh
./scripts/package-web.sh --cases          # crea dist/odoo-compuser-web-<ver>-<fecha>.tar.gz
```

El paquete trae **plugin, extensión, eval y scripts**, y (con `--cases`) la **memoria de
casos**. **No** trae la base de conocimiento (39 MB) ni tokens.

En la máquina nueva:

```sh
tar -xzf odoo-compuser-web-*.tar.gz && cd odoo-compuser-web-*
./scripts/install-web.sh --dry-run        # primero mirar qué haría
./scripts/install-web.sh --plugin ./plugin --kb /opt/odoo20_kb \
                         --data-dir /var/lib/odoo-compuser --cases ./casos --port 8080 --service
```

El instalador es idempotente, configura el modelo del perfil si falta, crea las carpetas,
instala el servicio (systemd o launchd) y **termina imprimiendo las pairing URLs**.

## Pasos

### 1. Requisitos

- **DSH** instalado (versión igual o más nueva que la usada acá).
- **Node 22+** y **pnpm** (los usa DSH para instalar plugins).
- **Python 3** (buscador de la base de conocimiento y algunos scripts).
- **Google Chrome** (la extensión es MV3 con `sidePanel`).
- Para computer use: **una pestaña de Odoo abierta y logueada** en ese Chrome.

### 2. Clonar e instalar el plugin en un perfil `web`

```sh
git clone <repo> jinzo_plataforma_dsh
cd jinzo_plataforma_dsh

# el perfil web se crea solo en el primer comando
dsh plugin --profile web add "$PWD/admin-plugins/odoo-compuser-v2"
```

### 3. Fijar el puerto (para que la URL de pareo no cambie nunca)

```sh
dsh --profile web --host 127.0.0.1 --port 8080 --no-open
```

En la primera corrida anotá la línea `dsh web: http://127.0.0.1:8080/?token=…` (ese
token es de proceso; sirve para entrar una vez y queda la cookie).

### 4. Configurar el modelo del perfil

En `~/.dsh/profiles/web/cordis.patch.yml`:

```yaml
- id: agent-default-model
  name: "@deepseek-ai/dsh-agent-default-model"
  config:
    provider: deepseek-account
    model: deepseek-flash
```

Sin este bloque el chat **no responde** y el error se ve en la conversación:
`llm-deepseek: no API key for provider route …`.

### 5. Configurar el plugin

`~/.dsh/profiles/web/cordis.patch.yml` (o el `cordis.patch.yml` del plugin) incluye:

```yaml
- id: odoo-compuser-v2
  config:
    chatAutoApprove: true
    chatReadOnly: true
    chatStepBudget: 26
    # Linux: rutas portables (en macOS son el default)
    dataDir: /var/lib/odoo-compuser
    knowledgeBasePath: /opt/odoo20_kb
    connections:
      - id: default
        label: Odoo
        baseUrl: https://<instancia>
```

### 6. Copiar la base de conocimiento y la memoria

```sh
# base de conocimiento (39 MB)
mkdir -p /opt && cp -R odoo20_kb /opt/odoo20_kb

# memoria de casos (el aprendizaje acumulado)
sudo mkdir -p /var/lib/odoo-compuser/casos
sudo cp casos/*.jsonl /var/lib/odoo-compuser/casos/
sudo chown -R "$USER" /var/lib/odoo-compuser
```

Rutas por defecto si no se configuran: en **macOS** `~/Library/Application Support/odoo-compuser`
y `…/odoo20_kb`; en **Linux** `$XDG_DATA_HOME/odoo-compuser` (o `~/.local/share/…`).

### 7. Instalar la extensión y parear

1. `chrome://extensions` → **Modo desarrollador** → *Cargar descomprimida* → carpeta de la extensión.
2. Abrir el panel **Odoo Compuser** en DSH y copiar la **pairing URL**.
3. En la extensión: **URL** → pegar → **Guardar URL** → debe quedar `conectada`.
4. **Ingresar a Odoo** (usuario/contraseña de esa instancia; la contraseña sólo vive en memoria).
5. Probar: *“andá a ventas”* → el riel **Flujo** debe mostrar los nodos.

### 8. Servicio persistente (que sobreviva reinicios)

**Linux (systemd):**

```ini
# /etc/systemd/system/odoo-compuser.service
[Unit]
Description=DSH backoffice Odoo Compuser
After=network.target

[Service]
Type=simple
User=<usuario>
ExecStart=/usr/local/bin/dsh --profile web --host 127.0.0.1 --port 8080 --no-open
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```sh
sudo systemctl daemon-reload && sudo systemctl enable --now odoo-compuser
```

**macOS (launchd):** ver `~/Library/LaunchAgents/com.jinzo.odoocompuser.plist` de la
máquina original (mismo `ProgramArguments`, `KeepAlive true`).

### 9. Verificar que quedó idéntico

```sh
# 1) el plugin responde y está conectado
curl -s "http://127.0.0.1:8080/odoo-compuser/diag?token=<token>" | head -c 400

# 2) la memoria se lee (no depende de la instancia)
curl -s "http://127.0.0.1:8080/odoo-compuser/memoria/selftest?token=<token>"
# esperado: {"ok":true,"primeraVez":"saved","segundaVez":"updated","veces":2,...}

# 3) la política está activa
#    diag debe mostrar mode.chatReadOnly=true y budget.perTurn=26

# 4) evaluación funcional (mueve la pestaña; ~30 min)
node scripts/eval-odoo.mjs --token <token> --limit 3
```

## Checklist de aceptación

- [ ] `diag` responde y `connections[].connected = true`
- [ ] `mode.chatReadOnly = true`, `budget.perTurn = 26`
- [ ] `memoria.casos` > 0 y el `selftest` devuelve `updated` / 1 fila
- [ ] El chat responde (modelo configurado, no error de API key)
- [ ] El riel **Flujo** se llena al navegar
- [ ] La KB se consulta: `python3 <kb>/buscar.py --menu "pagos"` devuelve ruta + modelo
- [ ] El agente **no** escribe (un intento de `fill` devuelve “Modo consulta”)
- [ ] `eval-odoo.mjs --limit 2` corre sin errores

## Dónde queda cada cosa (paths)

| Artefacto | Path |
| --- | --- |
| **Reporte de evaluación (.md)** | `<repo>/eval/reports/eval-<fecha>.md` ← se crea solo al correr `scripts/eval-odoo.mjs` |
| Set de evaluación | `<repo>/eval/odoo-eval.jsonl` |
| Instalador | `<repo>/scripts/install-web.sh` |
| Empaquetador (máquina origen) | `<repo>/scripts/package-web.sh` |
| Memoria de casos | `<dataDir>/casos/<conexión>.jsonl` (macOS: `~/Library/Application Support/odoo-compuser/casos`) |
| Base de conocimiento | `<knowledgeBasePath>` (macOS: `~/Library/Application Support/odoo20_kb`) |
| Perfil de DSH | `~/.dsh/profiles/web/` (`cordis.patch.yml` = configuración del agente) |
| Log del servicio (macOS) | `~/Library/Logs/odoo-compuser-8080.log` |
| Log del servicio (Linux) | `journalctl -u odoo-compuser -f` |
| **ZIP de la extensión** | `<repo>/dist/odoo-compuser-v2-extension.zip` (y `<paquete>/zips/`) |
| **ZIP del plugin (bundle)** | `<repo>/dist/dsh-odoo-compuser-v2-bundle.zip` (y `<paquete>/zips/`) |
| Paquete de migración | `<repo>/dist/odoo-compuser-web-<ver>-<fecha>.tar.gz` |
| Manifiesto del paquete | dentro del tar: `MANIFEST.txt` |

El reporte de evaluación **no** se versiona: es salida de cada corrida. Se nombra con la
fecha y tiene la columna `Humano` para puntuar a mano.

## Errores típicos y su causa

| Síntoma | Causa | Solución |
| --- | --- | --- |
| `el backoffice no responde` | DSH arrancó en otro puerto | fijar `--port 8080` (paso 3) y volver a guardar la URL |
| Chat no contesta y dice `no API key` | perfil sin modelo | paso 4 |
| `Modo consulta: no se ingresan datos` | **es correcto**: el agente no escribe | si se quiere escritura, `chatReadOnly: false` |
| `memoria.casos = 0` | no se copió la carpeta o `dataDir` distinto | paso 6 |
| El agente “inventa” menús | la KB no está o la ruta es incorrecta | verificar `knowledgeBasePath` y `buscar.py --menu` |
| La extensión no conecta | token de otra máquina/perfil | generar pairing URL nuevo y guardarlo |
