## Punti tipici che appaiono all'esame
Sia nelle domande aperte che in quelle chiuse sono presenti questi punti fondamentali da tenere a mente prima di spiegare cos'è l'HTML:
- In HTML5 l'attributo `type` dell'elemento `<input>` è stato esteso fino a supportare **23 tipologie di campi di input**, diversamente dall'HTML4 dove erano 10.
- Il tag `<footer>` contiene tutti i contenuti visualizzati in fondo alla pagina o a una sua sezione.
- I **microdata** sono metadati non visibili all'utente che servono a enfatizzare la semantica della pagina, migliorando l'indicizzazione nei motori di ricerca (SEO).
  Per esempio, immaginiamo di avere la seguente pagina web con le informazioni di una persona o di un libro:
  ```html
  <div>
      <h1>Informatica Teorica</h1>
      <p>Autore: Mario Rossi</p>
      <p>Prezzo: 25.00€</p>
  </div>
  ```
  Un utente umano capisce subito che *"Informatica Teorica"* è il titolo di un libro, *"Mario Rossi"* è l'autore e *"25.00 €"* è il prezzo.
  Tuttavia, per un motore di ricerca (come Google) o uno strumento automatico, questo è solo **testo generico** contenuto in tag generici (`<h1>`, `<p>`). Il computer non "sa" con certezza se Mario Rossi sia l'autore, il personaggio principale di una storia o un cliente. Per questo si ricorre ai **microdata**, che aggiungono particolari attributi (`itemscope`, `itemtype`, `itemprop`) ai tag HTML esistenti: **non cambiano l'aspetto visivo** della pagina per l'utente, ma danno al motore di ricerca la **semantica esatta** di ciascun dato.
  ```html
  <!-- itemscope indica che questo blocco descrive un elemento specifico -->
  <!-- itemtype definisce il "tipo" di elemento, in questo caso un Libro (Book) -->
  <div itemscope itemtype="https://schema.org/Book">

      <!-- itemprop="name" indica che questo è il titolo del libro -->
      <h1 itemprop="name">Informatica Teorica</h1>

      <!-- itemprop="author" indica che questo è l'autore -->
      <p>Autore: <span itemprop="author">Mario Rossi</span></p>

      <!-- itemprop="offers" indica l'offerta commerciale / prezzo -->
      <div itemprop="offers" itemscope itemtype="https://schema.org/Offer">
          <p>Prezzo: <span itemprop="price">25.00</span> <meta itemprop="priceCurrency" content="EUR">€</p>
      </div>

  </div>
  ```
  In questo modo il motore di ricerca capisce che il tipo di oggetto è un libro e la pagina può comparire in un **Rich Snippet**, mostrando risultati migliori.
- Il tag `<audio>` consente di inserire un file audio all'interno della pagina riproducendolo tramite un player integrato; la compatibilità dei formati dipende dal **dispositivo/browser** utilizzato dall'utente.
- Il tag `<canvas>` crea una tela grafica sulla quale si possono realizzare animazioni di elementi tramite le funzioni di **JavaScript**.
- **Style CSS3**: un codice di stile definito **inline** (cioè direttamente all'interno di un tag HTML con l'attributo `style`) **sovrascrive** lo stile definito in un foglio esterno o nella sezione `<head>`.
  In CSS3 abbiamo inoltre i **selettori**, che possono essere:
  - `.name` (con il punto): seleziona tutti gli elementi HTML appartenenti alla **classe** `name`.
  - `#name` (con il cancelletto): seleziona l'unico elemento avente l'**ID** `name`.
  - `tag` (solo nome del tag): seleziona tutti gli elementi di quel determinato **tipo di tag** (es. `p`, `h1`).
### Cos'è una classe e cos'è un ID
Per approfondire queste differenze si può fare riferimento a [W3Schools](https://www.w3schools.com/html/), il sito più famoso su cui andare ad apprendere tutta la logica di HTML.

>[!NOTE] ID
>L'ID è un **identificatore unico**. Funziona esattamente come il codice di una matricola: all'interno di una pagina HTML non possono esistere due elementi con lo stesso ID.

- **Utilizzo tipico**: si usa per identificare elementi unici e strutturali della pagina (es. la barra di navigazione principale, la form di login, il piè di pagina principale).
- **Sintassi CSS**: nel foglio di stile CSS si seleziona preceduto dal simbolo del **cancelletto (`#`)**.

![[Pasted image 20261221140211.png]]

>[!NOTE] La classe
>Una classe è un'**etichetta di gruppo**. Funziona come una categoria e può essere usata su più elementi; uno stesso elemento può avere più classi.

Si usa quando più elementi (anche diversi tra loro) devono condividere lo stesso stile visivo o lo stesso comportamento (es. tutti i bottoni del sito, tutti i paragrafi evidenziati, tutte le immagini con bordo). Nel foglio di stile CSS si seleziona preceduta dal **punto (`.`)**.

![[Pasted image 20261221144420.png]]

In termini di **priorità CSS (specificità)**, le regole definite tramite **ID** sono più "forti" di quelle definite tramite **classe**.
Se lo stesso elemento ha uno stile definito sia tramite ID che tramite classe e le due regole vanno in conflitto (es. `#testo { color: red; }` e `.testo { color: blue; }`), prevarrà lo stile indicato dall'**ID** (diventerà rosso).
## Evoluzione e vantaggi di HTML5
Agli esordi del Web, le pagine erano costituite da semplici ipertesti testuali. Con l'aumento delle prestazioni della rete e il cambiamento delle esigenze degli utenti, i contenuti multimediali complessi venivano integrati tramite plugin proprietari (es. **Adobe Flash**). Nel 2014 il W3C ha rilasciato lo standard **HTML5**, abbandonando i plugin esterni a favore di soluzioni native, più leggere ed efficienti.

I vantaggi fondamentali di HTML5 sono:
- **Interattività nativa**: gestione di animazioni, audio e video senza l'uso di plugin esterni.
- **Pulizia del codice**: sintassi snella che migliora la velocità di caricamento e la leggibilità da parte dei motori di ricerca.
- **Semantica intuitiva**: i tag definiscono le porzioni strutturali del documento (`<header>`, `<nav>`, `<article>`, `<section>`, `<footer>`).
- **Form efficaci**: controlli e validazioni native dei dati nei campi di input senza dover richiamare script JS esterni.
- **Compatibilità cross-browser**: supporto uniforme garantito dai moderni browser desktop e mobile.
- **Cache non in linea**: possibilità di visualizzare il sito web (in parte) anche senza connessione a Internet.
- **Abbandono dei tradizionali cookie**: introduzione di `LocalStorage` e `SessionStorage` per salvare dati in locale con maggiore velocità, capacità e sicurezza.
- **Geolocalizzazione**: funzionalità nativa utilizzabile in qualsiasi punto della pagina per definire la posizione.
- **SEO**: informazioni semantiche strutturate nei dati di ricerca che aggiungono dettagli oltre ai classici tag `title` e `description`.
- **Fogli di stile moderni (CSS3)**: gestione nativa di elementi estetici come bordi arrotondati, sfumature, ombreggiature ed effetti di transizione.

>[!NOTE] Nota di Andrea
>Alcuni plugin come Bootstrap lo facevano al tempo, ora è integrato.
### JavaScript
**JavaScript (JS)** è il **linguaggio di programmazione del Web** che rende le pagine HTML **dinamiche e interattive**.
Per capire la differenza all'interno di un sito web:
- **HTML** crea la **struttura** (lo "scheletro": testi, titoli, immagini).
- **CSS** definisce lo **stile** (l'estetica: colori, font, layout).
- **JavaScript** aggiunge il **comportamento** (la "mente": cosa succede quando l'utente interagisce).

Con JavaScript una pagina web non è solo una scheda statica da leggere, ma diventa un'applicazione attiva in grado di:
1. **Rendere la pagina reattiva agli eventi**: mostrare menu a comparsa al click, validare i form prima dell'invio, creare animazioni o gallerie di immagini.
2. **Aggiornare i contenuti in tempo reale**: modificare testi, colori o immagini senza dover ricaricare l'intera pagina (es. la chat che riceve un nuovo messaggio).
3. **Disegnare sul `<canvas>`**: controllare pixel per pixel la "tela" grafica di HTML5 per creare grafici interattivi, mappe o videogiochi nel browser.
### Struttura semantica della pagina HTML5
Con la semantica di HTML5 si attribuisce una nuova struttura che non si basa più sull'uso dei blocchi contenitore generici precedenti (ovvero racchiudere gli elementi di un'area tra i tag `<div>`):
- **Prima (HTML4/XHTML)**: la pagina veniva suddivisa mediante contenitori generici del tipo `<div id="header">`, `<div id="nav">`, `<div class="post">`, `<div id="footer">`.
- **Dopo (HTML5)**: ogni area della pagina ha un tag dedicato con valore semantico proprio.
#### Intestazione del documento
- **Doctype semplificato**:
  ```html
  <!DOCTYPE html>
  ```
  *(In HTML4 la dichiarazione era verbosa e complessa).*
- **Intestazione `<head>` e meta tag**: contiene le impostazioni che non vengono visualizzate direttamente nella pagina, ma servono al browser e ai motori di ricerca:
  ```html
  <head>
      <meta charset="UTF-8">
      <meta name="description" content="Esercizio di IUM">
      <meta name="keywords" content="HTML5, CSS3, IUM, Universita">
      <meta name="author" content="Nome Studente">
      <title>Titolo della Pagina</title>
  </head>
  ```
#### Nuovi tag
1. `<article>`: rappresenta un contenuto autonomo e indipendente dalla pagina, concepito per essere distribuito o riutilizzato.
   ![[Pasted image 20261221151853.png]]
2. `<header>`: rappresenta l'intestazione di una pagina o di una singola sezione. Può essere presente più volte all'interno del medesimo documento.
   ![[Pasted image 20261221152204.png]]
3. `<section>`: indica una sezione generica all'interno del documento, utilizzata per raggruppare argomenti omogenei. Di norma contiene un titolo esplicativo iniziale per identificare la sezione.
   ![[Pasted image 20261221174936.png]]
4. `<aside>`: racchiude informazioni secondarie collegate al contenuto principale, come barre laterali, box con note correlate e pubblicità.
   ![[Pasted image 20261221175052.png]]
5. `<footer>`: contiene le informazioni di piè di pagina, sia generali (come il copyright del sito) che specifiche della sezione, come le note legali, i contatti, ecc.
   ![[Pasted image 20261221175136.png]]
## Gestione dei contenuti e dei Web Form
L'elemento `<figure>` raggruppa contenuti autonomi come illustrazioni, diagrammi, foto o blocchi di codice. Il tag `<figcaption>` definisce la didascalia esplicativa visibile associata.

```html
<figure>
    <img src="sede-dipartimento.jpg" alt="Dipartimento di Informatica" title="Sede del DIB" width="400" height="200" />
    <figcaption>Vista esterna della sede del Dipartimento.</figcaption>
</figure>
```
### Elementi di input
HTML5 introduce il controllo nativo dei dati inseriti nei form direttamente dal browser, evitando funzioni di controllo scritte a mano in JS.

Ad esempio, il campo di input per l'email (**`input type="email"`**) verifica automaticamente che la stringa inserita rispetti la sintassi di un indirizzo e-mail valido prima dell'invio del modulo. L'attributo booleano `multiple` consente l'inserimento di più indirizzi.
```html
<form name="registrazione" method="post" action="/send">
    <label>Email:
        <input type="email" name="email" placeholder="nome@dominio.it" required>
    </label>
    <input type="submit" value="Registrati">
</form>
```

Il tipo di input di ricerca (**`input type="search"`**) è un campo di ricerca che, in base all'interfaccia utente o al browser, aggiunge una "X" per azzerare il testo inserito o mostra bordi arrotondati.
```html
<form name="ricerca" method="post" action="/search">
    <label>Cerca:
        <input type="search" name="keyword" placeholder="HTML5, CSS3..." required maxlength="50" autocomplete="on">
    </label>
    <input type="submit" value="Ricerca">
</form>
```
### Contenuti multimediali
Per quanto riguarda il campo audiovisivo, HTML5 mette a disposizione tag nativi propri:
- **`<audio>`**: integra un lettore audio nativo.
  ```html
  <audio controls>
      <source src="audio.mp3" type="audio/mpeg">
      Il tuo browser non supporta l'elemento audio.
  </audio>
  ```
- **`<canvas>`**: elemento contenitore utilizzabile come "superficie da disegno" tramite script JavaScript: `<canvas id="myCanvas" width="200" height="100"></canvas>`.
## CSS3 e fogli di stile
Il CSS3 usa uno stile a **cascata**, ovvero indica la gerarchia con cui il browser applica le regole di stile quando un medesimo elemento è associato a più definizioni.
Chi sta sopra nella gerarchia prevale riversandosi su chi sta sotto. La gerarchia segue queste regole:
- Lo stile **inline**: è il primo per priorità e sovrascrive gli altri.
- Lo stile **interno**: è quello definito nel tag `<style>` dentro la sezione `<head>`.
- Lo stile **esterno**: è quello definito in un file `.css` collegato a monte del file HTML tramite `<link rel="stylesheet">`.

![[Pasted image 20261221180301.png]]
### Selettori composti e scala completa di specificità
Oltre ai selettori semplici per singolo tag, classe (`.`) o ID (`#`), i fogli di stile permettono di combinare più criteri e risolvono eventuali conflitti tramite una precisa scala di priorità:
- **Selettore composto `tag.classe` (senza spazi)**: restringe la regola ai soli elementi di quel tag specifico che possiedono quella classe. Ad esempio, `div.spostamento` seleziona esclusivamente i tag `<div>` con `class="spostamento"`, mentre viene ignorato su `<form class="spostamento">` o `<p class="spostamento">`.
  >[!WARNING] Attenzione
  >   Inserendo uno spazio, come in `div .spostamento`, il significato cambia in selettore discendente, cioè "qualunque elemento con classe `spostamento` contenuto dentro un `<div>`")
  
- **Scala completa di priorità (specificità) in caso di conflitto**: quando più regole CSS puntano allo stesso elemento HTML definendo proprietà contrastanti, prevale il selettore più specifico secondo l'ordine:

$$\text{stile inline} \;>\; \text{ID } (\texttt{\#}) \;>\; \text{classe } (\texttt{.}) \text{ / } \texttt{tag.classe} \;>\; \text{tag } (\texttt{h2, p, div})$$

A parità di specificità prevale sempre **l'ultima regola scritta** in ordine sequenziale nel codice.
### Proprietà CSS ricorrenti per l'aspetto e il layout
Per rappresentare visivamente come il browser disegna gli elementi stilizzati, le proprietà CSS più frequenti riguardano bordi, colori e posizionamento:
- **Bordi (`border` / `border-style`)**:
  - `border-style` definisce il tratto del contorno: `solid` (linea continua), `dotted` (punteggiata), `dashed` (tratteggiata) o `double` (doppia).
  - Nella **forma compatta** si specificano in un'unica istruzione spessore, stile e colore, ad esempio `border: 5px solid red;`.
  - Se non viene dichiarato esplicitamente un `border-color`, il bordo **eredita automaticamente il `color` del testo** dell'elemento: ad esempio, con `h2 { border-style: dotted; color: blue; }` sia la scritta sia il bordo punteggiato dell'`<h2>` risultano blu.
- **Colori (`color` e `background-color`)**: `color` modifica solo il colore del testo (e di default quello del bordo, se non specificato altrimenti), mentre `background-color` colora lo sfondo dell'intero box.
- **Posizionamento e spaziature (`position`, `margin`, `padding`)**:
  - `position: relative; left: 30px; top: 10px;` sposta l'elemento rispetto alla sua posizione normale nella pagina (nell'esempio, verso destra di `30px` e verso il basso di `10px`).
  - `margin` crea spazio **esterno** al bordo (separando l'elemento dagli altri), mentre `padding` crea spazio **interno** tra il bordo e il contenuto.
## Comportamento degli elementi nel layout e rendering su browser
Per interpretare un codice HTML/CSS e disegnarne correttamente la resa grafica su un browser, oltre alle regole di stile occorre considerare come i diversi tag occupano lo spazio nella pagina e come vengono visualizzati gli attributi dei form.
### Elementi Block vs Inline
Ogni elemento HTML segue di default una delle due modalità principali di disposizione nel layout:
- **Elementi Block** (`<h1>`–`<h6>`, `<p>`, `<div>`, `<form>`, `<header>`, `<footer>`, `<ul>`/`<ol>`): iniziano sempre su una **nuova riga** e si estendono per **tutta la larghezza disponibile** della pagina o del contenitore (di conseguenza, un loro eventuale bordo attraversa l'intera larghezza della pagina).
- **Elementi Inline** (`<label>`, `<input>`, `<span>`, `<a>`, `<img>`): restano **affiancati sulla stessa riga** finché c'è spazio disponibile; per andare a capo è necessario inserire il tag `<br>`.
### Differenza tra `value` e `placeholder` nei Web Form
All'interno dei campi di input di un `<form>`, gli attributi `value` e `placeholder` hanno un comportamento visivo e funzionale diverso:
- **`value` (es. `value="Mario"`)**: inserisce un **testo reale precompilato** (in nero) dentro la casella; se l'utente preme il tasto di invio senza modificare nulla, viene effettivamente inviato il valore `"Mario"`.
- **`placeholder` (es. `placeholder="nome@dominio.it"`)**: mostra solo un **suggerimento temporaneo** in grigio chiaro che non costituisce un dato compilato e sparisce appena l'utente inizia a digitare.

>[!NOTE] Checklist anti-trappola per gli esercizi di disegno HTML/CSS
>Prima di disegnare la visualizzazione su browser di un codice HTML/CSS all'esame conviene verificare sempre quattro punti:
>1. **Prefissi dei selettori in `<style>`**: controllare se davanti al nome c'è il **punto (`.`)** per le classi o il **cancelletto (`#`)** per gli ID (senza prefisso la regola cerca un tag HTML con quel nome, ignorando eventuali classi omonime).
>2. **Selettori vincolati a un tag specifico**: verificare se il selettore è composto (`div.classe`, `p#id`) e se corrisponde davvero al tag effettivo usato nel `<body>`.
>3. **Ritorni a capo ed elementi Block/Inline**: contare i `<br>` (uno = a capo, due = riga vuota) e distinguere gli elementi **block** (bordo largo tutta la pagina) da quelli **inline**.
>4. **Stili inline nel `<body>`**: verificare che sui tag nel `<body>` non siano presenti attributi `style="..."` che sovrascrivano le regole definite in `<head>`.
## Collegamenti con l'usabilità dal libro (*Facile da usare*)
Il libro di riferimento del corso (*Facile da usare* di Roberto Polillo, 2010) è antecedente al rilascio ufficiale dello standard HTML5 (2014) e non tratta quindi i singoli tag HTML5, ma collega HTML, CSS e progettazione web a tre aspetti importanti per l'usabilità:
- **Struttura semantica e accessibilità (W3C/WAI)**: le raccomandazioni del **W3C** (e della sua iniziativa *WAI*, vedi [[10 - Accessibilità]]) rappresentano gli standard di riferimento per le tecnologie del Web. Una pagina web non strutturata in modo ottimale può risultare formalmente accessibile tramite un *lettore di schermo* (*screen reader*), ma faticosa e poco usabile da navigare: per questo in HTML5 sono fondamentali i tag semantici, l'attributo `alt` nelle immagini e il tag `<label>` nei form.
- **Usabilità dei Web Form e input vincolati**: nella progettazione delle form sul Web il libro raccomanda di descrivere sempre il formato atteso, imporre **input vincolati** per prevenire gli errori di digitazione (vedi [[8 - Gestione degli errori]]) e mostrare eventuali messaggi di errore subito vicino al campo errato senza cancellare i dati già compilati. I nuovi `type` di `<input>` in HTML5 (es. `email`, `date`, `number`) e attributi come `placeholder` e `required` permettono di applicare nativamente queste linee guida.
- **Proprietà CSS per la tipografia digitale e la leggibilità**: il libro adotta la nomenclatura **CSS** per definire le proprietà che regolano la leggibilità fisica (*legibility*) a schermo:
  - **Proprietà del font**: `font-style` (`normal`, `italic`, `oblique`), `font-variant` (`normal`, `small-caps`), `font-weight` (`bold`) e `font-size` (corpo del carattere, consigliato non inferiore a 12 pt a video).
  - **Proprietà del testo**: `text-decoration` (sul Web la sottolineatura `underline` va riservata **esclusivamente ai link** per evitare ambiguità), `letter-spacing`, `word-spacing`, `text-align`, `text-indent` e `line-height` (interlinea).
  - **Evoluzione dei font sul Web**: prima di CSS3 i siti potevano usare quasi solo la decina di *screen-font* già preinstallati sui computer degli utenti (come *Verdana*, *Arial* o *Georgia*), limite poi superato in CSS3 con il caricamento diretto dei font dal server (*Web Fonts* tramite `@font-face`).
## Ripasso per l'esame
![[Pasted image 20261221180404.png]]

---
# Esercizio guidato in vista dell'esame
In questa esercitazione ci concentreremo prima sulle domande aperte dell'esame, poiché più lunghe e prolisse da argomentare. Susseguirà solo nella parte sottostante e successiva alla risposta diretta delle domande a crocette.
## Risposte Aperte
![[Pasted image 20261222121919.png]]
### Domanda n.1
La domanda numero uno chiede:
>Che cos'è un prototipo? Illustrare il suo ruolo nella progettazione human-centred

>[!SUCCESS] Risposta
>Il prototipo è una rappresentazione concreta, parziale o semplificata di un sistema interattivo realizzata prima dell'implementazione finale. Si classifica per **fedeltà** e per **estensione**.
>Nell'HCD ha il ruolo di: comunicazione, valutazione precoce e iterativa eseguendo test di usabilità quando correggere gli errori ha un costo minimo e permette l'esplorazione di strade alternative.
### Domanda n.2
>descrivere le tecniche di raccolta requisiti con vantaggi/svantaggi e criteri di scelta, indicare quali sono riusabili in altre fasi del ciclo di sviluppo e riportare l'applicazione al caso di studio

>[!SUCCESS] Leggenda delle tecniche
>|Tecnica|Cos'è|Vantaggi|Svantaggi|Quando sceglierla|
|---|---|---|---|---|
|**Interviste** _(strutturate, semi-strutturate, libere)_|Colloquio 1-a-1 con utenti o stakeholder.|Alta profondità; flessibilità nel seguire spunti imprevisti; si colgono tono ed espressioni.|Costose in tempo; campione limitato; rischio bias dell'intervistatore.|Nelle fasi esplorative iniziali o con figure chiave (esperti di dominio).|
|**Focus Group**|Discussione guidata con 6–10 partecipanti.|Fa emergere consenso, conflitti e nuove idee dal confronto; rapido.|Effetto _groupthink_ (voci dominanti); poca profondità sui casi singoli.|Per raccogliere percezioni condivise, opinioni su concept e priorità generali.|
|**Questionari**|Domande scritte (chiuse/aperte) distribuite su larga scala.|Economici; raggiungono molti utenti; analisi statistica rapida sulle chiuse.|Nessun chiarimento in tempo reale; basso tasso di risposta; scarsa profondità.|Per dati quantitativi su campioni ampi o validazione di ipotesi già note.|
|**Osservazione diretta** _(sul campo / etnografia)_|Osservazione degli utenti mentre lavorano nel contesto reale.|Mostra ciò che gli utenti _fanno davvero_ e i vincoli ambientali/sociali.|Lunga e costosa; effetto Hawthorne; grande mole di dati da analizzare.|Con compiti complessi, conoscenza tacita o forte dipendenza dal contesto.|
|**Osservazione indiretta** _(diari, log)_|Raccolta dati asincrona senza presenza continua del ricercatore.|Poco intrusiva; copre lunghi periodi in modo naturale.|I diari dipendono dall'impegno dell'utente; i log mostrano _cosa_ accade ma non _perché_.|Studi longitudinali o utenti distribuiti geograficamente.|
|**Analisi documentale / Prodotti simili**|Studio di manuali, normative e sistemi concorrenti.|Non impegna gli utenti; rapida; chiarisce vincoli e standard di dominio.|Documenti spesso obsoleti o distanti dalla pratica reale.|Come passo preliminare prima di interviste o osservazioni.|


>[!SUCCESS] Uso in altre fasi del ciclo di sviluppo
>- Osservazione diretta (think aloud) nei test di usabilità per rilevare blocchi reali; SUS per misurare la soddisfazione post-test; interviste/focus group di debriefing per capire il perché degli errori.
>- Progettazione, focus group e workshop per validare i prototipi
>- Osservazione indiretta per individuare funzioni poco usate o colli di bottiglia per le versioni successive
>  
>Per il caso di studio dipende da come si sono svolte le varie fasi
### Domanda n.3
> Spiegare cosa sono le leggi della Gestalt, quando sono state sviluppate e da chi, motivare perché sono importanti per il progetto di interfacce utente. Riportare la Legge di vicinanza e la Legge di chiusura. Disegnare uno schizzo di pagina web che viola le due leggi, spiegando il perché, e disegnare la stessa pagina in cui le due leggi sono rispettate. In alternativa si può disegnare uno schizzo di pagina web che viola una legge e uno che ne viola un’altra, considerando cioè una legge per volta, e poi ridisegnare gli schizzi di pagina web rispettando ogni legge.

>[!SUCCESS] Risposta all'origine e al significato delle Leggi
>Le leggi della Gestalt sono principi della psicologia percettiva nati in Germania negli anni '20 del Novecento ad opera di Max Wertheimer, Köhler e Koffka. Descrivono come la mente organizzi automaticamente gli stimoli visivi in totalità dotate di senso.
>La legge esprime che: il tutto è diverso dalla somma delle sue parti

>[!SUCCESS] Perché sono importanti per le interfacce utente
>Perché riducono il carico cognitivo sfruttando meccanismi percettivi innati per comunicare gerarchia, raggruppamenti e relazioni tra comandi senza appesantire l'interfaccia.

>[!SUCCESS] Legge di vicinanza e chiusura
>- La legge di vicinanza dice che elementi vicini nello spazio vengono percepiti come parte di uno stesso gruppo.
>- La legge di chiusura dice che la mente completa contorni interrotti o parziali percependo comunque figure chiuse e unitarie.

Ne sussegue il disegno con le leggi di chiusura e vicinanza non rispettati e rispettati:
![[Pasted image 20261222131020.png]]
Nella prima metà del foglio:
- _Violazione vicinanza:_ `Cognome:` è più vicino al campo `[ Mario ]` che al proprio campo `[ Rossi ]`, creando ambiguità.

- _Violazione chiusura:_ linee interrotte incoerenti e scarso allineamento impediscono di percepire `Riepilogo` e `Dati spedizione` come due blocchi separati.

Nella seconda metà del foglio:
- _Rispetto vicinanza:_ ogni etichetta è adiacente al proprio input, con ampio spazio bianco tra coppie distinte.

- _Rispetto chiusura:_ i due contenitori hanno bordi/allineamenti coerenti (o anche solo angoli accennati) che la mente chiude immediatamente in due unità visive distinte.
### Domanda n.4
> Riportare la definizione di UX secondo l'ISO 9241 e discutere brevemente su di essa. Successivamente riportare la definizione di usabilità secondo l'ISO 9126 e la definizione di usabilità data da Jackob Nielsen, confrontandole tra loro e discutendo analogie e differenze. Infine, illustrare i motivi per cui oggi c'è maggior enfasi sull'UX che sull'usabilità

>[!SUCCESS] Risposta
> - ISO 9241 UX: l'ISO nel punto 210 dice che Le percezioni e le reazioni di un utente che derivano dall'uso o dall'aspettativa d'uso di un prodotto, sistema o servizio. Si evince quindi che è soggettiva e abbraccia il **prima** (l'aspettativa), il **durante** (interazione) e il **dopo** (ricordo).
> - ISO 9126: l'ISO sull'usabilità è la capacità di un software di essere compreso, appreso, utilizzato e risultare attraente in condizioni specificate.
> - Jackob Nielsen sull'usabilità: sono le 5 dimensioni misurabili empiricamente, quindi apprendibilità, efficienza, memorizzabilità, errori, soddisfazione.
> - Perché oggi prevale l'UX all'usabilità: perché l'usabilità ormai è un requisito dato per scontato (che non dovrebbe essere); la tecnologia è pervasiva nella vita quotidiana e lavorative e la scelta degli utenti dipende sempre più dagli aspetti emotivi, estetici ed edonici lungo l'intero percorso d'uso.

>[!SUCCESS] Analogie e differenze tra usabilità di Nielsen e dell'ISO 9126
>- Analogie: entrambe includono apprendibilità, facilità operativa e una dimensione di piacevolenza, poiché l'attrattività è soddisfazione
>- Differenze: ISO 9126 ha un taglio ingegneristico orientato al prodotto software ed esplicita la comprensibilità, Nielsen invece ha un taglio incentrato sull'interazione empirica con l'utente e integra efficienza d'uso, caratteristica separata dalla logica di calcolo dell'ISO 9126, oltre ad includere memorizzabilità e gestione degli errori.
### Domanda n.5
>Descrivere le principali caratteristiche del modello di progettazione human-centred (o user-centred) proposto dall’ISO 9241-210 (precedentemente ISO 13407), discutere brevemente la sua importanza, riportare la sua rappresentazione grafica commentandola e descrivere le principali differenze con la progettazione system-centred.

>[!SUCCESS] Principali caratteristiche del modello human-centred ed importanza
>I sei principi chiavi dell'ex ISO 13407 sono:
>- Comprensione esplicita di utenti, compiti e contesto d'uso
>- Coinvolgimento attivo degli utenti lungo l'intero ciclo
>- Progettazione guidata da valutazioni centrate sull'utente
>- Processo iterattivo
>- Attenzione all'intera User Experience
>- Team multidisciplinare
>  
>L'importanza del modello di progettazione human-centred è la riduzione del rischio di rigetto del prodotto, taglia i costi di manutenzione/riprogettazione tardiva, migliora l'efficacia, accessibilità e soddisfazione.

>[!SUCCESS] Differenze con la progettazione system-centred
>|Aspetto|System-Centred|Human-Centred (ISO 9241-210)|
|---|---|---|
|**Focus**|Tecnologia, prestazioni, funzioni.|Utente, bisogni, limiti, contesto.|
|**Adattamento**|L'utente si adatta al sistema.|Il sistema si adatta all'utente.|
|**Utenti**|Assenti o solo nel collaudo finale.|Coinvolti in modo continuo.|
|**Processo**|Lineare / a cascata.|Iterativo e incrementale.|
|**Team**|Prevalentemente tecnico.|Multidisciplinare.|

Ne sussegue il disegno con commento dello schema grafico:
![[Pasted image 20261222134721.png]]
### Domanda n.6
>Disegnare la visualizzazione che si ottiene eseguendo il seguente codice HTML su un browser:
```html
<!DOCTYPE html>
<html>
<head>
<style>
  title { border-style: solid; }
  h2 { border-style: dotted; color: blue; }
  div.spostamento {
    position: relative;
    left: 30px;
    border: 5px solid red;
  }
</style>
</head>
<body>
  <h2 class="title">Form HTML</h2>
  <form action="/action_page.php" class="spostamento">
    <label for="fname">Nome: </label><br>
    <input type="text" id="fname" name="fname" value="Mario"><br>
    <label for="Iname">Cognome:</label><br>
    <input type="text" id="lname" name="Iname" value="Rossi"><br><br>
    <input type="submit" value="Registra">
  </form>
</body>
</html>
```

Ne sussegue la rappresentazione grafica di questo html:
![[Pasted image 20261222141208.png]]
## Domande a crocette
![[Pasted image 20261222141504.png]]
1. **Secondo lo User-Centred design:**
    
    - A. l'utente progetta l'applicazione adatta ai suoi scopi e la fa realizzare
        
    - B. il primo passo nel progetto di un'applicazione è conoscere il più possibile le caratteristiche dell'utente
        
    - C. è l'utente che deve impegnarsi per conoscere al meglio le funzionalità di un programma
        
    - D. Non so
        
    - **Risposta: B** — Lo User-Centred Design parte dalla conoscenza approfondita delle caratteristiche dell'utente.
    - **Riferimento PDF**: [[3 - Ingegneria dell'usabilità.pdf#page=1|3 - Ingegneria dell'usabilità (p. 1)]], cap. *Progettare vs realizzare* (*L'approccio tradizionale contro il nuovo approccio*, *1. Analisi dell'utente*) e [[3 - Ingegneria dell'usabilità.pdf#page=10|pp. 10–11]], cap. *Il ciclo di progettazione centrata sull'uomo (ISO 9241-210)* (fase *1. Comprendere e specificare il contesto d'uso*).
        
2. **Le WCAG 2.0 si fondano sui seguenti principi:**
    
    - A. Percepibilità, comprensibilità, robustezza e affidabilità
        
    - B. Percepibilità, utilizzabilità e comprensibilità
        
    - C. Percepibilità, utilizzabilità, comprensibilità e robustezza
        
    - D. Non so
        
    - **Risposta: C** — I principi WCAG 2.0 (POUR) sono percepibilità, utilizzabilità, comprensibilità e robustezza.
    - **Riferimento PDF**: [[10 - Accessibilità.pdf#page=4|10 - Accessibilità (p. 4)]], cap. *I 4 principi per costruire bene secondo le WCAG* e sottocap. *Struttura, livelli ed evoluzione delle WCAG*.
        
3. **I test sommativi**
    
    - A. sono test più completi dei test formativi e utilizzano un numero maggiore di partecipanti
        
    - B. sono test più completi dei test formativi e hanno il vantaggio di utilizzare un numero limitato di partecipanti
        
    - C. sono test più completi derivanti dalla somma di più test formativi
        
    - D. Non so
        
    - **Risposta: A** — I test sommativi sono più completi dei formativi e richiedono un numero maggiore di partecipanti per la validità statistica.
    - **Riferimento PDF**: [[12 - Valutare l'usabilità.pdf#page=10|12 - Valutare l'usabilità (p. 10)]], cap. *Preparazione dei materiali e dell'ambiente di prova* → sottocap. *Test formativi e test sommativi*.
        
4. **La legge della somiglianza afferma:**
    
    - A. Gli elementi del campo visivo che hanno lo stesso colore tendono ad essere raccolti in unità (a parità di altre condizioni)
        
    - B. Gli elementi del campo visivo che sono tra loro vicini tendono ad essere raccolti in unità (a parità di altre condizioni)
        
    - C. Gli elementi del campo visivo che sono tra loro simili tendono ad essere raccolti in unità (a parità di altre condizioni)
        
    - D. Non so
        
    - **Risposta: C** — La legge della somiglianza riguarda elementi tra loro simili (non solo per colore); la B descrive la vicinanza.
    - **Riferimento PDF**: [[7 - Interaction Design.pdf#page=5|7 - Interaction Design (p. 5)]], cap. *Leggi della Gestalt* → sottocap. *Legge della somiglianza*.
        
5. **Un prototipo orizzontale:**
    
    - A. Fornisce solo alcune funzioni realizzate in dettaglio
        
    - B. Fornisce le funzioni del prodotto finale, anche se in versione semplificata o limitata
        
    - C. Fornisce tutte le funzioni realizzate in dettaglio
        
    - D. Non so
        
    - **Risposta: B** — Un prototipo orizzontale offre ampiezza di funzioni in versione semplificata o limitata.
    - **Riferimento PDF**: [[5 - Prototipi.pdf#page=3|5 - Prototipi (p. 3)]], cap. *Classificazione dei prototipi* → sottocap. *Completezza funzionale* (*Prototipo orizzontale*).
        
6. **Il Think aloud:**
    
    - A. è un metodo di osservazione diretta che richiede agli utenti di commentare le loro azioni mentre eseguono dei compiti con l'applicazione da valutare
        
    - B. consiste nel ricercare in letteratura i requisiti degli utenti
        
    - C. è un metodo di osservazione degli utenti che consente misure sulla performance dell'utente
        
    - D. Non so
        
    - **Risposta: A** — Nel _Think Aloud_ l'utente commenta ad alta voce le proprie azioni durante il test (cosa che può alterare i tempi, quindi non serve a misurare la performance pura).
    - **Riferimento PDF**: [[9 - Metodi di valutazione dell'usabilità.pdf#page=3|9 - Metodi di valutazione dell'usabilità (p. 3)]], cap. *Metodi user-based* → *Osservazione* (*Thinking aloud*) e [[12 - Valutare l'usabilità.pdf#page=3|12 - Valutare l'usabilità (p. 3)]], cap. *Logistica e modalità di svolgimento* → *Thinking aloud*.
![[Pasted image 20261222141534.png]]
7. **L'usabilità dipende da:**
    
    - A. obiettivi, compiti, utente
        
    - B. obiettivi, utente, contesto d'uso
        
    - C. obiettivi, utente
        
    - D. Non so
        
    - **Risposta: B** — Secondo l'ISO 9241-11 dipende da obiettivi, utente e contesto d'uso.
    - **Riferimento PDF**: [[1-2 - Sistemi interattivi, Usabilità e UX.pdf#page=9|1-2 - Sistemi interattivi, Usabilità e UX (p. 9)]], cap. *Usabilità e User Experience (Modulo 2)* (*Definizione di usabilità secondo ISO 9241-11*) e [[1-2 - Sistemi interattivi, Usabilità e UX.pdf#page=11|pp. 11–12]], sottocap. *Le tre dimensioni dell'usabilità (Concetto relativo)* (vedi anche [[10 - Accessibilità.pdf#page=1|10 - Accessibilità (p. 1)]]).
        
8. **La legge Stanca per assicurare l'accesso degli utenti diversamente abili agli strumenti informatici prevede:**
    
    - A. Una verifica tecnica
        
    - B. Una verifica soggettiva
        
    - C. Una verifica tecnica e una verifica soggettiva
        
    - D. Non so
        
    - **Risposta: C** — La Legge Stanca prevede sia una verifica tecnica sia una verifica soggettiva.
    - **Riferimento PDF**: [[10 - Accessibilità.pdf#page=3|10 - Accessibilità (p. 3)]], sottocap. *Tappe storiche* (*Legge Stanca*) e [[10 - Accessibilità.pdf#page=5|p. 5]], cap. *Validazione dell'accessibilità* (*Accessibilità teorica* + *Accessibilità reale*).
         
9. **Il termine "usabilità universale" è stato coniato [per] indicare:**
    
    - A. Un prodotto o servizio universalmente usabile può essere utilizzato da tutti gli utenti, a patto che questi non abbiano particolari esigenze
        
    - B. Un prodotto o servizio universalmente usabile può essere utilizzato da specifici utenti, in specifici contesti, per raggiungere specifici obiettivi
        
    - C. Un prodotto o servizio universalmente usabile può essere utilizzato facilmente da tutti, senza discriminazioni
        
    - D. Non so
        
    - **Risposta: C** — L'usabilità universale punta a un utilizzo facile per tutti senza discriminazioni (la B definisce l'usabilità classica).
    - **Riferimento PDF**: [[10 - Accessibilità.pdf#page=1|10 - Accessibilità (p. 1)]], riquadro *Usabilità universale*.
        
10. **Cosa si intende per Etnografia:**
    
    - A. è una disciplina ben consolidata nel campo delle ricerche psicologiche per raccogliere dati su cultura, comportamento e usi di comunità di persone.
        
    - B. è una disciplina ben consolidata nel campo delle ricerche sociali e antropologiche per raccogliere dati su cultura, comportamento e usi di comunità di persone.
        
    - C. è una disciplina sviluppata nel campo della progettazione di sistemi interattivi per raccogliere dati su cultura, comportamento e usi di comunità di persone che utilizzeranno un sistema interattivo.
        
    - D. Non so
        
    - **Risposta: B** — L'etnografia nasce nelle ricerche sociali e antropologiche, poi adottata in IUM.
    - **Riferimento PDF**: [[4 - Requisiti e tecniche per Raccolta dati.pdf#page=14|4 - Requisiti e tecniche per Raccolta dati (pp. 14–16)]], cap. *8. L'Osservazione* (*Osservazione sul Campo* e *Il Grado di Partecipazione dell'Osservatore* / *Osservatore partecipante*, oltre a [[4 - Requisiti e tecniche per Raccolta dati.pdf#page=10|p. 10]], *Culture diverse*) e [[1-2 - Sistemi interattivi, Usabilità e UX.pdf#page=8|1-2 - Sistemi interattivi, Usabilità e UX (p. 8)]], *Interdisciplinarietà della HCI* (contributo di sociologia e antropologia).
        
11. **Durante la fase di raccolta dei requisiti, i suggerimenti spontanei degli utenti sono:**
    
    - A. Informazioni preziose per una corretta evoluzione del prodotto
        
    - B. Informazioni irrilevanti per una corretta evoluzione del prodotto
        
    - C. Informazioni poco importanti per una corretta evoluzione del prodotto
        
    - D. Non so
        
    - **Risposta: A** — I suggerimenti spontanei sono informazioni preziose per scoprire bisogni latenti ed evolvere il prodotto.
    - **Riferimento PDF**: [[4 - Requisiti e tecniche per Raccolta dati.pdf#page=18|4 - Requisiti e tecniche per Raccolta dati (p. 18 e p. 20)]], cap. *10. Altre Fonti di Requisiti, Analisi della Concorrenza e Sintesi Finale* → sottocap. *1. Suggerimenti spontanei degli utenti* e *Tabella riepilogativa delle 6 Tecniche*.
        
12. **Il modello di interazione di Norman descrive:**
    
    - A. il processo di sviluppo di un sistema interattivo
        
    - B. l'interazione in termini di obiettivi e azioni dell'utente
        
    - C. l'interazione in termini di obiettivi e azioni del sistema
        
    - D. Non so
        
    - **Risposta: B** — Il modello di Norman descrive l'interazione in termini di obiettivi e azioni dell'utente.
    - **Riferimento PDF**: [[1-2 - Sistemi interattivi, Usabilità e UX.pdf#page=17|1-2 - Sistemi interattivi, Usabilità e UX (pp. 17–18)]], cap. *Il Modello di Interazione di Donald Norman* (*I 7 stadi dell'azione di Norman* e *I Due Golfi di Norman*).
        
13. **Gli scenari d'uso sono utili per:**
    
    - A. Individuare le necessità degli utenti
        
    - B. Immaginare un nuovo sistema ed individuare correttamente i requisiti
        
    - C. Descrivere l'interfaccia del sistema che si è realizzato
        
    - D. Non so
        
    - **Risposta: B** — Gli scenari d'uso servono a immaginare un nuovo sistema e individuarne correttamente i requisiti.
    - **Riferimento PDF**: [[11 - Figma.pdf#page=1|11 - Figma (p. 1 e p. 9)]], *Parte 1 - Dalla raccolta dei dati alla specifica dei requisiti* → cap. *Scenari d'uso e Personae: rendere concreto il contesto d'uso* e cap. *Integrazione degli strumenti e Documento dei requisiti*.
![[Pasted image 20261222141552.png]]
14. **L'interfaccia utente:**
    
    - A. è il risultato dell'elaborazione dei dati in ingresso
        
    - B. consente la comunicazione utente/computer e viceversa
        
    - C. consente il collegamento di dispositivi hardware periferici al computer
        
    - D. Non so
        
    - **Risposta: B** — L'interfaccia utente abilita la comunicazione bidirezionale utente/computer.
    - **Riferimento PDF**: [[1-2 - Sistemi interattivi, Usabilità e UX.pdf#page=2|1-2 - Sistemi interattivi, Usabilità e UX (pp. 2–3)]], cap. *Interfaccia d'uso* (*Definizione di interfaccia d'uso*) e cap. *Dialogo utente-sistema*.
        
15. **I concetti di accessibilità e usabilità:**
    
    - A. Sono diversi tra loro
        
    - B. Sono diversi tra loro, ma condividono alcuni aspetti
        
    - C. Sono sinonimi
        
    - D. Non so
        
    - **Risposta: B** — Accessibilità e usabilità sono concetti distinti ma condividono diversi aspetti (come evidenziato anche nei tuoi appunti collegati a Polillo).
    - **Riferimento PDF**: [[10 - Accessibilità.pdf#page=2|10 - Accessibilità (p. 2)]], cap. *Accessibilità vs usabilità*.
        
16. **La tecnica del Mago di Oz:**
    
    - A. Consiste nel realizzare un prototipo interattivo con cui l'utente interagisce
        
    - B. Consiste nel realizzare un prototipo statico in cui uno sviluppatore fornisce il prototipo statico all'utente in base alle azioni che l'utente ha svolto
        
    - C. Consiste nel realizzare un prototipo interattivo in cui le risposte sono fornite da parte di uno sviluppatore che opera all'insaputa dell'utente
        
    - D. Non so
        
    - **Risposta: C** — Nel _Mago di Oz_ un operatore umano simula le risposte del prototipo all'insaputa dell'utente.
    - **Riferimento PDF**: [[5 - Prototipi.pdf#page=7|5 - Prototipi (pp. 7–8)]], cap. *Altre tecniche di prototipazione iniziale* → sottocap. *Mago di Oz (Wizard of Oz)*.
        
17. **Le tecnologie assistive sono:**
    
    - A. Strumenti e soluzioni tecniche, hardware e software, che permettono alla persona diversamente abile, di accedere alle informazioni e ai servizi erogati dai sistemi informatici
        
    - B. Strumenti hardware che permettono alla persona diversamente abile di accedere alle informazioni e ai servizi erogati dai sistemi informatici
        
    - C. Soluzioni software che permettono alla persona diversamente abile di accedere alle informazioni e ai servizi erogati dai sistemi informatici
        
    - D. Non so
        
    - **Risposta: A** — Le tecnologie assistive includono soluzioni sia hardware sia software.
    - **Riferimento PDF**: [[10 - Accessibilità.pdf#page=3|10 - Accessibilità (p. 3)]], cap. *Le tecnologie assistive*.
        
18. **Il tag** `**<head>**`**:**
    
    - A. Contiene tutte le risorse e i metadati non visibili nella pagina visualizzata nel browser
        
    - B. Contiene tutti i contenuti visualizzati in cima alla pagina
        
    - C. Deve essere sempre presente nelle pagine html
        
    - D. Non so
        
    - **Risposta: A** — Come indicato nei tuoi appunti (_Intestazione del documento_ e _CSS3 e fogli di stile_), `<head>` contiene metadati e risorse (`<meta>`, `<title>`, `<style>`) non visualizzati direttamente nella pagina del browser.
    - **Riferimento lezione**: questa stessa Lezione 13 (non ancora esportata in `PDF/`), sottocap. [[#Intestazione del documento]] (in *Struttura semantica della pagina HTML5*) e cap. [[#CSS3 e fogli di stile]].
        
19. **Nei CSS3, il funzionamento a cascata prevede che:**
    
    - A. Stili definiti su file esterni e richiamati nella sezione `<head>` sovrascrivono quelli definiti nella pagina html fuori dalla sezione `<head>`
        
    - B. Uno stile esterno (richiamato nella sezione `<head>`) sovrascrive quello inline
        
    - C. Uno stile definito inline cioè all'interno del codice html sovrascrive quello esterno (richiamato nella sezione `<head>`)
        
    - D. Non so
        
    - **Risposta: C** — Come riportato nei tuoi appunti su _CSS3 e fogli di stile_, nella cascata lo stile **inline** ha priorità massima e sovrascrive sia lo stile interno (`<style>` in `<head>`) sia quello esterno (`<link>`).
    - **Riferimento lezione**: questa stessa Lezione 13 (non ancora esportata in `PDF/`), cap. [[#Punti tipici che appaiono all'esame]], cap. [[#CSS3 e fogli di stile]] e sottocap. [[#Selettori composti e scala completa di specificità]].
        
20. **Il tag** `**<audio>**`**:**
    
    - A. Consente di inserire solo un certo tipo di file audio nel sito riproducendoli in un opportuno audio player e la loro compatibilità dipende dal dispositivo/browser utilizzato
        
    - B. Utilizza meccanismi basati sulla tecnologia flash per riprodurre gli audio
        
    - C. Consente di inserire qualsiasi file audio nel sito riproducendolo in un opportuno audio player
        
    - D. Non so
        
    - **Risposta: A** — Come già sintetizzato nei tuoi _Punti tipici che appaiono all'esame_, `<audio>` riproduce nativamente (senza Flash) formati specifici la cui compatibilità dipende da browser e dispositivo.
    - **Riferimento lezione**: questa stessa Lezione 13 (non ancora esportata in `PDF/`), cap. [[#Punti tipici che appaiono all'esame]], cap. [[#Evoluzione e vantaggi di HTML5]] e sottocap. [[#Contenuti multimediali]].