# Monte Carlo Lab → Instalador de Windows (.exe)

Este proyecto usa **Electron** para envolver tu app web en un programa de escritorio real para Windows, con su propia ventana, icono y acceso directo de instalación (usando NSIS, el mismo sistema de instaladores de programas como VLC o Discord).

No necesitas cuenta de desarrollador ni pagar nada. Elige uno de los dos caminos:

---

## Opción A — Tienes una PC con Windows

1. Instala **Node.js** (LTS) desde https://nodejs.org si no lo tienes.
2. Descomprime esta carpeta.
3. Abre una terminal (PowerShell o CMD) dentro de la carpeta y ejecuta:
   ```bash
   npm install
   npm run dist
   ```
4. Cuando termine, el instalador queda en la carpeta `dist/`, con un nombre parecido a `Monte Carlo Lab Setup 1.0.0.exe`.
5. Comparte ese único archivo `.exe` con quien quieras. Al ejecutarlo, instala la app con acceso directo en el escritorio y el menú inicio.

---

## Opción B — No tienes PC con Windows (compilación gratis en la nube)

Usamos GitHub Actions para que una máquina Windows en la nube compile el `.exe` por ti. Es gratuito.

1. Crea una cuenta en https://github.com si no tienes.
2. Crea un repositorio nuevo (puede ser privado) y sube **todo el contenido de esta carpeta**, incluyendo la carpeta oculta `.github/` (asegúrate de que tu método de subida no la omita).
3. Ve a la pestaña **Actions** de tu repositorio. Si no arrancó solo, entra al flujo "Build Windows Installer" y dale clic en **Run workflow**.
4. Espera unos 3–5 minutos mientras compila.
5. Abre esa ejecución terminada y descarga el artefacto **MonteCarloLab-Windows-Installer** (viene comprimido en `.zip`; dentro está el `.exe`).
6. Ese `.exe` ya lo puedes compartir con cualquier persona.

---

## Nota sobre la advertencia de Windows ("Editor desconocido")

Windows puede mostrar una advertencia de SmartScreen la primera vez que alguien abra tu instalador, porque no está firmado digitalmente con un certificado de editor (eso cuesta dinero, ~$100–300/año, y es opcional). Quien lo instale puede continuar con **"Más información" → "Ejecutar de todas formas"**. Esto es normal para apps pequeñas distribuidas de forma independiente y no impide que funcione.

---

## Actualizar la app más adelante

Si cambias algo en la app, solo reemplaza `www/index.html` con la versión nueva y repite el paso de compilación (Opción A o B). Todo el cálculo de la simulación sigue corriendo 100% en la computadora de quien la use.
