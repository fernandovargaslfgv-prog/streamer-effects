# Cómo configurar Streamer Effects

Tu chat canjea puntos del canal y el efecto sale en tu pantalla y en el directo. Se configura una sola vez.

**[Descargar para Windows](https://github.com/fernandovargaslfgv-prog/streamer-effects/releases/latest/download/Streamer-Effects-Setup.exe)**

![Una partida agrietada por el efecto terremoto](tutorial/terremoto.webp)

## Instala la app y conecta tu Twitch

Necesitas Windows 10 u 11 de 64 bits, OBS 31 o más nuevo y un canal con puntos del canal, es decir, afiliado o socio.

1. Descarga el instalador y ábrelo.
1. Si Windows dice que no lo reconoce, pulsa **Más información** y luego **Ejecutar de todas formas**. Pasa porque el programa aún no tiene firma.
1. Abre la app y pulsa **Conectar**. Se abre el navegador.
1. Comprueba que el código del navegador es el mismo que el de la app y acepta.

¿Ya tenías una versión anterior? Instala la nueva encima. Tus ajustes se conservan.

![Pantalla Conecta tu Twitch con el botón Conectar](tutorial/conectar.webp)

## Pon efectos en tus recompensas

1. Crea la recompensa en Twitch, en tu panel de creador, dentro de los puntos del canal. Ponle el nombre y el precio que quieras.
1. En la app, abre **Recompensas**. Si no aparece, pulsa **Actualizar de Twitch**.
1. Elígela a la izquierda y pulsa **Añadir efecto**.
1. Toca los efectos que quieras y pulsa **Listo**. Se guarda solo.
1. Pulsa **Probar** para verlo sin gastar puntos.

Con un solo efecto sale siempre ese. Con varios, hasta 10, sale uno al azar.

Para quitar uno, pulsa la **X** que tiene debajo. Para cambiar su duración o su sonido, toca su imagen.

En **Efectos** también puedes subir tus propios GIF, imágenes y vídeos.

![Recompensa Sorpresa con Terremoto, Borracho y Discoteca](tutorial/recompensas.webp)

![Lista de efectos para añadir](tutorial/anadir.webp)

## Pon el enlace en OBS

Con esto tu directo enseña los efectos.

1. En la app, abre **OBS**, pulsa **Crear enlace** y cópialo. Solo se muestra una vez.
1. En OBS, en Fuentes, pulsa **+** y elige **Navegador**.
1. Pega el enlace en **URL** y pon el tamaño de tu escena, normalmente 1920 de ancho y 1080 de alto.
1. Deja esa fuente arriba del todo.

> **No enseñes ni compartas el enlace.** Si se te escapa en directo, pulsa «Crear enlace nuevo» y cámbialo en OBS.

![Pantalla OBS de la app con los dos apartados](tutorial/obs.webp)

## Haz que el chat lo vea igual que tú

Terremoto, Borracho, Discoteca, Cristal roto y Modo espejo mueven la imagen del juego. Para que también se mueva en el directo:

1. Abre OBS y ponte en la escena donde sale el juego.
1. En OBS, abre **Herramientas** y luego **Ajustes del servidor WebSocket**.
1. Marca **Habilitar servidor WebSocket**, pulsa **Mostrar información de conexión** y copia la contraseña.
1. En la app, en **OBS**, pégala y pulsa **Conectar con OBS**. El puerto se deja en 4455.

### Así deben quedar las fuentes en OBS, de arriba abajo

1. Navegador: el enlace del paso anterior
1. Tu cámara y tus alertas
1. Streamer Effects (pantalla): la crea la app, no la borres
1. Tu juego

> **Mientras dura el efecto, el directo enseña tu pantalla entera.** Cierra o aparta lo que no quieras que se vea encima del juego.

![La app conectada con OBS](tutorial/obs-conectado.webp)

## Estate quieto, con tarjeta roja

Sale una tarjeta roja, suena el pitido y te quedas sin ratón, sin teclado o sin los dos durante unos segundos.

> **Léelo antes de encenderlo.** Algunos juegos no permiten programas que toquen tus controles. Riot, por ejemplo, puede suspender cuentas de Valorant. Si lo usas, es bajo tu responsabilidad.

1. En **Ajustes**, en «Acciones en el juego», pulsa **Encender**. Viene apagado.
1. En tu recompensa pulsa **Añadir efecto**, baja hasta **En tu juego** y elige qué bloquear.
1. Toca su imagen para cambiar la duración, el aviso o el volumen del pitido.

El bloqueo dura 15 segundos como máximo. Si necesitas recuperar el control antes, pulsa Ctrl + Alt + Supr.

![Tarjeta roja con una mano y el texto ¡Quieto! encima de una partida](tutorial/tarjeta-roja.webp)

![Ajustes de Quieto del todo con tarjeta roja y pitido](tutorial/quieto.webp)

## Llena la pantalla con tu mira

1. En Valorant, abre **Ajustes**, **Mira**, y usa **Exportar código de perfil**.
1. En la app, añade **Miras falsas** a una recompensa y toca su imagen.
1. Pega el código. Todas las miras saldrán como la tuya.

Este efecto solo dibuja encima de la pantalla: no toca el juego ni tus controles.

![Ajustes de Miras falsas con un código de mira](tutorial/miras.webp)

## Si algo falla

**No veo los efectos encima del juego**  
Pon el juego en ventana sin bordes. Mira también en Ajustes que la pantalla de los efectos sea la del juego.

**Yo lo veo, pero el chat no**  
Revisa que la fuente Navegador esté visible y arriba en la escena que estás emitiendo. Si solo falla el movimiento, pulsa Comprobar en la pantalla OBS.

**Dice que no hay ninguna captura del juego**  
Ponte en OBS en la escena donde sale el juego, comprueba que la captura llena la pantalla y pulsa Comprobar.

**OBS no acepta la contraseña**  
Cópiala otra vez desde Mostrar información de conexión. No es la contraseña de Twitch.

**El chat no oye la música ni el pitido**  
El sonido sale por tu ordenador. OBS tiene que capturar el audio del escritorio, no solo el del juego.

**El juego va más lento durante un efecto**  
En Ajustes, en «Mover la imagen del juego», elige Usar modo ligero. Los efectos salen solo como dibujos.

**Los canjes no llegan**  
Abajo debe poner «Efectos encendidos». Si sigue igual, en Ajustes desconecta Twitch y vuelve a conectarlo; después tendrás que crear otro enlace para OBS.

**Quiero pararlo todo ya**  
Pulsa Parar y apagar, abajo en la app.

Las flashes y la discoteca llenan la pantalla de luz. Avisa en tu canal, porque pueden afectar a personas fotosensibles.

¿Sigue fallando? Cuéntalo en [la página de incidencias](https://github.com/fernandovargaslfgv-prog/streamer-effects/issues). Las capturas son de la versión 1.1.0 con un canal de ejemplo.
