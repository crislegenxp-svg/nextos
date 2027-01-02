# Cambios

## 1.14 (2027-01-02)

- Corregido: los programas de Windows que se abren tan grandes como la pantalla se quedaban con parte de la ventana en negro al cambiar de tamaño. Si actualizas, se nota la próxima vez que enciendas el ordenador.
- Programas de Windows: al abrir el instalador de Roblox, que se instala pero no llega a funcionar porque su antitrampas no admite Wine, NextOS lo dice antes y te lleva en la Tienda a Sober, un programa gratuito que abre Roblox en Linux. No lo hacen ni Roblox ni NextOS.

## 1.13 (2027-01-02)

- Corregido: los programas de Windows hechos como Antigravity, Claude o Discord se veían cortados y descolocados al cambiar de tamaño, o en blanco. Ahora dibujan con la tarjeta gráfica.
- Corregido: en el Administrador de tareas, finalizar un programa de Windows o Steam en el escritorio de NextOS cerraba a la vez todos los programas de ese tipo, y los de Windows se quedaban abiertos sin ventana.
- Escritorio de NextOS: la ventanita con los iconos de los programas de Windows sale en una esquina y ya no quita el teclado.

## 1.12 (2027-01-01)

- Programas de Windows: se instalan los que vienen en el formato de la Microsoft Store (.msix, .msixbundle, .appx), que Wine no sabe instalar. También los .exe que solo descargan uno de esos paquetes, como el de Claude: antes acababan con «MSIX signature is not valid». NextOS comprueba la firma, lo instala y lo pone en el menú. Los que no están firmados por alguien conocido, o están cambiados, no se instalan. Las aplicaciones hechas solo para la Store siguen sin funcionar.
- Corregido: muchos instaladores (como el de Antigravity) decían que su programa ya estaba abierto y no seguían.
- Programas de Windows: al iniciar sesión con el navegador, este sabe volver al programa.
- Corregido: algunos programas de Windows dejaban dos iconos en el escritorio.
- Escritorio Windows 11, «Copiar la interfaz de mi Windows…»: ahora copia también la barra de tareas (su posición, los botones y lo anclado), el color y el modo claro u oscuro. Al acabar dice qué ha copiado y qué programas anclados no tienes aquí. Lo anclado en Inicio no se puede leer. Se deshace con un botón.

## 1.11 (2027-01-01)

- Actualizar sin reiniciar: las actualizaciones se instalan mientras usas el ordenador. La barra, el menú y las aplicaciones nuevas aparecen al momento. Lo que usa la base del sistema (el kernel, los controladores, las bibliotecas principales) queda preparado y entra solo la próxima vez que enciendas. Nadie te obliga a reiniciar, y si quieres hacerlo ya, hay un botón. Para llegar a esta versión todavía hace falta un último reinicio.
- Programas de Windows, mucho más naturales: cada .exe y .msi sale en Archivos con su propio icono, y antes de abrirlo ves cómo se llama y de quién dice ser. Las ventanas son planas, con letra suave y del tamaño de tu pantalla, y la primera vez tarda casi la mitad.
- Programas de Windows: cuando termina un instalador, un aviso te deja abrir el programa. Para quitar uno hay una lista. Si cancelas una instalación, ya no dice que ha fallado.
- Escritorio Windows 11: con el botón derecho en una aplicación de Inicio, y también en la búsqueda, puedes anclarla a la barra de tareas o desinstalarla.
- Escritorios Windows 10 y 11: el botón derecho sobre Inicio abre el menú de siempre, con el Administrador de tareas, la Configuración, Apagar y demás.
- Tienda, en Windows 11: la biblioteca tiene un botón «Desinstalar», que pregunta antes.
- Escritorios Windows 10 y 11: las ventanas que preguntan por un .exe tienen los colores y la letra de ese escritorio, en claro y en oscuro.
- Corregido: en los escritorios Windows 10 y 11 no salían los avisos de los programas; solo quedaban guardados en la campana. Ahora aparecen abajo a la derecha.
- Corregido: en las instalaciones nuevas la hora no se ponía sola. Ahora se ajusta por internet.
- Corregido: si Configuración ya estaba abierta y pedías otra página, no cambiaba. Y un programa de Windows recién quitado podía seguir en el menú.
- Nexty 2.7, trucos: enséñale ocho, desde sentarse hasta dar una voltereta. Cuanto más te quiere, más caso te hace. Los que ya sabe se los puedes pedir charlando: «dame la pata».
- Nexty 2.7, concentración: eliges 15, 25 o 50 minutos para estudiar o trabajar, y Nexty se tumba a tu lado sin molestar. Al acabar avisa y os lleváis monedas.
- Nexty 2.7, fotos: el botón de la cámara guarda una foto de su casa en Imágenes, con su nombre y la fecha.
- Nexty tiene tres misiones nuevas y cinco medallas más.

## 1.10 (2027-01-01)

- «Programas de Windows», aplicación nueva: instala y abre archivos .exe y .msi con doble clic. Usa Wine, que traduce el programa al vuelo, sin máquina virtual. Se instala con un botón (descarga unos 480 MB y ocupa unos 3 GB). No funcionan todos: fallan los que llevan antitrampas, los controladores y los Office y Adobe recientes.
- Windows 11, «Usar el aspecto de mi Windows…»: si tienes Windows en otro disco, copia de él las letras, los fondos, los iconos, los punteros y los sonidos, solo para tu usuario. Pide tu contraseña, y el disco de Windows solo se lee. Se deshace con un botón.
- «Comprobar mi PC» prueba también la memoria (RAM), sin reiniciar. Una memoria que falla estropea archivos y causa cuelgues raros.
- Kernel de reserva: cuando sale uno más nuevo, NextOS lo prueba en un arranque. Si no arranca, apaga y enciende el equipo: vuelve el de antes.
- Nexty 2.6, misiones y medallas: tres misiones al día con premio, y 24 medallas. Están en el botón de la estrella.
- Nexty celebra las fiestas: año nuevo, Reyes, San Valentín, carnaval, Pascua, Halloween, Navidad y su cumpleaños, cada una con un regalo. Hay dos gorros nuevos.
- Nexty avisa si queda poca batería o poco espacio, si se va Internet o si es muy tarde. Se quita en sus ajustes.
- Corregido: si la lista de paquetes se descargaba mal, el sistema dejaba de encontrar actualizaciones. Ahora la baja de nuevo.
- El aviso «Sistema actualizado» se va solo a los 20 segundos.

## 1.9 (2026-12-31)

- «Comprobar mi PC», aplicación nueva: mira la gráfica, la pantalla, el wifi, internet, el Bluetooth, el sonido, la suspensión, el disco, la batería, la temperatura y más. Lo explica con palabras normales, y lo que puede lo arregla con un botón.
- Crea un informe para pedir ayuda. No lleva tu nombre, tu red ni tus archivos, y no se envía a nadie: lo lees y lo pasas tú.
- Secure Boot: si tu placa lo tiene activado, el equipo ya no se queda parado en el menú de arranque. Desde «Comprobar mi PC» puedes hacer que acepte el kernel de NextOS sin apagarlo. El controlador de NVIDIA sigue necesitando que esté apagado.
- La ISO también arranca con Secure Boot activado, y ocupa menos.
- Si un kernel no se puede cargar, el equipo prueba solo con el siguiente.
- Corregido: las aplicaciones de los escritorios Windows 10 y 11, como Calculadora o Paint, salían en el menú del escritorio de NextOS.

## 1.8.5 (2026-12-30)

- Nexty, Nextea: la tienda es más grande, con tres pasillos, flechas en el suelo y seis habitaciones completas que compras enteras o pieza a pieza. Se paga en la caja de la salida, y sin pagar no se sale.
- Nexty, comida: 16 comidas y bebidas nuevas, cada una con su precio y su efecto.
- Nexty, tu casa: en Decorar, las flechas «+» amplían las habitaciones. Con «Entrar en casa» la recorres en primera persona.
- Nexty, visitas: creas un código para enseñar tu casa, y con el de otra persona visitas la suya. Quien visita mira y juega, pero no cambia nada. Puedes cambiar el código, anularlo o expulsar a alguien.
- Nexty, en compañía: en Nextea también ves a otras personas con sus perros. Con Tab sale la lista de quién hay.
- Nexty, dar monedas: con la M se las das a otra persona, con aviso a las dos, historial y un límite de 500 al día.
- Nexty, frases: al mantener la G sale un sol con las frases en sus rayos, y la rueda del ratón cambia de sección.

## 1.8.4 (2026-12-30)

- Windows 11, barra de tareas: ordenas los iconos arrastrándolos, estén anclados o no. La flecha abre un panel con los iconos ocultos, y al lado sale el idioma del teclado.
- Windows 11, Papelera: dibujo nuevo, más ancho, que cambia cuando tiene algo dentro.
- Explorador de archivos de Windows 11: seleccionas varios archivos arrastrando el cursor, también desde el espacio vacío.
- «Este equipo» enseña cada disco con su nombre y su letra.
- Nexty en pantalla completa, con su botón o con F11. Se sale con F11 o Esc.
- Corregido: al pasar del escritorio de NextOS al de Windows 11, el botón de Inicio podía salir con otro icono y el tema oscuro no llegaba a todas partes.

## 1.8.3 (2026-12-30)

- El escritorio Windows 11 se parece mucho más: menú Inicio con categorías, barra de tareas con miniaturas y vista de tareas, búsqueda, ajustes rápidos, notificaciones y menú del botón derecho nuevos.
- También sus programas: Configuración, Explorador de archivos, Tienda, Administrador de tareas, Terminal, Fotos, Reproductor multimedia, Calculadora, Bloc de notas con pestañas y Paint con pinceles y formas.
- Al actualizar, la barra conserva los programas que habías anclado. El escritorio de NextOS no cambia.
- Nexty, en los paseos: llevas objetos en la mano y los eliges en una barra de nueve huecos. Se los das a tu perro, a la gente o a otros jugadores.
- Los puestos de la calle son ahora ocho tiendas en las que se entra, con estanterías, mostrador y dependiente.
- La correa choca con farolas, bancos y coches, y se dobla en las esquinas. Tu perro sabe volver por donde vino.
- Las personas tienen cara nueva, la cámara va a la altura de los ojos, tu perro te imita, y con la G eliges frases, siete de ellas nuevas.
- Corregido: en Nexty se podían ganar monedas sin límite durmiendo, jugando o deshaciendo una venta. Dormir ahora da monedas solo si tiene sueño, y como mucho una vez cada cuatro horas.
- Corregido: la aplicación Novedades no enseñaba los cambios de la 1.8.2 a quien actualizaba.

## 1.8.2 (2026-12-27)

- Nexty: en los paseos hay gente que a veces saluda, y puestos y tiendas donde comprarle comida con las monedas del juego. Cada tienda tiene sus precios.
- Paseos en compañía: si quieres, ves a otras personas con sus perros. Eliges un nombre de usuario único y se habla solo con frases y gestos ya escritos. Puedes bloquear y reportar, apagarlo o borrar tu usuario en los Ajustes de Nexty. Sin conexión, sales en solitario.
- Ponle a tu perro el nombre que quieras: al empezar o en los Ajustes de Nexty.
- Los charcos mojan de verdad: tu perro vuelve goteando y sigue mojado hasta que lo secas.
- Baño interactivo por 10 monedas: echas agua, enjabonas, aclaras y secas con toalla o secador. La limpieza básica sigue siendo gratis.
- Si dejas el ratón quieto un buen rato, Nexty juega con tu cursor.
- Los bancos, farolas y demás objetos de la calle ya no tapan puertas ni pasos de peatones.

## 1.8.1 (2026-12-27)

- El escritorio Windows 10 en Ajustes > Escritorios: Inicio a la izquierda con la lista de programas y mosaicos, cuadro de búsqueda en la barra, ventanas de esquinas rectas, centro de actividades y su propio fondo, iconos y sonidos, todos originales.
- Los programas toman ese aspecto: el Explorador con sus botones arriba, el Bloc de notas con menús, Paint con su cinta, la Calculadora y los demás.
- Si ya tienes el de Windows 11, el de Windows 10 pesa muy poco: comparten casi todo.
- En Windows 11, los textos salen con su letra; en la 1.8.0 salía otra.
- En los dos, Win+A abre siempre los ajustes rápidos; a veces no respondía.

## 1.8.0 (2026-12-27)

- Ajustes > Escritorios: elige entre el escritorio de NextOS, el de siempre, y otro hecho con KDE Plasma que se parece a Windows 11. Se cambia cuando quieras, también desde la pantalla de acceso, y tus archivos son los mismos.
- El escritorio Windows 11 no viene instalado: al pedirlo, NextOS dice cuánto hay que descargar, enseña el progreso y deja cancelar o reintentar. Se puede quitar después sin perder nada.
- Trae barra centrada, Inicio con programas anclados, búsqueda, ajustes rápidos, calendario, notificaciones, modo oscuro, ventanas que se acoplan y los atajos de siempre (Win, Win+E, Win+D, Win+Z, Win+flechas).
- Quince programas con ese aspecto: Explorador de archivos, Configuración, Bloc de notas, Calculadora, Paint, Fotos, Reproductor multimedia, Reloj, Calendario, Cámara, Grabadora, Recortes, Terminal, Administrador de tareas y Tienda. El navegador sigue siendo el tuyo.
- Las contraseñas guardadas, el wifi y las cuentas abiertas en tus programas son las mismas en todos los escritorios: cambiar no cierra tus sesiones.
- Cada escritorio guarda su fondo, su barra y sus atajos, y antes de instalar nada se copia tu configuración. Los iconos, sonidos y fondos son originales de NextOS.
- En Ajustes, el botón para elegir el cursor abría la ventana detrás del panel: ahora el panel se cierra y se ve.

## 1.7.6 (2026-12-27)

- Cuatro juegos nuevos en la máquina arcade y los ordenadores de Nexty, además de la serpiente: bloques, carreras, parejas y pesca. Cada uno guarda tu récord y todos dan monedas, con un tope al día.
- Dos miniseries propias en pixel art para la tele y el proyector, por episodios. Nexty las ve contigo.
- En el caballete pintas tus cuadros y los cuelgas en la pared. En la impresora 3D imprimes figuritas para decorar.
- El huerto crece de verdad: siembras, riegas y recoges ingredientes para cocinar. El buzón trae una sorpresa al día.

## 1.7.5 (2026-12-27)

- Cincuenta objetos nuevos para la casa de Nexty. Cada uno hace algo propio al tocarlo, con su animación y su sonido: chimenea, piano, tocadiscos, proyector, tobogán, piscina, cama elástica, pulidora, telescopio, PC de juegos y muchos más. La ficha de Nextea dice para qué sirve cada uno.
- Habitación nueva: el estudio, por monedas o por amor, como las demás.
- Diez recetas nuevas, cuatro ingredientes y aparatos que cocinan cosas distintas: tostadora, batidora, cafetera de aceite, freidora de aire, palomitero, máquina de helados, isla, vitrocerámica y barbacoa.
- El lavabo, la fuente y la mesita, que antes solo adornaban, ahora se usan.

## 1.7.4 (2026-12-27)

- Nextea, la tienda de muebles de Nexty: se camina por ella en primera persona, con una zona para cada habitación. Miras algo de cerca y ves cuánto cuesta y para qué sirve; Nexty lo prueba si se lo pides, y solo se paga en la caja. En los ordenadores que no pueden dibujarla sale un catálogo.
- Los muebles y aparatos se compran ahora solo en Nextea, y «Decorar» enseña lo que tienes.
- Cinco objetos nuevos que se usan: horno, máquina arcade, hamaca, ducha y columpio.
- Cocina: con ingredientes de la tienda y tres pruebas cortas salen pizza, tarta de bayas o brownie, que alimentan más que la comida comprada. Cuanto mejor lo haces, más raciones.
- La máquina arcade tiene la serpiente. Guarda tu récord y da monedas, hasta 25 al día.

## 1.7.3 (2026-12-27)

- El cursor que eliges se pone en todos los programas, sean del tipo que sean: los del sistema, los de Flatpak, los AppImage, los antiguos y también la pantalla de acceso. Antes algunos seguían con el suyo o con otro tamaño.
- El tamaño del cursor va ahora de 8 a 240 píxeles, y se ve igual en todas partes. Se cambia en Cursores o en Ajustes > Ratón y cursor.
- Sonidos nuevos en botones, interruptores, teclado, apagar y reiniciar: más cortos, secos y suaves.
- Nexty 2: pantalla nueva en pixel art, con letra propia y botones que suenan mucho más suave.
- La habitación de Nexty gira y se acerca: arrástrala con el botón derecho, usa la rueda o las flechas. Las paredes de delante se apartan, y las plantas, las luces y las nubes se mueven.

## 1.7.2 (2026-12-26)

- Varias ventanas a la vez, sin fallos: si tienes una maximizada, abrir o cerrar otra detrás ya no la encoge; al salir de pantalla completa, las demás no se quedan fuera de la vista; y al apilar, sacar, soltar o mover ventanas no quedan huecos ni se descentra todo.
- Lo que apilas tú se queda apilado: NextOS ya no lo deshace.
- Al abrir varias ventanas seguidas, la selección ya no va saltando de una a otra.
- Sonidos de caramelo: uno al apagar, otro al reiniciar, unas gotitas mientras mantienes pulsado el botón y otro al escribir en el menú de aplicaciones. Se quitan en Ajustes > General > «Sonidos de caramelo».
- Corregido: con Ultra Performance, la barra podía quedarse sin su servicio después de un juego a pantalla completa.

## 1.7.1 (2026-12-26)

- En los paseos puedes acariciar a Nexty: con la C viene a que lo acaricies, y si lo tienes cerca basta un clic. Le sube el ánimo y el amor, una vez cada 40 segundos.
- Corregido: el ratón podía salirse de la ventana durante un paseo si lo dejabas quieto al empezar.
- Nexty tiene su propio sitio en la casa: ya no te sigue cuando miras otra habitación. Va donde necesita o donde le apetece, y puedes llamarlo o mandarlo a una habitación. Si duerme, sigue durmiendo mientras decoras las demás.
- Muchos más objetos en la tienda de Nexty: armarios, sillas, escritorio, litera, puf, rascador, cortinas, espejo, relojes, pósteres, guirnaldas, pecera y plantas.
- Los aparatos funcionan, con animación y sonido: nevera, microondas, lavadora, bañera, robot aspirador, tele, consola, radio, ventilador y estación de carga.
- Nexty puede venir volando a ver qué haces y decirte algo corto. Viene apagado y se activa en sus ajustes. Solo mira el nombre de la aplicación que usas: no hace capturas ni lee títulos. Puedes elegir qué aplicaciones no mira.
- Con un juego o una aplicación a pantalla completa Nexty desaparece y no suena; vuelve al salir.
- Los AppImage se abren con doble clic. Si es un archivo recién descargado, antes te pregunta si te fías.

## 1.7 (2026-12-26)

- Paseos de Nexty en 3D y en primera persona, con aspecto de pixel art: llevas la correa y Nexty va delante. De momento hay una calle, el barrio, con dos situaciones: un gato robot y un charco. Las demás zonas están en obras.
- En la calle hay coches, unos aparcados y otros que circulan: van por su carril, guardan la distancia y respetan los semáforos y los pasos de cebra. Si uno no ve a Nexty y le da un golpe, pierde algo de energía, se levanta y durante unos segundos nada le puede dar. Nunca muere por eso.
- Nexty decide solo en los paseos: camina, olfatea, se sienta, se adelanta, se queda atrás, te mira, persigue mariposas y a veces tira de la correa. Depende de su energía, su ánimo, su amor y su peso. Si se queda sin energía, vuelve a casa en brazos.
- Durante el paseo el ratón no sale de la ventana. Esc abre la pausa y lo suelta.
- La casa de Nexty se decora: cinco habitaciones, muebles que se colocan y se giran, suelos y paredes. Todo se paga con las monedas del juego.
- Nexty rebota, rueda y se golpea con más realismo al lanzarlo, y tiene muchos más sonidos, con volumen para cada cosa.

## 1.6.1 (2026-12-25)

- Nexty 1.1, dibujado de nuevo en pixel art: ahora tiene volumen, luz y sombra, y se gira para mirar a los dos lados. El dibujo normal desaparece; si lo usabas, tu partida sigue igual. Te sigue con los ojos dentro de su casa.
- Nexty pesa: si lo levantas y lo sueltas, cae y rebota; si lo lanzas, sale volando, y si el golpe es fuerte se marea. De vez en cuando pasea por el borde de la pantalla, y no se queda delante de la barra. Todo esto se apaga en «Movimiento y gravedad», en sus ajustes.
- Nexty suena: ladra, gime y hace ruiditos de perro robot cuando lo acaricias, lo cuidas, lo lanzas o se asusta. No ladra por su cuenta, y se apaga en «Sonidos», en sus ajustes.
- Nexty tiene miedo: de las alturas, de que lo sacudas, de los sustos y de algunas palabras.
- Nexty habla con un modelo más ligero, de 1 GB, que empieza a contestar mucho antes. La primera vez que abres la charla tarda unos segundos en cargarse. Si ya tenías el anterior, hay que descargar el nuevo en «Hablar», y el viejo se borra solo.

## 1.6 (2026-12-24)

- Nexty: un perro robot que vive en el escritorio. Es opcional: está en la Tienda, en «Para jugar», y no viene en la imagen. Hay que darle de comer y de beber, jugar con él, bañarlo y sacarlo de paseo; cuanto mejor lo cuidas, más te quiere.
- Nexty se elige en dibujo normal o en pixel art, y tiene ropa, juguetes y casas que se compran con las monedas del juego. No hay dinero de verdad.
- Nexty puede hablar con un modelo de lenguaje que funciona en tu ordenador, si quieres descargarlo. Se aparta solo cuando un juego ocupa toda la pantalla, y se desinstala entero desde sus ajustes.

## 1.5 (2026-12-24)

- Ultra Performance: ya no es una aplicación. Es un botón del panel del sistema, o Super+U, y se queda como lo dejes al reiniciar. De momento es gratis para todos.
- Ultra Performance hace más: el juego se lleva el procesador antes que las demás aplicaciones, las actualizaciones y otras tareas del sistema esperan, y la gráfica, el disco y el wifi no se duermen. Al apagarlo, todo vuelve a como estaba.
- Wifi: ya no se duerme para ahorrar mientras el ordenador está enchufado, y con Ultra Performance tampoco con batería.
- Internet: al enviar datos a tope, lo demás no se queda esperando, y una conexión que pierde paquetes mantiene mucho mejor la velocidad de subida.
- Actualizaciones: se descargan hasta diez paquetes a la vez en lugar de tres.

## 1.4.2 (2026-12-24)

- Claude: se abre desde el menú. Antes se quedaba en marcha sin ninguna ventana, igual que cualquier otro programa de consola abierto desde el menú o el dock. Tiene icono propio.
- Menú de la tecla Windows: está siempre preparado, la animación ya no da saltos y gasta menos procesador. El fondo de los demás paneles también cuesta menos de dibujar.

## 1.4.1 (2026-12-24)

- Kernel: pasa de la versión 7.0.0-48 a la 7.0.0-56 de Ubuntu, que corrige fallos de seguridad y errores. Desde ahora el kernel también se actualiza con lo demás. El anterior se queda en el menú de arranque por si hiciera falta.
- NVIDIA: con un kernel nuevo hay que preparar otra vez el controlador, y la pantalla de arranque lo avisa mientras tanto.
- Instalador: un icono en lugar de un botón que estaba en inglés.

## 1.4 (2026-12-24)

- Música: aplicación nueva, escrita en Rust. Reproduce las canciones de tu carpeta Música y guarda listas que también admiten enlaces de YouTube y de Spotify. Los enlaces suenan en el reproductor oficial de cada servicio, con sus anuncios si los tiene, y Spotify solo deja oír ahí una muestra. Funciona con las teclas multimedia y con el reproductor de la barra.
- Capturas: están escritas en Rust y se abren antes. Herramienta nueva para ocultar una zona, y al pulsar el aviso se abre el editor.
- Actualizaciones: el aviso y el programa que las instala están escritos en Rust, con las mismas comprobaciones de firma.
- NVIDIA: con el controlador se instalan `nvidia-smi`, que hace falta para ver el uso y la temperatura, y los servicios que guardan la memoria de la gráfica al suspender. Si ya tenías el controlador de la 1.3, se completa solo.
- La preparación de Steam y el borde de las ventanas también pasan a Rust.
- Pantalla de acceso: el panel llega hasta abajo.

## 1.3 (2026-12-24)

- Más gráficas: el escritorio ya no se queda en negro cuando la tarjeta aún no tiene controlador, como pasaba con las NVIDIA recientes. Se dibuja con el procesador hasta que lo tenga, y en los equipos con dos gráficas usa la que sirva.
- NVIDIA: en una gráfica compatible el controlador oficial se instala solo, durante la instalación o la primera vez que hay internet. La aplicación «Gráfica NVIDIA», con el controlador, el uso, la temperatura y la memoria, solo aparece si tienes una.
- Cursores: aplicación nueva con cientos de cursores, de 22 formas y 32 colores, con vista previa y tamaño.
- Novedades: aplicación nueva con lo que trajo cada versión, sin tener que ir a la web.
- Pantallas: en Ajustes > Pantalla se ordenan arrastrándolas y se pueden girar.
- Ratón y cursor: página nueva en Ajustes, con la sensibilidad, la aceleración, la rueda, el modo para zurdos, el panel táctil y el tamaño del cursor.
- Fondo: un monitor nuevo empieza con el último fondo elegido, en vez de quedarse en negro.
- Iconos: los de una aplicación recién instalada salen al momento, sin cerrar la sesión.
- Colores: el escritorio, los bordes de las ventanas y la pantalla de acceso pasan del verde y naranja al violeta del logo. Si ya habías cambiado los colores, se quedan los tuyos, y el tema de antes sigue en Ajustes como «NextOS Alba».
- Terminal, tienda y administrador de tareas: están escritos en Rust y hacen lo mismo que antes.
- Tienda: ya no gasta 400 MB al preparar el catálogo (ahora unos 30), las fotos se guardan para la próxima vez y reconoce mejor las licencias libres.
- Memoria: el escritorio gasta unos 100 MB menos, porque el fondo de la vista general ya no necesita su propia ventana. El servicio de energía es más ligero, y los que reparten las ventanas, cuidan de los monitores y abren el menú con la tecla Windows también están en Rust.
- Cierre de sesión: el escritorio se cierra en orden, en vez de que el sistema lo corte.
- Instalador: sin el borde naranja y con el logo de NextOS en los huecos de la derecha.
- Bienvenida: pone NextOS. Créditos de Criscode, Cris01 (CrislegenX) y VirtualVentures.

## 1.2 (2026-12-23)

- Archivos es una aplicación propia, escrita en Rust: pestañas, búsqueda dentro de las carpetas, panel de detalles, miniaturas, comprimir y extraer, discos y carpetas de red.
- Copiar enseña el progreso y se puede cancelar sin dejar archivos a medias. Si un nombre ya existe, compara los dos antes de decidir.
- Deshacer (Ctrl + Z) para copiar, mover, cambiar el nombre, crear y tirar a la papelera.
- Nautilus sigue instalado: el sistema usa sus ventanas de «Abrir» y «Guardar».

## 1.1 (2026-12-23)

- Capturas nuevas (`nextos-capture`): rectángulo, ventana, pantalla, forma libre, temporizador, copia automática y editor.
- Hercios máximos automáticos por monitor, con selector en Ajustes > Pantalla.
- Firefox, el editor, las imágenes, los documentos y los vídeos se pueden desinstalar. Foot desaparece.
- El dock no enseña aplicaciones que ya no están.
- Terminal: las letras suben a su sitio, las borradas caen y el cursor se desliza.
- Archivos: vista previa con Espacio, móviles, cámaras, carpetas de Windows, miniaturas de fotos y vídeos, y en el botón derecho terminal, fondo de pantalla, convertir imágenes y copiar la ruta.
- Steam con Proton activado para todos los juegos de Windows.
- `nextos-claude`: instala Claude Code desde el repositorio firmado de Anthropic, con contexto de NextOS.
- Ajustes > Bienvenida: Vortexine y créditos.
- Seguridad: bloqueo tras 8 contraseñas falladas, módulos raros del kernel cerrados, `kexec` desactivado, paquetes esenciales protegidos y firma de RPM Fusion comprobada antes de instalar NVIDIA.

## 1.0 (2026-12-23)

- Cortafuegos: zona propia, sin el puerto 22 ni ningún otro abierto. Sin LLMNR. La sesión Live ya no tiene `sudo` sin contraseña.
- Borde de las ventanas: color a elegir, o ninguno, en Ajustes > Tema.
- Botones de cerrar y maximizar nuevos e iguales en GTK, Firefox, Ajustes y las aplicaciones de NextOS.
- Terminal propia, con pestañas, buscador y animación al escribir; sustituye a Ptyxis.
- La línea de órdenes dice cuánto tardó una orden larga y el código de las que fallan.
- Al instalar se crea un arranque a medida del equipo, de menos de la mitad de tamaño.
- `nextos-nvidia`: instala el controlador de NVIDIA sobre el kernel de Ubuntu (en pruebas).

## 1.0 Beta 5 (2026-12-23; publicada, ISO y actualización)

- Administrador de tareas: Ctrl+Mayús+Esc.
- Las ventanas se reparten la pantalla y se recolocan al cerrar una.
- El fondo aparece al entrar, sin pantalla lisa ni parpadeo; animación de arranque más corta.
- Los temas de la comunidad conservan los iconos de las aplicaciones, y los de vídeo muestran su foto si falta el códec.
- Primera ISO pública, con su código fuente.

## 1.0 Beta 4 (2026-12-23; publicada como actualización, ISO sin publicar)

- Tienda propia: busca, instala y quita programas de Flathub, Fedora y Arch en un solo sitio.
- La tienda sustituye a «Software»; los programas de Flathub se actualizan solos cada día.
- Instalador rediseñado: menos pantallas, identidad de NextOS, animaciones y mapa del mundo para elegir la ciudad.
- Mientras está abierto el instalador no hay barra, muelle ni atajos; al cancelar vuelve el escritorio.

## 1.0 Beta 3 (2026-12-23; publicada como actualización, ISO sin publicar)

- La barra muestra los iconos de las aplicaciones abiertas en cada espacio de trabajo.
- Terminal nueva (Ptyxis) con pestañas y los colores de NextOS: Windows + T.
- Windows + 1…9, Windows + rueda o la rueda sobre la barra cambian de espacio; hay cinco fijos.
- Sonidos de interfaz y notificación propios.

## 1.0 Beta 2 (2026-12-23; publicada como actualización, ISO sin publicar)

- Actualizaciones sin la ISO: aviso con las novedades, descarga en segundo plano e instalación al reiniciar, con el progreso en la animación de arranque.
- Aplicación «Actualizaciones de NextOS» para buscarlas a mano.
- Índice y paquetes firmados; si el servidor falla o algo está alterado, no se instala nada.

## 1.0 Beta 1 (2026-12-23, candidata sin publicar)

- Primera ISO: sesión de prueba e instalador gráfico, para PC x86_64 con UEFI.
- Fedora 45 con el kernel 7.0.0-48 de Ubuntu 26.04 LTS y SELinux activo.
- Escritorio Serpantinum sobre Niri, en español, con la identidad y la animación de NextOS.
- Software con Flathub, programas de Arch con `nextos-arch` y códecs opcionales.
- Swap comprimida: evita que el escritorio se congele con poca memoria.
- Paquetes firmados; actualización y vuelta atrás del kernel.

### Limitaciones conocidas

- Solo probada en máquinas virtuales. Sin Secure Boot, BIOS antiguo ni cifrado de disco.
- Instalar junto a Windows no está probado; junto a Fedora en el mismo disco no está soportado.
- Todavía no hay servidor de actualizaciones para los paquetes propios ni para el kernel.
