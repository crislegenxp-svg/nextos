# NextOS

**Una distribución Linux pensada para quien viene de Windows.** Se prueba desde un USB sin instalar nada y después se actualiza sola.

[Descargar la última versión](../../releases/latest) · [Cambios](CHANGELOG.md) · [Avisar de un fallo](../../issues) · [English](README.en.md)

![El escritorio de NextOS](images/escritorio.png)

## Índice

1. [Qué es](#qué-es)
2. [Características](#características)
3. [Requisitos](#requisitos)
4. [Descarga](#descarga)
5. [Verificar la ISO](#verificar-la-iso)
6. [Instalación](#instalación): [en un USB](#en-un-ordenador-con-un-usb) · [en una máquina virtual](#en-una-máquina-virtual)
7. [Actualización](#actualización)
8. [Escritorios](#escritorios)
9. [Nexty](#nexty)
10. [Problemas conocidos](#problemas-conocidos)
11. [En desarrollo](#en-desarrollo)
12. [Historial de cambios](#historial-de-cambios)
13. [Cómo contribuir](#cómo-contribuir)
14. [Licencia](#licencia)

## Qué es

NextOS es un sistema operativo completo y gratuito para ordenadores de 64 bits. Junta tres piezas:

| Pieza | De dónde sale |
|---|---|
| Sistema, programas y seguridad | Fedora Linux 45, con SELinux activo |
| Kernel | El de Ubuntu 26.04 LTS (Linux 7.0), sin modificar |
| Escritorio | Niri y Serpantinum, modificados, más las aplicaciones propias de NextOS |

Lo hacen Criscode, Cris01 (CrislegenX) y VirtualVentures. No envía datos de uso.

## Características

- **Aplicaciones propias:** Tienda, Archivos, Terminal, Música, Capturas, Administrador de tareas, Cursores y Actualizaciones.
- **Una sola tienda** para los programas de Flathub, Fedora y Arch. Los de Arch van en un contenedor, sin tocar el sistema.
- **Juegos de Windows** con Steam y Proton, que ya queda activado. No todos funcionan, sobre todo los que llevan antitrampas.
- **Ultra Performance:** un botón que da prioridad al juego y lo deja todo como estaba al apagarlo.
- **Tres escritorios** para elegir, con los mismos archivos.
- **Actualizaciones firmadas**, con el kernel anterior siempre a mano por si algo falla.
- En español y en inglés.

| Tienda | Ajustes |
|---|---|
| ![La Tienda de NextOS](images/tienda.png) | ![Los ajustes de NextOS](images/ajustes.png) |

## Requisitos

| | Mínimo | Recomendado |
|---|---|---|
| Procesador | 64 bits (x86_64) | |
| Memoria | 2 GB | 4 GB o más |
| Disco | 20 GB | 40 GB o más |
| Arranque | UEFI, con **Secure Boot desactivado** | |
| USB para instalar | 4 GB | |

No funciona en ordenadores con BIOS antigua ni con procesadores ARM.

## Descarga

Baja el archivo `.iso` de la [última versión](../../releases/latest). Ocupa unos 2,1 GB. Las versiones anteriores están en [Releases](../../releases).

Los archivos «Source code» de cada versión los crea GitHub y solo llevan esta página: no sirven para instalar.

## Verificar la ISO

Comprueba que el archivo ha llegado entero. El resultado tiene que ser igual al **SHA-256** que sale en el texto de su versión.

En Windows, con PowerShell:

```powershell
Get-FileHash .\NextOS-*.iso
```

En Linux:

```bash
sha256sum NextOS-*.iso
```

**Comprobar también la firma** (opcional). Descarga este repositorio, copia la ISO en la carpeta `checksums/VERSIÓN` y, desde ella:

```bash
gpg --import ../../RPM-GPG-KEY-nextos
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
```

La huella de la clave es `41FE 2762 E228 39F8 12A6  1E3C 47D3 5C2B 52BF 5704`.

## Instalación

> **Instalar borra el disco que elijas, con todo lo que tenga.** Haz antes una copia de lo que te importe.

### En un ordenador, con un USB

1. Graba la ISO en el USB con [Fedora Media Writer](https://fedoraproject.org/workstation/download), [Rufus](https://rufus.ie) en modo DD o balenaEtcher. **Se borra lo que haya en el USB.** Copiar el archivo sin más no sirve.
2. En la configuración del ordenador (BIOS), activa UEFI y desactiva Secure Boot.
3. Arranca desde el USB y elige «NextOS - Probar o instalar». Si la pantalla se queda en negro, elige «Gráficos básicos».
4. Prueba el wifi, el sonido y el brillo. Hasta aquí no se ha tocado tu disco.
5. Abre «Instalar NextOS», elige idioma, teclado, disco y usuario, y revisa el resumen antes de confirmar.
6. Al terminar, reinicia y quita el USB.

### En una máquina virtual

1. Crea una máquina con **UEFI**, 4 GB de memoria y un disco vacío de 40 GB.
2. Pon la ISO como CD y arranca.
3. Elige «NextOS - Probar o instalar» y sigue desde el paso 5 de arriba.

Sin aceleración gráfica, el escritorio va más lento que en un ordenador.

## Actualización

Las versiones nuevas llegan solas: sale un aviso, se descargan mientras trabajas y se instalan al reiniciar. **No hace falta volver a descargar la ISO.** También puedes buscarlas en «Actualizaciones de NextOS» o con:

```bash
sudo dnf upgrade
```

Si algo no arranca después, mantén pulsada Mayús al encender y elige el kernel anterior.

## Escritorios

En Ajustes > Escritorios cambias de uno a otro cuando quieras. Tus archivos, contraseñas y cuentas son los mismos.

| NextOS | Windows 11 | Windows 10 |
|---|---|---|
| ![Escritorio de NextOS](images/escritorio.png) | ![Escritorio con aspecto de Windows 11](images/windows-11.png) | ![Escritorio con aspecto de Windows 10](images/windows-10.png) |
| Viene instalado | Se descarga aparte | Se descarga aparte |

Los dos últimos están hechos con KDE Plasma e imitan el aspecto de Windows, con iconos, fondos y sonidos propios. No llevan nada de Microsoft.

## Nexty

Un perro robot que vive en el escritorio. Es opcional: se instala desde la Tienda, en «Para jugar».

- Le das de comer, lo bañas, juegas con él y lo sacas de paseo en 3D por el barrio.
- Tiene una casa que se decora, con más de cien muebles y aparatos, minijuegos y cocina.
- Todo se paga con monedas del juego. No hay compras con dinero de verdad.
- Puede charlar contigo con un modelo que funciona en tu ordenador, si decides descargarlo.

| Su casa | Un paseo |
|---|---|
| ![La casa de Nexty](images/nexty-casa.png) | ![Un paseo con Nexty](images/nexty-paseo.png) |

## Problemas conocidos

- **Secure Boot** no está soportado: hay que desactivarlo.
- **Ordenadores reales:** se ha probado sobre todo en máquinas virtuales y en muy pocos ordenadores. El wifi, el Bluetooth, la suspensión y algunas gráficas pueden fallar.
- **NVIDIA:** el controlador oficial se instala solo cuando hay internet, pero todavía no se ha comprobado con una tarjeta real. Hasta que esté, el escritorio se dibuja con el procesador y va más lento.
- **Instalar junto a Windows** en el mismo disco no está probado. Tampoco lo instales en un disco que ya tenga Fedora.
- **Cifrar el disco** no es posible desde el instalador.
- **Códecs:** el de H.264 se instala después, desde el menú.

## En desarrollo

Esto **todavía no está disponible**:

- Paseos de Nexty con gente por la calle, puestos de comida, baño interactivo y nombre propio para tu perro.
- Paseos de Nexty con otros jugadores.
- Más zonas para pasear.

## Historial de cambios

Todo está en [CHANGELOG.md](CHANGELOG.md). Lo último:

### 1.8.1 (2026-12-27)

- El escritorio Windows 10 en Ajustes > Escritorios: Inicio a la izquierda con la lista de programas y mosaicos, cuadro de búsqueda en la barra, ventanas de esquinas rectas, centro de actividades y su propio fondo, iconos y sonidos, todos originales.
- Los programas toman ese aspecto: el Explorador con sus botones arriba, el Bloc de notas con menús, Paint con su cinta, la Calculadora y los demás.
- Si ya tienes el de Windows 11, el de Windows 10 pesa muy poco: comparten casi todo.
- En Windows 11, los textos salen con su letra; en la 1.8.0 salía otra.
- En los dos, Win+A abre siempre los ajustes rápidos; a veces no respondía.

### 1.8.0 (2026-12-27)

- Ajustes > Escritorios: elige entre el escritorio de NextOS, el de siempre, y otro hecho con KDE Plasma que se parece a Windows 11. Se cambia cuando quieras, también desde la pantalla de acceso, y tus archivos son los mismos.
- El escritorio Windows 11 no viene instalado: al pedirlo, NextOS dice cuánto hay que descargar, enseña el progreso y deja cancelar o reintentar. Se puede quitar después sin perder nada.
- Trae barra centrada, Inicio con programas anclados, búsqueda, ajustes rápidos, calendario, notificaciones, modo oscuro, ventanas que se acoplan y los atajos de siempre (Win, Win+E, Win+D, Win+Z, Win+flechas).
- Quince programas con ese aspecto: Explorador de archivos, Configuración, Bloc de notas, Calculadora, Paint, Fotos, Reproductor multimedia, Reloj, Calendario, Cámara, Grabadora, Recortes, Terminal, Administrador de tareas y Tienda. El navegador sigue siendo el tuyo.
- Las contraseñas guardadas, el wifi y las cuentas abiertas en tus programas son las mismas en todos los escritorios: cambiar no cierra tus sesiones.
- Cada escritorio guarda su fondo, su barra y sus atajos, y antes de instalar nada se copia tu configuración. Los iconos, sonidos y fondos son originales de NextOS.
- En Ajustes, el botón para elegir el cursor abría la ventana detrás del panel: ahora el panel se cierra y se ve.

## Cómo contribuir

- **Un fallo:** abre un [aviso](../../issues) y cuenta qué hiciste, qué esperabas y qué pasó. Añade la versión de NextOS y el modelo del ordenador.
- **Probar en tu ordenador:** cuenta en un aviso qué funciona y qué no. Es lo que más falta hace.
- **Ideas y traducciones:** también por aviso.

No pongas contraseñas ni datos personales: los avisos son públicos.

## Licencia

Lo escrito para NextOS lleva licencia MIT. Lo demás conserva la suya:

| Componente | Licencia |
|---|---|
| Paquetes de Fedora Linux, sin modificar | La de cada paquete |
| Kernel Linux de Ubuntu 26.04 LTS, sin modificar | GPL-2.0 |
| [Serpantinum](https://github.com/ilyamiro/serpantinum), modificado | AGPL-3.0 o posterior |
| [Niri](https://github.com/niri-wm/niri), modificado | GPL-3.0 o posterior |
| [Quickshell](https://quickshell.org), modificado | LGPL-3.0 |
| [Matugen](https://github.com/InioX/matugen) | GPL-2.0 |

**Código fuente:** el del kernel y el de cada paquete hecho para NextOS está en [nextos-sources](https://github.com/crislegenxp-svg/nextos-sources/releases), en la versión del mismo número. Allí también está la lista de los paquetes de Fedora con la dirección de su código, y todas las licencias. Si falta algo, abre un aviso y te lo damos.

NextOS no está afiliado a Fedora, Red Hat, Ubuntu, Canonical ni Microsoft, ni cuenta con su respaldo. Sus nombres son de sus dueños. Se ofrece sin garantía.
