# Escape rooms de mesa

Escape rooms para jugar en casa, en pantalla o en papel. Cada caso tiene dos archivos:

- **`index.html`**: el juego completo. Trae el expediente con todos los documentos y la *sala de investigación*, donde se prueban los códigos, se piden pistas y corre el cronómetro. Solo necesita un navegador.
- **`expediente.pdf`**: los mismos documentos, listos para imprimir y repartir en sobres.

## Casos

| Nº | Caso | Ambientación | Jugadores | Duración | Edad | Jugar | Imprimir |
|----|------|--------------|-----------|----------|------|-------|----------|
| 1 | El faro de Punta Sombra | Un faro de la costa gallega, 1957 | 1–4 | 60 min | 12+ | [Abrir](https://rovart.github.io/escape-rooms-de-mesa/casos/01-el-faro-de-punta-sombra/) | [PDF](casos/01-el-faro-de-punta-sombra/expediente.pdf) |
| 2 | El jarabe número siete | Una botica de pueblo, 1899 | 1–4 | 60 min | 12+ | [Abrir](https://rovart.github.io/escape-rooms-de-mesa/casos/02-el-jarabe-numero-siete/) | [PDF](casos/02-el-jarabe-numero-siete/expediente.pdf) |

## Cómo se juega

1. Abrid el enlace **Jugar** del caso, en el ordenador o en el móvil. También podéis descargar su `index.html` y abrirlo con el navegador sin conexión (salvo las fuentes, que vienen de Google Fonts).
2. Pulsad **Empezar el caso**. El cronómetro arranca y aparecen los primeros documentos.
3. Cada candado abierto da documentos nuevos. Algunos papeles sirven para más de un candado, así que conviene volver a ellos.
4. Cada candado tiene dos pistas y la solución. Solo cuentan si las abrís.

La partida se guarda en el navegador: podéis cerrar la página y seguir otro día. El botón **Reiniciar** la borra.

### En papel

1. Imprimid el `expediente.pdf` (cada caso dice en la portada si hace falta color o doble cara).
2. Separad las hojas por sobres: cada sobre empieza con una portada numerada.
3. Dejad a mano el `index.html` en un móvil para comprobar los códigos y pedir pistas. Abrid cada sobre solo cuando la sala lo indique.

Algunos casos tienen piezas para recortar o doblar. La portada del PDF dice qué material hace falta.

## Para crear un caso nuevo

- Cada caso va en su carpeta: `casos/NN-titulo-del-caso/`, con `index.html` y `expediente.pdf`.
- Antes de diseñar, leed [RECURSOS.md](RECURSOS.md): ahí están las mecánicas que ya se han usado, para que cada caso sea distinto. Al terminar, añadid las del caso nuevo.
- El PDF se genera desde el propio HTML, que tiene una versión de impresión:

  ```bash
  chromium --headless=new --no-pdf-header-footer --virtual-time-budget=20000 --print-to-pdf=expediente.pdf http://127.0.0.1:8000/casos/NN-titulo/index.html
  ```

  (con un servidor local en marcha, por ejemplo `python3 -m http.server 8000`, para que carguen las fuentes).
