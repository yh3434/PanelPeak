<p align="center"><a href="../README.md">简体中文</a> &nbsp;·&nbsp; <a href="../guides/zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <a href="../guides/en.md">English</a> &nbsp;·&nbsp; <a href="../guides/ja.md">日本語</a> &nbsp;·&nbsp; <a href="../guides/ko.md">한국어</a> &nbsp;·&nbsp; <a href="../guides/fr.md">Français</a> &nbsp;·&nbsp; <b>Español</b> &nbsp;·&nbsp; <a href="../guides/ru.md">Русский</a></p>

<img width="100%" src="../media/es/cover.png" alt="PanelPeak · Control de pantallas para Mac">

<p align="center"><a href="https://panelpeak.pages.dev/es/">PanelPeak ↗</a> &nbsp;·&nbsp; <a href="https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/PanelPeak-0.9.1-Universal.zip">↓ Descargar ZIP Universal</a> &nbsp;·&nbsp; <a href="https://github.com/yh3434/PanelPeak/releases/tag/v0.9.1">v0.9.1</a> &nbsp;·&nbsp; <a href="https://panelpeak.pages.dev/es/download/">Instalación</a> &nbsp;·&nbsp; <a href="#license">Compra y activación</a></p>

# PanelPeak · Control de pantallas para Mac

Ajusta el brillo, el tamaño del texto y la frecuencia de cada pantalla desde la barra de menús. Si no confirmas el nuevo modo en 15 segundos, se restaura el anterior.

**Beta pública 0.9.1 (91)** · macOS 13.0+ · Chip de Apple e Intel · 8 idiomas

**7 días de prueba gratis · Pago único de 29 CNY · Un solo pago por Mac**

> Firma ad hoc, sin notarización de Apple. Lee las instrucciones antes de abrir la app. [Guía de seguridad de Apple](https://support.apple.com/es-es/102445)
>
> La versión Universal es para macOS 13 o posterior. El cambio y la recuperación de modos virtuales se probaron en chips de Apple. En Intel solo se verificó la compilación. Faltan pruebas físicas de retroiluminación, DDC/CI, HDR y adaptadores.

## 0.9.1 · Vuelve al modo normal sin reiniciar

Se corrigió un error que podía activar el «Modo seguro» tras cerrar la app normalmente. Si el cierre es inesperado, la automatización y los controles de hardware se siguen poniendo en pausa.

Si el aviso aparece tras actualizar, abre «Panel rápido» en la barra de menús y pulsa «Volver al modo normal». El botón también está en la parte superior de la ventana principal. Se conservan las pantallas virtuales, las resoluciones y la pausa manual de las reglas.

> ¿Usas un Mac mini a distancia? Al cerrar la versión anterior, también se cierran sus pantallas virtuales. Asegúrate de tener otra conexión o acceso directo al Mac antes de cerrar y sustituir la app.

## Así es PanelPeak

Capturas de la app para Mac con pantallas y valores de ejemplo.

<p align="center"><img width="45%" src="../media/es/home.png" alt="Panel rápido"> &nbsp; <img width="45%" src="../media/es/dark.png" alt="Panel rápido ◐"></p>

**Panel rápido** · Arrastra desde el icono de la barra de menús para probar el brillo. Suelta para aplicarlo o pulsa el número para escribir un valor exacto.

**Regla de texto** · Compara la misma línea a dos tamaños. Guarda dos modos favoritos para alternar entre ellos.

<img width="100%" src="../media/es/modes.gif" alt="Panel rápido · Regla de texto · ¿Mantener el cambio?">

### Disposición y duplicado

Arrastra las pantallas para ver por dónde pasa el puntero. Prueba la disposición o la duplicación antes de confirmarla.

<img width="100%" src="../media/es/layout.png" alt="Disposición y duplicado">

### Espacios y reglas

Guarda ajustes distintos para casa y la oficina. Al reconectar, revisa las pantallas reconocidas y qué va a cambiar.

<img width="100%" src="../media/es/desks.png" alt="Espacios y reglas">

### Pantallas virtuales

Crea un escritorio independiente para compartir o presentar. Prueba a duplicar una pantalla HiDPI virtual en un monitor secundario compatible.

<img width="100%" src="../media/es/virtual.png" alt="Pantallas virtuales">

## Guías

[Ajustar el brillo externo](https://panelpeak.pages.dev/es/guides/brightness/) · [Ampliar el texto con nitidez](https://panelpeak.pages.dev/es/guides/hidpi/) · [Crear una pantalla virtual](https://panelpeak.pages.dev/es/guides/virtual/) · [Recuperar el modo anterior](https://panelpeak.pages.dev/es/guides/recovery/)

**Recuperar el modo anterior** · Durante la prueba pulsa Esc o «Revertir». Si la pantalla se queda en negro, deja los cables conectados y espera a que terminen los 15 segundos. Si ves la barra de menús, haz clic derecho en el icono y elige «Recuperar». Revisa las pantallas y el historial en «Diagnóstico y recuperación» antes de restaurar. Abre la app manteniendo Mayús para pausar la automatización y los controles físicos. El temporizador solo protege ciertos ajustes. Revisa la alimentación, la entrada y los cables del monitor. Cuando la imagen se vea bien, pulsa «Volver al modo normal» en «Panel rápido». Si no se pueden leer los ajustes, restaura una copia o importa un archivo de ajustes válido primero.

## Descargar e instalar PanelPeak

[PanelPeak-0.9.1-Universal.zip](https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/PanelPeak-0.9.1-Universal.zip) · 6880967 bytes · [SHA256SUMS.txt](https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/SHA256SUMS.txt) · [Notas de versión](https://github.com/yh3434/PanelPeak/releases/tag/v0.9.1)

SHA-256  `0b14060f6fc4f84976f61826c8f3c03f504535e1543b7f17b702d19e6a32d5d8`

Guarda el ZIP y el archivo de verificación juntos. Abre Terminal en esa carpeta y ejecuta el comando. Busca OK junto al nombre. Si falla, detén la instalación.

```sh
shasum -a 256 -c SHA256SUMS.txt
```

1. Verifica el origen y el SHA-256. Antes de actualizar, exporta los ajustes, cierra la versión anterior y conserva una copia.
2. Descomprime el ZIP y mueve PanelPeak a Aplicaciones. Al no tener firma Developer ID ni certificación de Apple, macOS puede bloquear la apertura. Lee las indicaciones de Apple y no lo abras si dudas del origen. [Guía de seguridad de Apple](https://support.apple.com/es-es/102445)
3. Pulsa el icono de pantalla en la barra de menús. Comprueba las pantallas y modos disponibles antes de iniciar la prueba.

Concede permisos según sea necesario. La imagen dentro de imagen y la transmisión pueden requerir grabación de pantalla y algunas teclas, accesibilidad. El audio por software requiere macOS 14.2 y una salida compatible. La extensión del centro de control requiere macOS 26.

Los modos físicos dependen de macOS y la conexión. HiDPI virtual añade opciones a algunos monitores secundarios. Esta versión no modifica EDID ni firmware, no fuerza RGB o VRR ni eleva XDR más allá del límite del sistema.

<a id="license"></a>

## Compra y activación

**Pago único de 29 CNY · Un solo pago por Mac**

Las 168 horas empiezan al pulsar «Probar gratis 7 días» en «Compra y activación». No hay renovación automática.

1. Prueba tu monitor, cable y base de conexión. Para comprar, pulsa «Escribir para comprar», revisa el identificador y envía el correo.
2. Espera las instrucciones de pago por correo. Tras la confirmación manual, recibirás el código en la misma dirección. No pagues dos veces.
3. Pega el código completo en la app y pulsa «Activar». La verificación se realiza sin conexión en el Mac. Guarda el correo y el número de pedido.

Al acabar la prueba conservas los ajustes y puedes recuperar pantallas y detener tareas. Usa «Recuperar o transferir» con el número de pedido si pierdes el código o cambias de Mac. El traslado es manual tras desactivar el equipo anterior.

## Privacidad

Los ajustes, espacios de trabajo y registros de prueba y activación se guardan en este Mac. El código es un resumen específico del producto. El correo de compra no incluye el número de serie original.

El vendedor recibe tu dirección y mensaje al enviar el correo. Los registros de pedido y dispositivo sirven para verificar pagos, reemitir códigos y hacer traslados. Responde al correo original si tienes dudas sobre tus datos o tu pedido.

[Privacidad](https://panelpeak.pages.dev/es/privacy/)

## Informar de un problema

Los informes de GitHub son públicos. Elimina correos, identificadores, pedidos, códigos y registros o capturas sin anonimizar.

[Informar de un problema](https://github.com/yh3434/PanelPeak/issues/new/choose)
