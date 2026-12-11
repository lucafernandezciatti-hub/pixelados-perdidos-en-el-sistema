# Pixelados: Perdidos en el sistema

Prototipo jugable del videojuego de **Pixelados**, hecho para el final de *IA Generativa y Diseño* (Universidad Torcuato Di Tella, 2.º semestre 2026).
Grupo 03 — Donna Liporace y Luca Fernández Ciatti.

**▶ Jugar:** abrí `index.html` en cualquier navegador (no necesita instalar nada), o entrá a la versión publicada en GitHub Pages:
**[lucafernandezciatti-hub.github.io/pixelados-perdidos-en-el-sistema](https://lucafernandezciatti-hub.github.io/pixelados-perdidos-en-el-sistema/)**

## De qué se trata

Luca y Donna quedan atrapados dentro de un videojuego que se glitcheó. Bitsy, la mascota del universo Pixelados, los guía mundo por mundo hasta descubrir que el error tiene su cara: el **virus**.

| Acto | Mundo | Tipo de juego |
|---|---|---|
| 1 | Pradera del plomero → castillo con lava | Plataformas |
| 2 | Gotham bajo la lluvia | Beat 'em up contra matones |
| 3 | Hogwarts | Escobas contra oleadas de dementores |
| 4 | Los tres mundos mezclados | Plataformas cambiando de versión |

Antes de cada acto elegís personaje (Luca o Donna) y Bitsy te da un tutorial con las movidas de ese mundo.

### El acto 4

Podés cambiar de versión en cualquier momento, y cada una vence a un solo tipo de enemigo:

- **Plomero** — aplasta hongos saltándoles encima.
- **Batman** — tumba matones a piñas.
- **Hogwarts** — baja dementores con hechizos.

Los enemigos vienen mezclados, así que hay que ir cambiando de versión sobre la marcha hasta llegar al portal.

## Controles

| Tecla | Acción |
|---|---|
| ← → ↑ ↓ | Moverse (↑ ↓ cambian de carril en Gotham) |
| Z / espacio | Saltar · golpe en Gotham · hechizo en la escoba |
| X | Salto en Gotham · patronus · habilidad de la versión en el acto 4 |
| C | Giro especial en Gotham · cambiar de versión en el acto 4 |
| 1 2 3 | Elegir versión directo en el acto 4 |
| Enter | Pausa |

En celular aparecen botones en pantalla.

## Cómo se hizo

Toda la imagen del juego está generada con IA y el código lo escribió Claude a partir de nuestras indicaciones.

- **Personajes ("Nosotros")**: versiones de Luca y Donna para cada mundo, generadas con IA a partir de fotos y del sistema visual de Pixelados.
- **Sprites, fondos y tiles**: Gemini, con prompts que piden pixel art 16-bit, la paleta del juego y fondo magenta plano para poder recortarlos.
- **Animaciones**: GIFs generados con IA tomando la imagen fija del personaje como primer cuadro (regla clave: el primer cuadro siempre es la imagen original, para que no se deforme). Después se recortan, se quita el fondo magenta y se arman como hojas de sprites.
- **Interfaz (UI)**: cuatro hojas pedidas a Gemini en la misma conversación para que compartan estilo (HUD, teclas, paneles y botones). Como son pixel art de verdad, se redujeron a su grilla de píxel original para que se vean nítidas.
- **Programación**: un solo archivo HTML con canvas, sin dependencias. Las imágenes van embebidas adentro, por eso pesa ~4,5 MB.

### Prompts de referencia

Base usada para todas las animaciones (después se agrega qué hace el personaje):

> Animación en GIF de pixel art para un videojuego 2D. REGLA PRINCIPAL: el primer cuadro del GIF tiene que ser EXACTAMENTE la imagen de referencia adjunta, sin cambios de proporciones, colores, ropa, cara ni estilo. Todos los cuadros siguientes parten de ese personaje y solo cambian la pose; no lo deformes, no lo redibujes con otro estilo, no cambies su tamaño. Cámara fija, mismo encuadre en todos los cuadros, el personaje anima en el lugar. Vista de costado mirando a la derecha. Fondo magenta plano #FF00FF, sin sombras en el piso, sin texto. Pixel art nítido, sin suavizado. Entre 8 y 12 cuadros.

Inicio del pedido de la hoja de HUD a Gemini (las otras tres hojas se pidieron en la misma conversación, "con exactamente el mismo estilo"):

> Hoja de sprites de interfaz (HUD) para un videojuego retro en pixel art 16-bit, estilo arcade de los 90, contornos oscuros gruesos de 1 píxel (#0B0820), sombreado por bandas, sin antialiasing. Paleta del juego: índigo profundo #160F45 y #23196A, violeta #7B6CF0, lila claro #CBC4FF, amarillo #FFD23F, rojo #FF3358, verde neón #2DF58C, rosa #FF5FB8. Fondo MAGENTA PLANO #FF00FF…

## Estructura del repo

```
index.html                  el juego (última versión, v1.10)
versiones/                  versiones anteriores del prototipo (v1.0 a v1.10)
sprites/finales/hojas/      hojas de animación ya recortadas y sin fondo
sprites/finales/ui/         elementos de interfaz (corazones, teclas, paneles, botones…)
sprites/finales/bitsy/      Bitsy de cada mundo, limpias
sprites/originales/         lo que salió de la IA antes de procesar:
  animaciones-gif/          GIFs de animación tal como se generaron
  gemini/                   sprites, fondos, tiles y hojas de UI de Gemini
  gemini-original/          descargas originales sin recortar
  base/, sueltos/           imágenes base de los personajes y pruebas
```

## Versiones

- **v1.10** — segunda ronda de playtest: la puerta del castillo funciona como transición, bloques que sueltan corazones, acto 4 sin jefe (termina en el portal), botón para salir desde el mapa, dementores que arrancan más arriba.
- **v1.9** — cambios del primer playtest: el juego se ve dentro de una compu vieja, portada e historia nuevas, acto 1 más largo con entrada al castillo, Gotham solo con matones, salida por el portal en Hogwarts y ajustes del acto 4.
- **v1.8** — interfaz nueva generada con Gemini.
- **v1.7** — acto 4 con cambio de versión, jefe de tres modos, hongo y dementor animados.
- **v1.6** — Donna Harry Potter animada.
- **v1.5** — Luca Harry Potter animado, Bitsy nítida y tutorial antes de cada acto.
- **v1.4** — matones animados.
- **v1.3** — animaciones de Gotham y selector con las versiones de "Nosotros".
- **v1.2** — sprites de Gemini, acto 1 en dos etapas, matones, fondos nuevos.
- **v1.1 / v1.0** — primeras versiones jugables.
