# Corporación Ad Astra: credenciales de tripulación

Sitio estático en GitHub Pages: https://adastracorporation.github.io/Membership/

Toma datos y genera la credencial en **PNG** (frente, ficha de rol y reverso por separado o
juntos en una imagen, a elección) o **PDF** (A6, una cara por página). Al escanear un QR, la
vista muestra el frente y la ficha de rol; las descargas incluyen además el reverso con el QR. No guarda nada y funciona aislado: no consume ningún servicio externo.

## Cómo funciona

- **Imágenes solo por enlace.** La foto y el logo se ponen como enlace `https`. El QR guarda solo
  la dirección, así que es pequeño y quien lo escanee ve la imagen con su calidad original.
- **Sin evasiones.** En pantalla nunca se muestran el reverso con el QR ni los IDs de la crew y
  del tripulante: se generan solo en el archivo descargado (PNG o PDF). Así, una captura de la
  vista previa o de una credencial escaneada no sirve como credencial. Al abrir una credencial
  escaneada, el enlace se borra de la barra de direcciones. La única forma de copiarlo es
  *Llevar al Explorador* (ver más abajo), pensado para unirse a una partida.
  Una credencial escaneada **no se puede descargar ni imprimir**: así nadie baja la credencial
  de otra persona. Solo se descarga desde el formulario, al que se llega con la contraseña de la
  crew (al fundarla, al unirse o al renovar).
- **Todo va en el QR.** El QR del reverso contiene la credencial completa: los datos y los enlaces
  de la foto y del logo de la crew, todo comprimido. Al escanearlo, la página la reconstruye. El sitio no recibe nada: los datos van en el fragmento `#C…` del enlace,
  que el navegador no envía al servidor.
- **Entrada.** La página abre directamente el formulario para fundar una crew (sin QR es lo
  único posible); para unirse a una existente se escanea el QR de un miembro.
- **Crews.** Cualquiera puede fundar una: nombre, color, estilo y contraseña. Recibe un
  **ID único** (`CR-XXXXXX`), así que dos crews con el mismo nombre son distintas.
- **Unirse.** Desde la página, *Unirme a una crew* permite escanear con la cámara el QR de un
  miembro o subir una imagen donde se vea (el PNG del reverso, una captura). También se puede
  escanear con la cámara del celular y pulsar *Unirme a esta tripulación*. Luego se escribe la
  contraseña de la crew. La credencial nueva hereda la crew (incluido su logo) y su
  QR también puede invitar.
- **Estilos.** Clásica, Nocturna, Minimal y Ceremonial. Los elige el fundador, que además
  decide si cada miembro puede escoger el suyo. Quien se une recibe el estilo de la crew.
- **Vencimiento.** Las credenciales vencen al año de su emisión, salvo la del **líder** (quien
  fundó la crew), que es permanente. La marca de líder no se hereda al unirse. Una vencida muestra el
  sello *VENCIDA*, no sirve para invitar y se puede **renovar** con la contraseña.
- **Renovar.** Se escanea la credencial vieja, se pulsa *Renovar* y se escribe la contraseña de
  la crew. Sale una credencial nueva, válida por un año, con los mismos datos y la misma fecha de
  **ingreso** (la primera vez que entró a la crew). Solo cambian la emisión y el vencimiento.
- **Cambiar de tripulación.** Un personaje pasa de una crew a otra conservando su historia. Se
  entra desde *Cambiar de tripulación* (en la portada o en la vista de una credencial escaneada):
  1. Se escanea, sube o pega la credencial actual del personaje (tiene que tener estadísticas; si
     no, primero se renueva en su crew). Puede estar vencida.
  2. Se escanea, sube o pega el QR de un miembro de la crew de destino (vigente y de otra crew).
  3. Se ve el antes y el después (ficha y tabla) y se escriben **dos contraseñas**: la de la crew de
     origen (*carta de baja*) y la de la crew de destino. La carta de baja impide que alguien que
     solo tiene una foto de tu QR clone a tu personaje en otra crew. Si la credencial antigua no
     tiene contraseña de crew, no se pide.

  La credencial nueva conserva nombre, especie, pronombres, foto (enlace) y todo el campo `x`
  (estadísticas, nivel, XP, facciones, equipo, tiempo de vuelo, misiones). Nombre y especie quedan
  fijos. La **fecha de ingreso** pasa a ser la del cambio, el cargo se vacía (se elige al emitir),
  el estilo y el logo son los de la crew de destino y la marca de líder no viaja. El **ID de
  miembro cambia** (depende de la crew), así que `x` guarda `tr=<nº de traspasos>.<ID anterior>.<crew
  anterior>`; con eso la Carta Estelar reconoce al mismo tripulante y un enlace de partida (`#X`)
  emitido con el ID anterior se puede aplicar a la credencial nueva.
- **Estadísticas de rol.** Cada credencial lleva una ficha de tripulante para el
  [Explorador estelar](#contrato-con-el-explorador-estelar):
  - Seis estadísticas con base 3 (mín. 1, máx. 10 al crear): Pilotaje, Ingeniería, Ciencia,
    Medicina, Seguridad y Diplomacia.
  - **Reserva por tirada:** *Tirar* lanza 4 + 1d6 (de 5 a 10 puntos) con una animación. Antes era 10 + 3d6 (13-28):
    las fichas creadas así siguen siendo válidas y se reconocen por su total. Se puede repetir 2 veces
    (3 tiradas en total) y la última queda fija; repetir reinicia el reparto. La tirada es
    reproducible: sale de una semilla calculada con el nombre (no usa `Math.random`).
  - **Reparto libre** con +/−: se ven los puntos restantes, no se pasa del máximo ni se gasta más
    de la reserva (bajar una estadística de 3 devuelve puntos) y hay un botón para reiniciar. No se
    puede descargar la credencial hasta repartirlos todos y elegir rol y rasgo.
  - **Rol** (Piloto, Ingeniería, Ciencia, Medicina, Seguridad, Comunicaciones) y **rasgo**:
    Valiente (+1 Seguridad), Curioso (+1 Ciencia), Cauteloso (recibe mitad de daño), Optimista
    (moral baja la mitad en viajes), Gruñón (+1 Ingeniería), Carismático (+1 Diplomacia), Manos
    firmes (+1 Pilotaje y +1 Medicina), Insomne (más riesgo en hibernación), Veterano (+1 Pilotaje,
    Seguridad e Ingeniería). El bonus del rasgo se muestra aparte (rayado en las barras) y no se
    guarda sumado.
  - **Derivados:** Salud máx. = 50 + 5×Seguridad + 5×Medicina; Moral base = 50 + 5×Diplomacia
    (ambos con el bonus del rasgo). Nivel 1 y 0 XP al crear; salud actual 100 % y moral = moral
    base (máx. 100).
  - Al **renovar** se conservan; solo cambian con una partida del Explorador. Una credencial
    antigua sin estadísticas se sigue leyendo (con un aviso) y se completan al renovarla; el líder,
    que no renueva, tiene para eso el botón *Completar estadísticas*.
  - El campo del texto libre que antes se llamaba «Rol» ahora es **Cargo en la crew** (Capitán,
    Líder…); el rol de juego es aparte.
- **Webapp instalable.** Se puede instalar en el celular o el computador:
  - *Instalar app* aparece en la cabecera cuando el navegador lo permite (Chrome, Edge, Android).
    En iPhone/iPad explica cómo hacerlo desde Safari (Compartir → *Añadir a pantalla de inicio*).
  - Funciona sin conexión: `sw.js` guarda solo los archivos del sitio, nunca credenciales ni
    imágenes externas. Con conexión usa siempre la versión publicada (red primero).
- **Actualizar** (botón de la cabecera):
  - *Después de una partida:* se pega el enlace que da el Explorador estelar (`…#X…`). Abre la
    actualización de personaje, igual que al abrir ese enlace. También acepta un enlace `#C…`.
  - *La app:* busca una versión nueva y, si la hay, la aplica y recarga. El punto rojo del botón
    avisa cuando ya se descargó una. El workflow de Pages pone el commit en `sw.js` en cada
    publicación, y así se detecta la versión nueva.
- **Imágenes por enlace.** La foto y el logo son siempre un enlace `https`: el QR guarda solo la
  dirección y la imagen se ve en su calidad original, GIF incluidos. Depende de que el enlace siga
  activo, y el sitio que la aloja verá quién abre la credencial. Quien se une hereda el enlace del
  logo de la crew. Las credenciales antiguas con la imagen dentro del QR se siguen viendo; al
  renovarlas, la página pide el enlace.
- **Aislado.** La Content-Security-Policy de `index.html` bloquea en el navegador cualquier
  conexión fuera del sitio, salvo las imágenes `https` que el propio usuario enlaza (y wsrv.nl al descargar el PNG).

## Detalles técnicos

- Enlace: `<página>#C<base43>`. Base43 usa solo caracteres del modo alfanumérico del QR
  (`0-9 A-Z $ * + - . / :`), más compacto que el texto normal. El QR tiene dos segmentos:
  la dirección (modo byte) y los datos (alfanumérico), con corrección de errores M o L.
- Imágenes: enlaces `https` (≤500 caracteres) dentro del bloque de texto.
- Enlaces de Google: un archivo compartido de **Google Drive** se convierte solo a imagen
  directa (`lh3.googleusercontent.com/d/<id>`), y una imagen directa de **Google Fotos**
  (`lh3.googleusercontent.com/…`) se ajusta a 512 px (`=s512`). El enlace de *compartir* de
  Google Fotos (`photos.app.goo.gl/…`) es una página, no una imagen, y convertirlo exigiría un
  servidor: la página lo detecta y guía para copiar la dirección de la imagen.
- **Redes sociales:**
  - Sirven X, Reddit, Pinterest, Bluesky, Tumblr, Fur Affinity, DeviantArt e Imgur. Con el
    enlace de una publicación, la página muestra un botón para abrirla y dice qué dirección de
    imagen copiar (p. ej. `https://pbs.twimg.com/…`). Las páginas de Imgur se convierten solas
    y las imágenes de X se ajustan a tamaño mediano.
  - No sirven Instagram, Facebook, Threads, Discord, TikTok, Telegram ni iCloud: abren
    páginas y las direcciones de sus imágenes caducan (Discord, en unas 24 horas). La página
    lo explica y sugiere usar otro servicio.
- Imágenes cuyo sitio no permite copiarlas (sin CORS, como Google, X y la mayoría de redes): el
  navegador no deja que la página lea sus píxeles, así que **solo al descargar el PNG** se piden a
  través de [wsrv.nl](https://wsrv.nl), un servicio público y gratuito de imágenes que sí lo
  permite (wsrv.nl ve la dirección de la imagen). En pantalla, al escanear y en el PDF se usa el
  enlace original. Si wsrv.nl no la obtiene, el PNG lleva el emblema y se avisa.
- Bytes (v5, binario):
  - **Cabecera de 31 bytes:** banderas, ID de crew en 30 bits, color RGB, emisión e ingreso en días desde 2020 y hash crudo de 16 bytes.
  - **Bloque de texto:** `nombre␟especie␟pronombres␟crew␟cargo␟x␟foto␟logo` (`␟` = `\x1f`, sin vacíos al final).
- **Compresión.** Se prueban cuatro variantes y se guarda la más corta: tal cual, deflate, diccionario y diccionario + deflate.
  - El diccionario cambia 30 fragmentos frecuentes por un byte (`0x01`-`0x1E`): `https://`, los dominios de imágenes más usados, las claves de `x`, «Corporación»…
  - La bandera bit 3 marca deflate y el bit 15 del largo marca diccionario.
  - En una credencial típica con dos enlaces ahorra un 33 %: el QR pasa de 206 a 138 caracteres.
  - La Carta Estelar tiene una copia exacta del diccionario; no se puede cambiar su orden.
- Versiones anteriores: v4 y v3 llevaban el texto sin diccionario y las imágenes en bloques
  `[tipo<<4|formato][largo][bytes]` (WebP, JPEG o enlace). Se siguen leyendo.
- Carga: html2canvas (~200 KB) solo se descarga al pedir el PNG, y jsQR (~130 KB) solo al
  leer un QR sin lector nativo del navegador (BarcodeDetector); qrcode va minificado.
- Contraseña: PBKDF2-SHA256, 210 000 iteraciones. La sal incluye el ID de la crew, su estilo
  y si los miembros pueden elegir estilo; alterar eso en un QR invalida la contraseña.
- ID de miembro `AA-XXXX`: derivado de nombre, especie e ID de crew; no cambia al renovar.

## Contrato con el Explorador estelar

El Explorador estelar (carta estelar y simulador de rol de Ad Astra, en el navegador) lee y
escribe exactamente este formato. Todo viaja en enlaces y QR: no hay servidor ni conexión entre
los dos sitios.

### A) Campo `x` en la credencial

Sexto texto del QR, después de `r` y con el mismo separador (`[n,e,p,c,r,x].join("\x1f")`),
máx. 160 caracteres:

```
R1;rol=<código>;ras=<Rasgo>;s=<pil>,<ing>,<cie>,<med>,<seg>,<soc>;lv=<nivel>;xp=<xp>;hp=<salud actual 0-100>;mo=<moral 0-100>;t=<semilla>.<nºtirada>.<total>
R1;rol=cie;ras=Curioso;s=3,4,9,5,3,4;lv=1;xp=0;hp=100;mo=75;t=8F3A1C2B.1.21
```

- `rol`: `pil` · `ing` · `cie` · `med` · `seg` · `soc` (Piloto, Ingeniería, Ciencia, Medicina,
  Seguridad, Comunicaciones).
- `ras`: nombre exacto del rasgo (`Valiente`, `Curioso`, `Cauteloso`, `Optimista`, `Gruñón`,
  `Carismático`, `Manos firmes`, `Insomne`, `Veterano`).
- `s`: valores repartidos **sin** el bonus del rasgo, en el orden pil, ing, cie, med, seg, soc. Al
  leer se aceptan 1-12 (las mejoras de partida pueden pasar de 10).
- `hp` es la salud actual en porcentaje (0-100); `mo`, la moral actual (0-100).
- `t`: semilla (8 dígitos hexadecimales), número de tirada (1-3) y total (5-10; las credenciales antiguas, 13-28).
- Opcionales, en este orden entre `mo` y `t`: `fa`, `iv`, `fv`, `ms`, `mi` (ver *Fin de misión*) y
  `tr=<nº de traspasos>.<ID de miembro anterior>.<ID de crew anterior>` (p. ej. `tr=1.AA-K7QZ.CR-ABC234`),
  que se añade al cambiar de tripulación.
- Si `x` no cabe en 160 caracteres se recorta el equipo (`iv`) desde el final y, si aún no cabe, las facciones.
- Un `x` inválido se descarta: la credencial se lee sin estadísticas.

**Tirada reproducible.** `semilla` = FNV-1a de 32 bits sobre los bytes UTF-8 del nombre
normalizado (`NFC`, sin espacios al inicio o final, espacios internos colapsados, minúsculas).
Para la tirada `n`, el PRNG es mulberry32 con estado inicial `(semilla XOR (n × 0x9E3779B1)) >>> 0`
(multiplicación de 32 bits, `Math.imul`); cada dado es `1 + floor(azar() × 6)`; se tira un solo dado y
`total = 4 + dado` (las antiguas: tres dados y `total = 10 + suma`). Con `semilla` y `n` cualquiera puede recalcular los dados y comprobar el total.

### B) Actualización desde una partida: `#X…`

`<página>#X<base43>`, donde los bytes son deflate-raw de un JSON UTF-8:

```json
{"v":1,"id":"AA-XXXX","n":"Nombre","e":"Especie","x":"R1;...","res":"resumen breve de la partida"}
```

`id` es el ID de miembro: SHA-256 de `[n,e,i].join("|")` normalizado NFC y en minúsculas →
`"AA-"` + 4 símbolos de `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (byte % 32), con `i` el ID de la crew.
Al abrirlo, la página borra el fragmento de la barra de direcciones y muestra *Actualización de
personaje desde una partida*, el resumen y las estadísticas nuevas. Luego pide escanear o subir el
QR de la credencial actual (o pegar su enlace), compara antes/después y rechaza la credencial si su
ID no coincide con `id`. Con la contraseña de la crew emite la credencial renovada con el `x`
nuevo, conservando la crew, la fecha de ingreso, la marca de líder y los demás datos.

### C) Exportar al Explorador

En la vista de una credencial escaneada vigente, *Llevar al Explorador* copia al portapapeles el
enlace de la credencial (`<página>#C…`). En el Explorador se pega ese enlace, o se sube el PNG del
reverso, para unirse a una partida.

## Límites

- Es un control social, no de seguridad: todo ocurre en el navegador y el hash de la
  contraseña va en cada QR. Alguien con conocimientos técnicos puede saltárselo, y una
  contraseña corta se puede adivinar por fuerza bruta. Usa frases largas.
- Con enlaces y compresión el QR es simple. Se lee bien desde la pantalla o impreso a buen tamaño; muy pequeño puede costar.
- El vencimiento usa el reloj del dispositivo que escanea.
- Para el PNG, las imágenes enlazadas sin CORS dependen de wsrv.nl; si no responde, el PNG lleva
  el emblema. El PDF siempre las incluye.

## Archivos

```
index.html   página
app.js       lógica: formularios, empaquetado, QR, estilos, PNG y PDF
style.css    estilos de la página y de la credencial
logo.png     emblema   favicon.png  icono
manifest.webmanifest, sw.js   webapp instalable y sin conexión
icon-192.png, icon-512.png, icon-maskable.png, apple-touch-icon.png   íconos de la app
vendor/      html2canvas, qrcode-generator (MIT) y jsQR (Apache-2.0), se cargan solo al usarse
.github/workflows/pages.yml   publica la raíz en Pages en cada push a main
```

## Probar en local

```
python3 -m http.server 8000
```

## Fin de misión (QR general de la Carta Estelar)
Al cerrar una misión, la Carta Estelar muestra **un solo QR** (o enlace `#X…`) para toda la tripulación. Cada jugador,
desde la app: **Actualizar → Escanear QR de la misión** (o subir su imagen), y después escanea o sube su credencial. Members
busca su personaje en la misión, muestra el antes/después y, con la contraseña de la crew, emite la credencial renovada.

Formato (`#X` versión 2, deflate-raw + base43 de un JSON UTF-8):

```json
{"v":2,"mi":{"id":"HEX8","f":"AAAA-MM-DD","nave":"…","dn":730,"ye":2.1,"ly":24.2,"sj":3,"ss":5,"q":2},
 "c":[{"id":"AA-XXXX","n":"Nombre","e":"Especie","x":"R1;…","dv":730,"res":"…"}]}
```

El campo `x` de cada personaje ya trae los valores finales y añade, antes de `t`, `fv=<días de vuelo acumulados>`,
`ms=<misiones completadas>` y `mi=<código de la última misión>`. Una misión no se aplica dos veces a la misma credencial
(se compara `mi`). La versión 1 (un personaje por enlace) se sigue aceptando.

También puede traer, justo después de `mo`, las **facciones** y el **equipo** que el personaje llevaba encima al acabar:

- `fa=aa.lc` lista las facciones separadas por punto: `aa` Corporación Ad Astra, `lc` Liga de Comerciantes Libres, `mh` Manada de Hierro, `ce` Círculo de la Estrella Oscura, `cv` Corsarios del Vacío y `ca` Custodios del Archivo.
- `iv=k,aai,cvc2` lista hasta 6 objetos. Cada uno lleva el código de su facción si lo tiene, una letra y la cantidad cuando es de 2 a 9.
  - Objetos de facción: `i` insignia, `u` uniformes, `s` salvoconducto, `r` reliquia, `t` tecnología, `c` contrabando.
  - Equipo sin dueño: `b` botiquín, `h` herramientas, `a` arma, `d` traductor, `n` sensor, `k` casco.

La ficha los muestra y los conserva. Al subir la credencial a otra partida, el personaje entra con su equipo y su afiliación, y eso influye en si otras facciones lo reconocen. Si no cabe todo en los 160 caracteres de `x`, la Carta recorta el equipo.
