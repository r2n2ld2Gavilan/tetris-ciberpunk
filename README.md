# 🟦 Tetris Ciberpunk Responsive

Juego tipo Tetris desarrollado en un solo archivo con HTML, CSS, Bootstrap 5 por CDN, Font Awesome por CDN y JavaScript puro.

## Características

- Tablero clásico de 10 × 20.
- Siete tetrominós: I, O, T, L, J, S y Z.
- Colisiones, apilamiento, eliminación de líneas y puntaje.
- Temporizador con partidas de 2, 3 o 5 minutos.
- Dificultades: fácil, normal, difícil y extrema.
- Selección de tipos de figuras y paleta de colores.
- Controles de teclado, botones táctiles y mouse.
- Diseño oscuro ciberpunk, centrado y responsive.
- Sin API Keys, sin `.env`, sin `npm` y sin llamadas `fetch`.

## Controles

- `←` y `→`: mover.
- `↓`: bajar una posición.
- `Z` y `X`: rotar.
- `Espacio`: caída rápida.
- `P`: pausar o continuar.
- Mouse/táctil: arrastrar lateralmente para mover y pulsar sobre el tablero para rotar.

## Ejecutar localmente

Abre `index.html` directamente en el navegador. También puedes usar la extensión Live Server de Visual Studio Code.

## Publicar en GitHub Pages

1. Crea un repositorio público en GitHub.
2. Sube `index.html` y este `README.md` a la rama `main`.
3. Ve a **Settings > Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`.
6. Guarda y espera a que GitHub muestre la URL pública.

URL de ejemplo:

`https://tu-usuario.github.io/tu-repo-tetris`

## Publicar en Vercel

1. Entra a Vercel e inicia sesión con GitHub.
2. Selecciona **Add New > Project**.
3. Importa el repositorio.
4. Deja el proyecto como sitio estático, sin comando de compilación.
5. Presiona **Deploy**.

URL de ejemplo:

`https://tu-proyecto-tetris.vercel.app`

## Estructura

```text
tetris-ciberpunk/
├── index.html
├── README.md
├── documentacion-tetris-ciberpunk.pdf
└── assets/
```

La carpeta `assets/` queda disponible para sonidos o imágenes futuras, aunque la versión actual no necesita archivos externos propios.
