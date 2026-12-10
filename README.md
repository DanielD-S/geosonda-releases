# Instalar GeoSonda y comprobar que el instalador es el original

Esta guía es para quien usa GeoSonda en Windows 10 u 11, sin conocimientos
técnicos. Explica cómo instalarla, qué hacer si Windows o el antivirus
muestran un aviso y cómo revisar uno mismo que el archivo es el auténtico.

## 1. Descargar

1. Entra a <https://github.com/DanielD-S/geosonda-releases/releases/latest>.
2. Abajo, en **Assets**, descarga `GeoSonda-Setup-X.Y.Z.exe` (X.Y.Z es el
   número de versión, por ejemplo `0.2.0`).

Descárgalo solo desde esa página. Si alguien te lo envía por correo, chat o
pendrive, compruébalo como se explica en el punto 4 antes de abrirlo.

## 2. Instalar

Abre el archivo descargado y sigue el asistente. Puedes elegir si quieres un
acceso directo en el escritorio (viene marcado).

- **No pide permisos de administrador**: se instala solo para tu usuario, en
  la carpeta `%LOCALAPPDATA%\Programs\GeoSonda`
  (por ejemplo `C:\Users\tu_nombre\AppData\Local\Programs\GeoSonda`).
- Crea un acceso en el menú Inicio y, si lo dejaste marcado, en el escritorio.
- La primera vez que GeoSonda abre un visor de mapas descarga el navegador que
  usa por dentro (Chromium, unos 150 MB). Solo pasa una vez; necesita internet.

## 3. Si Windows muestra «Windows protegió su PC»

Es la pantalla azul de **SmartScreen**. Aparece porque el instalador todavía
no tiene **firma digital** (un certificado comprado que identifica al
fabricante) y porque cada versión nueva es un archivo que Windows aún no ha
visto muchas veces. No significa que se haya encontrado un virus.

Si lo descargaste de la página del punto 1 (y, si quieres más seguridad, lo
comprobaste como en el punto 4):

1. Pulsa **Más información**.
2. Pulsa **Ejecutar de todas formas**.

## 4. Comprobar que el archivo es el original (SHA-256)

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

## 5. Revisarlo tú mismo en VirusTotal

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

## 6. Si tu antivirus lo bloquea (falso positivo)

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

## 7. Desinstalar

En Windows 11: **Configuración → Aplicaciones → Aplicaciones instaladas →
GeoSonda → Desinstalar**. En Windows 10: **Configuración → Aplicaciones →
Aplicaciones y características → GeoSonda → Desinstalar**. Se borra la carpeta del programa, sus accesos directos y el
navegador Chromium que descargó. Los archivos que hayas extraído (GeoPackage,
CSV, KMZ) no se tocan: quedan donde los guardaste.

## 8. Avisar un problema

En <https://github.com/DanielD-S/geosonda-releases/issues>. Indica la versión, qué
aviso apareció (una captura ayuda) y, si es un antivirus, cuál.
