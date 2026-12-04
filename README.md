# Hito Jinzo Tools

Herramientas de Hito para clientes. Cada herramienta ocupa una carpeta con su propia
documentación.

## Odoo Compuser — extensión de Chrome + backoffice

Agente de soporte funcional de Odoo que trabaja **sobre tu propia pestaña de Odoo**
(computer use: navega, lee la pantalla, muestra capturas) y te contesta en un chat dentro
de Chrome. En esta etapa trabaja en **modo consulta**: puede mirar, navegar y buscar, pero
**no escribe ni modifica datos**.

### Descargar

| Archivo | Qué es | Versión |
| --- | --- | --- |
| [`downloads/odoo-compuser-v2-extension-1.3.8.zip`](downloads/odoo-compuser-v2-extension-1.3.8.zip) | Extensión de Chrome (80 KB) | 1.3.8 |
| [`downloads/dsh-odoo-compuser-v2-bundle-1.3.0.zip`](downloads/dsh-odoo-compuser-v2-bundle-1.3.0.zip) | Plugin del backoffice DSH (60 KB) | 1.3.0 |

También en [Releases](../../releases) con historial por versión.

### Instalar la extensión (una vez)

1. Descargá el ZIP de la extensión y **descomprimilo** (Chrome no acepta el ZIP directo).
2. Abrí `chrome://extensions` → activá **Modo desarrollador**.
3. **Cargar descomprimida** → elegí la carpeta descomprimida.
4. Abrí el panel **Odoo Compuser** en tu backoffice y copiá la *pairing URL*.
5. En la extensión: pestaña **URL** → pegá → **Guardar URL** → debe decir `conectada`.
6. **Ingresar a Odoo** con tu usuario de la instancia.

> El identificador de la extensión depende de la ruta de la carpeta: si la movés, el pareo
> guardado (URL y token) se pierde. Dejala en un lugar fijo.

### Qué necesitás del lado del backoffice

Un servidor con **DSH** y el plugin instalado en un perfil `web` con puerto fijo.
El procedimiento completo (Linux y macOS, con verificación y checklist) está en
[`docs/MIGRACION-WEB.md`](docs/MIGRACION-WEB.md).

### Cómo se comporta

- Trabaja en **etapas** y te avisa en cada una: entender → ubicar → fundamentar → responder → cerrar.
- Responde con la **ruta exacta** del menú, los campos y los pasos; cita la documentación
  oficial de Odoo de tu versión.
- **No inventa**: si no lo vio en tu instancia, lo dice.
- Si el arreglo requiere escribir en Odoo, **te explica los pasos** para que lo hagas vos.

### Versiones

Ver [Releases](../../releases). Cada release trae los ZIP de esa versión.
