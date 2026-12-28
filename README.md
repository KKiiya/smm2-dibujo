# smm2-dibujo

Script que dibuja una imagen en el lienzo de comentarios de Super Mario Maker 2 corriendo en Ryujinx, controlando el mouse. Funciona en Linux (X11) y en Windows.

## Cómo funciona

1. Convierte la imagen a los 17 colores de la paleta del juego, en 320 × 180 píxeles.
2. Lee el lienzo con una captura de pantalla.
3. Dibuja solo lo que falta, por filas y un color a la vez, con el lápiz de 1 px. Pinta por capas: primero los colores con más área, con trazos que pasan por encima de lo que se pinta después. Borra lo que sobra con el borrador de 1 px.
4. Vuelve a capturar, compara píxel por píxel y corrige, hasta 10 rondas. Si un trazo cayó en otra fila, ajusta el punto de toque y lo recuerda en `calibracion.json`.

La primera vez, para cada tamaño de ventana, calibra la relación entre la posición del mouse y el píxel del lienzo. El resultado se guarda en `calibracion.json`.

## Requisitos

- Python 3 con `numpy` y `Pillow`: `pip install -r requirements.txt`
- **Linux:** sesión X11, `python-xlib` y `xdotool`. `i3-msg` es opcional.
- **Windows:** `pywin32` y `mss` (se instalan con `requirements.txt`).
- **En Ryujinx:**
  - "Acceso directo al mouse" desactivado, para que el clic izquierdo funcione como toque de pantalla.
  - Pantalla completa (F11), sin barra de menú ni barra de estado.
- El juego abierto en la pantalla de dibujo de comentarios.

## Uso

```bash
python3 dibujar_smm2.py --diagnostico                                   # revisa que reconozca la pantalla
python3 dibujar_smm2.py imagen.png --vista-previa vista.png --no-dibujar  # solo ver la conversión
python3 dibujar_smm2.py imagen.png                                      # dibujar
python3 dibujar_smm2.py --limpiar                                       # borrar el lienzo
```

No muevas el mouse mientras dibuja. Si detecta movimiento o cambias de ventana, se detiene. Ctrl+C también lo detiene y suelta el botón del mouse.

## Opciones principales

| Opción | Para qué sirve |
|---|---|
| `--ancho`, `--alto`, `--x`, `--y` | Tamaño y posición dentro del lienzo |
| `--ajuste contener\|cubrir\|estirar` | Cómo encajar la imagen |
| `--fondo COLOR` | Color del área sin imagen y de la transparencia |
| `--colores a,b,c` | Limitar la paleta |
| `--mapa "R,G,B=color;..."` | Forzar que un tono vaya a un color |
| `--pixelado` | Escalar con vecino más cercano (pixel art) |
| `--tramado` | Tramado Floyd-Steinberg para degradados (más trazos) |
| `--sin-limpiar-bordes` | No corregir los píxeles de mezcla en los bordes |
| `--pintar-blanco` | Pintar el blanco con lápiz en vez de dejar el lienzo sin pintar |
| `--solo-verificar` | Comparar el lienzo con la imagen sin dibujar |
| `--calibrar` | Repetir la calibración |
| `--lento 2` | Más pausa entre trazos, si se salta muchos (el script también las sube solo) |
| `--sin-capas` | No pintar por capas (más trazos) |
| `--rematar` | Asegurar el último píxel de cada trazo desde la primera ronda (más lento) |
| `--volver` | Volver al workspace anterior al terminar (i3) |

## Notas

- Probado con Ryujinx 1.1.7 (2026-12-28) y Super Mario Maker 2 v3.0.3 en Linux con i3 y en Windows 11.
- En Windows la captura usa PrintWindow (funciona aunque la ventana esté tapada) y el mouse se mueve con la API de Win32.
- Al terminar no presiona "Aceptar"; eso queda en tus manos.
