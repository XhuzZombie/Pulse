# Historial de Pulse

Notas recuperadas de la documentación del proyecto. Algunas versiones antiguas solo se conservan parcialmente; consulta [el archivo](ARCHIVO.md).

## 0.37.3

Incluye los cambios de la 0.37.2, que se probó localmente.

- **Disrupters** ahora usa un dragón de cristal. Solo ves el aro por el hueco entre la cabeza y la cola. El dragón se mueve a su propio ritmo y deja libres las demás teclas.
- **Nitidez**. Los textos, iconos y aros se adaptan a la resolución de la pantalla. La interfaz base usa la tipografía Outfit.
- **Actualizaciones automáticas**. Al abrir Pulse, el juego descarga y verifica las nuevas versiones en segundo plano. El reinicio espera a que estés en el menú, la biblioteca o los ajustes.
- **Skins**. Se retiran Escenario y Astra Cathedral. Si usabas alguna de ellas, Pulse abre el diseño base. Tus skins importadas se conservan.

## 0.37.1

- Los Disrupters despliegan un abanico de alas articuladas sobre el aro. La cobertura aumenta con las estrellas y el centro de la tecla queda visible.
- Las tarjetas de modificadores adoptan los materiales y colores de la skin. Al desplazarte, las filas se funden en los bordes. Las skins importadas pueden aportar su propia ilustración.
- El selector respeta el ajuste de movimiento, distingue los tres niveles de intensidad y devuelve el foco al botón Modificadores al cerrarse. La rueda desplaza la lista que está bajo el cursor.
- El aviso de AutoPass aparece y desaparece al cambiar la opción desde la biblioteca.
- Corregido un error de Kinetic Bloom al salir del menú antes de que aparecieran los pájaros.

## 0.37.0

- **VS U**: compite contra tus propias partidas anteriores en la barra de nota. Tu avance es morado y el de tus anteriores intentos rojo; la barra adopta el color de quien vaya por delante en ese momento. Solo se comparan partidas compatibles del mismo mapa, velocidad y modificadores.
- **Práctica → Extra**: ejercicios sin canción de coordinación, resistencia, lectura progresiva, velocidad, reacción, ritmo, mezcla y combinaciones complicadas, con dificultad progresiva.
- **Práctica → IA**: entrenador local que analiza tus resultados, explica las dificultades detectadas y propone ejercicios específicos. No necesita conexión ni servicios externos. Si faltan datos, lo indica.
- Las propuestas del entrenador se renuevan semanalmente con aviso. **Los ejercicios guardados se conservan**. Metrónomo opcional para practicar.
- Esta publicación incluye las mejoras locales de Obsidian Resonance de 0.36.1 a 0.36.5: mundo de líquido negro, agujero negro y rayos animados, materiales minerales y correcciones de biblioteca/editor.

Las partidas se empiezan a registrar para VS U a partir de esta versión. Los récords anteriores se conservan, pero no se convierten en repeticiones inventadas. Los ejercicios de entrenamiento no alteran tus récords competitivos.

## 0.36.5 (desarrollo local; cambios incluidos en 0.37.0)
- Retirado el fondo ilustrado antiguo de Obsidian. El mundo de líquido negro se usa también en Ajustes y como fondo predeterminado de las partidas, respetando el fondo propio de cada canción.
- El disco solo muestra su mitad delantera y enlaza con el arco curvo; gas irregular, reflejos cálidos en botones y cartas, rayos sin cuñas en sus curvas y placas mayores en Mis niveles.
- Detalle del mundo independiente (Ligero, Equilibrado y Completo) en Ajustes > Interfaz, con animación de botones conservada. Texto secundario más legible y selección mineral de las canciones.
- Corregidos los clics en zonas vacías del menú, el contador de modificadores al filtrar, los niveles dañados con Adecuado para mí y la pérdida de acceso a archivos compartidos tras sustituir el audio de un nivel importado.

## 0.36.4 (desarrollo local; cambios incluidos en 0.37.0)
- El disco del agujero negro enlaza con el arco mediante una curva continua y suave. El gas, sus filamentos y su halo tienen tonos naranjas cálidos, conservados al personalizar la skin.
- Rayos con centro oscuro, corona mucho más visible, ramificaciones de brillo variable y un impacto que ilumina las crestas del líquido. La animación y el reflejo se calculan en la GPU con una geometría por descarga.
- Botones pulidos: ondas finas en el aro líquido de Jugar, vetas y grabados en las placas de Mis niveles, reflejos que recorren las facetas de Ajustes y respuesta de sus caras al cursor. Se conservan las tres formas y sus títulos.

## 0.36.3 (desarrollo local; cambios incluidos en 0.37.0)
- Agujero negro casi tres veces mayor: se pierde detrás del horizonte y del borde derecho. El disco inclinado muestra su curvatura y el gas fluye en filamentos a distintas velocidades orbitales.
- Nuevo horizonte curvo, con un borde líquido y capas de bruma. El oleaje conserva los reflejos del cielo y de los rayos.
- Todos los rayos entran desde el borde superior, son mayores y extienden sus ramas de forma progresiva, con variaciones de brillo. El impacto y su reflejo aparecen cuando el rayo alcanza el líquido.
- Ajustes tiene una pieza de obsidiana facetada con detalles móviles propios. Jugar conserva su aro líquido.

## 0.36.2 (desarrollo local; cambios incluidos en 0.37.0)
- Obsidian: agujero negro con arco luminoso curvado, disco visto de canto y filamentos animados inspirados en las nuevas referencias.
- El mar negro tiene oleaje en varias direcciones y un reflejo que se deforma con las olas. Los laterales rocosos se sustituyen por una superficie líquida continua con remolinos suaves.
- Rayos de núcleo oscuro con ramificaciones y distancias variables, reflejados en el agua y con iluminación localizada en cada impacto. Respetan los ajustes de efectos, movimiento, partículas e iluminación.
- Los botones conservan sus formas principales, con aros líquidos continuos, biseles y reflejos más suaves; se retiran sus subtítulos y fragmentos que sobresalían.
- La biblioteca y Mis niveles comparten la misma escena animada del menú, sin el fondo ilustrado anterior. Las demás skins conservan su diseño.

## 0.36.1 (desarrollo local; cambios incluidos en 0.37.0)
- Menú de Obsidian Resonance: planeta oscuro con costas de obsidiana, mar de líquido negro y un agujero negro lejano. La escena se dibuja en tiempo real, sin ilustraciones de fondo.
- Se retiran las imágenes antiguas que se superponían a los botones líquidos y minerales del menú.
- Los consejos tienen su propia línea encima de la tarjeta de habilidad, sin superponerse con otros textos.
- Numeración: los cambios pequeños avanzan 0.36.1, 0.36.2...; una actualización grande pasa a 0.37.0.
- El resto de pantallas y skins conserva su diseño. No hubo una descarga pública independiente de esta versión.

## 0.35.0

- La versión instalada aparece siempre abajo a la izquierda, en todas las pantallas y skins.
- Ajustes > Versiones: Preguntar antes, Automáticamente o Manualmente. Búsqueda de versiones estables en GitHub, descarga con progreso y cancelación, e instalación al cerrar Pulse.
- Paquetes firmados y verificados; recuperación de archivos si falla la sustitución. No se reemplazan canciones, niveles, skins personales, ajustes ni récords.
- Historial público y descargas en https://github.com/XhuzZombie/Pulse/releases. Las copias antiguas incompletas se identifican como archivo, sin inventar versiones descargables.

## 0.34.0

- Las descripciones emergentes conservan oculto el cursor al quedar inmóvil; los menús y diálogos interactivos mantienen su puntero.
- Obsidian Resonance: materiales líquidos animados, minerales suspendidos y reflejos del color elegido en los tres objetos del menú. Los cristales se separan al acercar el cursor y responden al pulso musical.
- Biblioteca con soporte líquido, filas minerales dimensionadas y marcos independientes de las portadas. Título, artista, notas y duración tienen espacio reservado junto a los controles.
- Ajustes con cortes minerales y deslizadores de cristal. Receptores de obsidiana en las posiciones originales de cada modo.
- Colores y cuatro acabados aplicados a materiales, reflejos y contornos; las escenas de Obsidian se retiran al cambiar de skin. Kinetic Bloom conserva su diseño aprobado.

## 0.33.0

- Kinetic Bloom recupera la onda vertical de hojas y flores en los niveles. Las hojas diagonales siguen retiradas; las flores inferiores son más grandes y pulsan con suavidad.
- Los carteles caen desde arriba una sola vez al abrir el juego, después del fundido inicial, y se asientan con un pequeño rebote. Las aves esperan a que terminen de caer para posarse.
- Aves con recorridos por delante y detrás de los carteles, frenado al cruzarse, picoteos suaves entre vecinas, vuelos compartidos y despegue al hacer clic. Colibríes más rápidos y rutas curvas a distancia.
- La casa se apoya en un campo continuo. El humo sale sin interrupciones durante periodos largos y se disipa suavemente. Humo y auroras evolucionan con el tiempo y conservan su estado al visitar los ajustes.
- La farola junto al molinillo se dibuja detrás de las flores cercanas, manteniendo su iluminación local.
- La flor de Jugar permanece abierta sobre la pantalla y sigue abriéndose para revelar circularmente la biblioteca. Volver viaja sin pausa ni texto ampliado; los carteles dan paso a sus páginas con un fundido completo.

## 0.32.0

- Kinetic Bloom: aves con vuelos compartidos, miradas entre vecinas y alas inmóviles al descansar. No todas buscan un cartel.
- Casa más cercana y conectada al campo, con humo suave intermitente. Farolas más grandes apoyadas sobre el reproductor y el suelo, con iluminación cálida más amplia.
- Auroras con cortinas y pliegues de luz; estrellas con destellos delicados.
- Seis líneas independientes por ráfaga: la cola sigue el recorrido anterior de la punta. Las flores recuperan su posición con un balanceo que se amortigua.
- Sol y luna para elegir Día/Noche. Cursor floral compacto; al desactivarlo se recupera el cursor de Pulse.
- La flor cubre la pantalla al abrir Biblioteca; Volver se expande y sale hacia el extremo opuesto. Entrada suave a los carteles.
- En partida, flores al ritmo por todo el borde inferior sustituyen las hojas laterales. Los acordes conservan su aspecto.
- Corregidos el recorte superior del collar del disco y el color de Con rango al activarlo.

## 0.31.0

- Kinetic Bloom tiene Día y Noche en Ajustes > Interfaz, junto a los colores de la skin. Se guardan por separado de la combinación pastel.
- Noche incorpora Luna, estrellas, auroras en algunas visitas, luciérnagas y dos farolas: una sobre el reproductor y otra junto al molinillo. Las luces iluminan su entorno; la casita del fondo conserva una iluminación cálida y distante. De día no hay farolas.
- Nubes en distintos planos y una casita con flores al fondo a la derecha. Se retira la vegetación de las esquinas superiores.
- Diez aves de distintas siluetas, incluidos dos colibríes: entran y salen de pantalla y pueden compartir los carteles en seis posiciones. Los colibríes observan en el aire y mantienen el pico sobre el centro de la flor mientras mueven el cuerpo.
- Viento desde distintos puntos de la derecha; sus filamentos se separan, cambian de altura y describen remolinos independientes. Las flores reaccionan con más movimiento local.
- Collares de discos más densos, con grupos de hojas y flores que se apartan desde su propio punto del borde.
- Carteles sensibles al cursor y al punto del toque, con cuerdas y flores que acompañan el balanceo. Transiciones suaves en biblioteca, Mis niveles y pestañas de ajustes.
- Cursor floral según tu combinación de colores, desactivable en Ajustes > Interfaz. Restaurar los colores conserva la elección Día/Noche y la del cursor.
- Se conserva el funcionamiento del molinillo, el nenúfar y la partida, junto con las demás skins y los archivos personales.

## 0.30.0

- Kinetic Bloom: más flores y mayores en el suelo y los carteles, con cinco familias nuevas. Los acentos del cuaderno y las tarjetas siguen el color elegido.
- Siete aves ilustradas con giro y profundidad: cinco pájaros de jardín y dos colibríes. Alternan recorridos, aterrizajes, observación, aseo y visitas al néctar; respetan la opción de movimiento.
- El viento cambia de forma durante su recorrido. El molinillo conserva su dibujo y funcionamiento.
- Las flores rodean todo el borde del disco y se apartan radialmente. Los discos de canciones fuera de la vista terminan su regreso detrás del cuaderno.
- El nenúfar conserva su apertura; sus pétalos cambian según la combinación elegida. Miel abre un girasol con centro oscuro y texto claro.
- Receptores con marcas florales y aro de llegada más claro. Ondas laterales de hojas y flores; acordes con camino de hojas, flor giratoria y silueta de destino.
- Volver sale de la biblioteca a la primera. Los ajustes no vacían su contenido entre pestañas y los gráficos 3D usan texto legible sobre papel.

## 0.29.0

- Kinetic Bloom usa flores ilustradas de siete familias: rosas, margaritas, cosmos, acianos, anémonas, ásteres y girasoles. Hojas, flores y carteles se mueven por separado.
- Nueve combinaciones pastel: eliges un solo color y el jardín coordina sus flores, tinta y detalles. La flor del reverso del disco cambia de especie según la combinación.
- Nenúfar más pequeño y carteles más grandes. La hoja conserva su centro y ondula el borde; al abrirse se encoge mientras aparecen cuarenta pétalos en capas. Las barras musicales siguen el contorno y cambian de color.
- Ráfagas visibles que recorren la pantalla, con intensidad y pausas aleatorias. Las plantas responden al llegar el viento a su posición; el molinillo acelera y se detiene, y su palo se inclina ligeramente.
- Pájaro con alas independientes y vuelo más rápido. Lámpara apoyada sobre el césped, con llama que baja de intensidad y vuelve a encenderse. Más naturaleza y azul en la franja inferior.
- Estrellas con extremos de lápiz finos que sobrepasan las esquinas; selección de barras marcada por un trazo vertical.
- Anillas fuera del cuaderno. Los discos alcanzan el tamaño de la fila y salen por fuera del papel antes de reaparecer delante; se conservan los cambios simultáneos.
- Se conservan las demás skins y todos los archivos personales.

## 0.28.0

- Kinetic Bloom rehecha: fondo de papel más despejado, biblioteca sobre cuaderno y ficha de canción con espacio para sus datos y acciones. Los marcos se generan para el tamaño de cada control, sin estirar la misma tira de flores.
- Nenúfar cenital con hoja y pétalos separados que se abren mediante movimiento; carteles sujetos al borde superior por cuerdas. Ramas con brisa, pájaro en vuelo, molinillo con ráfagas y luz variable de la lámpara.
- Barras, estrellas y símbolos con trazos de lápiz. Las plantas de los discos permanecen en su soporte y se apartan al levantar el disco; no viajan pegadas a la portada.
- El aspecto de Obsidian Resonance, Astra Cathedral y Pulse · Escenario se conserva. Las posiciones y tolerancias de las notas siguen siendo las mismas.
- Editor 3D: el cubo destaca el tramo que está sonando; mover el cursor tras seleccionar un punto prepara otro sin modificar el anterior. El instante escrito se conserva y no se permite sustituir accidentalmente otro punto del mismo sonido e instante.
- Deshacer agrupa el arrastre de un eje; los cambios de volumen con teclado también se pueden deshacer. Cambiar el inicio de una pista resincroniza su audio. «Toda la canción» incluye las pistas sin recorrido propio y las rutas individuales conservan prioridad.
- Desactivar 3D o marcar audio 3D original desactiva los efectos espaciales de las pistas. La curva se reutiliza mientras no cambia el tramo; el panel 3D oculto deja de calcular su vista.
- Páginas, secciones y decoraciones ocultas dejan de animarse. Cambiar de skin retira la transición anterior y libera las imágenes de su caché; al probar un nivel se suspende el editor conservado hasta volver.
- Los marcos de Bloom tienen un límite de caché de 64 MB y sus símbolos reutilizan sus imágenes. Cambiar de resolución no acumula indefinidamente cuadernos de otros tamaños.
- Se conservan canciones, niveles, preferencias, récords y recursos personales. ARTE.md y SKINS.md se entregan junto al ejecutable; la guía existente dentro de data/skin no se sobrescribe.

## 0.27.0

- Cuatro skins ilustradas integradas: Obsidian Resonance, Kinetic Bloom, Astra Cathedral y Pulse · Escenario. Cada una utiliza objetos, materiales, composición y fuentes propios.
- Obsidian combina cristal, minerales y líquido oscuro; Bloom, un jardín dibujado con nenúfar de Jugar, discos florales y cuaderno de ajustes; Astra, sellos, vidrieras y libro antiguo; Pulse, objetos de DJ y ondas musicales inferiores.
- Selección en Ajustes > Interfaz > Skin. Los colores de esta skin se guardan por separado y personalizan sus acentos sin reemplazar las ilustraciones.
- Ajustes > Video permite elegir calidad visual, vibración, Animaciones y efectos y Partida limpia. Esta última reduce el fondo y la decoración conservando las señales necesarias para jugar.
- Los receptores conservan la disposición de cada modo, incluida la U de Qua. Las skins no cambian las tolerancias temporales, las notas ni las reglas de los modificadores.
- La guía SKINS.md describe las opciones. Las láminas originales se conservan como referencia; Spider-Man permanece como idea.
- Las fuentes redistribuidas incluyen sus licencias OFL en Licencias.

## 0.26.1

- Editor completo: el cubo muestra inmediatamente la curva lateral y vertical del tramo editado, con el mismo recorrido que reproduce el audio. Los puntos nuevos también tienen vista previa antes de guardarlos.
- El tramo seleccionado se ilumina; los dos anteriores se mantienen tenues. El último punto avisa cuando necesita un siguiente punto para definir la curva de salida. El movimiento De golpe se identifica como un salto.
- El panel de sonido 3D se puede plegar con < y reabrir con >. La transición es suave y conserva los valores y controles.
- Las nuevas propuestas de skins se revisan por separado. Esta versión conserva las skins ya instaladas.

## 0.26.0

- Tres skins incluidas: Obsidian Resonance (metal y núcleo segmentado), Kinetic Bloom (pétalos y filamentos) y Astra Cathedral (órbitas y constelaciones). Selección en Ajustes → Interfaz → Skin. Formas vectoriales, fondos, marcas, botones y receptores propios; colores personalizados por skin.
- Mejora del diseño actual sin sustituir tus imágenes: botones del menú con cintas de luz y núcleos, iluminación coherente y textos estables.
- Discos independientes: colocación rápida, elevación y descenso gradual de los bordes, regreso más lento con curvas y cambios suaves de velocidad. Se acumulan las selecciones sin reiniciar las animaciones anteriores; los destinos siguen el scroll y la posición real de las cartas. Fuera de vista, los discos regresan detrás de una carta del borde.
- Aguja rígida con cápsula rectangular: solo la punta vibra con la música. Scratch durante el cambio, needle drop al colocar y música después del sonido. Pausar no cancela las animaciones de retorno.
- Modificadores: desplazamiento suave sobre todas las cartas y encabezados. Disrupters oculta una zona mucho mayor del aro, aumentando con las estrellas.

## 0.25.1

- Nueve modificadores con estrellas integradas directamente en su cuadrado. Cada intensidad cambia efectos y multiplicador; Memory no tiene estrellas.
- Tres variantes de intrusos geométricos con piezas flotantes y siluetas propias.
- Récords separados por intensidad, conservando los récords anteriores. AutoPass no modifica el progreso.

## 0.25.0

- Once modificadores nuevos: Very easy, Very difficult, Night, Perfect!, No Fail, Fake, Health, Don't Touch, Disrupters, 10 fingers y Random.
- Very easy añade hasta un 30% de notas en huecos disponibles; Very difficult retira aproximadamente un tercio. Los nombres invertidos son intencionados. No se alteran los niveles guardados.
- Perfect!, No Fail y Health son condiciones de derrota alternativas: todo Perfecto, ningún fallo o vida limitada. No Fail no es invencibilidad. Un intento fallido no se guarda como récord completado.
- Fake usa aros discontinuos con una X. Ignorarlos no penaliza; pulsarlos descuenta al menos tres notas base o el 8% de los puntos acumulados, y equivale a tres fallos de precisión.
- Don't Touch da un aviso antes de golpear precisión/nota y puntos. Expulsa al personaje con Espacio (configurable). Disrupters asoma figuras geométricas alrededor de las teclas.
- 10 fingers añade dos botones en Kraken: Q y P inicialmente, configurables en Ajustes → Controles → Modificadores. Los perfiles que ya usan esas teclas reciben alternativas libres.
- Random redistribuye dentro de cada mano y cambia entre intentos; no se ofrece en Puño porque solo tiene una tecla por mano.
- Récords separados por condiciones; AutoPass evita las notas falsas, expulsa intrusos y no guarda progreso. Práctica conserva sus límites de segmento.
- Editor: Switch y Blocked se despliegan solo al abrir su sección. Curvatura 3D con dos barras: lateral y vertical, combinables. Recorridos acotados sin esquinas por recorte; modo Constante conserva velocidad por distancia.
- Propuestas de skins pendientes de elección: seis estilos completos y 64 ideas en docs/PROPUESTAS-SKINS.md. No se aplica ninguna skin nueva.

## 0.24.1

- Estrellas de los selectores con el dibujo anterior, conservando sus animaciones.
- Favoritos con corazón clásico: contorno vacío y relleno rojo al activarlo.
- Altavoz del ejemplo de velocidad reducido a 32 × 28. Descarta archivos no reproducibles, conserva la canción al pausar/reactivar y explica si el volumen está silenciado. Comprobado con clic, señal de audio real y cambios de velocidad en directo.

## 0.24.0

- Editor con guía breve al entrar, cierre con X y botón Guía para volver a verla. No exige prácticas.
- Completo integra pistas, lectura, reproducción, pulso y decoración en sus secciones. Volúmenes de pistas actualizados en directo y reproductores conservados al editar automatizaciones.
- Seleccionar una nota o evento permite cambiarlo al momento. Duración indica segundos reales del tramo; mover el cursor no desplaza la nota seleccionada.
- Sonido 3D: reinicio individual de X/Y/Z, control detrás/delante invertido, movimientos Suave, De golpe y Constante, curvatura y recorrido visible de los dos tramos anteriores. Historial ordenado por tiempo. Constante conserva la velocidad por distancia también en curvas.
- Portada permite elegir una imagen o varios fotogramas PNG/JPG/WebP ordenados por nombre para animarla. La velocidad de animación aparece junto a Portada en Completo.
- Decoraciones con nombres claros, vista previa y seguimiento de la pista elegida. «Prepárate» detecta subidas musicales del catálogo y admite marcas manuales en Básico y Completo: indica el comienzo de la parte fuerte y avisa antes.
- Enfoques relativos a cada dificultad; Zig Zag, azul, identifica secuencias de recorrido alterno.
- Modificadores en cartas cuadradas animadas, multiplicador individual y total. Switch y Blocked usan las estrellas de la skin. Memory no tiene estrellas: muestra las teclas al iniciar la cuenta atrás y las desvanece antes de comenzar la canción.
- Interruptores con transición suave, favorito con corazón rojo y pop, ajustes de márgenes y brillos de botones, precisión alta con arcoíris y brillo continuo alrededor del inicio semicircular de las mantenidas. Rangos centrados en resultados.
- Engranaje de ajustes en la pausa: la partida permanece detenida. Ejemplos animados de lectura y reproducción; el ejemplo musical empieza silenciado y se activa con su altavoz. Calidad visual, vibración, animaciones y partida limpia pasan a Vídeo.

## 0.23.0

- HUD con posiciones estables, precisión en tonos claros, combo destacado por hitos y posición personal que celebra adelantamientos. Ajustes → Juego → Partida limpia reduce fondos y decoración conservando notas y valoraciones.
- Rango: las canciones muy inferiores a tu habilidad no producen desgaste ni sirven para obtener habilidad por repetición. Las primeras partidas informativas ajustan con rapidez; después se estabiliza. Un mal resultado aislado pesa menos que un patrón. Superar un récord no añade habilidad automáticamente.
- Resultados: precisión, récord y rango separados; práctica directa del peor fragmento, mapa de errores por tecla y consejos basados en patrones suficientes de la partida.
- Bucles de práctica con tres segundos previos sin notas anteriores al segmento. Progresión opcional: tres vueltas con al menos 95 % y sin fallos aumentan la velocidad en 0,05×, hasta 1,5×. Los límites del fragmento respetan las notas mantenidas; práctica no escribe récords ni rango.
- Biblioteca con memoria de filtros, búsqueda, canción abierta y desplazamiento; favoritos, «Practicar luego», recientes y sin probar. «Adecuado para mí» prioriza recomendaciones orientativas y explicadas sin ocultar el resto. Las condiciones del récord muestran velocidad y modificadores.
- Selección rápida: los discos completan un recorrido abreviado y enlazan con la última selección pendiente, sin bloquear los controles. Las navegaciones seguidas acortan las transiciones.
- Editor Básico / Completo: pistas de audio separadas, automatización de lectura y reproducción, posiciones 3D manuales, pulso, patrones decorativos, modificadores programados y portadas animadas. Los paquetes .pulselevel incluyen esos medios y ajustes.

## 0.22.0

- Precisión: el aro llega al mismo radio que las bolitas y el destello de impacto se activa en el instante nominal. Las ventanas de valoración se miden en milisegundos reales y no dependen de la anticipación visual; también conservan su duración real al cambiar la velocidad de reproducción.
- Respuesta de pulsación inmediata con animación independiente del acierto. Valoraciones con Temprano, A tiempo o Tarde; en mantenidas y acordes se indica Inicio o Final. Una omisión, una pulsación equivocada y una interrupción temprana tienen señales y mensajes diferentes.
- Mantenidas recuperables: soltar demasiado pronto registra una interrupción y rompe el combo, pero permite volver a mantener y evaluar el final. Retomar no concede puntos ni borra el fallo; las interrupciones repetidas de la misma nota no se pueden usar para obtener ventajas. Si no se retoma, también falla el final.
- Entrega de acordes: hasta 120 ms reales entre soltar el origen y pulsar el destino, en cualquiera de los dos órdenes. La valoración sigue dependiendo del momento de ambas acciones. Se acepta un toque corto en el destino dentro de esa entrega.
- Lectura: símbolos de pulsación, mantenida y acorde; el destino del acorde se reconoce desde su aparición. El rombo de suelta se ilumina al llegar el final y conserva el interior hueco. El tramo libre tiene una barra temporal delimitada.
- La práctica del tutorial ya no modifica la calibración. La calibración explícita inicial permanece.
- Ajustes → Juego distingue Velocidad de lectura (0,5–2×, solo anticipación visual) y Velocidad de reproducción (ritmo musical y puntuación). La lectura no crea marcas separadas ni añade multiplicadores.
- Biblioteca: filtros combinables de Coordinación (verde), Resistencia (amarillo) y Velocidad (rojo), con hexágonos redondeados e iconos de las mecánicas. Se muestran en canciones y variantes cuando sus patrones tienen ese énfasis. Las canciones reúnen las etiquetas de sus variantes visibles; varios filtros muestran cualquiera de los enfoques seleccionados. Los descriptores se calculan a partir de simultáneas, solapamientos, carga sostenida y repeticiones de tecla/mano, no del volumen musical. El catálogo los lleva precomputados para conservar la carga gradual.

## 0.21.0

- Cambio de discos más ágil: llegada en unos 0,98 s, aguja superior que se aparta y baja, sonido de contacto ligeramente anticipado y vibración con la música. El disco anterior sale por fuera de la carta; si su canción está fuera de vista, se oculta detrás de la carta del extremo correspondiente.
- Cartas de información con altura estable y autores/títulos limitados a dos líneas; el texto completo aparece al mantener el cursor. Las notas y la duración permanecen visibles.
- Combo visible desde 10, sin multiplicador escrito. Los multiplicadores de puntuación siguen funcionando. Los recorridos de acordes pueden cruzar cualquier zona de la interfaz.
- Nuevo botón Jugar con forma de cápsula y disco integrado; controles de reproducción más juntos.
- Audio → Sonido 3D → Ver más: Sonido espacial, Cambio de posición, Ubicación de sonido, Seguimiento de 3D en ritmo y Seguimiento inteligente. Ubicación de sonido suspende el movimiento y lo restaura al desactivarse si estaba activo. Una vista de cubo con oyente y fuente muestra la posición elegida mediante X, Y y Z.
- Escenarios acústicos: Habitación, Sala de estar y Cafetería. El seguimiento visual desplaza el énfasis de luces y barras hacia la fuente sin mover las notas.
- Seguimiento inteligente: ocho familias de recorridos, alternancia de acentos, acercamientos y cambios de altura, entrada gradual y variación moderada de volumen. Usa los golpes y la energía real; las 55 canciones del catálogo incluyen análisis para anticipar subidas. Las canciones nuevas sin análisis reaccionan a la señal en tiempo real.

## 0.20.0

- Dirección visual basada en una referencia generada con Higgsfield y realizada con dibujo nativo: vinilo curvo para Jugar, fundas apiladas para Mis niveles, dial para Ajustes, navegación con iconos de instrumento, paneles de cristal oscuro y medallones de rango. Conserva las imágenes del usuario y los colores de las skins.
- Reproductor del menú con mandos propios en blanco y plata: sin rellenos de color, brillo tenue al pasar el cursor y controles por teclado.
- El disco anterior desaparece suavemente al salir por los límites superior o inferior de la biblioteca. Su máscara sigue la posición real de la lista, incluso al desplazarse.
- Audio → Sonido 3D → Ver más: movimiento continuo, velocidad 0,15–3×, profundidad espacial y dos planos de posición X/Y y X/Z. Los planos comparten X y admiten arrastre o flechas. Con movimiento continuo desactivado, conserva la posición; al apagar el 3D general, todas las opciones quedan atenuadas y bloqueadas.
- Ocho canciones nuevas: 55 canciones, 2.640 variantes de origen y 984 disponibles según clasificación editable. Las 2.256 variantes anteriores mantienen exactamente sus notas, tiempos e identificadores.

## 0.19.0

- Partida: combo y puntos centrados, posición personal sin texto extra, modificadores al pie, pausa discreta con ESC. Asura y Kraken forman una V; si el tamaño invade la interfaz se usa una fila superior ajustada al espacio.
- Ritmo: detector de transitorios de la música, iluminación y líneas laterales reactivas. Las secciones con un aumento notable de densidad tienen preparación y un impacto decorativo que no mueve las notas.
- Acordes: recorridos libres por la zona de teclas, con entradas y salidas alrededor del círculo y protección de los indicadores. Editor → selecciona un acorde → Recorrido… permite añadir y mover puntos, copiar un recorrido y reutilizarlo en otro nivel. La luz avanza a velocidad constante por distancia en cada tramo.
- Mantenidas: el extremo del rombo queda hueco y el brillo sigue también el comienzo semicircular. Perfecto y Excelente tienen destellos detrás, sin barra inferior. Switch usa portales de color para el cambio y esquinas doradas para el retorno.
- Biblioteca: búsqueda de canciones/artistas, resultados incompatibles atenuados, filtros animados sin ocultar los controles, desplazamiento fraccional, hover sin recortes, estrellas reales disponibles y ajuste suave del deslizador al soltarlo. La canción del menú aparece primero; si no cumple los filtros se muestra incompatible. Los discos siguen sus posiciones reales mientras se desplaza o despliega la lista. Se ven los soportes vacíos y el disco anterior regresa por detrás de las cartas. Durante el cambio suena scratch, después needle drop, y al terminar este comienza la canción. Pausar mantiene el silencio también al volver al menú.
- Tutorial: practicar es opcional, los ejercicios varían las teclas y la sincronía se afina con muestras consistentes durante la práctica. Calibración inicial con dos rectángulos que llegan a un rectángulo central.
- Música: todas las canciones pueden sonar en el menú. Los archivos de CM se han reunido en CB manteniendo identificadores y marcas. Al salir de la biblioteca continúa la canción escuchada y después cambia a otra. Reproductor transparente con cristal definido, vuelta de disco y título que se desvanece al cambiar.
- Sonido 3D: movimiento panorámico, profundidad y variación espacial opcionales. En el editor puedes marcar «Esta canción ya tiene audio 3D», compartido entre sus versiones. Se conserva la mezcla original incluso durante cruces entre canciones. Al desactivarlo se deja de aplicar el efecto de Pulse; no se intenta borrar un efecto ya grabado en el archivo.

## 0.18.0

- Ajustes con barra lateral: Juego, Audio, Video, Controles e Interfaz. Velocidad de partida 0,50–1,50×, tamaño de botones, vibración visual y presets Baja/Media/Alta.
- Audio con General/Música/Efectos, selección de salida, sincronía en milisegundos, amplitud estéreo opcional y frecuencia de mezcla 44,1/48/96 kHz. Cambiar la frecuencia requiere reiniciar; no mejora por sí mismo la calidad del archivo original. El ajuste se guarda en override.cfg junto al ejecutable.
- Video: resoluciones que caben en la pantalla actual, ventana a resolución nativa, pantalla completa, ventana sin bordes a pantalla completa, VSync y brillo. Pausa/reinicio y controles de práctica también se pueden reasignar.
- Deslizadores sin cambios accidentales con la rueda y con el color o degradado completo de la skin. La biblioteca desplaza con inercia, resalta canciones al pasar el cursor y atenúa su barra cuando está inactiva. Nuevo orden por duración en ambas direcciones.
- Cambios de pantalla por fundido sin capturar la pantalla ni aplicar zoom. Selector continuo de estrellas, nota que aparece desde transparente y precisión cero representada por una raya. Resultados con fundido entre gráfica y valoraciones.
- Precisión más pequeña arriba a la izquierda, color gradual según el acierto y arcoíris cerca del 100 %. Información de partida agrupada a su lado, nombre centrado y puntos debajo. Valoraciones más altas con nuevas animaciones; chispas con el color de la nota acertada.
- Ondas al pulsar el ratón, controles acordes al tema y navegación con flechas, Intro, Esc y Retroceso. La opción Con vídeo/Sin vídeo aparece únicamente si la canción tiene vídeo. En práctica o a velocidad distinta de 1× se usa la portada para evitar vídeo desincronizado.
- La velocidad cambia la reproducción y el tono de la canción, el tiempo real de las notas y el multiplicador de puntos (velocidad elevada a 1,5). Cada velocidad conserva marcas separadas; el cálculo de rango tiene en cuenta su duración efectiva. La práctica mantiene su sistema independiente y no guarda puntos ni rango.

## 0.17.0

- Interfaz nativa renovada siguiendo una referencia visual generada con Higgsfield: botones finos, paneles oscuros, contornos luminosos contenidos y texto de lectura más clara. Se conservan las imágenes del usuario y la personalización de las skins.
- Biblioteca sin marco exterior. Al desplegar una canción hay una fila por dificultad y un deslizador de estrellas; las marcas aparecen en unos 0,6 s. Ordenar por dificultad conserva todas las filas y su animación gradual. Las filas muestran notas, duración y densidad en notas/segundo; dentro de cada dificultad y estrella se ordenan por densidad.
- Catálogo visible inicial: 864 variantes de 47 canciones. Las 25 clasificadas como potentes ofrecen Difícil/Extremo en todos los modos; las otras 22, Fácil/Normal en Puño/Qua. La clasificación inicial utiliza ritmo, densidad de ataques e intensidad del audio; puede corregirse con «Potente» en el administrador. Las 2.256 fuentes originales se conservan para poder revertir la selección, junto con tus ediciones y marcas.
- Ajustes separados en Sistema, Visual, Controles y Apariencia. Movimiento, partículas, iluminación reactiva y sacudida tienen controles independientes bajo el interruptor general de efectos.
- Calibración con sonido y señal visual antes del tutorial. Muestra una estimación robusta del desfase y permite repetir u omitir. El tutorial tiene clics para practicar y ajuste fino de sincronía; la música de fondo permanece detenida.
- Práctica sin marcas ni rango: retroceso, segmentos repetibles, velocidad 0,50–1,50× y controles reasignables. Segmentos y velocidad se guardan por nivel. La música conserva el tono; en práctica se usa la portada en lugar del vídeo para permitir saltos fiables.
- Un rango por modo. El rango anterior se conserva en Qua; Puño, Asura y Kraken comienzan su propia calibración. Las marcas personales anteriores se señalan en la barra y muestran tu posición; superar tu mejor marca con al menos 90 % añade 3 de habilidad al terminar una partida con rango. No se concede por reiniciar o en práctica/Autopass.
- Resultados con aparición progresiva de los recuentos, después la gráfica y un consejo opcional basado en la partida. Se conserva un historial de hasta diez marcas por mapa y combinación de modificadores.
- Intercambio local `.pulselevel`: exportar desde Mis niveles, con imagen o con vídeo; importar desde Mis niveles. Las variantes del catálogo comparten una sola copia de cada medio. Los archivos importados idénticos se reutilizan y los paquetes se validan antes de instalarse. El servicio online y abrir paquetes con doble clic desde Windows quedan para otra fase.
