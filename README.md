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

- **Comprobar mi PC:** mira qué funciona en tu equipo, lo explica con palabras normales y arregla lo que puede con un botón.
- **Aplicaciones propias:** Tienda, Archivos, Terminal, Música, Capturas, Administrador de tareas, Cursores y Actualizaciones.
- **Una sola tienda** para los programas de Flathub, Fedora y Arch. Los de Arch van en un contenedor, sin tocar el sistema.
- **Programas de Windows:** abre un .exe, .msi o .msix con doble clic. Funciona con Wine, sin máquina virtual, y se instala con un botón. Cada programa sale en el menú con su icono, como los demás. No todos funcionan.
- **Juegos de Windows** con Steam y Proton, que ya queda activado. No todos funcionan, sobre todo los que llevan antitrampas.
- **Ultra Performance:** un botón que da prioridad al juego y lo deja todo como estaba al apagarlo.
- **Tres escritorios** para elegir, con los mismos archivos.
- **Actualizaciones firmadas y sin reiniciar**, con el kernel anterior siempre a mano por si algo falla.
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
| Arranque | UEFI. Secure Boot puede estar activado, salvo con una gráfica NVIDIA | |
| USB para instalar | 4 GB | |

No funciona en ordenadores con BIOS antigua ni con procesadores ARM.

## Descarga

Baja el archivo `.iso` de la [última versión](../../releases/latest). Ocupa unos 2 GB. Las versiones anteriores están en [Releases](../../releases).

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
2. En la configuración del ordenador (BIOS), activa UEFI. Desactiva Secure Boot solo si tienes una gráfica NVIDIA.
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

Las versiones nuevas llegan solas: sale un aviso, se descargan y se instalan mientras trabajas, sin reiniciar. Lo que usa la base del sistema, como el kernel, entra solo la próxima vez que enciendas. **No hace falta volver a descargar la ISO.** También puedes buscarlas en «Actualizaciones de NextOS» o con:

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

Los dos últimos están hechos con KDE Plasma e imitan el aspecto de Windows, con iconos, fondos y sonidos propios. No llevan nada de Microsoft. Si tienes Windows en otro disco, el de Windows 11 puede copiar de él la barra de tareas, el color, las letras, los fondos y los iconos.

## Nexty

Un perro robot que vive en el escritorio. Es opcional: se instala desde la Tienda, en «Para jugar».

- Le pones nombre, le das de comer, lo bañas, juegas con él y lo sacas de paseo en 3D por el barrio, con gente que saluda y tiendas en las que se entra a comprar comida.
- Si quieres, en los paseos y en la tienda de muebles ves a otras personas con sus perros, y con un código visitáis vuestras casas. Se habla solo con frases y gestos ya escritos, os podéis regalar comida y monedas del juego, y se puede bloquear y reportar. El servidor es gratuito y nuevo: si falla, sales en solitario.
- Tiene una casa que se decora, se amplía y se recorre en primera persona, con más de cien muebles y aparatos, minijuegos y cocina.
- Aprende trucos, se hace fotos contigo y se tumba a tu lado en silencio mientras estudias.
- Todo se paga con monedas del juego. No hay compras con dinero de verdad.
- Puede charlar contigo con un modelo que funciona en tu ordenador, si decides descargarlo.

| Su casa | Un paseo |
|---|---|
| ![La casa de Nexty](images/nexty-casa.png) | ![Un paseo con Nexty](images/nexty-paseo.png) |

## Problemas conocidos

- **Secure Boot:** si está activado, NextOS empieza con el kernel de reserva, el de Fedora. En «Comprobar mi PC» puedes hacer que tu placa acepte el de NextOS. El controlador de NVIDIA necesita que esté desactivado.
- **Ordenadores reales:** se ha probado sobre todo en máquinas virtuales y en muy pocos ordenadores. El wifi, el Bluetooth, la suspensión y algunas gráficas pueden fallar.
- **NVIDIA:** el controlador oficial se instala solo cuando hay internet, pero todavía no se ha comprobado con una tarjeta real. Hasta que esté, el escritorio se dibuja con el procesador y va más lento.
- **Instalar junto a Windows** en el mismo disco no está probado. Tampoco lo instales en un disco que ya tenga Fedora.
- **Cifrar el disco** no es posible desde el instalador.
- **Códecs:** el de H.264 se instala después, desde el menú.

## En desarrollo

Esto **todavía no está disponible**:

- Más zonas para pasear.

## Historial de cambios

Todo está en [CHANGELOG.md](CHANGELOG.md). Lo último:

### 1.13 (2027-01-02)

- Corregido: los programas de Windows hechos como Antigravity, Claude o Discord se veían cortados y descolocados al cambiar de tamaño, o en blanco. Ahora dibujan con la tarjeta gráfica.
- Corregido: en el Administrador de tareas, finalizar un programa de Windows o Steam en el escritorio de NextOS cerraba a la vez todos los programas de ese tipo, y los de Windows se quedaban abiertos sin ventana.
- Escritorio de NextOS: la ventanita con los iconos de los programas de Windows sale en una esquina y ya no quita el teclado.

### 1.12 (2027-01-01)

- Programas de Windows: se instalan los que vienen en el formato de la Microsoft Store (.msix, .msixbundle, .appx), que Wine no sabe instalar. También los .exe que solo descargan uno de esos paquetes, como el de Claude: antes acababan con «MSIX signature is not valid». NextOS comprueba la firma, lo instala y lo pone en el menú. Los que no están firmados por alguien conocido, o están cambiados, no se instalan. Las aplicaciones hechas solo para la Store siguen sin funcionar.
- Corregido: muchos instaladores (como el de Antigravity) decían que su programa ya estaba abierto y no seguían.
- Programas de Windows: al iniciar sesión con el navegador, este sabe volver al programa.
- Corregido: algunos programas de Windows dejaban dos iconos en el escritorio.
- Escritorio Windows 11, «Copiar la interfaz de mi Windows…»: ahora copia también la barra de tareas (su posición, los botones y lo anclado), el color y el modo claro u oscuro. Al acabar dice qué ha copiado y qué programas anclados no tienes aquí. Lo anclado en Inicio no se puede leer. Se deshace con un botón.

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
