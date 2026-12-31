# NuAnda UtyPython

**Desenvolupament Python.** Has fet una eina en Python i la vols donar a algú que no té Python instal·lat. Amb NuAnda UtyPython arrossegues el fitxer .py, tries una icona .ico o .png i crees el programa: a Windows, una carpeta amb l'.exe, les seves dades i, si vols, el seu propi instal·lador; en un Mac amb xip Apple, l'aplicació .app i el seu .dmg. Abans et diu quines llibreries falten, les instal·la i, si alguna no s'instal·la, t'explica per què amb paraules senzilles.

[Pàgina del programa i prova gratuïta de 3 dies](https://nuanda2.com/programari/utypython) · En castellà: [README.md](README.md) · En italià: [README.it.md](README.it.md)

> En aquest repositori hi ha la documentació de NuAnda UtyPython: què fa, preguntes freqüents i avisos d'errors. Aquí no es descarrega el programa.

![NuAnda UtyPython](https://nuanda2.com/img/nuanda-utypython-ca.webp)

## Com convertir Python a exe pas a pas

1. **Arrossega el fitxer .py** a la finestra o tria'l. NuAnda UtyPython t'ensenya les llibreries instal·lades i les que falten.
2. **Tria la icona**, un fitxer .ico o .png.
3. **Escriu les dades del programa**: nom, versió, autor i copyright, que surten a les propietats de l'.exe.
4. **Crea el programa**, en una carpeta o en un fitxer únic, amb consola o sense.
5. **Prova'l i crea l'instal·lador.** NuAnda UtyPython obre el programa acabat de crear, et diu si arrenca o es tanca amb un error i en prepara l'instal·lador.

![NuAnda UtyPython amb un fitxer .py acabat d'arrossegar: llibreries instal·lades, que falten i que cal actualitzar, icona, dades del programa i la carpeta de dades trobada tota sola](https://nuanda2.com/img/nuanda-utypython-programa-ca.webp)

Tot es fa des d'una finestra, sense escriure cap ordre. El fitxer .py es mou a la carpeta del programa, al costat de l'.exe, la icona i les dades. En mode carpeta, les llibreries queden totes juntes a la carpeta «File»: a la vista només hi ha el que et serveix, i el programa s'obre de seguida.

## Tot el que fa NuAnda UtyPython, en una sola finestra

El més habitual per convertir Python a exe és escriure ordres a la consola, endevinar quina llibreria falta, tornar-ho a provar i descobrir al final que el programa no arrenca en un altre ordinador. NuAnda UtyPython fa tota aquesta feina per tu i t'avisa de cada problema abans que el trobi qui rep el programa:

- **Obre el .py en una o dues dècimes de segon** i troba tot sol els fitxers de dades que fa servir el programa.
- **Et diu quines llibreries falten** i les instal·la una a una.
- **Si una llibreria no s'instal·la, t'explica per què** amb paraules normals i què has de fer.
- **Posa la teva icona** a l'.exe, a la carpeta i a la finestra del programa, també amb tkinter i CustomTkinter.
- **Escriu el nom, la versió, l'autor i el copyright** a les propietats de l'.exe.
- **Crea el programa i el prova**: et diu si arrenca o si es tanca amb un error.
- **Crea l'instal·lador**, amb benvinguda, accessos directes i desinstal·lació, com el d'un programa comercial.
- **Manté Python al dia** amb l'instal·lador oficial de python.org.

Tot amb el ratolí: arrossegues el fitxer, tries la icona i prems un botó.

## Crear un executable de Python a Windows per a qui no té Python

En principi, un programa escrit en Python només funciona si l'ordinador on s'executa té Python i els paquets que fa servir. Això és un problema quan vols passar una eina a un company o a un client que no programa.

En convertir Python a exe, qui rep el programa només ha d'obrir l'aplicació. El fitxer .exe funciona a Windows sense instal·lar Python.

## Un executable amb la seva pròpia icona i les seves dades

Una eina que has de lliurar es reconeix abans si té la seva icona. Tries un fitxer .ico o un .png, i el PNG es converteix en .ico amb totes les mides. La icona surt a l'.exe, a la carpeta i a la finestra del programa, també a les aplicacions fetes amb tkinter o CustomTkinter.

A les propietats de l'.exe surten el nom, la versió, l'autor i el copyright que escrius.

## Un instal·lador per al teu programa

A Windows, a més de l'.exe, NuAnda UtyPython crea l'instal·lador del teu programa: pantalla de benvinguda amb la teva icona, imatges nítides a qualsevol escala de Windows, colors trets de la icona, accessos directes al menú Inici i a l'escriptori, i desinstal·lació. L'instal·lador porta a dins els fitxers de dades del programa. Els textos de l'instal·lador poden anar en català, castellà, italià o anglès, i la carpeta de l'instal·lador porta el nom segons l'idioma: Instal·lador, Instalador, Installatore o Installer.

Quan un client actualitza a Windows un programa creat amb UtyPython, les dades que ha modificat es conserven. En desinstal·lar-lo, pot triar si les desa.

![NuAnda UtyPython després de crear el programa: l'.exe creat en 6 segons, 25,7 MB, i el seu instal·lador amb accessos directes i desinstal·lació](https://nuanda2.com/img/nuanda-utypython-creado.webp)

A Mac prepara el fitxer .dmg, el format habitual per distribuir una aplicació .app.

## Convertir Python en una app per a Mac

En un Mac amb xip Apple (M1 o posterior) i macOS 13 o posterior, NuAnda UtyPython converteix el teu fitxer .py en una aplicació .app amb la seva icona i crea el .dmg per lliurar-la. Revisa les llibreries igual que a Windows i et diu si el programa acabat de crear arrenca.

Per fer servir NuAnda UtyPython al Mac cal tenir Python instal·lat.

## Llibreries: què falta i per què no s'instal·la

Quan obres el .py veus les llibreries instal·lades i les que falten. Les versions noves es busquen després, en segon pla, perquè no hagis d'esperar.

Pots cercar llibreries, actualitzar-les totes o només les que triïs, desinstal·lar-les i desar-ne la llista per instal·lar-la en un altre ordinador. S'instal·len una a una i, si alguna no s'instal·la, NuAnda UtyPython n'explica el motiu amb paraules senzilles i et diu què cal fer:

- una versió de Python massa nova per a aquella llibreria
- cal el compilador Microsoft C++
- un fitxer en ús
- la llibreria s'instal·la amb un altre nom
- un problema de xarxa o un conflicte entre versions
- una dependència que falta

![NuAnda UtyPython explica per què una llibreria no s'actualitza: pymupdf 2.3 necessita onnxruntime, que encara no existeix per a Python 3.15, amb què cal fer i l'error del registre](https://nuanda2.com/img/nuanda-utypython-libreria-ca.webp)

Tot queda anotat en un registre.

Ja t'ha sortit un error? Mira com resoldre «No module named» a PyInstaller.

## Python sempre al dia

NuAnda UtyPython et mostra la versió de Python instal·lada i la nova, l'actualitza amb l'instal·lador oficial de python.org i et dona la llista de llibreries que cal reinstal·lar.

A Windows, a més, neteja les restes de les versions antigues i pot treure les entrades duplicades d'IDLE.

## Per a qui és NuAnda UtyPython

El fan servir desenvolupadors i tècnics que escriuen petites eines en Python i necessiten que les obri gent sense Python a l'ordinador. La interfície és en català, castellà, italià i anglès i a Windows arrenca en l'idioma del sistema.

Si el que necessites és un programa complet per a la teva empresa, el podem desenvolupar amb el nostre servei de programari a mida.

## Què fa

- **Obre el .py a l'instant.** Arrossegues el fitxer .py i en una fracció de segon veus les llibreries instal·lades, les que falten i els fitxers de dades que fa servir.
- **Icona .ico o .png.** El PNG es converteix en .ico amb totes les mides. La icona va a l'.exe, a la carpeta i a la finestra del programa.
- **Programa a punt per lliurar.** Crea l'.exe en una carpeta amb el nom del programa: en carpeta o fitxer únic, amb consola o sense.
- **Carpeta ordenada.** A la vista queden l'.exe, el .py, la icona, les dades i l'instal·lador. Les llibreries van totes juntes a «File».
- **Sense claus per error.** Els fitxers que semblen contenir claus o contrasenyes no entren al programa si no els tries tu, i UtyPython t'avisa.
- **Instal·lador propi.** Crea l'instal·lador de Windows amb benvinguda, accessos directes i desinstal·lació, en català, castellà, italià o anglès.
- **Llibreries sense sorpreses.** Instal·la, actualitza o desinstal·la llibreries i, si una no s'instal·la, explica el motiu i què cal fer.
- **Python al dia.** Actualitza Python amb l'instal·lador oficial de python.org i, a Windows, neteja les restes de les versions antigues.
- **També a Mac.** En un Mac amb xip Apple crea l'aplicació .app del teu programa i el .dmg per lliurar-la.

## Per a qui és

Per a desenvolupadors i tècnics que fan eines en Python i les han de lliurar a gent que no té Python instal·lat.

## Sistemes

Windows, macOS

## Instal·lació

**Windows.** L'instal·lador no porta certificat de signatura de codi: si Windows SmartScreen l'atura, prem «Més informació» › «Executa igualment».

**Mac.** L'instal·lador no porta certificat d'Apple: si macOS el bloqueja la primera vegada, ves a Configuració del Sistema › Privadesa i seguretat i prem «Obre igualment».

Després obre el programa i ves a **Configuració › Introdueix el codi** per activar el codi que reps per correu.

## Preguntes freqüents

**L'ordinador de destinació necessita Python?**  
No, el fitxer .exe funciona a Windows sense instal·lar Python.

**Puc posar una icona a l'aplicació?**  
Sí. Tries un fitxer .ico o .png, i el PNG es converteix en .ico amb totes les mides.

**També crea l'instal·lador del programa?**  
Sí: un instal·lador de Windows amb accessos directes i desinstal·lació, amb els textos en català, castellà, italià o anglès.

**Què passa si una llibreria no s'instal·la?**  
NuAnda UtyPython n'explica el motiu amb paraules senzilles i què cal fer, per exemple instal·lar el compilador Microsoft C++ o fer servir una altra versió de Python.

**Què passa amb el meu fitxer .py?**  
Es mou a la carpeta del programa, al costat de l'.exe, la icona i les dades.

**Què passa si la creació del programa falla?**  
La carpeta anterior queda com estava. I quan se substitueix un fitxer, l'anterior es desa en una còpia.

**Cal escriure ordres?**  
Cap. Arrossegues el fitxer .py a la finestra i crees el programa amb un clic.

**En quins sistemes funciona?**  
A Windows i a Mac amb xip Apple (M1 o posterior) i macOS 13 o posterior. A Windows crea programes .exe i el seu instal·lador; a Mac, aplicacions .app i el seu .dmg. Al Mac cal tenir Python instal·lat.

**Què faig si el Mac no obre l'instal·lador?**  
L'instal·lador per a Mac no porta certificat d'Apple. La primera vegada, fes doble clic al fitxer .pkg i tanca l'avís de macOS. Després ves a Configuració del Sistema › Privacitat i seguretat, fes clic a «Obre igualment» i confirma amb la contrasenya del Mac.

**Es pot adaptar a les necessitats de la meva empresa?**  
Sí. Si ens ho demanes, adaptem el programa o en fem una versió a mida per a les teves necessitats. Ho fem amb el servei de programari a mida.

## Novetats

**Versió actual: 14.4.0.** Totes les versions: [CHANGELOG.ca.md](CHANGELOG.ca.md).

### 14.4.0

- Carpeta del programa més ordenada: les llibreries van a «File» i a la vista queda només el que necessites.
- Els programes creats amb versions anteriors també s'ordenen quan els tornes a crear.
- Si la creació falla, la carpeta anterior queda com estava. Els fitxers substituïts es desen en una còpia.
- Els mòduls .py del teu programa es reconeixen i s'inclouen sols.
- Els fitxers que semblen contenir claus o contrasenyes no entren al programa si no els tries tu.
- A Windows, quan un client actualitza el teu programa, les dades que ha modificat es conserven.

### 14.3.1

- Fes clic al número de versió, a baix, per buscar actualitzacions: el programa sempre et respon.

### 14.3.0

- El programa t'avisa quan hi ha una versió nova i, a Windows, s'actualitza sol.
- Nou instal·lador en italià, castellà i català.

## Has trobat un error o vols una funció?

Obre un avís a [Issues](../../issues) indicant la versió del programa, el sistema i què ha passat. No hi posis contrasenyes ni dades d'accés.

---

© NuAnda SEO Consulting S.L. · [nuanda2.com](https://nuanda2.com)
