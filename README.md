# Streamer Effects

Tus espectadores canjean puntos del canal de Twitch y el efecto aparece en tu pantalla, encima del juego, y en OBS.

**[Descargar para Windows](https://github.com/fernandovargaslfgv-prog/streamer-effects/releases/latest/download/Streamer-Effects-Setup.exe)** (gratis, Windows 10 u 11 de 64 bits)

![Pantalla de efectos](captura.png)

## Qué puedes hacer

- Usar los efectos incluidos: seis flashes, terremoto, borracho, cristal roto, tinta, niebla, araña, discoteca, modo espejo y más.
- Subir tus propios vídeos (WebM o MP4), GIF e imágenes. Los vídeos pueden sonar.
- Llenar la pantalla de miras iguales a la tuya con tu código de Valorant.
- Poner hasta 10 opciones en un mismo canje para que salga una al azar.
- Hacer que un canje pulse una tecla o te deje unos segundos sin ratón o teclado. Viene apagado; se activa en Ajustes.

## Cómo empezar

**[Tutorial paso a paso, con capturas](TUTORIAL.md)**. En resumen:

1. Descarga el instalador y ábrelo. Todavía no está firmado, así que Windows puede avisar de que no lo reconoce: pulsa **Más información** y **Ejecutar de todas formas**.
2. Pulsa **Conectar** y acepta en Twitch. Necesitas un canal con puntos del canal (afiliado o socio).
3. Crea las recompensas en Twitch. En **Recompensas** elige una y añade sus efectos.
4. En **OBS**, crea el enlace y pégalo en una fuente de navegador de 1920 × 1080. Hace falta OBS 31 o posterior.
5. Para que el chat vea Terremoto, Borracho, Discoteca, Cristal roto y Modo espejo igual que tú, conecta OBS en esa misma pantalla con la contraseña de su servidor WebSocket. Durante esos segundos el directo enseña tu pantalla entera; la imagen va de la app a OBS dentro de tu ordenador. La contraseña se guarda cifrada en tu ordenador.

Juega en ventana sin bordes para que los efectos se vean encima del juego.

## Antes de usarlo

- **Destellos:** las flashes llenan la pantalla de luz y la discoteca late con la música. Avisa a tu público si alguien puede ser sensible.
- **Juegos en línea:** cada juego tiene sus normas sobre programas que pulsan teclas o bloquean controles. Revísalas antes de activar esa parte.
- **Tus datos:** la aplicación se conecta a `overlay.oharanexus.xyz`, que guarda la autorización de Twitch cifrada, tus canjes y los archivos que subas. Los efectos que mueven la pantalla se hacen en tu ordenador y esa imagen no se envía.

## Actualizar

Descarga la última versión con el mismo botón e instálala encima. Tus ajustes se conservan. Los cambios de cada versión están en [Releases](https://github.com/fernandovargaslfgv-prog/streamer-effects/releases).

¿Algo falla? Cuéntalo en [Issues](https://github.com/fernandovargaslfgv-prog/streamer-effects/issues).

Streamer Effects no está afiliado a Twitch ni a OBS.
