<p align="center"><img src="docs/diseno/logo_aprobado.png" width="160" alt="Icono de Shelfio"></p>

# Shelfio

Toda tu colección, en un solo lugar. Biblioteca personal de libros, mangas, cómics y otras publicaciones para Android.

Kotlin · Jetpack Compose · Material 3 · Room · Navigation Compose · CameraX + ML Kit. Los datos se guardan solo en el móvil: no hay cuentas ni servidor propio. La app funciona siempre en vertical.

## Qué hace

- La barra de abajo tiene **Inicio · Biblioteca · Añadir · Estantes · Gráficas**. El tipo «Manga» se llama **Lecturas asiáticas** (manga, manhwa, manhua y novela ligera).
- **Inicio**: saludo, búsqueda, contadores (Libros, Lecturas asiáticas, Cómics y Otros; tocar uno abre la Biblioteca filtrada), botón «Añadir», préstamos activos, últimos añadidos, En lectura y Pendientes de compra (primero los de prioridad alta).
- **Añadir**: el «+» de abajo o «Añadir» en Inicio preguntan **qué quieres añadir** (Libro / novela, Lecturas asiáticas (manga, manhwa, manhua y novela ligera), Cómic u Otro) y abren su formulario con un **buscador por título** que rellena la ficha. Todo se puede escribir o corregir a mano. Al crear una serie se crea su primer tomo.
- **Biblioteca**: búsqueda (título, autor, editorial, ISBN, ubicación y a quién se prestó), filtros por tipo y por estado de la colección (Completas, Me faltan, En publicación). Cada tarjeta enseña el estado editorial: «Original: …» y «Tu idioma: …» (solo los que estén rellenados).
- **Ficha de serie**: portada, datos, otros títulos, estado editorial, progreso y lista de tomos (deslizar un tomo a la derecha lo edita y a la izquierda lo borra; mantenerlo pulsado también lo borra). «Lo tengo» y estado de lectura con un toque (en un libro suelto, la barra de lectura), «Añadir siguiente tomo», «Añadir los tomos que me faltan», portada (foto o galería), estantes y sus **trofeos** (bronce, plata, oro y platino; al tocar uno se explica cómo se consigue o por qué ya lo tienes). Si solo hay un tomo se ve como un libro normal. El tipo se puede cambiar en Editar (por ejemplo, de Otro a Cómic).
- En libros y «Otro» que no tienes, la **prioridad de compra** se elige solo en la propia ficha, en «Tu ejemplar» (la nota de compra, en «Editar»). En series con tomos, en la pantalla de cada tomo.
- **Tomo** (en libros se llama «volumen»): número, título, ISBN (con cámara), lo tengo, **barra de lectura** (Nada · Un cuarto · Mitad · Entero; el libro del deslizador se abre y se cierra y el estado Sin leer, Leyendo o Leído cambia solo; Pausado y Abandonado aparte), ubicación física, prioridad y nota de compra si no lo tengo, préstamo (la fecha de devolución no puede ser pasada) y portada propia: foto, galería o «Portada de la serie».
- **Lista de deseos**: todos los tomos que no tienes, agrupados por serie, con búsqueda, orden por prioridad, fecha o título, y «Lo he comprado» (pregunta dónde lo guardas). Arriba sale el **total** («Faltan 48 tomos · 412,50 €»), el aviso de series sin precio y, con presupuesto mensual, en cuántos meses la completas; cada serie lleva su subtotal. Se filtra por tipo y por prioridad, y el total cambia con los filtros.
- **Calculadora de coste**: en la ficha de la serie se apunta a mano el **precio por tomo** y en la de un tomo su **precio propio** (ediciones especiales, tomos dobles), que manda sobre el de la serie. Se acepta coma o punto y no hay negativos; vacío es «sin precio». El **coste pendiente** suma los tomos que no tienes y el **valor de mi colección** los que sí; solo cuentan los tomos que existen en la app y las series sin precio no suman, pero se avisa. En Inicio sale la tarjeta «Completar tu colección: X €», en Perfil las dos cifras y el **presupuesto al mes** (opcional), en Gráficas el coste pendiente por tipo y en el informe PDF los dos totales y el desglose por serie. Importes siempre como 1.240,50 €.
- **Préstamos**: en los dos sentidos. «Prestar» (lo que es tuyo) y «Me lo han prestado» (lo que no es tuyo), con «Marcar como devuelto». Pestañas He prestado, Me han prestado e Historial; retrasados en rojo y búsqueda por persona. Solo se guarda el nombre.
- **Estantes** (antes «Colecciones»): agrupaciones tuyas («Favoritos», «Fantasía»…); una serie puede estar en varios. Cada estante sale como una tarjeta con su foto (galería, cámara o la portada de una serie) o, si no tiene, las portadas de sus últimas series. Dentro: buscador, **ordenar** (título A-Z/Z-A, autor A-Z/Z-A, último o primero añadido), **filtros** (tipo, leídos/no leídos, prestados/no prestados, completas/me faltan y con platino) y botón **«Añadir»**: de tu biblioteca o una nueva con el buscador, que al guardarse entra en el estante. Con el interruptor **Lista / Estantería** se ve como una estantería de verdad: un lomo por cada tomo que tienes (o que te han prestado), con el color de su portada, en baldas de madera de 10 lomos; un trofeo marca las series con platino, unas manos los tomos que has prestado y unas manos rojas los que no son tuyos. La app recuerda la última vista elegida.
- **Logros**, estilo consola (desde Perfil o el icono de copa de Gráficas): 19 trofeos de bronce, plata y oro, el **Platino de Shelfio** al tenerlos todos y cuatro trofeos por serie (bronce: primer tomo leído; plata: la mitad; oro: completa; platino: completa, toda leída y finalizada, con su frase por tipo: «¡Excelsior!» en cómic, «Nakama» en lecturas asiáticas, «Página a página» en libros y «Universo expandido» en otros; un libro u «Otro» de un solo volumen solo da bronce al llegar a la mitad con la barra y plata al leerlo entero, sin oro ni platino). Aviso «¡Trofeo desbloqueado!» al conseguirlos y 4 estilos de trofeo a elegir en Perfil. **Antitrampas**: cada tomo leído cuenta una sola vez y como mucho 20 al día (lo que ya estaba leído al estrenar los logros cuenta entero) y un trofeo conseguido no se pierde.
- **Gráficas** (última pestaña de abajo): barras que comparan libros, lecturas asiáticas, cómics y otros (todos o solo los que elijas, por ejemplo dos) según lo que tengo, leídos, leyendo, pendientes o series; con dos tipos dice la diferencia y con uno solo lo compara consigo mismo (tengo, pendientes, leídos y leyendo, y qué porcentaje tienes). Debajo, «¿De qué he leído más?» con el porcentaje leído de cada tipo.
- **Perfil** (botón arriba a la derecha de Inicio, Biblioteca, Estantes y Gráficas; no está en la barra de abajo): estadísticas, accesos a Lista de deseos y Préstamos, **webs recomendadas** (ListadoManga, AbeBooks, MangaDex, AniList, MangaUpdates, Google Books, Open Library y Comic Vine, con su logo; al tocarlas se abren en el navegador. El logo lo da el servicio de iconos de Google) y ajustes: nombre del saludo, clave propia de Google Books (opcional), **copia de seguridad** (exportar, compartir e importar .zip), **informe PDF** con el estilo de la app (portada oscura con logo y totales, una ficha con portada por serie, estantes como baldas de portadas, lista de deseos y préstamos) y, solo en la versión de pruebas, **datos de prueba** para cargar y borrar ejemplos.

### Portadas

Si no hay portada real, la app dibuja una con código: azul para libros, violeta para mangas, cian para cómics y gris azulado para «Otro». La portada real viene del resultado elegido en el buscador, de una foto («Hacer foto») o de la galería del móvil («Galería»). Se guarda en el móvil y se ve sin conexión. En todos los tipos, la app pregunta si la imagen va «Solo portada» o también en los tomos o volúmenes (cada uno recibe su propia copia). La portada del buscador se guarda aparte: «Quitar» una foto vuelve a ella, y si se quita también esa, vuelve a la generada. La foto de un tomo nunca pasa a ser la portada de la serie.

## Cómo se buscan los libros

1. Eliges el tipo en «¿Qué quieres añadir?».
2. El **buscador por título** pregunta a las fuentes de ese tipo y junta los resultados, sin repetidos y con su portada:

| Tipo | Fuentes | Clave |
|---|---|---|
| Libro / novela | Google Books + Open Library | Google: de la app (restringida a Android) o del usuario |
| Lecturas asiáticas (manga, manhwa, manhua y novela ligera) | AniList + MangaUpdates (cada resultado dice si es manga, manhwa, manhua o novela ligera) | No hacen falta |
| Cómic | Google Books + Open Library + Comic Vine | Comic Vine: de la app |
| Otro | Google Books + Open Library | Google |

3. Al tocar un resultado se rellena la ficha. Con AniList y MangaUpdates puedes **elegir el título principal** en un desplegable (uno solo) y **guardar otros** en otro desplegable donde se marcan varios (inglés, original japonés o coreano…) en «Otros títulos»; también se pueden escribir a mano y la búsqueda los encuentra. MangaUpdates da autor, sinopsis y estado al elegirlo, pero no la editorial española. Comic Vine da la serie original (editorial, año, número de entregas), no la edición española ni el autor.
4. Lo que la fuente no trae se queda vacío: la app nunca inventa datos.
5. El campo **ISBN (Opcional)** tiene un botón de **cámara**: lee el código de barras (ML Kit) y lo escribe. Ya no se buscan datos por ISBN, porque Google Books fallaba demasiado con ediciones españolas.

## Instalar

Descarga la APK desde [Releases](https://github.com/peter1323/Shelfio/releases/latest). Si no sabes cuál elegir, la `universal` vale para cualquier móvil con Android 8.0 o superior. Si ya tienes Shelfio, instálala encima: no se pierden los datos.

## Pendiente y fuera de alcance

- **Más adelante**: campos distintos en el formulario según el tipo.
- **Fuera de alcance**: varias ediciones de una misma serie, sincronización en la nube (la copia de seguridad cubre el cambio de móvil) e iOS.
