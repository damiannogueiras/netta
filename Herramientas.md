# Herramientas

Documentación compartida de **TouchDesigner**, **Ableton** y **MediaPipe**, más los scripts comunes. Vive una sola vez en el repo `herramientas` (checkout en `TD/herramientas/`) y se consulta desde aquí como **submodule**: no hay copias duplicadas y no se mezcla contenido de otras obras.

## Notas

- [[00-Herramientas/docs/README|Índice de herramientas]]
- [[00-Herramientas/docs/touchdesigner|TouchDesigner]]
- [[00-Herramientas/docs/ableton|Ableton]]
- [[00-Herramientas/docs/mediapipe|MediaPipe]]
- [[00-Herramientas/docs/osc|Protocolo OSC]]
- [[00-Herramientas/docs/zigbee|Zigbee]]
- [[00-Herramientas/docs/yolo|YOLO]]

## Scripts compartidos

En `00-Herramientas/scripts/`: `pipe/` (MediaPipe), `yolo/` y `zigbee/`. Se ejecutan desde la raíz de TD con `venvTD311`, porque los modelos `.pt` viven allí y no están en este submodule.

## Aviso

`00-Herramientas` es un submodule de git, no una carpeta propia de la bóveda. Para traer cambios del repo canónico:

```bash
git submodule update --remote 00-Herramientas
```

Las notas se editan en el origen (`TD/herramientas/`) y se empujan desde allí. Si abres esta bóveda en otra máquina, ejecuta `git submodule update --init` después de clonar.
