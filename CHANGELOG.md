# Cambios — extensión de Chrome

## 1.3.8
- Indicador vivo de trabajo: puntos animados y cronómetro (`m:ss`) con el paso real.
- Se muestran siempre los errores de turno (antes se ocultaban con la traza apagada).
- Login tolerante: reconoce formularios de Odoo con otros nombres de campo y considera
  “sesión abierta” cuando no hay formulario de login.
- El worker no puede quedarse sin polling: auto-sanación al detectar que no hay loop vivo.
- Riel de flujo con la secuencia real de pantallas recorridas.
- Videollamada (Jitsi) dentro del panel.
- Guardado explícito de la pairing URL: marca “cambios sin guardar” y muestra la URL vigente.

## 1.3.0
- Modo consulta con avisos por etapa, capturas en el chat y traza opcional.
- Preguntas y aprobaciones dentro del panel (sin salir a la ventana de DSH).
