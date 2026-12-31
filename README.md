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

- Le pones nombre, le das de comer, lo bañas, juegas con él y lo sacas de paseo en 3D por el barrio, con gente que saluda y tiendas en las que se entra a comprar comida.
- Si quieres, en los paseos y en la tienda de muebles ves a otras personas con sus perros, y con un código visitáis vuestras casas. Se habla solo con frases y gestos ya escritos, os podéis regalar comida y monedas del juego, y se puede bloquear y reportar. El servidor es gratuito y nuevo: si falla, sales en solitario.
- Tiene una casa que se decora, se amplía y se recorre en primera persona, con más de cien muebles y aparatos, minijuegos y cocina.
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

### 1.9 (2026-12-31)

- «Comprobar mi PC», aplicación nueva: mira la gráfica, la pantalla, el wifi, internet, el Bluetooth, el sonido, la suspensión, el disco, la batería, la temperatura y más. Lo explica con palabras normales, y lo que puede lo arregla con un botón.
- Crea un informe para pedir ayuda. No lleva tu nombre, tu red ni tus archivos, y no se envía a nadie: lo lees y lo pasas tú.
- Secure Boot: si tu placa lo tiene activado, el equipo ya no se queda parado en el menú de arranque. Desde «Comprobar mi PC» puedes hacer que acepte el kernel de NextOS sin apagarlo. El controlador de NVIDIA sigue necesitando que esté apagado.
- La ISO también arranca con Secure Boot activado, y ocupa menos.
- Si un kernel no se puede cargar, el equipo prueba solo con el siguiente.
- Corregido: las aplicaciones de los escritorios Windows 10 y 11, como Calculadora o Paint, salían en el menú del escritorio de NextOS.

### 1.8.5 (2026-12-30)

- Nexty, Nextea: la tienda es más grande, con tres pasillos, flechas en el suelo y seis habitaciones completas que compras enteras o pieza a pieza. Se paga en la caja de la salida, y sin pagar no se sale.
- Nexty, comida: 16 comidas y bebidas nuevas, cada una con su precio y su efecto.
- Nexty, tu casa: en Decorar, las flechas «+» amplían las habitaciones. Con «Entrar en casa» la recorres en primera persona.
- Nexty, visitas: creas un código para enseñar tu casa, y con el de otra persona visitas la suya. Quien visita mira y juega, pero no cambia nada. Puedes cambiar el código, anularlo o expulsar a alguien.
- Nexty, en compañía: en Nextea también ves a otras personas con sus perros. Con Tab sale la lista de quién hay.
- Nexty, dar monedas: con la M se las das a otra persona, con aviso a las dos, historial y un límite de 500 al día.
- Nexty, frases: al mantener la G sale un sol con las frases en sus rayos, y la rueda del ratón cambia de sección.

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
