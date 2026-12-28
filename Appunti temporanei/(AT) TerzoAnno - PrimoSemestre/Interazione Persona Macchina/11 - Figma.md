Nel processo di progettazione centrato sull'utente (**Human-Centered Design**, definito dallo standard **ISO 9241-210**), il passaggio dalla comprensione iniziale degli utenti fino alla realizzazione e valutazione di un sistema interattivo richiede strumenti metodologici precisi e complementari:
- nella **Parte 1** si analizzano gli artefatti impiegati per trasformare i dati raccolti sul campo (vedi [[4 - Requisiti e tecniche per Raccolta dati.pdf|4 - Requisiti e tecniche per Raccolta dati]]) in specifiche chiare e condivise — **scenari d'uso**, **personae**, **user stories** e **casi d'uso** — fino alla stesura del **Documento dei requisiti**;
- nella **Parte 2** si affronta la traduzione operativa di tali requisiti in soluzioni progettuali concrete e valutabili mediante la prototipazione interattiva di interfacce utente con **Figma**.

---
# Parte 1 - Dalla raccolta dei dati alla specifica dei requisiti

## Scenari d'uso e Personae: rendere concreto il contesto d'uso

> [!info] Definizione di Scenario d'uso e di Persona
> - Uno **scenario d'uso** è una storia immaginaria ma tipica che descrive l'utilizzo concreto del sistema da parte di un utente fittizio e realistico (una **persona**), mettendone in luce bisogni, motivazioni, vincoli e contesto operativo.
> - Una **persona** è un profilo archetipico che traduce un generico ruolo utente in un individuo verosimile, dotato di obiettivi, competenze, abitudini e vincoli specifici.

L'obiettivo primario degli scenari d'uso è rendere tangibile il modo in cui il prodotto verrà adoperato nella realtà, facendo affiorare **requisiti impliciti** che difficilmente emergerebbero da elenchi astratti di funzioni. Affinché la definizione di una *persona* risulti efficace, essa deve essere sempre funzionale al ragionamento progettuale sul prodotto: non deve mai ridursi a una biografia decorativa piena di dettagli irrilevanti, né tantomeno scadere nello stereotipo.
### Esempi applicativi di scenari d'uso

> [!example] Caso 1: Prenotazione alberghiera a Catania (Persona: Luigi)
> - **Profilo della persona:** **Luigi**, ingegnere edile di $35$ anni, sposato; viaggia spesso per lavoro e per vacanza scegliendo strutture curate, ma non è mai stato in Sicilia.
> - **Scenario:** Luigi deve recarsi a Catania per affari e vuole prenotare online un albergo moderno e di prima categoria vicino alla filiale della sua azienda, situata in centro a pochi passi da Piazza del Duomo. Per politica aziendale deve pagare con carta *American Express* intestata all'impresa, desidera una camera doppia a uso singolo e non sa ancora se si fermerà due o tre notti, poiché la durata dipenderà dall'esito di una trattativa.
> - **Sei requisiti impliciti che emergono dallo scenario:**
>   1. visualizzare su una **mappa di Catania** la posizione degli alberghi di prima categoria;
>   2. rendere chiaramente individuabili sulla mappa i punti di riferimento principali come **Piazza del Duomo** (poiché Luigi non conosce la città);
>   3. includere **fotografie** veritiere della struttura e degli ambienti per valutarne lo stile moderno;
>   4. consentire la prenotazione di **camere doppie a uso singolo**;
>   5. supportare il pagamento tramite circuito **American Express**;
>   6. prevedere una **politica di pagamento e cancellazione flessibile** che eviti l'addebito immediato dell'intero soggiorno, permettendo di prenotare tre notti con facoltà di disdire la terza senza penali sproporzionate.

> [!example] Caso 2: Gestione delle cartelle cliniche ospedaliere (Persona: Andrea)
> - **Profilo della persona:** **Andrea**, medico pneumologo di $35$ anni in un ospedale di Milano; visita ogni giorno tra i $10$ e i $20$ pazienti tra ambulatorio e reparto.
> - **Articolazione dello scenario in tre momenti operativi:**
>   1. **Preparazione delle visite:** Andrea recupera dall'archivio le cartelle dei pazienti con appuntamento giornaliero per visitarli in ordine di arrivo.
>   2. **Valutazione del caso:** distingue tra *prima visita* (raccolta della storia clinica, stesura dell'anamnesi, valutazione di patologie e sintomi) e *visita di controllo*.
>   3. **Decisione del seguito:** se il quadro è semplice o chiaribile con esami ambulatoriali a riscontro immediato, prescrive subito la terapia; nei casi complessi prescrive accertamenti specialistici (spesso eseguibili presso altre strutture) e fissa un nuovo appuntamento per valutarne gli esiti.
> - **Indicazione progettuale emergente:** il sistema non può trattare i moduli come compartimenti stagni, ma deve integrare in un **unico flusso di lavoro continuo** archivio clinico, scheda di visita, prescrizione di esami/terapie e calendario degli appuntamenti.
### I quattro principi per scrivere buoni scenari
Affinché uno scenario d'uso costituisca un valido strumento di analisi, la sua redazione deve rispettare quattro criteri metodologici:
1. **Situazioni tipiche ma non ovvie**: mettere in scena casi realistici ma capaci di far emergere vincoli operativi, bisogni latenti ed eccezioni.
2. **Solo dettagli pertinenti**: selezionare esclusivamente gli elementi utili allo scopo dell'analisi, eliminando dettagli biografici superflui.
3. **Storie complete**: esplicitare l'intero arco dell'esperienza, dalle motivazioni che innescano l'azione fino alle conseguenze dell'uso del sistema.
4. **Più linguaggi espressivi**: combinare, quando opportuno, testo narrativo, fotografie, schizzi, *storyboard* o brevi video.
## User Stories: i requisiti orientati al valore
Nello sviluppo iterativo e nei contesti **Agile**, i bisogni individuati vengono spesso espressi in forma sintetica e modulare attraverso le **user stories**.

> [!info] Formula canonica di una User Story
> Una **user story** formula un singolo bisogno utente dal punto di vista del valore generato:
>
> *«Come **[ruolo]**, voglio **[obiettivo]**, così da **[beneficio]**»*

Ogni *user story* orienta l'individuazione delle funzionalità da sviluppare e, per risultare concretamente verificabile, è sempre corredata da **criteri di accettazione** (*acceptance criteria*), ossia condizioni oggettive che stabiliscono quando la storia può dirsi soddisfatta:
- **Esempio 1 (Carrello e-commerce):**
  - *User story:* «Come *cliente*, voglio *aggiungere prodotti al carrello*, così da *acquistarli insieme*».
  - *Criterio di accettazione:* il totale del carrello si aggiorna automaticamente a ogni aggiunta, modifica di quantità o rimozione.
- **Esempio 2 (Ricerca e filtri):**
  - *User story:* «Come *utente*, voglio *filtrare i prodotti per fascia di prezzo*, così da *trovare più rapidamente ciò che cerco*».
  - *Criterio di accettazione:* tutti e soli i prodotti visualizzati nell'elenco rispettano rigorosamente l'intervallo di prezzo selezionato.
### Confronto tra Scenari d'uso e User Stories
Pur ponendo entrambi l'utente al centro, i due strumenti rispondono a esigenze diverse lungo il ciclo progettuale:

| Aspetto | Scenari d'uso | User stories |
| :--- | :--- | :--- |
| **Livello di dettaglio** | Alto: descrive contesto, motivazioni e sequenza di passi | Basso: isola un singolo bisogno atomico |
| **Formato** | Narrazione discorsiva di una situazione concreta | Formula *«Come [ruolo], voglio [obiettivo], così da [beneficio]»* |
| **Lunghezza** | Uno o più paragrafi | Una singola frase + criteri di accettazione |
| **Chi li scrive** | Progettisti e analisti insieme agli utenti | *Product owner* e team di sviluppo |
| **Quando si usano** | Esplorare, comprendere e comunicare il contesto d'uso | Pianificare, stimare e prioritizzare lo sviluppo iterativo |
| **Esempio (carrello)** | Marta sceglie due paia di scarpe, le aggiunge al carrello, controlla il totale, rimuove un articolo e procede al pagamento | *«Come cliente, voglio aggiungere prodotti al carrello, così da acquistarli insieme»* |
## Casi d'uso e distinzione dalle funzionalità
Per passare dall'esplorazione narrativa del contesto alla modellazione strutturata del dialogo uomo-macchina si impiegano i **casi d'uso** (*use cases*).

> [!info] Definizione di Caso d'uso
> Un **caso d'uso** è un insieme strutturato di interazioni fra uno o più utenti (**attori**) e il sistema, finalizzato al raggiungimento di uno **scopo utile e significativo per l'utente**.

Un caso d'uso modella quindi un obiettivo operativo completo e **non coincide mai con una singola schermata** dell'interfaccia. Ogni caso d'uso è identificato da:
- un **nome**, espresso per convenzione nella forma **verbo + complemento oggetto** (es. *«Chiama l'ascensore al piano»*, *«Seleziona canale televisivo»*, *«Acquista prodotto»*, *«Prenota volo»*; in un e-commerce: *Ricerca prodotto*, *Ordina prodotto*, *Visualizza dati utente* lato cliente, e *Inserisci prodotto*, *Modifica prodotto* lato gestione catalogo);
- una **descrizione strutturata** dei flussi di interazione.

Nell'analisi sistematica dei casi d'uso di un sistema occorre rispondere a **tre domande guida**:
1. *Quali casi d'uso* dovrà svolgere ciascuna categoria di utenti nei vari contesti operativi?
2. *Quale rilevanza* assume ciascun caso d'uso per ogni profilo utente (**principale**, **accessorio** o **non applicabile**)?
3. *Quali metriche di usabilità* — declinate in **efficacia**, **efficienza** e **soddisfazione** — devono essere associate a ciascun caso d'uso come obiettivo verificabile?

Queste informazioni vengono solitamente riassunte in una **tabella (matrice) dei casi d'uso**, che riporta i casi d'uso sulle righe e incrocia sulle colonne le categorie di utenti e le rispettive metriche di usabilità.
### Casi d'uso vs Funzionalità ($\text{Caso d'uso} \neq \text{Funzionalità}$)

> [!warning] Errore frequente: confondere Casi d'uso e Funzionalità
> - **Caso d'uso (prospettiva dell'utente):** insieme di interazioni orientato a un obiettivo dotato di senso per l'attore (es. *«Ascoltare un CD»*).
> - **Funzionalità (prospettiva tecnica del sistema):** singola operazione o prestazione elementare eseguita dal sistema (es. *«Acquisizione del CD»*).

Di norma, un singolo caso d'uso coordina **più funzionalità** tecniche, e una medesima funzionalità può essere **condivisa e riutilizzata** da casi d'uso differenti. Nell'esempio classico di un telefono cellulare:
- il caso d'uso **«Fa una telefonata»** utilizza $2$ funzionalità in sequenza: *(1) Cercare nome in rubrica* $\to$ *(2) Chiamare numero corrente della rubrica*;
- il caso d'uso **«Invia un SMS»** ne coordina $5$: *(1) Creare nuovo SMS* $\to$ *(2) Cercare nome in rubrica* $\to$ *(3) Inserire testo in SMS* $\to$ *(4) Inserire numero corrente della rubrica in SMS* $\to$ *(5) Inviare SMS*, riutilizzando la stessa funzionalità di ricerca in rubrica.

![[Pasted image 20261212120055.png]]

## Modellazione UML dei casi d'uso

### Diagramma grafico e descrizione testuale strutturata
Nel linguaggio standard **UML (*Unified Modeling Language*)**, i casi d'uso vengono rappresentati visivamente attraverso i **diagrammi dei casi d'uso**, basati sui seguenti elementi grafici:
- **Attore** (omino stilizzato): rappresenta un ruolo esterno che interagisce con il sistema — può trattarsi sia di un **utente umano** (es. *Utente*, *Gestore del negozio*) sia di un **sistema esterno** (es. *Sistema bancario*).
- **Caso d'uso** (ovale con il nome all'interno): rappresenta l'obiettivo d'interazione (es. *Acquista prodotto*).
- **Confini del sistema** (rettangolo perimetrale, spesso tratteggiato, nei diagrammi completi): racchiude tutti gli ovali dei casi d'uso lasciando gli attori all'esterno.
- **Associazione** (linea continua, o freccia, tra attore e ovale): indica che quell'attore avvia o partecipa al caso d'uso. In un diagramma completo di e-commerce, ad esempio, l'attore *Utente* è collegato a *Ricerca prodotto*, *Visualizza dati utente* e *Ordina prodotto*; il *Gestore del negozio* è collegato a *Inserisce prodotto* e *Modifica prodotto*; l'attore esterno *Sistema bancario* partecipa a *Ordina prodotto*.

![[Pasted image 20261212120110.png]]

Poiché il diagramma grafico fornisce soltanto una mappa sintetica ad alto livello, la dinamica effettiva dell'interazione viene dettagliata tramite una **descrizione testuale strutturata**, composta da *Nome*, *Attori*, *Scenario principale* (il flusso nominale di successo a passi numerati) ed *Estensioni* (i flussi alternativi o di gestione degli errori, numerati in riferimento al passo da cui si diramano):

> [!example] Specifica testuale strutturata del caso d'uso *Acquista prodotto*
> - **Nome:** Acquista prodotto
> - **Attori:** Utente (cliente), Sistema bancario
> - **Scenario principale (flusso base):**
>   1. Il cliente ricerca e seleziona il prodotto nel catalogo.
>   2. Il sistema chiede di completare i dati dell'ordine.
>   3. Il cliente inserisce i dati richiesti e l'indirizzo di consegna.
>   4. Il sistema calcola e presenta il conto finale comprensivo delle spese di spedizione.
>   5. Il cliente accetta l'importo e fornisce gli estremi della carta di credito.
>   6. Il sistema richiede e ottiene dal *Sistema bancario* l'autorizzazione all'acquisto.
>   7. Il sistema registra e conferma a schermo la vendita.
>   8. Il sistema invia al cliente un'email riepilogativa di conferma.
> - **Estensioni (flussi alternativi ed eccezioni):**
>   - **`3a.` Cliente preregistrato:** il sistema propone automaticamente l'indirizzo e la carta di credito già salvati nel profilo; il cliente può confermarli o modificarli, ricongiungendosi poi direttamente al **passo 6**.
>   - **`5a.` Rifiuto del conto finale:** il cliente non accetta l'importo complessivo e rinuncia all'acquisto (il caso d'uso termina senza addebiti).
>   - **`6a.` Autorizzazione bancaria negata:** il pagamento non va a buon fine; il sistema segnala il problema consentendo al cliente di reinserire o cambiare i dati della carta per riprovare, oppure di annullare l'acquisto.
### Relazioni UML tra casi d'uso e tra attori
Per organizzare modelli complessi fattorizzando comportamenti comuni o varianti senza duplicazioni, UML definisce **tre relazioni strutturali**:

1. **Inclusione (`«include»`) — Utilizzo obbligatorio:**
   Indica che un caso d'uso base incorpora *sempre e obbligatoriamente* i passi di un altro caso d'uso condiviso. La freccia tratteggiata con stereotipo `«include»` punta **dal caso d'uso base verso il caso d'uso incluso** (nell'esempio, sia *Acquista prodotto* sia *Verifica stato ordini* includono necessariamente *Autenticazione*).

![[Pasted image 20261212120224.png]]

2. **Estensione (`«extend»`) — Comportamento opzionale o condizionale:**
   Modella una funzionalità aggiuntiva che si innesta nel flusso base *soltanto al verificarsi di specifiche condizioni* (o su richiesta dell'utente). La freccia tratteggiata con stereotipo `«extend»` punta **dal caso d'uso estendente verso il caso d'uso base** (nell'esempio, *Help on line* estende *Acquista prodotto* e *Verifica stato ordini* solo se l'utente invoca la guida).

![[Pasted image 20261212120236.png]]

3. **Generalizzazione (specializzazione / ereditarietà):**
   Rappresentata da una **linea continua con punta triangolare vuota** rivolta verso l'elemento più generale, esprime una relazione *"è un caso particolare di"* applicabile sia agli **attori** (*Cliente Privato* e *Cliente Società* specializzano *Cliente*) sia ai **casi d'uso** (*Acquista libro* e *Acquista CD* specializzano *Acquista prodotto*).

![[Pasted image 20261212120250.png]]

> [!tip] Come non invertire il verso delle frecce `«include»` ed `«extend»`
> - Con **`«include»`** la freccia parte dal caso principale e **va verso il sottocompito comune** (*A include B*: $A \dashrightarrow B$).
> - Con **`«extend»`** la freccia parte dal caso opzionale e **punta verso il caso principale che viene esteso** (*B estende A*: $A \dashleftarrow B$).
## Integrazione degli strumenti e Documento dei requisiti
Scenari d'uso, *user stories*, casi d'uso e requisiti formali non sono tecniche concorrenti, ma tappe complementari di un **percorso di progressiva formalizzazione dal contesto al sistema**:

![[Pasted image 20261212120150.png]]

1. **Scenari d'uso (focus sul *contesto*):** offrono una visione olistica, concreta e narrativa dell'ambiente e delle motivazioni dell'utente per esplorare il problema e scoprire requisiti impliciti (es. l'intero viaggio di lavoro di Luigi a Catania).
2. **User stories (focus sul *valore*):** isolano singoli bisogni utente orientati al beneficio per pianificare e prioritizzare i rilasci incrementali in ottica Agile.
3. **Casi d'uso (focus sul *sistema*):** astraggono dai dettagli biografici della *persona* per modellare ruoli (attori) e sequenze dettagliate di input/output del sistema, inclusi i rami di errore (es. i passi di ricerca e prenotazione della camera).
4. **Requisiti formali (focus sui *vincoli verificabili*):** cristallizzano specifiche atomiche, funzionali e non funzionali, pronte per guidare progettazione e collaudo.
### Struttura del Documento dei requisiti
Tutto il lavoro di analisi confluisce nel **Documento dei requisiti**, l'artefatto contrattuale e progettuale che stabilisce *che cosa* realizzare e *perché* (lasciando alla progettazione il *come*), articolato tipicamente in **sei sezioni**:
1. **Sommario**: sintesi esecutiva (*executive summary*) e guida all'organizzazione del documento.
2. **Generalità**: scopo del prodotto, analisi della situazione attuale, profili degli utenti e contesto d'uso, scenari d'uso e valutazione di fattibilità tecnologica.
3. **Posizionamento**: analisi comparativa della concorrenza (*benchmarking*) e posizionamento del prodotto.
4. **Casi d'uso**: diagramma UML complessivo, matrice utenti/metriche e schede testuali dettagliate di ciascun caso d'uso.
5. **Altri requisiti**: requisiti di *user experience* e usabilità, requisiti non funzionali/prestazionali e vincoli normativi o progettuali.
6. **Appendici**: glossario dei termini di dominio, materiali di supporto e riferimenti bibliografici o standardistici.

---
# Parte 2 - Progettazione di interfacce e prototipazione con Figma

## Il ruolo di Figma nel processo Human-Centered Design e i livelli di fedeltà

> [!info] Cos'è Figma
> **Figma** è un editor di grafica vettoriale *cloud-native* e una piattaforma collaborativa in tempo reale per la prototipazione interattiva, impiegata come standard industriale per la progettazione di interfacce utente (**UI Design**) e sistemi di design (**Design Systems**).

All'interno del ciclo iterativo dello standard **Human-Centered Design (ISO 9241-210)** (approfondito in [[3 - Ingegneria dell'usabilità.pdf|3 - Ingegneria dell'usabilità]] e [[5 - Prototipi.pdf|5 - Prototipi]]):
- si parte dalla **pianificazione del processo (`P`)**;
- si attraversano ciclicamente le quattro attività operative:
  1. **Comprendere e specificare il contesto d'uso (`1`)**;
  2. **Specificare i requisiti dell'utente e di business (`2`)**;
  3. **Produrre le soluzioni di progettazione (`3`)**;
  4. **Valutare il progetto rispetto ai requisiti (`4`)**;
- se la valutazione **non soddisfa** i requisiti (frecce tratteggiate arancioni), si itera tornando alla fase opportuna (`1`, `2` o `3`) finché la soluzione non soddisfa tutti i requisiti fissati (freccia verde).

![[Pasted image 20261212120320.png]]

In questo ciclo il **prototipo** rappresenta il ponte operativo tra requisiti e verifica: Figma supporta direttamente la **fase `3`** (creazione delle soluzioni visive e interattive) e abilita la **fase `4`**, permettendo di eseguire **ispezioni euristiche** e **test di usabilità** con utenti reali prima di investire nella scrittura del codice definitivo.

>[!TIP] Video consigliati per l'apprendimento di Figma
>Essendo duro di comprensione capire un software solo leggendo le spiegazioni, consiglio di vedere questi video interattivi:
>1. [Versione app short](https://youtu.be/mua28wKOqII?si=kekHPu07b905WzUi)
>2. [Versione estesa](https://www.youtube.com/watch?v=jQ1sfKIl50E&pp=ygUOZmlnbWEgdHV0b3JpYWw%3D)
### I tre livelli di fedeltà del prototipo
In funzione della maturità del progetto e delle domande a cui la valutazione deve rispondere, la prototipazione si sviluppa su tre livelli di fedeltà:

| Dimensione | Bassa fedeltà (*Low-Fi*) | Media fedeltà (*Mid-Fi*) | Alta fedeltà (*Hi-Fi*) |
| :--- | :--- | :--- | :--- |
| **Aspetto visivo** | Schizzi e wireframe su carta | Wireframe digitali in scala di grigi | Stile visivo definitivo (colori, font, icone) |
| **Contenuti** | Segnaposto (*placeholder*) | Parziali ma strutturati | Realistici e completi |
| **Interazione** | Assente o simulata a mano (*paper computer*) | Navigazione di base (*point & click*) tra schermate | Stati dei componenti, feedback, errori e logica |
| **Obiettivo principale** | Esplorare e scartare rapidamente alternative | Validare architettura informativa e flussi | Condurre test di usabilità realistici sui task |
## Configurazione, organizzazione del progetto e interfaccia dell'editor

### Piano Education e gerarchia organizzativa
In ambito universitario è possibile registrarsi gratuitamente su Figma con l'email istituzionale (`@studenti.uniba.it`) e attivare il piano **Education** (previa verifica tramite *SheerID*), che sblocca progetti condivisi illimitati, librerie di team, modalità multiple per le variabili, logica condizionale nei prototipi e **Dev Mode**.

Per strutturare in modo pulito il lavoro di gruppo, Figma adotta una **gerarchia a quattro livelli**:
1. **Team**: corrisponde al gruppo di lavoro del corso.
2. **Progetto**: raccoglie tutti gli artefatti relativi allo specifico caso di studio assegnato.
3. **File**: separa ordinatamente i diversi ambienti di lavoro (es. lavagna *FigJam* per ricerca, *personas* e requisiti; file di *Design* per wireframe, prototipo e componenti).
4. **Pagine** (all'interno del singolo file): scandiscono le fasi del processo HCD — ad esempio *Cover*, *Requisiti e scenari*, *Wireframe*, *Hi-fi* e *Componenti*.
   
![[Pasted image 20261212131818.png]]
### Le cinque aree dell'interfaccia di Figma
Come illustrato nella schermata dell'editor (sul caso di studio *AulaLibera*), l'area di lavoro si divide in **cinque zone funzionali**:
1. **Pannello di navigazione** *(a sinistra)*: diviso nei tab **File** (elenco delle *Pages* e albero gerarchico dei *Layers*) e **Assets** (componenti locali e librerie importate).
2. **Canvas** *(al centro)*: superficie bidimensionale infinita su cui si dispongono i frame delle schermate.
3. **Toolbar** *(barra fluttuante in basso)*: racchiude gli strumenti di selezione, frame, forme, penna, testo, commenti, azioni rapide e lo switch tra modalità **Design** e **Dev Mode** (`</>`).
4. **Pannello delle proprietà** *(a destra)*: contestuale all'elemento selezionato, articolato nei due tab **Design** (aspetto e layout) e **Prototype** (collegamenti e interazioni).
5. **Presenta e condividi** *(in alto a destra)*: pulsante *Play* per avviare la simulazione interattiva del prototipo e pulsante *Share* per gestire permessi e link di condivisione.

![[Pasted image 20261212120340.png|700]]
### Scorciatoie da tastiera essenziali (macOS e Windows)
Padroneggiare le scorciatoie accelera drasticamente il flusso di progettazione (su Windows `⌘` corrisponde a `Ctrl`, `⌥` ad `Alt` e `⇧` a `Maiusc`/`Shift`):

| Categoria | Operazione | macOS | Windows |
| :--- | :--- | :--- | :--- |
| **Navigazione** | Spostare la vista sul canvas (*pan*) | `Spazio + trascina` | `Spazio + trascina` |
| **Navigazione** | Zoom avanti/indietro / Zoom al $100\%$ | `⌘ + scroll` / `⇧0` | `Ctrl + scroll` / `Shift+0` |
| **Navigazione** | Adatta tutto alla finestra / Zoom sulla selezione | `⇧1` / `⇧2` | `Shift+1` / `Shift+2` |
| **Navigazione** | Mostra/nascondi pannelli UI / Menu Azioni rapide | `⌘\` / `⌘K` | `Ctrl+\` / `Ctrl+K` |
| **Strumenti** | Selezione e spostamento (*Move*) / Scala proporzionale (*Scale*) | `V` / `K` | `V` / `K` |
| **Strumenti** | Frame / Rettangolo, Ellisse, Linea | `F` (o `A`) / `R`, `O`, `L` | `F` (o `A`) / `R`, `O`, `L` |
| **Strumenti** | Penna vettoriale / Testo / Commento | `P` / `T` / `C` | `P` / `T` / `C` |
| **Struttura** | Raggruppa (*Group*) / Racchiudi in Frame | `⌘G` / `⌥⌘G` | `Ctrl+G` / `Ctrl+Alt+G` |
| **Struttura** | Crea Sezione / Applica Auto Layout / Rinomina livelli | `⇧S` / `⇧A` / `⌘R` | `Shift+S` / `Shift+A` / `Ctrl+R` |
| **Design System** | Crea Componente / Salva versione nella cronologia | `⌥⌘K` / `⌥⌘S` | `Ctrl+Alt+K` / `Ctrl+Alt+S` |

## Contenitori, geometria, tipografia, accessibilità e stili

### I tre contenitori: Frame, Gruppo e Sezione
In Figma non tutti i raggruppamenti sono equivalenti; occorre distinguere con rigore tre costrutti:
- **Frame** (`F` o `Ctrl+Alt+G` / `⌥⌘G`): è l'**unità strutturale fondamentale** dell'interfaccia. Possiede dimensioni e sfondo propri indipendenti dai figli, può ritagliare i contenuti eccedenti (*Clip content*) e supporta **Auto Layout**, **vincoli** e **griglie di layout**. Si usa per intere schermate, componenti, card e barre di navigazione.
  - *Regola aurea:* **ogni schermata del prototipo deve essere un Frame di primo livello sul canvas**.
- **Gruppo** (`Ctrl+G` / `⌘G`): semplice involucro le cui dimensioni coincidono passivamente col rettangolo di ingombro (*bounding box*) degli oggetti contenuti; **non supporta né Auto Layout né griglie**, e va limitato a raggruppamenti grafici elementari o temporanei.
- **Sezione** (`Shift+S` / `⇧S`): contenitore organizzativo del canvas (non fa parte della UI dell'app) utile a racchiudere ed etichettare insiemi di schermate appartenenti allo stesso flusso, task o stato di revisione (memorizzando anche l'ultima schermata visitata quando si torna a una sezione nel prototipo).

Quando si attiva lo strumento *Frame*, il pannello destro offre preset espressi in **punti logici** (*pt* / *dp*, indipendenti dalla densità fisica dei pixel dello schermo) da scegliere in base al contesto d'uso reale:
- **Smartphone**: es. *iPhone 16* ($393 \times 852$) o *Android Compact* ($412 \times 917$);
- **Tablet**: es. *iPad mini*, *iPad Pro*;
- **Desktop**: es. *Desktop* ($1440 \times 1024$), *MacBook Air* ($1280 \times 832$);
- **Presentazione**: formato $16:9$ ($1920 \times 1080$).
### Forme vettoriali e pannello Design
Per costruire sfondi, divisori e controlli si utilizzano le primitive geometriche (*Rettangolo*, *Ellisse*, *Poligono*, *Stella*, *Linea*), combinabili tramite le **quattro operazioni booleane** (*Union*, *Subtract*, *Intersect*, *Exclude*). Lo strumento **Penna** (`P`) traccia curve di Bézier arbitrarie, ma nella progettazione di interfacce **è sconsigliato disegnare le icone a mano**: conviene sempre attingere a set di icone open-source coerenti per spessore e stile con la piattaforma target (es. *Material Symbols*, *SF Symbols*, *Lucide*).

Nel tab **Design** a destra si controllano tutte le proprietà dell'elemento selezionato:
- **Position**: coordinate $(X, Y)$, angolo di rotazione e vincoli di ancoraggio (*Constraints*);
- **Layout**: dimensioni $(W, H)$ e regole di *Auto Layout* / *Resizing*;
- **Appearance**: opacità globale e raggio di curvatura degli angoli (*Corner radius*);
- **Fill** e **Stroke**: riempimenti (tinta unita, gradienti, immagini) e bordi;
- **Effects**: ombre esterne/interne (*Drop/Inner shadow*) e sfocature (*Layer/Background blur*);
- **Export**: esportazione di asset e schermate in `PNG`, `JPG`, `SVG` o `PDF`.

> [!tip] Calcoli rapidi nei campi numerici
> Tutti i campi numerici di Figma accettano direttamente **espressioni aritmetiche** (come `393/2` o `320-32`), calcolando in automatico il valore risultante.

### Tipografia e gerarchia visiva
Lo strumento **Testo** (`T`) genera una casella a larghezza adattiva con un **clic singolo** oppure una colonna a larghezza fissa tramite **trascinamento**, offrendo tre comportamenti di ridimensionamento: *Auto width* (cresce in orizzontale su una riga, ideale per bottoni ed etichette brevi), *Auto height* (larghezza fissa, cresce in verticale andando a capo, ideale per paragrafi e card) e *Fixed size*.

Una gerarchia tipografica ordinata impiega di norma **una sola famiglia di font** declinata su **$5$–$6$ livelli** ben riconoscibili (dimensione / interlinea in px e peso):
- **Display**: `32 / 40` *Bold*
- **Titolo**: `24 / 32` *Semibold*
- **Sottotitolo**: `18 / 24` *Semibold*
- **Corpo**: `16 / 24` *Regular*
- **Etichetta (*Label*)**: `14 / 20` *Medium*
- **Didascalia (*Caption*)**: `12 / 16` *Regular*

Per assicurare una lettura confortevole su smartphone è buona norma mantenere il testo corrente intorno ai **$16\text{ px}$** con un'interlinea pari a **$1{,}4\times$–$1{,}5\times$** la dimensione del carattere.
### Colore, contrasto e accessibilità WCAG
In stretta continuità con i requisiti di accessibilità delle **WCAG 2.1 / 2.2 — Livello AA** (vedi [[10 - Accessibilità.pdf|10 - Accessibilità]]), ogni scelta cromatica nell'interfaccia deve rispettare soglie quantitative precise:
- **Testo normale** *(Criterio 1.4.3)*: rapporto di contrasto **$\ge 4{,}5:1$** rispetto allo sfondo.
- **Testo grande** — almeno $24\text{ px}$ ($18\text{ pt}$) regolari oppure almeno $18{,}7\text{ px}$ ($14\text{ pt}$) in grassetto *(Criterio 1.4.3)*: rapporto di contrasto **$\ge 3:1$**.
- **Componenti UI ed elementi grafici significativi** — bordi di campi di input, icone, indicatori di stato *(Criterio 1.4.11)*: rapporto di contrasto **$\ge 3:1$**.
- **Indipendenza dal solo colore** *(Criterio 1.4.1, Livello A)*: il colore non deve **mai** essere l'unico canale visivo usato per trasmettere un'informazione, un vincolo o un errore (va sempre accompagnato da testo, icone o forme).

*(A ciò si affianca, per i controlli interattivi, il requisito WCAG 2.2 AA **2.5.8 Dimensione del bersaglio**, che richiede aree cliccabili di almeno $24 \times 24\text{ px}$ CSS, estese a $44\text{ pt}$ / $48\text{ dp}$ dalle linee guida mobile Apple e Material Design).*

Valutando cinque tinte d'esempio su sfondo bianco (`#FFFFFF`) tramite strumenti di verifica come il *WebAIM Contrast Checker*:
- `#1A56DB` (blu primario, **$6{,}2:1$**) e `#047857` (verde successo, **$5{,}5:1$**): superano ampiamente il livello **AA** per testi e bottoni;
- `#767676` (grigio medio, **$4{,}5:1$**): si colloca esattamente sulla **soglia minima AA** per il testo normale;
- `#0D99FF` (azzurro acceso, **$3{,}0:1$**): **non idoneo** per testo normale, utilizzabile solo per testo grande o elementi grafici;
- `#AAAAAA` (grigio chiaro, **$2{,}3:1$**): **insufficiente** per qualsiasi elemento informativo o attivo.

![[Pasted image 20261212120408.png]]

### Contenuti realistici e Stili riutilizzabili
Per rendere il prototipo realmente valutabile durante i test con gli utenti occorre bandire testi fittizi come *Lorem ipsum* fin dalle fasi intermedie, adottando **contenuti realistici** coerenti col dominio e con le *personae*: stringhe di lunghezza verosimile (anche lunghe, per testare se le card vanno a capo correttamente) ed **etichette d'azione esplicite basate su verbi precisi** (*«Prenota»* o *«Conferma prenotazione»* anziché vaghi *«Invia»* o *«OK»*, come visto anche in [[8 - Gestione degli errori.pdf|8 - Gestione degli errori]]).

Per garantire uniformità visiva e manutenibilità su tutto il file, le scelte ricorrenti vanno registrate come **Stili** nelle quattro categorie **Colore**, **Testo**, **Effetti** e **Griglie**, organizzandole gerarchicamente tramite lo slash `/` (es. `Testo/Titolo`, `Testo/Corpo`, `Colore/Primario`): aggiornando la definizione di uno stile, ogni elemento ad esso associato si aggiorna istantaneamente in tutte le schermate.
## Griglie di layout, vincoli e Auto Layout

### Griglie e vincoli (*Constraints*)
L'allineamento coerente tra schermate diverse (in accordo con le leggi percettive della Gestalt viste in [[7 - Interaction Design.pdf|7 - Interaction Design]]) si ottiene impostando **griglie di layout** (*Layout grids*, indicate anche come *Layout guides* nell'interfaccia recente di Figma), salvate come stile e configurate secondo le convenzioni responsive standard:
- **Smartphone**: **$4$ colonne**;
- **Tablet**: **$8$ colonne**;
- **Desktop**: **$12$ colonne**;
- **Margini laterali e spaziature (*gutter*)**: tipicamente compresi tra **$16\text{ px}$ e $24\text{ px}$**.

Per i frame privi di *Auto Layout*, i **vincoli** (*Constraints*: *Left*, *Right*, *Left and right*, *Center*, *Scale*) stabiliscono come ciascun elemento figlio e si ancora o si ridimensiona quando cambia la dimensione del frame contenitore.
### Auto Layout e le tre modalità di Resizing
Il cuore della progettazione moderna e responsiva in Figma è l'**Auto Layout** (`Shift+A` / `⇧A`), che converte un frame in un contenitore flessibile i cui figli si dispongono e si adattano automaticamente quando i testi cambiano o si aggiungono nuovi elementi. L'Auto Layout è regolato da quattro proprietà:
1. **Direzione** del flusso: *Verticale*, *Orizzontale* o *Wrap* (a capo automatico);
2. **Allineamento** dei figli nel contenitore;
3. **Spaziature**: **Gap** (distanza tra elementi adiacenti) e **Padding** (margine interno tra contenuto e bordi del contenitore);
4. **Comportamento di ridimensionamento (*Resizing*)** lungo ciascun asse:
   - **Fixed** *(dimensione costante)*: larghezza o altezza restano fisse; se l'etichetta si allunga, il testo va a capo oppure sborda fuori dal contenitore.
   - **Hug** (*Hug contents* — *si adatta al contenuto*): il contenitore si stringe o si allarga dinamicamente attorno ai propri figli (es. un bottone che cresce passando da *«Prenota»* a *«Conferma prenotazione»*).
   - **Fill** (*Fill container* — *riempie il contenitore*): l'elemento figlio si estende fino a occupare tutto lo spazio messo a disposizione dal contenitore padre (es. un bottone *full-width* largo quanto la card).

![[Pasted image 20261212120429.png]]

### Auto Layout annidato: costruire dal piccolo al grande
Interfacce complete e robuste si ottengono **annidando più frame con Auto Layout dal piccolo al grande**, come mostrato nello schema dell'app *AulaLibera*:
1. **Blocco testi** (`Testi`: verticale, `gap 4`): impila titolo (*Aula 3*) e sottotitolo.
2. **Card** (`Card aula`: orizzontale, `gap Auto`): affianca il blocco testi e il bottone *Prenota*; impostando il gap su **`Auto`** (*space-between*, con la card in larghezza `Fill` o `Fixed`), i testi e il bottone vengono spinti automaticamente ai due estremi opposti.
3. **Lista** (`Lista aule`: verticale, `gap 12`): impila verticalmente le singole card.
4. **Schermata** (`Schermata`: verticale, `padding 16`): racchiude l'intera pagina garantendo margini costanti.

Per esigenze particolari dentro un contenitore Auto Layout sono inoltre disponibili:
- **`Absolute position`** (*Ignore auto layout*): sgancia un singolo elemento dal flusso automatico permettendogli di sovrapporsi liberamente (ideale per un badge numerico di notifica sull'angolo di un'icona);
- **`Min width` / `Max width`**: pongono limiti minimi e massimi all'espansione o contrazione degli elementi impostati in *Fill*.

![[Pasted image 20261212120442.png]]

## Gestione dei livelli, componenti, varianti, UI kit e variabili

### Nomi semantici dei livelli
Mantenere ordinato l'albero dei livelli assegnando **nomi semantici espliciti** (es. `Card aula / Aula 3`, `Campo ricerca`, `Tab bar` anziché lasciare `Rectangle 4` o `Group 7`, usando `Ctrl+R` / `⌘R` anche per rinominare blocchi di livelli in serie) fa sì che la gerarchia del file rispecchi fedelmente la struttura logica dell'interfaccia (*Schermata $\to$ Sezioni $\to$ Elementi*). Oltre a facilitare la collaborazione nel team, questa pratica è un **requisito tecnico indispensabile per le animazioni *Smart animate***, che riconoscono e interpolano gli oggetti tra due frame proprio confrontandone il nome e la posizione gerarchica.
![[Pasted image 20261212134023.png|509]]
### Componenti, istanze e override
Ogni elemento dell'interfaccia che compare più di una volta (bottoni, card, barre di navigazione, campi input) deve essere trasformato in **Componente** (`Ctrl+Alt+K` / `⌥⌘K`):
- **Componente principale (*Main component*, icona a quattro rombi `❖`)**: conservato preferibilmente nella pagina dedicata *Componenti*, funge da sorgente unica di verità.
- **Istanze (*Instances*, icona a rombo singolo `◇`)**: copie collegate distribuite nelle schermate; qualsiasi modifica strutturale o grafica al componente principale si propaga all'istante a tutte le istanze.
- **Override locali**: su ciascuna istanza è possibile personalizzare localmente testi, icone o stati (es. cambiare l'etichetta da *«Prenota»* a *«Conferma»*) senza perdere il collegamento agli aggiornamenti del componente principale.

> [!warning] Regola tassativa: mai scollegare le istanze (*Detach instance*)
> Non bisogna **mai eseguire il *Detach instance*** per modificare un singolo elemento: scollegare l'istanza spezza definitivamente l'ereditarietà dal componente principale, rendendo il prototipo incoerente e faticosissimo da aggiornare nelle iterazioni successive.

### Varianti e le quattro proprietà dei componenti
Quando un componente può presentarsi in stati o formati diversi, lo si organizza in un **set di varianti** adottando la convenzione di nomenclatura **`Proprietà=Valore`** (es. `Stato=Default`, `Stato=Hover`, `Stato=Pressed`, `Stato=Disabled`; `Dimensione=Large`), selezionabili tramite comodi menu a tendina e interruttori nel pannello destro dell'istanza.

Per evitare un'esplosione combinatoria del numero di varianti, Figma mette a disposizione **quattro tipi di proprietà del componente**:
1. **Variant**: distingue stati interattivi o varianti visive strutturali (`Stato = Default | Hover | Pressed | Disabled`).
2. **Boolean**: accende o spegne la visibilità di un livello interno con un semplice switch (`Mostra icona = On / Off`).
3. **Text**: espone nel pannello destro un campo per modificare direttamente una stringa testuale senza dover fare doppio clic nei livelli interni (`Etichetta = «Conferma»`).
4. **Instance swap**: consente di sostituire al volo un sottocomponente annidato con un altro compatibile (es. scambiare l'icona interna tra *calendario*, *stella* e *mappa*).

![[Pasted image 20261212120458.png]]

### Linee guida di piattaforma e UI Kit ufficiali
Coerentemente con il principio di *consistenza e standard* (Nielsen / ISO 9241-110), nella progettazione reale non si reinventano da zero i controlli standard, ma ci si allinea ai **Design System ufficiali** della piattaforma di destinazione:
- **Material Design 3**: ecosistema Google Android e applicazioni web;
- **Human Interface Guidelines (HIG)**: ecosistema Apple (iOS, iPadOS, macOS, watchOS);
- **Fluent 2**: ecosistema Microsoft Windows e Microsoft 365;
- **Designers Italia**: sistema di design ufficiale per i siti e i servizi digitali della Pubblica Amministrazione italiana.

Dalla *Figma Community* (e poi dal tab *Assets*) è possibile importare i rispettivi **UI kit ufficiali** (es. *Material 3 Design Kit*, *Apple Design Resources – iOS and iPadOS*), adattandoli al proprio progetto previa **verifica della licenza d'uso e del copyright** delle risorse esterne adottate.
### Variabili, collezioni e modalità (*Modes*)
Accanto agli *Stili* (ideali per proprietà grafiche composite come scale tipografiche complete, gradienti o ombre), Figma offre le **Variabili** (*Local variables*), che memorizzano **singoli valori atomici tipizzati** (*design token*) in quattro formati: **`Color`**, **`Number`**, **`String`** e **`Boolean`**.

Come mostrato nello schema, le variabili sono organizzate in **Collezioni** (es. *Tema*, *Spaziature*, *Prototipo*) e abilitano due capacità avanzate (disponibili nel piano *Education*):
1. **Modalità (*Modes*)**: una stessa variabile può assumere valori diversi a seconda della modalità attiva sulla schermata o sezione — ad esempio passando istantaneamente l'intera interfaccia dal tema **`Light`** (`color/surface = #FFFFFF`, `color/text = #111827`) al tema **`Dark`** (`color/surface = #111827`, `color/text = #F3F4F6`), oppure commutando la lingua delle stringhe.
2. **Variabili di prototipo**: variabili pensate per memorizzare e aggiornare **lo stato dinamico dell'applicazione durante la simulazione** (es. `utenteAutenticato: Boolean = false`, `postiSelezionati: Number = 0`, `emailInserita: String = ""`).

![[Pasted image 20261212120521.png]]

## Prototipazione interattiva, animazioni, logica e stati d'errore

### Anatomia di un'interazione e flussi per task
Aprendo il tab **Prototype**, i frame statici vengono collegati in un prototipo navigabile. Ogni connessione interattiva è definita da **cinque elementi** che compongono una regola leggibile:

$$\underbrace{\text{Hotspot}}_{\text{es. Bottone «Prenota»}} + \underbrace{\text{Trigger}}_{\text{es. On tap}} \longrightarrow \underbrace{\text{Azione}}_{\text{es. Navigate to}} + \underbrace{\text{Destinazione}}_{\text{es. Dettaglio aula}} + \underbrace{\text{Animazione}}_{\text{es. Smart animate, } 300\text{ ms}}$$

Nel tab *Prototype* si configurano anche i **Flow starting point** (creando e nominando un **punto di partenza distinto per ciascun task** previsto nel protocollo del test di usabilità), il comportamento di scorrimento (*Scroll behavior*: elementi fissi come header/tab bar e aree scorrevoli) e la cornice del dispositivo simulato.
![[Pasted image 20261212134446.png]]

| Principali Trigger (Eventi) | Principali Azioni (Risposte) |
| :--- | :--- |
| **`On tap` / `On click`**: tocco o clic (il più comune) | **`Navigate to`**: passa a un altro frame di primo livello |
| **`On drag`**: trascinamento (*swipe*, caroselli, slider) | **`Back`**: torna automaticamente alla schermata precedente |
| **`While hovering`**: mentre il puntatore sosta sull'elemento | **`Open` / `Close overlay`**: apre/chiude modali, dialog o menu a comparsa |
| **`While pressing`**: durante la pressione attiva | **`Change to`**: commuta la variante di un componente interattivo |
| **`Key / Gamepad`**: pressione di un tasto da tastiera | **`Set variable`**: assegna o calcola il nuovo valore di una variabile |
| **`After delay`**: scatta in automatico dopo un tempo prefissato | **`Conditional`**: esegue azioni diverse in base a un test `if / else` |

*(Nella pratica progettuale, la quasi totalità dei task di valutazione si realizza efficacemente combinando appena cinque mattoni: `On tap`, `Navigate to`, `Back`, `Open overlay` e `Change to`).*
### Transizioni e Smart Animate
Le transizioni visive tra due stati o schermate comprendono:
- **`Instant`**: passaggio immediato senza animazione;
- **`Dissolve`**: dissolvenza incrociata;
- **`Move in/out` · `Push` · `Slide in/out`**: scorrimenti direzionali tipici della navigazione mobile;
- **`Smart animate`**: confronta il frame di partenza e quello di arrivo e **interpola automaticamente posizione, dimensioni, rotazione, opacità e colore di tutti i livelli che possiedono esattamente lo stesso nome** (nell'esempio in figura, il livello `«Selezione»` scivola fluidamente dalla fascia oraria `9:00` nel *Frame A* alla fascia `11:00` nel *Frame B* con curva `Ease out` in $300\text{ ms}$), con possibilità di mantenere la posizione di scorrimento (*Preserve scroll position*).

![[Pasted image 20261212120542.png]]

### Componenti interattivi
Con i **componenti interattivi**, i passaggi di stato interni (tramite l'azione **`Change to`**, ad esempio `Stato=Default` $\xrightarrow{\text{While hovering}}$ `Stato=Hover` $\xrightarrow{\text{While pressing}}$ `Stato=Pressed`) vengono cablati **una sola volta nel set di varianti del componente principale**: ogni singola istanza inserita nel prototipo eredita automaticamente quel micro-comportamento. Questa tecnica è fondamentale per bottoni, *checkbox*, *toggle*, tab e campi di testo con stato *focus*, eliminando la cattiva pratica di duplicare intere schermate solo per accendere una spunta o cambiare colore a un pulsante.

![[Pasted image 20261212120553.png]]

### Logica dinamica con Variabili e Condizioni (`if / else`)
Quando uno scenario di valutazione richiede memoria di stato — come verificare che un modulo sia compilato, incrementare un contatore di posti o distinguere un utente ospite da uno autenticato — si combinano **`Set variable`** e **`Conditional`** (`if / else`) con operatori aritmetici, relazionali e booleani.

Nell'esempio sul bottone *«Accedi»* (`Trigger: On tap`):
- **`if`** `emailInserita == ""` $\to$ il campo email passa allo stato di errore (`Campo email / Errore`);
- **`else`** $\to$ si aggiorna lo stato con `Set variable utenteAutenticato = true` e si esegue `Navigate to -> Home` (`Dissolve · 200 ms`).

>[!ALLERT] Attenzione
>Nota pratica su Figma: poiché l'azione diretta `Change to` agisce sulle varianti dello stesso componente su cui è definita, quando un bottone esterno deve cambiare lo stato di un altro componente nella schermata — come `Campo email` — in Figma si collega la proprietà di variante `Stato` del campo email a una variabile di prototipo aggiornata dal bottone con `Set variable`, oppure si racchiude l'intero form in un componente

Vale sempre un principio di **sobrietà progettuale**: la logica condizionale va introdotta **solo dove serve davvero ai task del test di usabilità**, senza trasformare un prototipo Figma in un software completo.

![[Pasted image 20261212120606.png]]

### Progettare gli stati d'errore
In linea con i principi di *tolleranza e robustezza rispetto agli errori* (**ISO 9241-110**, approfonditi in [[8 - Gestione degli errori.pdf|8 - Gestione degli errori]]), un prototipo ad alta fedeltà non può limitarsi al solo "percorso felice" (*happy path*), ma deve progettare con cura gli **stati d'errore** lungo tre direttrici:
1. **Prevenzione**: usare input vincolati, valori predefiniti sicuri e azioni/bottoni disabilitati finché i dati obbligatori non sono validi.
2. **Diagnosi chiara**: mostrare messaggi comprensibili collocati **in immediata prossimità del campo errato**, accompagnati da icona e testo esplicito (senza mai affidarsi al solo bordo rosso).
3. **Correzione agevole (*Recovery*)**: **preservare sempre i dati già digitati** dall'utente e indicare concretamente come rimediare (es. *"Inserisci un indirizzo istituzionale `@studenti.uniba.it`"*).
![[Pasted image 20261212134743.png]]
## Valutazione, iterazione, Dev Mode ed errori da evitare

### Conduzione dei test di usabilità e ispezioni euristiche
Avviando la modalità **Presentazione**, il prototipo può essere navigato scegliendo nella barra laterale il flusso corrispondente a ciascun task, riportato allo stato iniziale con **Restart** (`R`) e condiviso tramite link per essere provato direttamente anche sullo smartphone reale dei partecipanti.

> [!warning] Regola metodologica cruciale prima dei test con gli utenti
> Prima di iniziare qualsiasi sessione di test di usabilità è obbligatorio **disattivare l'evidenziazione delle aree cliccabili (*Show hotspot hints on click*)** nelle opzioni della vista di presentazione: lasciarla attiva farebbe lampeggiare in blu i bottoni funzionanti a ogni tocco a vuoto, **suggerendo la soluzione al partecipante e invalidando la prova**.

Figma integra inoltre strumenti nativi ideali per le **ispezioni euristiche** (vedi [[9 - Metodi di valutazione dell'usabilità.pdf|9 - Metodi di valutazione dell'usabilità]]) e per tracciare le iterazioni del gruppo:
- **Commenti ancorati (`C`)**: ogni valutatore può fissare una nota sul punto esatto della schermata in cui rileva un problema, riportando codice dell'euristica violata, descrizione e **grado di severità** (es. *«H4 Coerenza: "Prenota" usa uno stile diverso in Dettaglio — Gravità 2»* o *«H3 Controllo: manca conferma prima di annullare — Gravità 3»*).
- **Cronologia delle versioni (`Ctrl+Alt+S` / `⌥⌘S`)**: permette di salvare *snapshot* nominati in momenti chiave (es. *«v1 prima del test»*, *«v2 post-ispezione euristica»*) per confrontare e documentare nella relazione di progetto i miglioramenti introdotti tra un'iterazione e la successiva.

![[Pasted image 20261212120620.png|700]]

### Passaggio allo sviluppo (*Dev Mode*) ed esportazione
Per supportare il passaggio all'implementazione (*handoff*) e la redazione della documentazione tecnica:
- **Dev Mode** (inclusa nel piano *Education*): consente di ispezionare distanze, margini, token/variabili colore, proprietà tipografiche e snippet di codice (`CSS`, `iOS`, `Android`) generati per ogni livello;
- **Export**: consente di esportare frame, componenti e schemi dei flussi a diverse risoluzioni ($1\times, 2\times$, vettoriale) in `PNG`, `JPG`, `SVG` o `PDF`.