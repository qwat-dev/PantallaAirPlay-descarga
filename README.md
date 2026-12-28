# Pantalla AirPlay para Android

Usa tu tablet Android como segunda pantalla inalámbrica del Mac, y manéjalo tocando la tablet o con el **S Pen**.

> **Proyecto de código abierto.** Es una versión modificada de [android-airplay-server](https://github.com/jqssun/android-airplay-server) v0.0.36, de [jqssun](https://github.com/jqssun) y colaboradores, con la misma licencia [GPLv3](LICENSE). No es la app original ni tiene relación con su autor.

## Descarga directa (última versión)

**[Descargar pantalla-airplay.apk](https://github.com/qwat-dev/PantallaAirPlay-descarga/releases/latest/download/pantalla-airplay.apk)**

La versión, el tamaño y la huella **SHA-256** de cada publicación están en la [página de la última versión](https://github.com/qwat-dev/PantallaAirPlay-descarga/releases/latest).

## Requisitos
- **Android 6 o superior**, de 64 bits (arm64). Probada en una Samsung Tab S9 FE.
- Un Mac con **Duplicar pantalla**. Probada con macOS 27.2.
- El Mac y la tablet en la misma red Wi-Fi.

## Cómo instalar en Android / Samsung
1. Pulsa el enlace de descarga superior para bajar `pantalla-airplay.apk`.
2. Abre el archivo descargado desde tus notificaciones o la app **Mis archivos → Descargas**.
3. Si Android lo solicita, permite **Instalar apps desconocidas** para tu navegador o gestor de archivos.
4. Pulsa **Instalar** y abre **Pantalla AirPlay**.

*(Si ya tienes una versión anterior instalada, se actualiza encima conservando tus ajustes.)*

## Cómo extender el escritorio del Mac
1. Abre la app en la tablet.
2. En el Mac: Centro de control → **Duplicar pantalla** → **Pantalla AirPlay**.
3. Si el Mac pregunta qué mostrar, elige **Extender pantalla**.

Al conectar, macOS pasa su sonido a la tablet. Para oírlo en el Mac, elige sus altavoces en Centro de control → **Sonido**.

## Control táctil (opcional)
Para manejar el Mac desde la tablet hace falta un programa en el Mac, que también deja el sonido en sus altavoces. Se instala con la app Terminal:

1. Instala las herramientas de Apple con `xcode-select --install`.
2. Descarga el [código fuente](https://github.com/qwat-dev/PantallaAirPlay-descarga/releases/latest/download/pantalla-airplay-codigo-fuente.tar.gz) y ábrelo: queda en una carpeta dentro de Descargas.
3. Escribe `zsh `, con un espacio al final, arrastra a la ventana el archivo `mac/instalar.sh` de esa carpeta y presiona Intro.
4. Conecta la tablet. Si el Mac y la tablet muestran el mismo número, acéptalo en el Mac.
5. Da el permiso que pide: Ajustes del Sistema → Privacidad y seguridad → Accesibilidad → **Pantalla AirPlay**.

| En la tablet | En el Mac |
|---|---|
| Tocar | Clic. Dos veces seguidas, doble clic |
| Deslizar uno o dos dedos | Desplazar la página |
| Mantener presionado y soltar, o tocar con dos dedos | Clic derecho |
| Mantener presionado y deslizar | Arrastrar: mover ventanas o elegir texto |
| S Pen | Mouse preciso: mueve el puntero sin tocar y aprieta al tocar |
| Botón del S Pen | Clic derecho, tanto al tocar como en el aire |
| Tocar con tres dedos | Muestra los botones de la app |

Para quitar el programa, repite el paso 3 y agrega `quitar` al final.

## Código fuente y licencia
Junto a cada APK está su [código completo](https://github.com/qwat-dev/PantallaAirPlay-descarga/releases/latest/download/pantalla-airplay-codigo-fuente.tar.gz), con los pasos para compilarlo en `COMPILAR.md`. Puedes usarlo, estudiarlo, modificarlo y compartirlo según la [GPLv3](LICENSE). Se entrega sin garantía.

Si encuentras un error o quieres proponer un cambio, [abre un aviso](https://github.com/qwat-dev/PantallaAirPlay-descarga/issues).

Usa [UxPlay](https://github.com/FDH2/UxPlay) para recibir la pantalla, [FFmpeg](https://ffmpeg.org) para el sonido y [Next Player](https://github.com/anilbeesetti/nextplayer) para los videos.

## Privacidad
- [Política de privacidad](PRIVACY_POLICY.md)

AirPlay, Mac y macOS son marcas de Apple Inc. Esta app no está asociada a Apple ni cuenta con su respaldo.
