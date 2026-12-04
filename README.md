# Odoo Compuser — extensión de Chrome

Chat de soporte funcional de Odoo **dentro de Chrome**, con computer use sobre tu propia
pestaña: navega, lee la pantalla, te muestra capturas y te contesta con la ruta exacta, los
campos y los pasos.

En esta etapa trabaja en **modo consulta**: puede mirar, navegar y buscar, pero **no escribe
ni modifica datos** en Odoo.

## Descargar

| Archivo | Versión | Tamaño |
| --- | --- | --- |
| [`downloads/odoo-compuser-v2-extension-1.5.2.zip`](downloads/odoo-compuser-v2-extension-1.5.2.zip) | 1.5.2 | 80 KB |

También en [Releases](../../releases), con historial por versión.

## Instalar (una vez)

1. Descargá el ZIP y **descomprimilo** (Chrome no acepta el ZIP directo).
2. Abrí `chrome://extensions` → activá **Modo desarrollador**.
3. **Cargar descomprimida** → elegí la carpeta descomprimida.
4. Abrí el panel **Odoo Compuser** en tu backoffice y copiá la *pairing URL*.
5. En la extensión: pestaña **URL** → pegá → **Guardar URL** → debe decir `conectada`.
6. **Ingresar a Odoo** con tu usuario de la instancia.

> El identificador de la extensión depende de la ruta de la carpeta: si la movés, el pareo
> guardado (URL y token) se pierde. Dejala en un lugar fijo.

## Qué necesitás para usarla

- **El backoffice** (servidor con DSH y el panel Odoo Compuser) que te provee tu
  implementador: de ahí sale la *pairing URL*.
- **Una pestaña de Odoo abierta y con sesión iniciada** en ese Chrome: el agente trabaja
  sobre esa pestaña, no sobre un navegador aparte.

## Cómo se comporta

- Trabaja en **etapas** y te avisa en cada una: entender → ubicar → fundamentar → responder → cerrar.
- Responde con la **ruta exacta** del menú, los campos y los pasos; cita la documentación
  oficial de Odoo de tu versión.
- **No inventa**: si no lo vio en tu instancia, lo dice.
- Si el arreglo requiere escribir en Odoo, **te explica los pasos** para que lo hagas vos.
- Muestra un riel con el **recorrido real** de pantallas y un indicador con el tiempo de trabajo.

## Versiones

Ver [Releases](../../releases). Cada release trae el ZIP de la extensión de esa versión.
