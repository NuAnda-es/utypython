# NuAnda UtyPython

**Sviluppo Python.** Hai scritto uno strumento in Python e vuoi darlo a chi non ha Python installato. Con NuAnda UtyPython trascini il file .py, scegli un'icona .ico o .png e crei il programma: su Windows, una cartella con l'exe, i suoi dati e, se vuoi, il suo installer; su un Mac con chip Apple, l'applicazione .app e il suo .dmg. Prima ti dice quali librerie mancano, le installa e, se una non si installa, ti spiega il perché con parole semplici.

[Pagina del programma e prova gratuita di 3 giorni](https://nuanda2.com/it/software/utypython) · In spagnolo: [README.md](README.md) · In catalano: [README.ca.md](README.ca.md)

> In questo repository c'è la documentazione di NuAnda UtyPython: cosa fa, domande frequenti e segnalazioni di errori. Qui non si scarica il programma.

![NuAnda UtyPython](https://nuanda2.com/img/nuanda-utypython-it.webp)

## Come convertire Python in exe passo per passo

1. **Trascina il file .py** nella finestra o sceglilo. NuAnda UtyPython ti mostra le librerie installate e quelle mancanti.
2. **Scegli l'icona**, un file .ico o .png.
3. **Scrivi i dati del programma**: nome, versione, autore e copyright, che compaiono nelle proprietà dell'exe.
4. **Crea il programma**, in una cartella o in un file unico, con o senza console.
5. **Provalo e crea l'installer.** NuAnda UtyPython apre il programma appena creato, ti dice se si avvia o si chiude con un errore e ne prepara l'installer.

![NuAnda UtyPython con un file .py appena trascinato: librerie installate, mancanti e da aggiornare, icona, dati del programma e la cartella di dati trovata da sola](https://nuanda2.com/img/nuanda-utypython-programa-it.webp)

Tutto si fa da una finestra, senza scrivere comandi. Il file .py viene spostato nella cartella del programma, accanto all'exe, all'icona e ai dati. In modalità cartella, le librerie stanno tutte insieme nella cartella «File»: in vista c'è solo quello che ti serve, e il programma si apre subito.

## Tutto quello che fa NuAnda UtyPython, in una sola finestra

Di solito, per convertire Python in exe, si scrivono comandi nel terminale, si indovina quale libreria manca, si riprova e alla fine si scopre che il programma non parte su un altro computer. NuAnda UtyPython fa tutto questo lavoro al posto tuo e ti avvisa di ogni problema prima che lo trovi chi riceve il programma:

- **Apre il .py in uno o due decimi di secondo** e trova da solo i file di dati che usa il programma.
- **Ti dice quali librerie mancano** e le installa una alla volta.
- **Se una libreria non si installa, ti spiega perché** con parole normali e cosa devi fare.
- **Mette la tua icona** sull'exe, sulla cartella e nella finestra del programma, anche con tkinter e CustomTkinter.
- **Scrive nome, versione, autore e copyright** nelle proprietà dell'exe.
- **Crea il programma e lo prova**: ti dice se si avvia o se si chiude con un errore.
- **Crea l'installer**, con benvenuto, collegamenti e disinstallazione, come quello di un programma commerciale.
- **Tiene Python aggiornato** con l'installer ufficiale di python.org.

Tutto con il mouse: trascini il file, scegli l'icona e premi un pulsante.

## Creare un eseguibile Python su Windows per chi non ha Python

Di norma un programma scritto in Python funziona solo se il computer su cui gira ha Python e i pacchetti che usa. È un problema quando vuoi passare uno strumento a un collega o a un cliente che non programma.

Convertendo Python in exe, chi riceve il programma deve solo aprirlo. Il file .exe funziona su Windows senza installare Python.

## Un eseguibile con la sua icona e i suoi dati

Uno strumento da consegnare si riconosce prima se ha la sua icona. Scegli un file .ico o un .png, e il PNG diventa .ico con tutte le misure. L'icona compare sull'exe, sulla cartella e nella finestra del programma, anche nelle applicazioni fatte con tkinter o CustomTkinter.

Nelle proprietà dell'exe compaiono il nome, la versione, l'autore e il copyright che scrivi.

## Un installer per il tuo programma

Su Windows, oltre all'exe, NuAnda UtyPython crea l'installer del tuo programma: pagina di benvenuto con la tua icona, immagini nitide a ogni scala di Windows, colori presi dall'icona, collegamenti nel menu Start e sul desktop, e disinstallazione. L'installer contiene anche i file di dati del programma. I testi dell'installer possono essere in italiano, spagnolo, catalano o inglese, e la cartella dell'installer prende il nome dalla lingua: Installatore, Instalador, Instal·lador o Installer.

Quando un cliente aggiorna su Windows un programma creato con UtyPython, i dati che ha modificato restano. Alla disinstallazione può scegliere se conservarli.

![NuAnda UtyPython dopo aver creato il programma: l'exe creato in 6 secondi, 25,7 MB, e il suo installer con collegamenti e disinstallazione](https://nuanda2.com/img/nuanda-utypython-creado.webp)

Su Mac prepara il file .dmg, il formato abituale per distribuire un'applicazione .app.

## Convertire Python in un'app per Mac

Su un Mac con chip Apple (M1 o successivo) e macOS 13 o successivo, NuAnda UtyPython trasforma il tuo file .py in un'applicazione .app con la sua icona e crea il .dmg per consegnarla. Controlla le librerie come su Windows e ti dice se il programma appena creato si avvia.

Per usare NuAnda UtyPython sul Mac serve Python installato.

## Librerie: cosa manca e perché non si installa

Quando apri il .py vedi le librerie installate e quelle mancanti. Le versioni nuove si cercano dopo, in secondo piano, così non devi aspettare.

Puoi cercare librerie, aggiornarle tutte o solo quelle che scegli, disinstallarle e salvarne l'elenco per installarlo su un altro computer. Si installano una alla volta e, se una non si installa, NuAnda UtyPython spiega il motivo con parole semplici e ti dice cosa fare:

- una versione di Python troppo nuova per quella libreria
- serve il compilatore Microsoft C++
- un file in uso
- la libreria si installa con un altro nome
- un problema di rete o un conflitto tra versioni
- una dipendenza mancante

![NuAnda UtyPython spiega perché una libreria non si aggiorna: pymupdf 2.3 ha bisogno di onnxruntime, che non esiste ancora per Python 3.15, con cosa fare e l'errore del registro](https://nuanda2.com/img/nuanda-utypython-libreria-it.webp)

Tutto resta annotato in un registro.

Ti è già comparso un errore? Guarda come risolvere «No module named» in PyInstaller.

## Python sempre aggiornato

NuAnda UtyPython ti mostra la versione di Python installata e quella nuova, la aggiorna con l'installer ufficiale di python.org e ti dà l'elenco delle librerie da reinstallare.

Su Windows, inoltre, pulisce i resti delle versioni vecchie e può togliere le voci doppie di IDLE.

## A chi serve NuAnda UtyPython

Lo usano sviluppatori e tecnici che scrivono piccoli strumenti in Python e hanno bisogno che li apra anche chi non ha Python sul computer. L'interfaccia è in italiano, spagnolo, catalano e inglese e su Windows parte nella lingua del sistema.

Se ti serve un programma completo per la tua azienda, possiamo svilupparlo con il nostro servizio di software su misura.

## Cosa fa

- **Apre il .py all'istante.** Trascini il file .py e in una frazione di secondo vedi le librerie installate, quelle mancanti e i file di dati che usa.
- **Icona .ico o .png.** Il PNG diventa .ico con tutte le misure. L'icona va sull'exe, sulla cartella e nella finestra del programma.
- **Programma pronto da consegnare.** Crea il programma in modalità cartella o file unico, con o senza console.
- **Cartella ordinata.** In vista restano l'exe, il .py, l'icona, i dati e l'installer. Le librerie stanno tutte insieme in «File».
- **Niente chiavi per sbaglio.** I file che sembrano contenere chiavi o password non entrano nel programma se non li scegli tu, e UtyPython te lo dice.
- **Installer proprio.** Crea l'installer di Windows con benvenuto, collegamenti e disinstallazione, in italiano, spagnolo, catalano o inglese.
- **Librerie senza sorprese.** Installa, aggiorna o disinstalla le librerie e, se una non si installa, spiega il motivo e cosa fare.
- **Python aggiornato.** Aggiorna Python con l'installer ufficiale di python.org e, su Windows, pulisce i resti delle versioni vecchie.
- **Anche su Mac.** Su un Mac con chip Apple crea l'applicazione .app del tuo programma e il .dmg per consegnarla.

## Per chi è

Per sviluppatori e tecnici che realizzano strumenti in Python e devono consegnarli a persone che non hanno Python installato.

## Sistemi

Windows, macOS

## Installazione

**Windows.** L'installatore non ha un certificato di firma del codice: se Windows SmartScreen lo ferma, premi «Ulteriori informazioni» › «Esegui comunque».

**Mac.** L'installatore non ha un certificato Apple: se macOS lo blocca la prima volta, vai in Impostazioni di Sistema › Privacy e sicurezza e premi «Apri comunque».

Poi apri il programma e vai in **Impostazioni › Inserisci codice** per attivare il codice ricevuto per email.

## Domande frequenti

**Il computer di destinazione deve avere Python?**  
No, il file .exe funziona su Windows senza installare Python.

**Posso dare un'icona all'applicazione?**  
Sì. Scegli un file .ico o .png, e il PNG diventa .ico con tutte le misure.

**Crea anche l'installer del programma?**  
Sì: un installer di Windows con collegamenti e disinstallazione, con i testi in italiano, spagnolo, catalano o inglese.

**Cosa succede se una libreria non si installa?**  
NuAnda UtyPython spiega il motivo con parole semplici e cosa fare, per esempio installare il compilatore Microsoft C++ o usare un'altra versione di Python.

**Che fine fa il mio file .py?**  
Viene spostato nella cartella del programma, accanto all'exe, all'icona e ai dati.

**Cosa succede se la creazione del programma non riesce?**  
La cartella di prima resta com'era. E quando un file viene sostituito, quello di prima si conserva in una copia.

**Bisogna scrivere comandi?**  
No. Trascini il file .py nella finestra e crei il programma con un clic.

**Su quali sistemi funziona?**  
Su Windows e su Mac con chip Apple (M1 o successivo) e macOS 13 o successivo. Su Windows crea programmi .exe e il loro installer; su Mac, applicazioni .app e il loro .dmg. Sul Mac serve Python installato.

**Cosa faccio se il Mac non apre l'installatore?**  
L'installatore per Mac non ha un certificato Apple. La prima volta fai doppio clic sul file .pkg e chiudi l'avviso di macOS. Poi vai in Impostazioni di Sistema › Privacy e sicurezza, fai clic su «Apri comunque» e conferma con la password del Mac.

**Si può adattare alle esigenze della mia azienda?**  
Sì. Se ce lo chiedi, adattiamo il programma o ne facciamo una versione su misura per le tue esigenze. Lo facciamo con il servizio di software su misura.

## Novità

**Versione attuale: 14.4.0.** Tutte le versioni: [CHANGELOG.it.md](CHANGELOG.it.md).

### 14.4.0

- Cartella del programma più ordinata: le librerie stanno in «File» e in vista resta solo quello che ti serve.
- Anche i programmi creati con le versioni precedenti si riordinano quando li ricrei.
- Se la creazione non riesce, la cartella di prima resta com'era. I file sostituiti vengono conservati in una copia.
- I moduli .py del tuo programma vengono riconosciuti e inclusi da soli.
- I file che sembrano contenere chiavi o password non entrano nel programma se non li scegli tu.
- Su Windows, quando un cliente aggiorna il tuo programma, i dati che ha modificato restano.

### 14.3.1

- Un clic sul numero della versione, in basso, cerca gli aggiornamenti: il programma ti risponde sempre.

### 14.3.0

- Il programma ti avvisa quando c'è una versione nuova e, su Windows, si aggiorna da solo.
- Nuovo installatore in italiano, spagnolo e catalano.

## Hai trovato un errore o vuoi una funzione?

Apri una segnalazione in [Issues](../../issues) indicando versione del programma, sistema e cosa è successo. Non inserire password né dati di accesso.

---

© NuAnda SEO Consulting S.L. · [nuanda2.com/it/](https://nuanda2.com/it/)
