# Mod Loader

[English](README.md) | [Türkçe](README.tr.md) | [Русский](README.ru.md) | [Español](README.es.md) | [Português (BR)](README.pt-BR.md) | [Français](README.fr.md) | [Polski](README.pl.md) | [Deutsch](README.de.md)

Un gestor de mods no oficial, hecho por la comunidad, para Cyberpunk 2077 en Windows. Versión 0.1.9 beta.

No lo hacen ni está afiliado a CD PROJEKT RED, Nexus Mods ni al equipo de NightCoop.

## Qué hace

- Instala mods desde archivos .zip, .rar y .7z. Suelta el archivo en la ventana o pulsa Instalar mod.
- Activa un mod copiando sus archivos a la carpeta del juego y lo desactiva borrando exactamente esos archivos. Los archivos sobrescritos se guardan y se devuelven.
- Avisa antes de que un mod sobrescriba un archivo de otro mod.
- Encuentra los mods que instalaste a mano y te deja importarlos.
- Reúne varias versiones de un mismo mod en una sola tarjeta, así se ve cuál es la actual.
- Comprueba e instala versiones de NightCoop desde la web oficial y verifica cada descarga con SHA-256.
- Explora y busca en Nexus Mods con filtros, etiquetas y desplazamiento infinito. Las cuentas gratuitas pueden instalar con enlaces nxm o desde la carpeta de descargas.
- Muestra qué requiere cada mod de Nexus y comparte tu lista de mods como perfil (un código o un archivo) para que otros instalen lo que les falta.
- Muestra los registros del juego, de los mods y del launcher, y los borra cuando se lo pides.
- Habla inglés, turco, ruso, español, portugués de Brasil, francés, polaco y alemán.
- Tiene temas del sistema, oscuro y claro.
- Instala mods FOMOD con su diálogo de opciones, comprueba CET, RED4ext, ArchiveXL y otros frameworks, y actualiza mods con Premium. ¿Dudas o ideas? Únete a nuestro [Discord](https://discord.gg/EaNcFyCEqP).
- Muestra qué mod reemplazó los archivos de qué mod, guarda una versión anterior de un mod actualizado para volver atrás, filtra la lista de mods, agrupa mods bajo tus propios encabezados e inicia el juego desde la barra lateral.
- Abre las páginas de descarga de Nexus dentro de la aplicación e instala el archivo con una barra de progreso, guarda las portadas de los mods como miniaturas para que la lista abra rápido y te deja arrastrar los mods a tu propio orden.
- Añade una página de gestor de descargas, perfiles entre los que puedes cambiar, un recorrido guiado en el primer arranque, una ventana de Nexus con botones de atrás y adelante que te lleva por los requisitos que faltan y una nueva pantalla de inicio.
- Descargas más estables, eliminación de mods más segura, portadas más grandes y algunas ayudas nuevas.
- Comparte tus mods con un enlace privado, controla el orden de carga del juego y mira las novedades tras cada actualización.
- Una barra de herramientas de mods más ordenada.
- Los grupos de mods se pueden borrar, conservan sus mods al cambiar de versión y los botones tienen iconos.
- Los mods con una actualización ahora se quedan en su grupo.
- El launcher ahora se llama Mod Loader, y al elegir un mod de otro grupo se borra la selección anterior.
- Los archivos separados de una página de Nexus quedan aparte, los mods se pueden renombrar y hay un botón Mostrar en la carpeta.
- Los mods con un archivo de programa (.exe) se instalan tras tu aprobación, la página de Descargas tiene nuevo aspecto y los avisos de actualización son más precisos.
- Los temas Night City, Crimson, Arctic, Rose y Matrix ahora se guardan, y la traducción automática envía las peticiones más despacio para que la bloqueen menos. Compartir por enlace también reintenta si el túnel no se abre. Los mods con nombres de archivo raros ya se descargan y se muestran los requisitos de cada archivo.
- Vuelve a funcionar compartir un perfil de mods con un código de 12 horas.
- Cambiar de perfil ya no congela la ventana y muestra el progreso.

## Instalación

1. Descarga el zip desde [Releases](https://github.com/This-null/cyberpunk-modloader/releases).
2. Descomprímelo y ejecuta el instalador.
3. Windows puede mostrar un aviso de SmartScreen porque el instalador no está firmado. Elige Más información y luego Ejecutar de todas formas.

## Privacidad

No se envía nada automáticamente. Los informes de error solo se guardan en tu ordenador. El launcher habla con la web de NightCoop y con Nexus Mods para listar y descargar mods. También lee el número de la última versión en GitHub para avisarte de actualizaciones. Puedes desactivarlo en Ajustes. Las notas de versión y las descripciones de los mods van a Google Translate solo si lo permites en Ajustes. Compartir un perfil en línea envía a nuestro servidor solo tu lista de mods (fuentes y versiones, sin archivos) y un ID aleatorio creado en tu ordenador, solo cuando pulsas el botón, y el código caduca a las 12 horas. Tu clave de API de Nexus se queda en el Administrador de credenciales de Windows de tu ordenador.

## Compilar desde el código

Necesitas Node 20 o superior, pnpm y Rust estable.

```
pnpm install
pnpm tauri dev
pnpm tauri build
```

## Licencia

MIT, consulta [LICENSE](LICENSE). Los archivos RAR se descomprimen con el código de UnRAR a través del paquete unrar, que tiene su propia licencia.

Usa los mods bajo tu propia responsabilidad y haz copia de tus partidas antes.
