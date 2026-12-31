# NuAnda UtyPython

**Desarrollo Python.** Has hecho una herramienta en Python y quieres dársela a alguien que no tiene Python instalado. Con NuAnda UtyPython arrastras el archivo .py, eliges un icono .ico o .png y creas el programa: en Windows, una carpeta con el .exe, sus datos y, si quieres, su propio instalador; en un Mac con chip Apple, la aplicación .app y su .dmg. Antes te dice qué librerías faltan, las instala y, si alguna no se instala, te explica por qué con palabras sencillas.

[Página del programa y prueba gratis de 3 días](https://nuanda.es/software/utypython/) · En catalán: [README.ca.md](README.ca.md) · En italiano: [README.it.md](README.it.md)

> En este repositorio está la documentación de NuAnda UtyPython: qué hace, preguntas frecuentes y avisos de errores. Aquí no se descarga el programa.

![NuAnda UtyPython](https://nuanda.es/img/nuanda-utypython-portada.webp)

## Cómo convertir Python a exe paso a paso

1. **Arrastra el archivo .py** a la ventana o elígelo. NuAnda UtyPython te enseña las librerías instaladas y las que faltan.
2. **Elige el icono**, un archivo .ico o .png.
3. **Escribe los datos del programa**: nombre, versión, autor y copyright, que aparecen en las propiedades del .exe.
4. **Crea el programa**, en una carpeta o en un archivo único, con o sin consola.
5. **Pruébalo y crea el instalador.** NuAnda UtyPython abre el programa recién creado, te dice si arranca o se cierra con un error y prepara su instalador.

![NuAnda UtyPython con un archivo .py recién arrastrado: librerías instaladas, que faltan y que hay que actualizar, icono, datos del programa y la carpeta de datos encontrada sola](https://nuanda.es/img/nuanda-utypython-programa-es.webp)
*Arrastras el .py y lo ves todo en una pantalla: librerías instaladas, que faltan o que hay que actualizar, icono, datos del programa y archivos de datos.*

Todo se hace desde una ventana, sin escribir comandos. El archivo .py se mueve a la carpeta del programa, junto al .exe, el icono y los datos. En modo carpeta, las librerías quedan todas juntas en la carpeta «File»: a la vista solo está lo que te sirve, y el programa se abre enseguida.

## Todo lo que hace NuAnda UtyPython, en una sola ventana

Lo habitual para convertir Python a exe es escribir comandos en la consola, adivinar qué librería falta, volver a intentarlo y descubrir al final que el programa no arranca en otro ordenador. NuAnda UtyPython hace todo ese trabajo por ti y te avisa de cada problema antes de que lo encuentre quien recibe el programa:

- **Abre el .py en una o dos décimas de segundo** y encuentra solo los archivos de datos que usa el programa.
- **Te dice qué librerías faltan** y las instala una a una.
- **Si una librería no se instala, te explica por qué** con palabras normales y qué tienes que hacer.
- **Pone tu icono** en el .exe, en la carpeta y en la ventana del programa, también con tkinter y CustomTkinter.
- **Escribe el nombre, la versión, el autor y el copyright** en las propiedades del .exe.
- **Crea el programa y lo prueba**: te dice si arranca o si se cierra con un error.
- **Crea el instalador**, con bienvenida, accesos directos y desinstalación, como el de un programa comercial.
- **Mantiene Python al día** con el instalador oficial de python.org.

Todo con el ratón: arrastras el archivo, eliges el icono y pulsas un botón.

## Crear un ejecutable Python en Windows para quien no tiene Python

En principio, un programa escrito en Python solo funciona si el ordenador donde se ejecuta tiene Python y los paquetes que usa. Eso es un problema cuando quieres pasarle una herramienta a un compañero o a un cliente que no programa.

Al convertir Python a exe, quien recibe el programa solo tiene que abrir la aplicación. El archivo .exe funciona en Windows sin instalar Python.

## Un ejecutable con su propio icono y sus datos

Una herramienta que vas a entregar se reconoce antes si tiene su icono. Eliges un archivo .ico o un .png, y el PNG se convierte en .ico con todas las medidas. El icono aparece en el .exe, en la carpeta y en la ventana del programa, también en las aplicaciones hechas con tkinter o CustomTkinter.

En las propiedades del .exe aparecen el nombre, la versión, el autor y el copyright que escribes.

## Un instalador para tu programa

En Windows, además del .exe, NuAnda UtyPython crea el instalador de tu programa: pantalla de bienvenida con tu icono, imágenes nítidas en cualquier escala de Windows, colores sacados del icono, accesos directos en el menú Inicio y en el escritorio, y desinstalación. El instalador lleva dentro los archivos de datos del programa. Los textos del instalador pueden ir en español, catalán, italiano o inglés, y la carpeta del instalador se llama según el idioma: Instalador, Instal·lador, Installatore o Installer.

Cuando un cliente actualiza en Windows un programa creado con UtyPython, los datos que ha modificado se conservan. Al desinstalarlo, puede elegir si los guarda.

![NuAnda UtyPython tras crear el programa: el .exe creado en 6 segundos, 25,7 MB, y su instalador con accesos directos y desinstalación](https://nuanda.es/img/nuanda-utypython-creado.webp)
*Programa creado en 6 segundos, con su instalador al lado. Desde aquí abres la carpeta, el programa o el instalador.*

En Mac prepara el archivo .dmg, el formato habitual para repartir una aplicación .app.

## Convertir Python en una app para Mac

En un Mac con chip Apple (M1 o posterior) y macOS 13 o posterior, NuAnda UtyPython convierte tu archivo .py en una aplicación .app con su icono y crea el .dmg para entregarla. Revisa las librerías igual que en Windows y te dice si el programa recién creado arranca.

Para usar NuAnda UtyPython en el Mac hace falta tener Python instalado.

## Librerías: qué falta y por qué no se instala

Al abrir el .py ves las librerías instaladas y las que faltan. Las versiones nuevas se buscan después, en segundo plano, para no hacerte esperar.

Puedes buscar librerías, actualizarlas todas o solo las que elijas, desinstalarlas y guardar la lista para instalarla en otro ordenador. Se instalan una a una y, si alguna no se instala, NuAnda UtyPython explica el motivo con palabras sencillas y te dice qué hacer:

- una versión de Python demasiado nueva para esa librería
- hace falta el compilador Microsoft C++
- un archivo en uso
- la librería se instala con otro nombre
- un problema de red o un conflicto entre versiones
- una dependencia que falta

![NuAnda UtyPython explica por qué una librería no se actualiza: pymupdf 2.3 necesita onnxruntime, que aún no existe para Python 3.15, con qué hacer y el error del registro](https://nuanda.es/img/nuanda-utypython-libreria-es.webp)
*Un caso real: pymupdf no se actualiza porque su versión nueva necesita una librería que aún no existe para Python 3.15. NuAnda UtyPython lo explica y te dice qué hacer.*

Todo queda anotado en un registro.

¿Ya te ha salido un error? Mira cómo resolver «No module named» en PyInstaller.

## Python siempre al día

NuAnda UtyPython te muestra la versión de Python instalada y la nueva, la actualiza con el instalador oficial de python.org y te da la lista de librerías que hay que reinstalar.

En Windows además limpia los restos de las versiones antiguas y puede quitar las entradas duplicadas de IDLE.

## Para quién es NuAnda UtyPython

Lo usan desarrolladores y técnicos que escriben pequeñas herramientas en Python y necesitan que las abra gente sin Python en su ordenador. La interfaz está en español, catalán, italiano e inglés y en Windows arranca en el idioma del sistema.

Si lo que necesitas es un programa completo para tu empresa, podemos desarrollarlo con nuestro servicio de software a medida.

## Qué hace

- **Abre el .py al momento.** Arrastras el archivo .py y en una fracción de segundo ves las librerías instaladas, las que faltan y los archivos de datos que usa.
- **Icono .ico o .png.** El PNG se convierte en .ico con todas las medidas. El icono va en el .exe, en la carpeta y en la ventana del programa.
- **Programa listo para entregar.** Crea el .exe en una carpeta con el nombre del programa: en carpeta o archivo único, con o sin consola.
- **Carpeta ordenada.** A la vista quedan el .exe, el .py, el icono, los datos y el instalador. Las librerías van todas juntas en «File».
- **Sin claves por error.** Los archivos que parecen contener claves o contraseñas no entran en el programa si no los eliges tú, y UtyPython te avisa.
- **Instalador propio.** Crea el instalador de Windows con bienvenida, accesos directos y desinstalación, en español, catalán, italiano o inglés.
- **Librerías sin sorpresas.** Instala, actualiza o desinstala librerías y, si una no se instala, explica el motivo y qué hacer.
- **Python al día.** Actualiza Python con el instalador oficial de python.org y, en Windows, limpia los restos de las versiones antiguas.
- **También en Mac.** En un Mac con chip Apple crea la aplicación .app de tu programa y el .dmg para entregarla.

## Para quién es

Para desarrolladores y técnicos que hacen herramientas en Python y tienen que entregarlas a gente que no tiene Python instalado.

## Sistemas

Windows, macOS

## Instalación

**Windows.** El instalador no lleva certificado de firma de código: si Windows SmartScreen lo detiene, pulsa «Más información» › «Ejecutar de todas formas».

**Mac.** El instalador no lleva certificado de Apple: si macOS lo bloquea la primera vez, ve a Ajustes del Sistema › Privacidad y seguridad y pulsa «Abrir igualmente».

Después abre el programa y ve a **Ajustes › Introducir código** para activar el código que recibes por correo.

## Preguntas frecuentes

**¿El ordenador de destino necesita Python?**  
No, el archivo .exe funciona en Windows sin instalar Python.

**¿Puedo poner un icono a la aplicación?**  
Sí. Eliges un archivo .ico o .png, y el PNG se convierte en .ico con todas las medidas.

**¿Crea también el instalador del programa?**  
Sí: un instalador de Windows con accesos directos y desinstalación, con los textos en español, catalán, italiano o inglés.

**¿Qué pasa si una librería no se instala?**  
NuAnda UtyPython explica el motivo con palabras sencillas y qué hacer, por ejemplo instalar el compilador Microsoft C++ o usar otra versión de Python.

**¿Qué pasa con mi archivo .py?**  
Se mueve a la carpeta del programa, junto al .exe, el icono y los datos.

**¿Qué pasa si la creación del programa falla?**  
La carpeta anterior queda como estaba. Y cuando se sustituye un archivo, el anterior se guarda en una copia.

**¿Hay que escribir comandos?**  
Ninguno. Arrastras el archivo .py a la ventana y creas el programa con un clic.

**¿En qué sistemas funciona?**  
En Windows y en Mac con chip Apple (M1 o posterior) y macOS 13 o posterior. En Windows crea programas .exe y su instalador; en Mac, aplicaciones .app y su .dmg. En el Mac hace falta tener Python instalado.

**¿Qué hago si el Mac no abre el instalador?**  
El instalador para Mac no lleva certificado de Apple. La primera vez, haz doble clic en el archivo .pkg y cierra el aviso de macOS. Después ve a Ajustes del Sistema › Privacidad y seguridad, pulsa «Abrir igualmente» y confirma con la contraseña del Mac.

## Novedades

**Versión actual: 14.4.0.** Todas las versiones: [CHANGELOG.md](CHANGELOG.md).

### 14.4.0

- Carpeta del programa más ordenada: las librerías van en «File» y a la vista queda solo lo que necesitas.
- Los programas creados con versiones anteriores también se ordenan al volver a crearlos.
- Si la creación falla, la carpeta anterior queda como estaba. Los archivos sustituidos se guardan en una copia.
- Los módulos .py de tu programa se reconocen e incluyen solos.
- Los archivos que parecen contener claves o contraseñas no entran en el programa si no los eliges tú.
- En Windows, cuando un cliente actualiza tu programa, los datos que ha modificado se conservan.

### 14.3.1

- Haz clic en el número de versión, abajo, para buscar actualizaciones: el programa siempre te responde.

### 14.3.0

- El programa te avisa cuando hay una versión nueva y, en Windows, se actualiza solo.
- Nuevo instalador en italiano, español y catalán.

## ¿Has encontrado un error o quieres una función?

Abre un aviso en [Issues](../../issues) indicando versión del programa, sistema y qué ha pasado. No pongas contraseñas ni datos de acceso.

---

© NuAnda SEO Consulting S.L. · [nuanda.es](https://nuanda.es)
