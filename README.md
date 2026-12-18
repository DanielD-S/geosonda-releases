<!--
Este archivo es la página principal (README) del repositorio público
DanielD-S/geosonda-releases: el proceso "Publicar versión" lo copia allá en
cada versión. Escribe pensando en cualquier persona, sin conocimientos técnicos.
Los títulos "1." a "8." se citan como "punto N" en el propio texto: si cambias
su orden, revisa esas referencias.
-->

# GeoSonda

**Encuentra y descarga los datos que hay detrás de los visores de mapas
públicos, sin saber programar.**

GeoSonda es un programa gratuito para Windows, hecho en Chile por Pudumaps, un
proyecto de [Daniel Díaz](https://www.linkedin.com/in/danieldiazsant/). Le pegas
la dirección de un visor de mapas, te muestra qué capas de información hay
detrás y te las deja en un archivo que puedes abrir en QGIS, ArcGIS, Excel o
Google Earth.

**[⬇ Descargar la última versión](https://github.com/DanielD-S/geosonda-releases/releases/latest)**
· [Cómo instalar](#1-descargar)
· [Uso responsable](#uso-responsable)
· [Aviso legal](#aviso-legal)

---

## Por qué existe

Muchísima información pública se muestra en visores de mapas: municipios,
ministerios, servicios del Estado, universidades. Se puede *ver*, pero
descargarla para trabajar con ella suele ser otra historia: no hay botón de
descarga, o hay que saber de servicios web, protocolos y programación.

Obtener datos de sitios web de forma automática (lo que en inglés se llama
*scraping*) es posible hace años, pero ha sido casi exclusivo de quienes
programan. **GeoSonda nace de la necesidad de acercar esa posibilidad al mundo
geo**: que una geógrafa, un planificador urbano, un funcionario municipal, una
estudiante, un periodista o una consultora puedan llegar a los datos públicos
sin escribir una línea de código.

Eso sí, GeoSonda **no «raspa» páginas**. Casi todos los visores públicos piden
sus datos a un **servicio estándar** (ArcGIS, WFS, OGC API y otros), que el
propio organismo publica para eso. GeoSonda encuentra ese servicio y le hace las
mismas consultas públicas, por partes y con pausas para no sobrecargarlo. Tú
decides qué capas bajar.

## Qué hace, en tres pasos

1. **Pegas la dirección** del visor de mapas (o del servicio, si ya la conoces)
   y pulsas **Sondear**.
2. **GeoSonda abre el visor por dentro**, como lo harías tú en el navegador, y
   anota de dónde saca sus datos. Te muestra la lista de capas, con su tipo
   (puntos, líneas o polígonos) y cuántos registros tiene cada una.
3. **Marcas las capas que te sirven y pulsas Extraer.** Puedes bajar todo o
   solo lo de una región o comuna de Chile, en el formato que prefieras:
   - **GeoPackage** (`.gpkg`), para QGIS o ArcGIS.
   - **CSV**, para Excel o planillas.
   - **KMZ**, para Google Earth.

Junto a los datos, GeoSonda guarda una **ficha de la fuente** con una cita
sugerida (institución, nombre de la capa, dirección y fecha de consulta), para
que siempre sepas de dónde salió cada dato y puedas citarlo.

### Si no sabes qué visor tiene lo que buscas

Pulsa **Buscar datos…** y escribe el tema con tus palabras: *relaves*,
*ciclovías*, *plan regulador Valparaíso*. GeoSonda busca en el catálogo
nacional de datos geoespaciales de Chile (<https://geoportal.cl/catalog>) y te
muestra qué institución publica cada dato y de qué fecha es. Eliges uno, pulsas
**Sondear esta ficha** y queda listo para extraer.

Solo aparecen las fichas que llevan directo a un servicio o a un archivo que
GeoSonda sabe abrir, cerca de 4 de cada 10 del catálogo. Algunas pueden fallar
si el servidor de la institución no está respondiendo.

### Predios, roles y avalúos del SII

El Servicio de Impuestos Internos publica su cartografía
[comuna por comuna](https://www.sii.cl/servicios_online/1048-cartografia_digital-.html),
en archivos comprimidos. En GeoSonda abres **Fuentes conocidas**, eliges la
opción del **SII**, marcas las comunas o regiones que necesitas y obtienes estas
capas:

- **Predios**: el contorno de cada uno con su rol, destino, dirección y avalúo
  fiscal. En los edificios y condominios (`Bien común`) indica cuántas unidades
  hay (`UNIDADES`) y cuánto suman sus avalúos (`AVALUO_UNIDADES`).
- **Roles**: un punto por cada rol, incluidos departamentos, bodegas y
  estacionamientos.
- **Áreas homogéneas** (opcional): zonas con el valor unitario del suelo que usó
  cada reavalúo.

Eliges también el formato:

- **GeoPackage** (el que viene elegido): un solo archivo con todas las comunas,
  para QGIS o ArcGIS.
- **GeoJSON**: una carpeta con un archivo por comuna y capa, en longitud y
  latitud (WGS 84), para mapas web o programación. Ocupa cerca del doble que el
  GeoPackage.
- **Tabla CSV**: una carpeta con una tabla por comuna y capa, sin contornos, para
  Excel o planillas. Trae la latitud y longitud de un punto de cada predio. En
  Excel, un rol como `1-2` puede verse como fecha: usa las columnas `MANZANA` y
  `PREDIO`.

Los archivos quedan solo en tu computador. Con el GeoJSON y el CSV se guarda
además `SII_fuentes.txt`, que dice cómo citar la fuente. Cada descarga va a una
carpeta nueva; si con **Cambiar…** eliges una que ya tiene el nombre de esas
comunas, los archivos se guardan ahí mismo, junto a los que tenga y sin
reemplazar ninguno.

Para mirar antes de descargar, elige una comuna y pulsa **Vista previa**: se abre
en tu navegador un mapa con hasta 400 predios de un mismo sector, y al hacer clic
en uno ves su rol, destino, dirección y avalúo. Como el SII solo entrega archivos
completos, GeoSonda baja el de esa comuna para mostrarlo; si después la
descargas, por lo general no lo baja de nuevo.

Antes de usarlos, ten en cuenta:

- Son datos **referenciales**: no acreditan deslindes ni límites comunales,
  regionales o internacionales, pueden tener diferencias con el inmueble y no
  reemplazan un certificado del SII.
- Los términos de uso de sii.cl autorizan el uso **personal y no comercial**,
  citando la fuente. Para usarlos en un trabajo comercial, o para compartir o
  publicar los archivos, pide antes autorización al SII.
- No traen nombres ni RUT, pero la dirección, el rol y el avalúo pueden
  relacionarse con una persona. No los uses para perfilar ni molestar a nadie.
- Un mismo rol puede aparecer en varias filas. Para sumar avalúos sin contar de
  más, usa la capa de roles y suma `AVALUO_TOTAL / VECES`.
- En el GeoPackage, Isla de Pascua y Juan Fernández quedan en capas propias,
  porque usan otro sistema de coordenadas.
- Si el SII no tiene publicado el archivo de una comuna, GeoSonda lo avisa y
  baja las demás.
- En diciembre de 2026, los archivos de once comunas aparecían en la página del
  SII bajo el nombre de otra. GeoSonda busca cada comuna en el archivo donde
  están sus datos y comprueba su contenido; si no calza, no la incluye y te avisa.

## Qué puede bajar y qué no

| Puede bajar (datos con tabla de atributos) | Detecta, pero no baja |
| --- | --- |
| Capas de servidores ArcGIS (MapServer y FeatureServer) | Imágenes de mapa (WMS, WMTS y teselas): son fotos del mapa, no datos. Si el mismo servidor ofrece también los datos de esa capa, GeoSonda los encuentra y los baja |
| Servicios WFS (por ejemplo, de GeoServer) | Teselas vectoriales (MVT): traen geometrías simplificadas |
| Servicios OGC API Features | Sistemas cerrados o hechos a medida, sin un servicio estándar |
| Archivos GeoJSON, KML, KMZ, Shapefile (zip) y GeoPackage | Sitios que exigen usuario y contraseña: GeoSonda **no** entra a ellos |

Cuando un visor no usa un servicio estándar, GeoSonda te lo dice y te muestra
lo que encontró, para que sepas por dónde seguir.

## Requisitos

- Windows 10 u 11.
- Conexión a internet.
- Espacio en disco para el programa y para el navegador que usa por dentro
  (Chromium: unos 130 MB de descarga, cerca de 300 MB en disco), que se
  descarga solo la primera vez que abres un visor.
- No necesitas permisos de administrador.

## Privacidad

GeoSonda no tiene publicidad ni estadísticas de uso, y **Pudumaps no
recibe tu actividad ni los datos que descargas**. Como todo programa que usa
internet, se conecta a otros sitios, y cada uno puede ver tu dirección IP:

- los visores y servicios que tú le indicas y, al abrir un visor, los sitios
  que ese visor usa (mapas de fondo, estadísticas del propio portal, etc.);
- geoportal.cl, cuando abres «Buscar datos…», para leer el catálogo nacional;
  lo que escribes en el buscador no se envía;
- sii.cl, cuando descargas la cartografía del SII; ese sitio puede ver qué
  comunas pides;
- el servidor que entrega el dato, cuando eliges una ficha de ese catálogo y
  pulsas «Sondear esta ficha»; puede ser de la institución o de un tercero;
- GitHub, para buscar si hay una versión nueva;
- el servidor de descarga de Chromium, la primera vez;
- OpenStreetMap y unpkg.com, para la vista previa del mapa.

Los archivos que extraes, el historial y el registro del programa quedan solo
en tu computador. El registro anota lo que hace GeoSonda, los errores, las
direcciones que sondeas y las comunas del SII que eliges; sirve para avisar un
problema y solo sale de tu computador si tú lo copias. Al desinstalar no se
borran: puedes eliminar el historial y el registro a mano, en la carpeta
%APPDATA%\GeoSonda.

---

## Instalar y comprobar que el instalador es el original

Esta parte explica cómo instalar GeoSonda, qué hacer si Windows o el antivirus
muestran un aviso y cómo revisar tú mismo que el archivo es el auténtico.

### 1. Descargar

1. Entra a <https://github.com/DanielD-S/geosonda-releases/releases/latest>.
2. Abajo, en **Assets**, descarga `GeoSonda-Setup-X.Y.Z.exe` (X.Y.Z es el
   número de versión, por ejemplo `0.2.0`).

Descárgalo solo desde esa página. Si alguien te lo envía por correo, chat o
pendrive, compruébalo como se explica en el punto 4 antes de abrirlo.

### 2. Instalar

Abre el archivo descargado y sigue el asistente. Primero te muestra las
condiciones de uso, el aviso legal y la privacidad (los mismos textos de esta
página) y te pide aceptarlos para continuar. Después puedes elegir si quieres
un acceso directo en el escritorio (viene marcado).

- **No pide permisos de administrador**: se instala solo para tu usuario, en
  la carpeta `%LOCALAPPDATA%\Programs\GeoSonda`
  (por ejemplo `C:\Users\tu_nombre\AppData\Local\Programs\GeoSonda`).
- Crea un acceso en el menú Inicio y, si lo dejaste marcado, en el escritorio.
- La primera vez que GeoSonda abre un visor de mapas descarga el navegador que
  usa por dentro (Chromium, unos 130 MB) y lo avisa en pantalla. Necesita
  internet. Puede repetirse tras una actualización que renueve ese navegador.

### 3. Si Windows muestra «Windows protegió su PC»

Es la pantalla azul de **SmartScreen**. Aparece porque el instalador todavía
no tiene **firma digital** (un certificado comprado que identifica al
fabricante) y porque cada versión nueva es un archivo que Windows aún no ha
visto muchas veces. No significa que se haya encontrado un virus.

Si lo descargaste de la página del punto 1 (y, si quieres más seguridad, lo
comprobaste como en el punto 4):

1. Pulsa **Más información**.
2. Pulsa **Ejecutar de todas formas**.

### 4. Comprobar que el archivo es el original (SHA-256)

Cada versión publica una «huella» del instalador, llamada **SHA-256**: un
texto de 64 letras y números. Si el archivo que tienes cambió aunque sea en un
solo byte (descarga dañada o archivo alterado), su huella es otra.

1. En la página de la versión, al final de la descripción, está el bloque
   **Verificación** con el SHA-256. También está en el archivo
   `GeoSonda-Setup-X.Y.Z.exe.sha256` de **Assets** (se abre con el Bloc de
   notas).
2. Abre la carpeta donde descargaste el instalador (normalmente
   **Descargas**).
3. Haz clic en la barra de direcciones de la carpeta, escribe `powershell` y
   presiona Enter. Se abre una ventana azul o negra en esa carpeta.
4. Escribe este comando, cambiando `X.Y.Z` por la versión, y presiona Enter:

   ```powershell
   Get-FileHash .\GeoSonda-Setup-X.Y.Z.exe -Algorithm SHA256
   ```

5. Compara el texto de la columna **Hash** con el publicado. Deben ser
   iguales (da lo mismo si uno está en mayúsculas y el otro en minúsculas).
   - **Iguales**: el archivo es exactamente el que se publicó.
   - **Distintos**: no lo abras. Bórralo y descárgalo de nuevo desde la página
     del punto 1. Si vuelve a pasar, avísanos (punto 8).

Lo mismo hace la actualización automática de GeoSonda por su cuenta: si la
huella no coincide, no instala nada.

### 5. Revisarlo tú mismo en VirusTotal

[VirusTotal](https://www.virustotal.com) es un servicio gratuito que revisa un
archivo con más de 60 antivirus a la vez.

- **Subiendo el archivo**: en virustotal.com, pestaña **FILE**, elige el
  instalador y espera el resultado.
- **Sin subirlo**: pestaña **SEARCH**, pega el SHA-256 publicado y busca. Si
  alguien ya lo revisó, verás el resultado.

Es normal que uno o dos antivirus poco conocidos marquen un programa nuevo y
sin firma digital (lo que se llama un **falso positivo**). Si lo marcan muchos,
no lo instales y avísanos.

Ojo: nadie puede «certificar» que un programa está libre de virus. Lo que sí
puedes comprobar es que el archivo es el mismo que se publicó (punto 4) y qué
opinan los antivirus sobre él (este punto).

### 6. Si tu antivirus lo bloquea (falso positivo)

1. Comprueba primero el SHA-256 (punto 4) y revisa en VirusTotal (punto 5).
2. Si el archivo es el original, repórtalo como falso positivo a tu antivirus:
   - **Microsoft Defender** (el que trae Windows):
     <https://www.microsoft.com/en-us/wdsi/filesubmission> (pide iniciar
     sesión con una cuenta Microsoft). Elige
     «Software developer» o «Home customer», sube el archivo e indica que
     crees que es un falso positivo («Incorrectly detected as malware»).
   - Otros antivirus tienen una página similar; búscala como
     «[nombre del antivirus] false positive».
3. Avísanos también (punto 8), así lo reportamos desde nuestro lado.

No desactives el antivirus para instalar GeoSonda.

### 7. Desinstalar

En Windows 11: **Configuración → Aplicaciones → Aplicaciones instaladas →
GeoSonda → Desinstalar**. En Windows 10: **Configuración → Aplicaciones →
Aplicaciones y características → GeoSonda → Desinstalar**. Se borra la carpeta
del programa, sus accesos directos y el navegador Chromium que descargó. Los
archivos que hayas extraído (GeoPackage, CSV, KMZ) no se tocan: quedan donde
los guardaste. Tampoco se borran tus preferencias ni el registro de errores,
que están en la carpeta `%APPDATA%\GeoSonda`; puedes eliminarla a mano.

### 8. Avisar un problema

En <https://github.com/DanielD-S/geosonda-releases/issues>. Indica la versión,
qué aviso apareció (una captura ayuda) y, si es un antivirus, cuál.

Si el problema ocurre dentro del programa, pulsa **Ver registro** (abajo a la
derecha) y luego **Copiar diagnóstico**, y pega ese texto en tu aviso. Trae la
versión, tu sistema, la dirección que sondeaste y los últimos mensajes y
errores. GeoSonda guarda esos mensajes en un archivo de tu computador
(`%APPDATA%\GeoSonda\geosonda.log`) y no los envía a ninguna parte: solo salen
si tú los copias.

No incluyas contraseñas ni datos personales en el aviso: esa página es pública.
Del diagnóstico se quitan tu nombre de usuario y las claves que vengan en una
dirección, pero revísalo antes de pegarlo.

---

## Uso responsable

GeoSonda existe para facilitar el acceso a **información pública**, no para
saltarse reglas. Antes de tu primera descarga, el programa te muestra un
resumen de estas condiciones y te pide aceptarlas:

- **Descarga solo datos públicos.** GeoSonda no entra a sitios con clave ni
  salta protecciones, y tú tampoco debes hacerlo. Si un visor pide usuario y
  contraseña, un pago o una suscripción, esos datos no son para GeoSonda.
- **Respeta las condiciones de cada portal.** Cada sitio puede tener su propia
  licencia o condiciones de uso: algunas permiten todo, otras piden citar la
  fuente y otras prohíben el uso comercial. Revísalas antes de usar los datos.
  Que un dato se pueda *ver* no significa que se pueda *reutilizar* libremente.
- **Cita siempre la fuente.** GeoSonda guarda una cita sugerida junto a los
  datos; úsala en tus informes, mapas y publicaciones.
- **Cuida los datos de personas.** Algunas capas traen nombres, RUT,
  direcciones, avalúos u otros datos que pueden relacionarse con una persona.
  No los publiques, no los cruces con otras fuentes para perfilar a alguien y no
  los uses para fines distintos de aquellos para los que se publicaron, salvo que
  la ley lo permita.
- **No sobrecargues los servidores.** Descarga solo lo que necesitas y no
  repitas descargas grandes sin motivo. Los servidores públicos los pagamos
  entre todos, y otras personas también los están usando.
- **Si tienes dudas, pregunta.** Ante cualquier duda sobre si puedes usar un
  dato, consulta al organismo que lo publica.

**Usos que no apoyamos**, aunque técnicamente fueran posibles: vigilar o
perfilar personas, acosar, discriminar, saturar o atacar servidores, eludir
cobros o restricciones de acceso, o revender como propios datos de terceros sin
permiso.

## Aviso legal

*Resumen en lenguaje simple. No es asesoría legal; si tienes un caso concreto,
consulta a un abogado.*

En este aviso, «Pudumaps» es el nombre del proyecto con que Daniel Díaz, su
autor, publica GeoSonda.

- **GeoSonda es una herramienta.** Quien decide qué capas descargar y qué hacer
  con ellas es la persona que la usa. En lo que la ley permite, **Pudumaps no
  controla, revisa ni guarda los datos que descargas, y no se hace responsable
  del uso que les des** ni de los daños que ese uso cause a ti o a terceros.
- **Los datos son de quien los publica.** Pertenecen a cada institución o
  portal, con sus propias condiciones. Pudumaps no es dueño de esos datos ni
  garantiza que estén completos, correctos o actualizados. GeoSonda es un
  proyecto independiente: no pertenece a la IDE Chile, a geoportal.cl, al SII ni a
  las instituciones que publican los datos, ni cuenta con su respaldo.
- **Se entrega «tal cual».** GeoSonda se ofrece gratis y sin garantías de que
  funcione con todos los visores ni de que no tenga errores. Un sitio puede
  cambiar en cualquier momento y dejar de ser compatible.
- **Tu responsabilidad.** Al usar GeoSonda te comprometes a respetar la ley
  chilena (y la de tu país, si usas el programa fuera de Chile), en especial
  las normas sobre:
  - **delitos informáticos** (Ley 21.459): no acceder a sistemas sin
    autorización ni saltar medidas de seguridad, y no afectar su
    funcionamiento;
  - **protección de datos personales** (Ley 19.628, y la Ley 21.719 cuando
    entre en vigencia, prevista para el 15-10-2027);
  - **propiedad intelectual** (Ley 17.336), incluidas las licencias y
    condiciones de uso de cada fuente de datos.
- **Límites de este aviso.** Nada de lo anterior excluye la responsabilidad que
  la ley no permite excluir, como la que corresponda por dolo o culpa grave, ni
  limita los derechos irrenunciables que tengas como consumidor.

Si eres titular de un servicio o portal y crees que GeoSonda se está usando de
forma indebida contra él, escríbenos en
[Issues](https://github.com/DanielD-S/geosonda-releases/issues) y lo
revisaremos.

## Sobre este repositorio

Aquí solo se publican los **instaladores** de GeoSonda y esta guía. El código
fuente es privado. Cada versión trae su instalador, su huella SHA-256 y las
novedades, en [Releases](https://github.com/DanielD-S/geosonda-releases/releases).

© 2026 Daniel Díaz (Pudumaps).
