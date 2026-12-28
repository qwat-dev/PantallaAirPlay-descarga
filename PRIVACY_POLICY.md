# Política de Privacidad — Pantalla AirPlay

**Aplicación:** Pantalla AirPlay (`cl.qwat.pantallaairplay`) y su programa opcional para Mac, un proyecto de código abierto
**Última actualización:** 28 de diciembre de 2026

---

## 1. Qué pasa con tus datos
**El proyecto no recibe ningún dato tuyo.**

- **Sin servidores:** la imagen y el sonido van de tu Mac a tu tablet por tu red local.
- **Sin grabaciones:** la app muestra la pantalla del Mac, pero no la graba.
- **Sin publicidad ni rastreo:** no tiene anuncios, cuentas de usuario ni analítica.
- **Control táctil:** los toques van cifrados de la tablet al Mac, por la misma red. El programa para Mac los convierte en movimientos y clics del mouse, y no los guarda.

Puedes comprobarlo en el [código fuente](https://github.com/qwat-dev/PantallaAirPlay-descarga/releases/latest/download/pantalla-airplay-codigo-fuente.tar.gz).

## 2. Qué se guarda, y dónde
- **En la tablet:** tus ajustes, la clave que identifica a la tablet, la clave de cada Mac emparejado y un registro técnico con las conexiones. El registro sale de la tablet solo si tú lo compartes desde la app.
- **En el Mac, si instalas el programa:** la lista de tablets emparejadas.

Android no incluye estos datos en sus copias de seguridad.

## 3. Cuándo usa internet
La app no lo necesita. Hay una sola excepción, **apagada de fábrica**: «Aceptar videos por enlace». Si la enciendes, el equipo que transmite puede entregarle una dirección de internet, que la app abre para reproducir ese video.

## 4. Permisos de Android
- **Red local, red y Wi-Fi:** para que el Mac encuentre la tablet y le envíe la imagen.
- **Notificaciones** (opcional): para avisar que la app está lista y abrirla con un toque.
- **Mostrar sobre otras apps** (opcional): para que la pantalla aparezca sola cuando el Mac se conecta.
- **Inicio con el equipo y segundo plano:** para estar lista sin abrirla cada vez.

La app **no pide** cámara, micrófono, ubicación, contactos ni acceso a tus archivos.

## 5. Cómo borrar tus datos
- **En la tablet:** desinstala la app, o borra su almacenamiento en los ajustes de Android.
- **En el Mac:** ejecuta `mac/instalar.sh quitar`. Borra el programa, la lista de tablets y su permiso.

## 6. Preguntas y cambios
Pregunta lo que necesites en los [avisos del proyecto](https://github.com/qwat-dev/PantallaAirPlay-descarga/issues); son públicos, así que no pongas datos personales. Si esta política cambia, la versión nueva quedará aquí con su fecha.
