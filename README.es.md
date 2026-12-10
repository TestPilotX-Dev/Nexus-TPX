<p align="center">
  <img src="assets/hero-es.jpg" alt="Nexus TPX: Atmosphère, extendido. Instala y juega tus juegos de Switch desde una memoria USB o un disco duro." width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/TestPilotX-Dev/Nexus-TPX?include_prereleases&style=for-the-badge&label=versi%C3%B3n&labelColor=15111C&color=DF204D" alt="Última versión"></a>
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/TestPilotX-Dev/Nexus-TPX/total?style=for-the-badge&label=descargas&labelColor=15111C&color=DF204D" alt="Descargas"></a>
  <a href="#-licencia"><img src="https://img.shields.io/badge/licencia-GPL--2.0-39384A?style=for-the-badge&labelColor=15111C" alt="Licencia: GPL-2.0"></a>
  <a href="https://discord.gg/Q4bS9faTJA"><img src="https://img.shields.io/badge/Discord-entra-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=15111C" alt="Entra a nuestro Discord"></a>
</p>

<p align="center">
  <a href="README.md">English</a> · <b>Español</b>
</p>

<p align="center">
  <b>Nexus TPX</b> es Atmosphère con la capa USB de Nexus, hecho por TestPilotX.<br>
  Instala tus juegos en una memoria USB o en un disco duro externo y juégalos desde el HOME, como cualquier otro juego.
</p>

## ¿Qué es Nexus TPX?

<p align="center">
  <img src="assets/layers-es.jpg" alt="Tres capas: Atmosphère, el código oficial de una versión exacta; la capa USB de Nexus, de TR4UNEXUS, su creador original; y encima Nexus TPX, con arreglos, pantallas de error y actualizaciones." width="100%">
</p>

Nexus TPX junta tres cosas:

- **Atmosphère en el centro.** Cada versión se compila desde el código oficial de Atmosphère de una versión concreta y funciona con las mismas versiones del sistema.
- **La capa USB de Nexus.** El soporte para memorias USB y discos duros viene de [Nexus](https://github.com/TR4UNEXUS/Nexus-Atmosphere), de TR4UNEXUS, y funciona como en Nexus: los juegos se cargan con el Loader de Nexus, que es lo que permite abrirlos desde un disco.
- **Nexus TPX encima.** Arreglos y mejoras a la capa USB, pantallas de error que explican qué pasó y nuestro propio logo al arrancar. Además, sacamos una versión nueva con cada actualización de Atmosphère.

El nombre de cada versión dice qué trae. Por ejemplo, `v1.12.2-tpx.1` es la primera versión de Nexus TPX sobre Atmosphère 1.12.2.

## ✨ Funciones

<table>
<tr>
<td width="50%" valign="top">

### 💾 Juegos desde USB o disco duro

Instala tus juegos en una memoria USB o en un disco duro externo. Aparecen en el HOME con una pequeña insignia USB y abren como cualquier otro juego. Tu microSD queda libre para todo lo demás.

</td>
<td width="50%" valign="top">

### 🧰 Nexus Manager

Instala y administra los juegos de tu disco desde la misma consola. Se compila desde su código y se actualiza junto con Nexus TPX, nunca por su cuenta.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⏏️ Expulsión segura

Un overlay de Ultrahand muestra el estado de tu disco y lo expulsa de forma segura antes de desconectarlo.

</td>
<td width="50%" valign="top">

### 🩺 Pantallas de error que ayudan

Si algo se cierra, Nexus TPX te dice qué fue y qué hacer, en español o en inglés. En pantalla siguen los datos clave de la pantalla de Atmosphère y la versión exacta de Nexus TPX.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔄 Siempre con el Atmosphère más reciente

Cuando Atmosphère saca una actualización, Nexus TPX saca una versión hecha sobre ella. Conservas todo lo de esta lista.

</td>
<td width="50%" valign="top">

### 🏷️ Fácil de reconocer

Nexus TPX muestra su propio logo al arrancar (con fusee, o en hekate con la línea `logopath=` de abajo), y en Configuración de la consola › Consola aparece `23.5.0|AMS 1.12.2+TPX|E`: la versión de Atmosphère, con nuestra etiqueta al lado.

</td>
</tr>
</table>

## ✅ Todo Atmosphère, y más

| | Atmosphère | Nexus TPX |
| :-- | :--: | :--: |
| Compilado desde el código oficial de Atmosphère | ✅ | ✅ |
| Funciona con las mismas versiones del sistema | ✅ | ✅ |
| Actualizado con cada versión de Atmosphère | ✅ | ✅ |
| Jugar desde una memoria USB o un disco duro | — | ✅ |
| Instalar juegos en tu disco desde la consola | — | ✅ |
| Overlay para expulsar el disco de forma segura | — | ✅ |
| Pantallas de error con los pasos a seguir, en español e inglés | — | ✅ |

## 🩺 Cuando algo sale mal

<p align="center">
  <img src="assets/error-screen-es.jpg" alt="La pantalla de error de Nexus TPX: el juego se cerró, tres pasos para arreglarlo y el código de error, el programa, el firmware, la versión y los registros." width="85%">
</p>

La pantalla dice qué se cerró (un juego, el HOME, una app de homebrew, un módulo del sistema o la función USB) y los pasos que casi siempre lo arreglan. También muestra el código de error, el programa, el firmware, la versión exacta de Nexus TPX y los registros principales, así que con una foto basta para pedir ayuda. El informe completo se guarda en `atmosphere/fatal_reports/`.

## 🎮 Requisitos

| | |
| :-- | :-- |
| **Consola** | Una Nintendo Switch que pueda correr custom firmware |
| **Bootloader** | [hekate](https://github.com/CTCaer/hekate) o [NX ARTEMIS](https://github.com/TestPilotX-Dev/NX-ARTEMIS) |
| **Versión del sistema** | Hasta la que indica cada versión. Atmosphère 1.12.2 funciona hasta la 23.5.0. |
| **Disco** | Una memoria USB, o un disco duro o SSD externo, en exFAT. FAT32 también sirve si ningún archivo pasa de 4 GB. NTFS no funciona. |
| **Corriente** | Un disco duro de escritorio de 3.5" necesita su propia fuente de corriente. |
| **Expulsión segura** | [Ultrahand](https://github.com/ppkantorski/Ultrahand-Overlay), para usar el overlay que expulsa el disco. |

## ⬇️ Descarga

<a href="../../releases/latest"><img src="https://img.shields.io/badge/Descargar-%C3%BAltima%20versi%C3%B3n-DF204D?style=for-the-badge&labelColor=15111C" alt="Descargar la última versión"></a>

Descarga `nexus-tpx-<versión>.zip` de la [última versión](../../releases/latest). Trae todo: Nexus TPX, Nexus Manager y el overlay para expulsar el disco. Cada versión dice qué trae de nuevo y hasta qué versión del sistema funciona.

## 🛠️ Instalación

<p align="center">
  <img src="assets/steps-es.jpg" alt="Tus juegos desde USB en 3 pasos: instala Nexus TPX en tu microSD, conecta tu disco y juega desde el HOME." width="100%">
</p>

1. **Instala Nexus TPX en tu microSD.**
   - Descomprime el `.zip` en la raíz de tu microSD y combina las carpetas.
   - Enciende la función USB: abre (o crea) `atmosphere/config/system_settings.ini` y agrega estas dos líneas en la sección `[atmosphere]`:
     ```ini
     [atmosphere]
     enable_usb_content = u8!0x1
     enable_usb_content_route = u8!0x1
     ```
   - ¿Vienes de Nexus? Borra `atmosphere/kips/nexus-loader.kip` y, si usabas un pack con HOC, también `atmosphere/kips/hoc.kip` y `atmosphere/exosphere.bin`. Quita de tus entradas de hekate todas las líneas `kip1=` y `secmon=` que agregó Nexus. Aunque ya no estén esas líneas, fusee carga esos archivos si siguen en tu microSD. Nexus TPX ya trae su Loader dentro de `package3`. No incluye overclock: si usabas HOC, también puedes borrar la carpeta `atmosphere/contents/00FF0000636C6BFF` (el sysmodule de HOC) y `switch/.overlays/horizon-oc-overlay.ovl`.
2. **Conecta tu disco** al USB del dock, o al USB-C con un adaptador OTG. Arranca Nexus TPX desde hekate, igual que arrancas Atmosphère, e instala tus juegos en el disco con Nexus Manager.
3. **Juega desde el HOME.** Los juegos de tu disco aparecen con una insignia USB.

> [!TIP]
> Para ver el logo de Nexus TPX mientras arranca hekate, agrega `logopath=atmosphere/nexus-tpx/bootlogo.bmp` a tu entrada de arranque. hekate lo muestra durante la espera de arranque, así que `bootwait` no debe ser 0.

> [!NOTE]
> Pronto podrás prepararlo todo con un clic desde [NX Paradox](https://testpilotx.net/nx-paradox/): deja lista tu microSD y tu disco por ti.

## ⚠️ Limitaciones conocidas

- **Reposo:** con la función USB encendida, una consola Mariko puede fallar al despertar (un problema conocido de Nexus). Mientras se resuelve, apaga la consola en vez de ponerla en reposo si tienes un disco conectado.
- **Desconectar el disco:** expúlsalo desde el overlay, o apaga la consola, antes de desconectarlo.
- **NX Duo:** NX Duo y un disco USB no se pueden usar al mismo tiempo, porque los dos necesitan el puerto USB-C de la consola.
- **Carpetas de red:** jugar desde una carpeta compartida en la red (SMB o NFS), el Direct Play de Nexus, no está incluido.
- **Menú de homebrew con R:** si mantienes R al abrir un juego del disco, se cierra con un error. Para abrir el menú de homebrew con toda la memoria, mantén R al abrir un juego de la microSD o de la consola.

## ❓ Preguntas frecuentes

**¿Nexus TPX de verdad es Atmosphère?**
Se compila desde el código oficial de Atmosphère de la versión que lleva en el nombre, con la capa USB de Nexus y los cambios de Nexus TPX encima, y funciona con las mismas versiones del sistema. El cambio principal es cómo se cargan los juegos: como en Nexus, pasan por el Loader de Nexus, que es lo que permite abrirlos desde un disco (y que, como en Nexus, no revisa las firmas ACID). La capa de Nexus también trae sus cambios al motor de trucos (dmnt), a los informes de error (erpt) y al planificador del kernel. `atmosphere/nexus-tpx/NOTICE.txt` lista los cambios.

**¿Qué relación tiene con Nexus?**
Nexus TPX está hecho sobre la capa USB de Nexus, de TR4UNEXUS, así que los juegos de tu disco funcionan como en Nexus. Le suma mejoras y arreglos, pantallas de error, logo propio al arrancar y una versión nueva con cada actualización de Atmosphère. No incluye el Direct Play por red, el overclock ni la marca de Nexus.

**Mi disco no aparece. ¿Qué reviso?**
Dale unos segundos: Nexus TPX enciende el USB cuando el HOME ya cargó, así que si abres Nexus Manager enseguida puede decir que no hay disco. Si sigue sin aparecer, revisa primero el formato: muchos discos vienen en NTFS, que no funciona, y hay que formatearlos en exFAT (formatear borra todo lo que tiene el disco, así que respáldalo antes). Un disco duro de 2.5" también puede necesitar más corriente de la que da el puerto: prueba el USB del dock o un hub USB con su propio eliminador. Uno de 3.5" necesita su propio eliminador.

**¿Puedo regresar al Atmosphère normal?**
Sí, cuando quieras. Copia los archivos del Atmosphère oficial encima de Nexus TPX. Los juegos instalados en tu disco necesitan Nexus TPX para jugarse desde ahí.

**¿Incluye juegos, claves o firmware?**
No. Nexus TPX no incluye juegos, claves, firmware ni archivos de ninguna consola. Usa tus propios juegos, obtenidos de forma legal.

**¿Es una versión oficial de Atmosphère o de Nexus?**
No. Nexus TPX es un proyecto independiente de TestPilotX y no está afiliado a Atmosphère ni a Nexus. Si tienes un problema con Nexus TPX, repórtalo aquí y no a esos proyectos.

## 🙏 Créditos

Nexus TPX existe gracias al trabajo de estos proyectos y sus autores:

- **[Atmosphère](https://github.com/Atmosphere-NX/Atmosphere)**, el custom firmware de código abierto para Nintendo Switch, de SciresM, TuxSH, hexkyz, fincs y todos sus colaboradores.
- **[Nexus](https://github.com/TR4UNEXUS/Nexus-Atmosphere)**, de TR4UNEXUS: la capa USB y el overlay USB Content. También trae trabajo de [Atmosphere-CNX](https://github.com/CostelaCNX/Atmosphere-CNX).
- **[Nexus Manager](https://github.com/TR4UNEXUS/Nexus-Manager-Source)**, de TR4UNEXUS (TechRepairs4U), el instalador de la consola, basado en sphaira 1.0.7: [sphaira](https://github.com/NaGaa95/sphaira) es de ITotalJustice y sus colaboradores, y hoy lo mantiene NaGaa95.
- **[libultrahand](https://github.com/ppkantorski/libultrahand)**, de ppkantorski; **switchbrew** ([libnx](https://github.com/switchbrew/libnx), hbl y hbmenu); **devkitPro**, y la tipografía **[Inter](https://github.com/rsms/inter)**.

Todo el crédito de su trabajo es de ellos. ¡Gracias!

## 📄 Licencia

Nexus TPX es software libre bajo la [Licencia Pública General de GNU, versión 2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html), igual que Atmosphère y Nexus. Nexus Manager está bajo la GPL-3.0. Su código completo es lo que lista `atmosphere/nexus-tpx/nexus-manager/BUILDINFO-NexusManager.txt`: su commit público, los parches que van con él en `atmosphere/nexus-tpx/nexus-manager/parches/` y el `build/cmake/` de zstd de [facebook/zstd](https://github.com/facebook/zstd) en el commit que nombra ese archivo.

Cada versión trae las licencias, los avisos de copyright y una oferta escrita del código fuente completo, en `atmosphere/nexus-tpx/`. Para recibir el código de tu versión, abre un [issue](../../issues) con el título «Código fuente» e indica la versión que viene en `atmosphere/nexus-tpx/BUILDINFO.txt`.

## 💬 Soporte

- **Discord:** entra a nuestra [comunidad](https://discord.gg/Q4bS9faTJA) para pedir ayuda, enterarte de las novedades y recibir aviso de cada versión.
- **Sitio web:** todo el ecosistema en [testpilotx.net](https://testpilotx.net).
- **Reportar fallas:** abre un [issue](../../issues) con tu versión de Nexus TPX (la primera línea de `atmosphere/nexus-tpx/BUILDINFO.txt`) y, si la hay, una foto de la pantalla de error.

---

<p align="center">
  <sub>Nexus TPX es parte del ecosistema de <a href="https://testpilotx.net">TestPilotX</a> · NX Paradox · NX ARTEMIS · NX Duo</sub>
</p>
