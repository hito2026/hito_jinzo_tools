# Cambios

## 1.3.8 — extensión
- Indicador vivo de trabajo: puntos animados y cronómetro (`m:ss`) con el paso real.
- Se muestran siempre los errores de turno (antes se ocultaban con la traza apagada).
- Login tolerante: detecta formularios de Odoo con otros nombres de campo y considera
  “sesión abierta” cuando no hay formulario.
- El worker no puede quedarse sin polling (auto-sanación y acción `heal`).
- Riel de flujo con la secuencia real de pantallas recorridas.
- Videollamada (Jitsi) dentro del panel.

## 1.3.0 — plugin (backoffice)
- Memoria de casos local por instancia (buscar/guardar/listar), sin dependencias.
- Catálogo en vivo de la instancia (versión, menús, campos, acciones, grupos).
- Política de 5 etapas, modo consulta con candados en código y presupuesto de pasos.
- Consulta de la documentación oficial de la versión y de la base de conocimiento local.
