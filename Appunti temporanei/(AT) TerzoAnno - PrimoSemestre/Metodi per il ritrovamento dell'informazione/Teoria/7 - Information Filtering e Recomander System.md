![[Pasted image 20261127164602.png|460]]
L'obiettivo del filtraggio dell'informazione (**Information Filtering**) è individuare le informazioni interessanti andando a filtrare (ovvero **togliere**) tutto ciò che non è rilevante per l'utente.
Nei classici motori di ricerca (**Information Retrieval**) il bisogno informativo è **dinamico**, ovvero cambia a ogni diversa ricerca, mentre la sorgente informativa è relativamente statica.
Invece, nell'**Information Filtering** il bisogno informativo diventa **stabile**, ed è la sorgente a essere dinamica, ovvero varia continuamente nel tempo e può provenire da molteplici fonti.

Questo concetto è alla base di piattaforme come TikTok: un algoritmo privo di ricerca esplicita dispone già dei contenuti e, in base alle interazioni dell'utente e al filtraggio delle informazioni, mostra ciò che può risultare più appagante.
![[Pasted image 20261127164953.png]]

La sorgente informativa è dinamica perché il set di contenuti varia costantemente (Amazon, TikTok, Spotify, ecc.).
Il bisogno informativo non viene esposto tramite una *query*, ma attraverso il **profilo utente** (*user model*): la piattaforma, in base alle esperienze e a ciò che l'utente guarda o con cui interagisce, sa cosa scartare e cosa mostrargli.
## Information Retrieval vs Information Filtering
![[Pasted image 20261127165302.png]]
### Sono ancora valide queste differenze?
![[Pasted image 20261127165552.png]]
Oggi molte di queste differenze si sono attenuate: anche le pagine web sono dinamiche e in cambiamento costante, e nei moderni motori di ricerca gli utenti sono ormai profilati e utilizzano il sistema in modo ripetitivo nel lungo periodo. Quindi entrambi gli ambiti operano in contesti dinamici.

Possiamo definire l'IR e l'IF **due facce della stessa moneta**, come li hanno descritti **N. Belkin e W. Croft** (1992).
![[Pasted image 20261127165716.png]]
Entrambi mirano allo stesso obiettivo, ovvero ottimizzare e facilitare l'accesso a sorgenti di dati (non strutturate).

Le prime regole per modellare l'utente e capire cosa mostrargli si basavano spesso sugli **stereotipi**: ad esempio, associando un utente a determinate caratteristiche o status, l'algoritmo filtra le informazioni mostrando ciò che è più probabile possa interessargli (e scartando il resto). Questi stereotipi hanno avuto origine già in uno studio del 1979 di **Elaine Rich**, in cui venne presentato il sistema **Grundy**, che costruiva modelli utente tramite stereotipi (ad esempio per suggerire romanzi); su questa base si sono sviluppati i primi sistemi di filtraggio mirati all'utente.
![[Pasted image 20261127170052.png]]

Questo sistema di filtraggio delle informazioni è anche alla base degli **algoritmi anti-spam**, dell'ordine con cui vengono mostrate le notizie su Google News o dei contenuti proposti sui social.
Alla stessa logica appartengono le **recommendations**, ovvero la raccomandazione di oggetti da acquistare, film da vedere o video tra i consigliati.

Tutti questi esempi usano algoritmi basati sull'Information Filtering.
![[Pasted image 20261127170723.png]]
Gran parte dei video, prodotti e film guardati o acquistati deriva infatti dai contenuti consigliati e non da una ricerca diretta.

>[!NOTE] Definizione di Recommender System di Burke (2002)
>I **Recommender Systems** guidano l'utente in modo **personalizzato** verso oggetti interessanti o utili all'interno di uno spazio in cui ci sono **tante possibili opzioni**.
## Il Problema
![[Pasted image 20261127173104.png]]
Nella sua formulazione più comune, il problema della raccomandazione si riduce alla **stima dei rating** (valutazioni) per gli oggetti (*item*) che non sono ancora stati visti o valutati dall'utente. Nella matrice utente-item mostrata sopra, le celle azzurre rappresentano i rating osservati, mentre quelle viola con `?` indicano le valutazioni mancanti da predire (ad esempio $r_{A,3}, r_{A,4}, r_{B,2}, \dots$).

![[Pasted image 20261127173128.png]]![[Pasted image 20261127173134.png]]
Formalmente, dati un insieme di utenti $U = \{u_1, \dots, u_M\}$ e un insieme di oggetti $X = \{x_1, \dots, x_N\}$, l'obiettivo è stimare una **funzione di utilità** $f: U \times X \to R$ che predica automaticamente quanto un utente apprezzerà un oggetto a lui sconosciuto.

Una volta stimati i rating mancanti (come mostrato nella seconda matrice), per ciascun utente $u \in U$ il sistema raccomanda l'oggetto con il rating stimato più alto:
$$\forall u \in U, \quad x'_u = \arg\max_{x \in X} f(u, x)$$
Nell'esempio, gli oggetti consigliati (indicati con la corona) sono l'*Item 3* per l'Utente A ($4.6$), l'*Item 5* per l'Utente B ($4.1$) e l'*Item 4* per l'Utente C ($4.7$).
### Valore per l'utente e per il business
![[Pasted image 20261127175048.png]]
Un Recommender System efficace deve mantenere un **equilibrio ottimale** (*optimal balance*) tra due prospettive diverse:
- **Prospettiva dell'utente (*User Value*):** punta a massimizzare la rilevanza, la piacevolezza (*enjoyment*) e la scoperta (*discovery*), garantendo soddisfazione, novità e diversità nei suggerimenti.
- **Prospettiva del fornitore (*Business Value*):** punta a massimizzare il profitto, il coinvolgimento (*engagement*), la fidelizzazione degli utenti (*retention*) e l'equità tra i contenuti proposti (*fairness*).
### Come funziona questo tipo di piattaforme
Ci sono tre componenti fondamentali per il funzionamento di queste piattaforme:
- L'**utente**, di cui è importante registrare le informazioni: cosa acquista, il profilo, quanto tempo rimane attivo sulla piattaforma, che tipo di contenuto guarda, ecc.
- Le informazioni sugli **oggetti** (*item*), ovvero se un film, prodotto o canzone è di tendenza, quanto viene visualizzato, acquistato o riprodotto in streaming e che impatto ha nell'ultimo periodo.
- Le **interazioni** e l'algoritmo di **Recommender System**, che mettono in relazione utenti e oggetti.

Mettendo insieme le preferenze dell'utente e le informazioni sugli oggetti (in modo diverso per ogni algoritmo), avviene l'operazione di **Recommender System**, che comprende l'analisi delle preferenze utente, l'analisi delle caratteristiche degli item, il **ranking** (ordinamento) degli oggetti e la selezione delle **top-N recommendations**.

Con i *top-N recommended items* possiamo poi stilare una lista personalizzata di prodotti o contenuti da mostrare all'utente.
## Tassonomia dei Recommender Systems
![[Pasted image 20261127175710.png]]
Le strategie **non personalizzate** vengono utilizzate per mostrare qualcosa di sicuro che funziona bene a livello generale, senza adattarsi al singolo utente: ad esempio i contenuti più popolari (*Popular*), quelli aggiunti di recente (*Novel*), quelli in crescita di popolarità (*Trending*) o selezionati casualmente (*Random*).

Le strategie **personalizzate**, invece, adattano i suggerimenti (come contenuti consigliati o annunci pubblicitari) al singolo utente in base ai video cliccati e, più in generale, a ciò che guarda e con cui interagisce sulle piattaforme.
![[Pasted image 20261127180047.png]]
- **Content-Based:** raccomanda oggetti simili a quelli apprezzati in passato dall'utente analizzandone il contenuto e le caratteristiche (tramite *Keywords / TF-IDF* o *Semantic Embeddings*).
- **Collaborative Filtering:** sfrutta le preferenze e le interazioni passate di molti utenti per individuare pattern comuni, utilizzando metodi basati su vicinato (*Neighborhood*: User-/Item-kNN), fattori latenti (*Latent Factors*: MF / BPR) o reti neurali e grafi (*Neural / Graph*: NCF / LightGCN).
- **Hybrid & Knowledge-Aware:** combina più strategie tra loro oppure integra basi di conoscenza esterne, come i **Knowledge Graphs**, per migliorare la qualità delle raccomandazioni.
### Riepilogo delle modalità e dei modelli
Riassumendo quanto visto finora, le principali modalità e fonti informative di raccomandazione sono quindi:
- **Non-personalized Recommendations**: un raccomandatore prende degli item e genera una lista ordinata tramite degli score non personalizzati.
- **Personalized Recommendations**: si vanno a conoscere le abitudini dell'utente per produrre una lista di raccomandazioni su misura.
- **Collaborative**: si basa sui dati della community, per esempio l'espressione di feedback.
- **Content-Based**: Il famoso "*mostrami altro simile*", è una combinazione tra le informazioni del profilo utente e le caratteristiche del prodotto.
- **Hybrid**: unisce più fonti informative (profilo/contesto, dati della community, feature degli item, modelli di conoscenza) e/o combina meccanismi diversi.
#### I due assi di classificazione: paradigmi e modelli
Per mettere ordine, i Recommender System si classificano lungo due assi complementari:
1. **Paradigma** (*come* vengono generate le raccomandazioni): tramite approccio **Memory-based** (senza apprendere un modello, ma basandosi direttamente su similarità e confronti) oppure **Model-based** (apprendendo un modello matematico dai dati).
2. **Modello di raccomandazione** (*quale* fonte informativa viene usata): può essere scelto tra quelli appena riassunti sopra, quindi *Collaborative*, *Content-Based* o *Hybrid*.

Il corso si concentrerà maggiormente sui **Content-Based** (articoli consigliati simili a quelli che un utente ha apprezzato in passato, basati sulle caratteristiche degli articoli stessi) e sul **Collaborative Filtering** (sfruttamento dei pattern nelle interazioni utente-articolo per individuare utenti o articoli simili, anche attraverso l'apprendimento di **rappresentazioni latenti** a partire dai dati di interazione).
## Filtraggio Collaborativo (*Collaborative Filtering*)
Iniziamo dal primo grande modello su cui si concentra il corso, partendo dagli approcci **Memory-Based** (basati sul vicinato) per poi passare più avanti a quelli *Model-Based*.
### Idea di base ed esempi
Nel box _"Chi ha acquistato questo articolo ha acquistato anche"_ di Amazon, il **Collaborative Filtering** sfrutta la _"wisdom of the crowd"_ partendo dall'assunto che persone con gusti simili in passato avranno gusti simili in futuro (Resnick e Varian, 1997). 
Identifica utenti con profilo simile a quello target per generare raccomandazioni *Top-N*.

**Esempio visivo di User-Based CF:** su una matrice utenti-item (con esempi di brani/artisti come Vinicio Capossela, The Strokes, Mannarino), si individua un utente target (es. _User 4_), si cercano i _vicini_ (_neighbor_, es. _User 2_) che condividono preferenze comuni (es. _Item 3_ e _Item 4_) e si propongono item apprezzati dal vicino ma non ancora visti dall'utente target (es. _Item 2_).
![[Pasted image 20261128030320.png]]

Abbiamo quindi un algoritmo in cui l'input è una matrice, mentre l'output è un numero: più è alto, più l'utente gradirà un determinato oggetto.
### Collaborative Filtering basato sugli utenti vicini (*User-based nearest-neighbor*)
Un esempio tipico di scenario che può anche capitare all'esame è avere un oggetto di cui non si conosce la valutazione, all'interno di una matrice in cui ci sono le preferenze di altri utenti (ovviamente in un caso reale la situazione è molto peggiore).
![[Pasted image 20261207130548.png]]
Per capire se l'oggetto 5 può piacere ad Alice, bisogna rispondere a 3 domande guida:
- Come misurare la **similarità** (ovvero come capire quanto due persone sono simili)?
- Come faccio a stabilire quali altri utenti considerare vicini o meno ad Alice?
- Dopo aver individuato i vicini, come uso le loro preferenze per capire cosa inserire nel dato mancante?

La formula più comune che si usa per calcolare quanto due utenti sono simili (vicini) tra loro è il **coefficiente di correlazione di Pearson**:
$$sim(a,b)=\frac{\sum_{p\in P}{(r_{a,p}-\bar{r}_{a})(r_{b,p}-\bar{r}_{b})}}{\sqrt{\sum_{p\in P}(r_{a,p}-\bar{r}_{a})^2}\times \sqrt{\sum_{p\in P}(r_{b,p}-\bar{r}_{b})^2}}$$
Legenda:
- $a,b$ sono i due utenti (quanto $a$ è simile a $b$)
- Il valore di similarità che può risultare è compreso tra $-1$ e $1$
- $P$ è l'insieme degli oggetti valutati sia da $a$ che da $b$
- $r_{a,p}$ è la valutazione (voto) dell'utente $a$ per l'oggetto $p$
- $\bar{r}_{x}$ è la valutazione media dell'utente $x$

Questa formula cicla su tutti gli oggetti che entrambi gli utenti hanno votato e, una volta trovati, considera il voto dato dall'utente $a$ per quell'oggetto ($r_{a,p}$), facendo la stessa cosa nella parentesi successiva per l'utente $b$ ($r_{b,p}$).

Calcolo la media dei voti del primo utente $\bar{r}_{a}$: questo mi serve come punteggio di riferimento per capire se, rispetto alla sua media, l'oggetto gli è piaciuto o no; se gli è piaciuto più della media, la prima espressione $(r_{a,p}-\bar{r}_{a})$ sarà $>0$, altrimenti $<0$.
La stessa operazione viene eseguita per l'utente $b$.
In questo modo si vede se all'utente $a$ il prodotto $p$ piace più della media, si fa la stessa cosa per $b$ e si moltiplicano i due risultati.
Se i due valori sono concordi il prodotto è positivo ($>0$), se sono discordi è negativo ($<0$).

La parte sottostante (al denominatore) è un fattore di normalizzazione, che bisogna imparare a memoria ma non ha un gran significato intuitivo: serve solo per riportare il valore nel range $[-1,1]$.
#### Altre similarità
Un altro metodo, oltre a quello di Pearson, è la **similarità del coseno**, anche se è meno utilizzata nell'ambito del Collaborative Filtering, perché ogni caso ha le sue peculiarità.
Si usa nello stesso modo dell'Information Retrieval.
![[Pasted image 20261207133607.png]]
Se vogliamo calcolare la similarità tra Alice e l'utente 2, guardiamo il vettore di Alice $[5,3,4,4]$ e le componenti del vettore dell'utente 2 $[4,3,4,3]$.
Eseguiamo il prodotto scalare: moltiplichiamo il primo elemento del primo vettore per il primo del secondo vettore, il secondo per il secondo e così via, sommando poi i risultati tra loro. Infine, il tutto viene diviso per il fattore di normalizzazione.
![[Pasted image 20261207134524.png]]

>[!NOTE] Formula generale della similarità del coseno
>$$sim_{c}(u,v)=\frac{{r_{u}}\cdot {r_{v}}}{||r_{u}||\times||r_{v}||}$$

Ovviamente, la differenza tra la formula della similarità del coseno e quella di Pearson porta a non avere sempre risultati simili tra loro.
![[Pasted image 20261207173952.png]]
Da qui si nota che un metodo fa risultare un utente più vicino rispetto a un altro.
Esiste una versione migliorata che cerca di appiattire queste discrepanze, ma quelle che useremo sono queste due.
#### Come stabilire quali utenti considerare vicini?
Una volta calcolata la similarità (rispondendo alla prima domanda guida), passiamo alla seconda domanda: per stabilire chi entra nell'insieme $N$ dei **vicini** di Alice si selezionano i **top-$k$** utenti con valore di similarità più alto, oppure tutti quelli che superano una certa **soglia** prefissata (negli esercizi sarà la traccia o una scelta progettuale a indicarci quanti vicini considerare).
#### Come uso le preferenze per riempire la casella mancante?
Lo si fa usando la seguente formula:
$$pred(a,p)=\bar{r}_{a}+\frac{\sum_{b\in N}sim(a,b)\times(r_{b,p}-\bar{r}_{b})}{\sum_{b\in N}sim(a,b)}$$
Questa formula calcola la **predizione** del voto dell'utente $a$ per l'oggetto $p$.
Per capire quanto l'utente $a$ gradisce l'oggetto $p$, bisogna sommare alla media dei voti dell'utente $a$ quanto l'oggetto $p$ piace ai vicini (se mediamente è piaciuto sarà $>0$, altrimenti $<0$), alzando o abbassando così il valore della media.

Con $b\in N$ si indicano i vicini: tramite la sommatoria scorro tutti gli utenti vicini e calcolo la differenza tra quanto il vicino ha gradito quell'oggetto ($r_{b,p}$, voto osservato) e la media dei voti del vicino stesso ($\bar{r}_{b}$). Dato che il vicino è simile all'utente $a$, se l'oggetto gli è piaciuto più della media è possibile che piaccia anche all'utente $a$ e quindi portiamo nel ciclo un valore positivo; se invece l'ha gradito meno della media, porteremo nel ciclo dei valori negativi. Tutto questo valore viene **pesato** dalla similarità ($sim(a,b)$), così da tenere conto di quanto il vicino sia effettivamente simile all'utente $a$; se invece c'è discrepanza, la similarità ne ridurrà il peso sul rating.

>[!NOTE] Predizione
>Predizione = media dell'utente target + deviazioni pesate dei vicini per l'oggetto $p$

Questa tipologia di algoritmi è vantaggiosa poiché non richiede una conoscenza di base su ciò di cui trattano gli oggetti, né tantomeno sul loro dominio: sono quindi algoritmi molto universali e basati sulla matematica.
Garantiscono inoltre suggerimenti simili ma non troppo tra di loro, così da non avere solo un tipo di consigli fissi.
### Problemi degli algoritmi di Collaborative Filtering
Il primo problema è detto **avvio a freddo** (*cold start*): sappiamo che ogni utente rappresenta una riga nella matrice delle preferenze, ma questo funziona solo per utenti già presenti. Di fatto, per un utente nuovo (con un account appena creato) è impossibile calcolare i vicini; per questo molte piattaforme richiedono inizialmente di votare dei generi preferiti o degli oggetti a cui si può essere interessati, così da iniziare a popolare parzialmente la matrice.
Un'altra alternativa per risolvere l'avvio a freddo (*cold start*) è fornire gli oggetti di tendenza come proposte iniziali, dato che generalmente tutti li conoscono.

Un altro problema è la **sparsità dei dati**: nei casi d'uso reali, infatti (come Amazon e Netflix), le matrici non sono interamente popolate (come quelle d'esempio viste prima), ma sono più di questo tipo:
![[Pasted image 20261207182252.png]]
Si tratta di una matrice molto grande e poco popolata. Infatti, le piattaforme con pochi utenti attivi non useranno mai il Collaborative Filtering come algoritmo, poiché risulterebbe difficoltoso e poco efficace.

Infatti, osservando l'esempio mostrato in figura, è difficile individuare un vicino per Alice, perché è diversa da tutti gli altri utenti; l'unica persona che le si avvicina, seppur molto poco, è Bob.

Un problema legato ai precedenti è quello della **pecora grigia** (*grey sheep problem*):
![[Pasted image 20261207182521.png]]
Il nome spiega bene cosa si intende: Emma è la "pecora grigia" (in senso figurato, come una pecora nera fuori dal gregge) della matrice, poiché per l'oggetto 1 ha preferenze uguali a quelle di Alice e Bob ma totalmente lontane da Carol e David, mentre è vicina a Carol per l'oggetto 3 e lontana da Alice e Bob per l'oggetto 2. Quindi non si potrà mai individuare a pieno chi sia il vicino giusto per Emma, poiché rappresenta una tipologia di utente a sé stante.

Un altro aspetto è legato alle **misure di similarità**: come detto prima, cambiando l'algoritmo di similarità si avranno risultati diversi; perciò bisogna calibrare e testare molte volte gli algoritmi per capire quale funziona meglio ed è il più efficace. Ovviamente, portando tutto questo in produzione in un'azienda, sarà richiesto un test molto lungo.

Un altro problema dipende dalle **preferenze dell'utente**: ogni mia preferenza viene registrata sulla piattaforma, ma se dopo alcuni anni i miei gusti cambiano, di base non c'è modo di modificare o aggiornare queste preferenze passate (anche se molti software usano un peso temporale, si tratta comunque di soluzioni che si applicano sulla matrice e non sull'algoritmo stesso).
Anche la **vulnerabilità alla manipolazione** di questo approccio crea problemi, poiché la creazione di profili falsi (*fake*) con specifiche preferenze può permetterci di far aumentare i voti dei nostri contenuti che vogliamo far salire di gradimento.

Infine, la formula per il calcolo della similarità presenta un problema di **scalabilità**, poiché la similarità viene calcolata a coppie ($a,b$ ; $b,c$ ; ecc.), quindi la complessità è **quadratica** (su tutte le possibili coppie di utenti). In casi reali con un milione di utenti, dover effettuare nell'ordine di un milione $\times$ un milione di calcoli di similarità rende poco scalabile l'algoritmo standard di Collaborative Filtering.
### Migliorare le predizioni: affinare la similarità di Pearson
Prima di vedere varianti pensate per mitigare problemi strutturali come la scalabilità (come l'approccio *Item-Based* nella sezione successiva), vediamo un modo per migliorare la qualità delle predizioni nel caso *User-Based*, affinando il calcolo della similarità.
![[Pasted image 20261207192931.png]]
Non tutti gli oggetti votati in comune hanno infatti lo stesso peso informativo: il fatto che un certo oggetto sia stato votato da meno utenti in totale è un'informazione importante, poiché possiamo usarla come fattore di pesatura per affinare la formula di Pearson. Con questa nuova informazione data dall'**IUF** (frequenza inversa degli utenti, *Inverse User Frequency*, che si comporta come l'IDF), la nuova formula di Pearson diventa:
$$FWPC(u,v)=\frac{\sum_{i\in I_{uv}}\lambda_{i}(r_{ui}-\bar{r}_{u})(r_{vi}-\bar{r}_{v})}{\sqrt{ \sum_{i\in I_{uv}}\lambda_{i}(r_{ui}-\bar{r}_{u})^2 \sum_{i\in I_{uv}}\lambda_{i}(r_{vi}-\bar{r}_{v})^2}}$$
Il parametro $\lambda_{i}$ rappresenta la pesatura aggiunta: si passa così dalla correlazione di Pearson semplice (**PC**, *Pearson Correlation*) alla correlazione di Pearson pesata sulla frequenza (**FWPC**, *Frequency-Weighted Pearson Correlation*). Il contributo sulla similarità del singolo oggetto (che sarà $>0$ se i due utenti sono concordi rispetto alla propria media, oppure $<0$ se sono in disaccordo) viene moltiplicato per il fattore $\lambda_{i}$: questo peso avrà un valore piccolo se l'oggetto è molto comune, e grande se invece l'oggetto è votato da una nicchia di persone.

Questo risulta utile per valorizzare gli oggetti apprezzati in una certa cerchia, ma non universalmente famosi.
### Collaborative Filtering basato sugli oggetti (*Item-based Collaborative Filtering*)
Un approccio alternativo di filtraggio collaborativo, non più basato sulla similarità tra utenti, è quello basato sugli oggetti, chiamato **Collaborative Filtering basato sugli oggetti** (*Item-based Collaborative Filtering*).
Amazon ad esempio lo utilizza, e da ciò deriva la formula: *"Se ti piace questo oggetto, ti piacerà anche questo"*.

Per comprenderlo, riprendiamo l'esempio di Alice:
![[Pasted image 20261207194142.png]]

Non lavoriamo più sulle righe per trovare gli utenti simili ad Alice, ma lavoriamo sulle colonne (cercando, di fatto, gli oggetti simili all'oggetto 5).
In questo caso **simile** non significa più avere **preferenze simili** tra utenti e non si basa su **caratteristiche simili** degli oggetti (i metadati sono infatti tipici degli approcci basati sul contenuto, *Content-Based*, e non del *Collaborative Filtering*): qui il principio di similarità è aver ricevuto **voti simili da parte degli utenti**.

Nell'esempio mostrato in figura avremmo usato Pearson se avessimo lavorato con un approccio basato sugli utenti (*user-based*); per prassi, qui si usa invece la **similarità del coseno** (già vista in precedenza).
Quindi il nostro vettore non sarà più la riga di Alice, ma la colonna dell'oggetto 1: $[5,3,4,3,1]$ (dove il primo voto, $5$, verrà ignorato poiché per l'oggetto 5 manca la valutazione di Alice). Calcoliamo allo stesso modo la similarità con l'oggetto 5 per tutti gli altri oggetti (fino all'oggetto 4) ed eseguiamo il resto dell'operazione spiegata in precedenza.

La predizione in questo caso funziona in modo analogo a prima, ma adattata alla nuova logica dell'algoritmo, lavorando quindi sugli oggetti simili (tra quelli già valutati dall'utente $u$, indicati con $ratedItem(u)$) e non sugli utenti simili:
$$pred(u,p)=\frac{\sum_{i\in ratedItem(u)}sim(i,p)\times r_{u,i}}{\sum_{i\in ratedItem(u)} sim(i,p)}$$
Segue un esempio d'uso:
![[Pasted image 20261208004730.png]]
(nell'immagine non si vede il risultato di $||v_{5}||$, ma è $\sqrt{51}$)
La similarità del coseno tra due oggetti si calcola considerando i rispettivi vettori colonna limitati ai soli utenti che hanno valutato entrambi gli oggetti (escludendo quindi Alice): al **numeratore** si esegue il prodotto scalare tra i due vettori (moltiplicando a coppie i voti dati dallo stesso utente ai due oggetti e sommando i risultati), mentre al **denominatore** si moltiplicano le norme euclidee dei due vettori, ciascuna ottenuta come radice quadrata della somma dei quadrati dei voti (ad esempio, per l'oggetto 5: $||v_5|| = \sqrt{3^2+5^2+4^2+1^2} = \sqrt{51}$).
![[Pasted image 20261208005327.png]]
Di fatto, da quella tabella, se prendiamo la similarità dei 2 oggetti più simili per calcolare la predizione sull'oggetto 5, moltiplicheremo la similarità dell'oggetto 1 per il punteggio presente nella riga soprastante di Alice ($5$, in questo caso) e sommeremo il risultato alla stessa operazione eseguita per l'oggetto 4, la cui similarità viene invece moltiplicata per il valore $4$ (dividendo infine il tutto per la somma delle due similarità).

>[!NOTE] Quando fermarsi?
>Anche in questo caso saranno la traccia o la scelta progettuale a dirci quali e quanti elementi prendere tra i più simili e dove fermarci.
#### Discussione
Anche in questo caso la scalabilità è un grande problema, per lo stesso motivo della versione basata sugli utenti. Amazon risolve questo problema a livello ingegneristico eseguendo calcoli e salvataggi periodici notturni delle similarità, invece di calcolarle in tempo reale (*a runtime*) nel momento in cui l'utente entra nella pagina: l'operazione viene svolta in secondo piano (*in background*) salvando le coppie di oggetti simili, così da poter mostrare subito i suggerimenti appena l'utente effettua l'accesso.
Questo approccio è più efficiente rispetto a quello basato sugli utenti, poiché gli oggetti sono più stabili rispetto alle mille attività che i singoli utenti possono eseguire. **Le righe si aggiornano più frequentemente e significativamente delle colonne**: per questo motivo, precalcolare le similarità rende il metodo efficiente e tuttora utilizzabile anche su piattaforme con moltissimi oggetti e utenti.
## Approcci basati su modello (*Model-Based*)
Tutte le tecniche viste finora fanno parte della famiglia dei metodi basati sulla memoria (**Memory-Based**) e seguono logiche simili a quelle dell'*Information Retrieval*, applicandole però a insiemi di dati diversi.

I metodi basati su modello (**Model-Based**), invece, rappresentano la famiglia più vicina all'intelligenza artificiale perché tendono ad apprendere un modello dai dati: non cerco più utenti o oggetti simili, ma costruisco un modello matematico che individua gli interessi dell'utente.

Il motivo per cui Amazon è uno dei pochi grandi sistemi che usa l'approccio di *Collaborative Filtering* basato sul vicinato (*Neighborhood-based CF*) è che è impostato da anni su queste matrici; molti altri grandi sistemi (come Netflix), invece, non usano questo approccio perché risentirebbero dei problemi tipici delle matrici elencati prima (scalabilità, nuovo utente, sparsità, ecc.).
Le piattaforme moderne come Netflix usano altre tecniche basate sull'idea di **fattorizzare la matrice**.
Nella pratica, questa tecnica viene realizzata tramite:
>[!WARNING] SVD
>SVD = Decomposizione ai valori singolari (*Singular Value Decomposition*)

L'obiettivo della fattorizzazione delle matrici è rendere più **compatta** la matrice senza perdere le informazioni rilevanti.
Questa è una possibile soluzione nei sistemi di raccomandazione per superare il problema della **sparsità** ed evitare la ricerca degli utenti o oggetti vicini ogni volta che si deve generare una raccomandazione.
### SVD
La formula della SVD ci dice che una generica matrice $M$ di dimensioni $n\times m$ si può scomporre (o approssimare) in tre matrici:
- $U$: matrice con lo stesso numero di righe di quella iniziale e $k$ colonne ($n\times k$)
- $\Sigma$: matrice diagonale quadrata di dimensioni $k\times k$, utile per fare da ponte tra le due matrici $U$ e $V^T$; è chiamata $\Sigma$ (*Sigma*) o $S$
- $V^T$: matrice trasposta di dimensioni $k\times m$
$$M \approx U\Sigma V^T$$
Dove $k < n$ (e $k < m$): supponiamo ad esempio $k=10$, che è la dimensione con cui vogliamo rendere compatta la nostra matrice finale, sapendo che:
- $n$: utenti (righe)
- $m$: oggetti (colonne)

Questa decomposizione segue le regole di base del prodotto tra matrici, scomponendo una matrice in tre matrici che, moltiplicate tra loro, restituiscono (o approssimano) quella iniziale.
$k$ rappresenta il numero di **fattori latenti**, che intuitivamente riassumono l'informazione di tante colonne in poche dimensioni. Nel nostro caso, ad esempio, tante colonne relative ai singoli oggetti verranno compattate in un'unica colonna associata a un certo genere musicale o di prodotti. Ovviamente, perché ciò sia efficace, deve valere $k\ll m$ (e $k\ll n$).
![[Pasted image 20261208012909.png]]

Dopo aver ottenuto le matrici compattate $U$ e $V^T$, eseguo il prodotto scalare tra la riga dell'utente in $U$ e la colonna dell'oggetto in $V^T$ (tenendo conto dei pesi in $\Sigma$) per stimare l'interesse di un certo utente verso un determinato oggetto, così da non dover più cercare i vicini e superare i problemi di **sparsità** e **scalabilità**.
Qui però si crea un altro problema: a fronte del vantaggio di non avere più caselle vuote, si perde il **significato diretto** dei dati, poiché dai fattori latenti non si legge più direttamente chi ha votato cosa.

Per capire che voto Giulia darebbe a Matrix, ad esempio, bisogna eseguire il prodotto scalare.
Contando che $p(Giulia)=(1.1,2.1,0.3)$ ogni elemento di questo vettore sarà moltiplicato per $q$. Andando ad avere:
![[Pasted image 20261208020651.png]]
$4$ sarà il risultato che si inserirà nella matrice dei film sotto Matrix.
![[Pasted image 20261208020743.png]]

Questa tecnica richiede più tempo all'inizio per fattorizzare alle tabelle ma a lungo termine è migliore rispetto alla soluzione basata sui vicini.
>[!WARNING] Per l'esame
>Non dobbiamo calcolare la fattorizzazione delle matrici, ma calcolare il punteggio della valutazione (*rating*) o altri dati; le tabelle già fattorizzate ci verranno fornite.
## Algoritmi basati sul contenuto (*Content-Based*)
Questi algoritmi, rispetto a quelli collaborativi, tendono a consigliare oggetti in base a quelli già visualizzati o apprezzati dall'utente in passato.
Gli **attributi** degli oggetti e le **preferenze** che ruotano attorno ad essi sono il fulcro di questi algoritmi.
![[Pasted image 20261208022115.png]]
Schematizzando come funziona questo paradigma, abbiamo:
- il profilo dell'utente con le sue preferenze;
- gli oggetti con le rispettive **descrizioni**, ovvero i loro attributi e le loro caratteristiche.
Questi elementi vengono dati in ingresso al sistema di raccomandazione (*Recommender System*), che fornirà poi i suggerimenti.

Ogni utente della piattaforma è indipendente da tutti gli altri.
È un algoritmo che funziona anche su piattaforme con un solo utente, poiché fornisce oggetti simili a quelli già graditi dall'utente stesso. Possiamo quindi dire che ogni utente è totalmente **indipendente** (viene definito un'**entità atomica**) e che ogni oggetto deve essere descritto da caratteristiche (spesso **testuali**).

Si confrontano le caratteristiche descrittive del profilo di un utente, costruito sulla base delle sue preferenze, per abbinarle agli articoli con descrizioni simili.
Per esempio, se un profilo ha attributi legati allo sport, andremo ad associarlo a oggetti che hanno attributi riguardanti lo sport e non la cucina.

Questo algoritmo comporta lo **svantaggio** di mantenere l'utente legato ad articoli della stessa zona di comfort, riproponendo molto spesso contenuti dello stesso tipo.
I **vantaggi** principali rispetto al filtraggio collaborativo sono invece il non avere più:
- l'**avvio a freddo sui nuovi oggetti** (*item cold start*): un nuovo oggetto viene inserito nel catalogo con i suoi attributi, i quali possono essere subito collegati a un utente con preferenze compatibili anche se nessun utente ha ancora votato quell'oggetto;
- la **scarsa trasparenza delle raccomandazioni** (*less transparent recommendations*): le spiegazioni ora sono esplicite e testuali, quindi c'è un motivo ben chiaro per cui viene consigliato quel prodotto;
- l'**impossibilità di sfruttare il contenuto degli oggetti** (*cannot exploit item content*): per natura in questo paradigma esistono gli attributi descrittivi, quindi gli oggetti avranno sempre un contesto informativo.
### Architettura generale di un sistema basato sul contenuto (CBRS)
![[Pasted image 20261208023409.png]]
- **Passaggio 1 – Contenuto dell'oggetto:**
  Partiamo dal prodotto e utilizziamo l'analizzatore del contenuto (*Content Analyzer*), che estrae gli attributi per gli oggetti; tutte queste informazioni vengono salvate, così da ottenere una **rappresentazione dell'oggetto**.
- **Passaggio 2 – Profilazione:**
  Nella profilazione si usano le conoscenze che si hanno sull'utente e le rappresentazioni degli oggetti costruite in precedenza. Il modulo di apprendimento del profilo (*Profile Learner*) mette in relazione queste caratteristiche tra loro creando un **profilo utente**.
- **Passaggio 3 – Filtraggio e feedback dell'utente:**
  Il componente di filtraggio finale (*Filtering Component*) confronta gli oggetti del catalogo con il profilo dell'utente (costruito precedentemente), individuando oggetti simili o con attributi sovrapposti a quelli del profilo per consigliarli all'utente.
### Cos'è il contenuto?
![[Pasted image 20261208024218.png]]
Alla luce dello schema qui presente, si comprende bene che un oggetto può essere descritto sia tramite un **contenuto strutturato** sia tramite uno **non strutturato**.
Il tipo di contenuto è particolarmente importante nella fase 1.
#### Panoramica dei sistemi basati sul contenuto di base
Gli approcci più moderni usano entrambe le tipologie di contenuto combinate insieme.
Generalmente, però, lungo i tre passaggi precedenti, i contenuti vengono elaborati in modo diverso a seconda che abbiano o meno una struttura:
- Nell'**analisi del contenuto** (*Content Analysis*), in caso di contenuto strutturato dobbiamo semplicemente recuperare i dati e salvarli. Se il testo invece non è strutturato, utilizziamo concetti già visti nell'*Information Retrieval*: tutta la pre-elaborazione dei dati (*preprocessing*: rimozione delle *stopword*, tokenizzazione, ecc.) verrà eseguita sul testo per estrapolare i termini chiave (o etichette, *tag*).
- La **profilazione utente**, nel caso strutturato, inserisce le caratteristiche (*feature*) dei prodotti apprezzati dal mio account direttamente all'interno del mio profilo. Nel testo non strutturato, invece, rappresentiamo queste informazioni sotto forma di vettori: se mi piacciono 5 oggetti (ovvero 5 vettori), il mio profilo sarà costruito sulla base dell'algoritmo di Rocchio, cioè tramite il **centroide** di tali vettori.
- Nella **raccomandazione**, nel caso strutturato avviene il calcolo della sovrapposizione (*overlap*) tra gli insiemi di parole chiave (*keyword*), così da stabilire se l'oggetto sia rilevante o meno. In quello non strutturato, invece, dobbiamo usare la **similarità del coseno** per capire quali sono gli oggetti più simili che possono interessare all'utente.
![[Pasted image 20261208025209.png]]
#### Caso strutturato: Similarità di Dice
Partendo dal primo caso visto nella panoramica sopra, ovvero quello con **contenuto strutturato** (non testuale), per misurare la sovrapposizione (*overlap*) tra profilo utente e oggetto si usa la **similarità di Dice**.
Questa si calcola prendendo la cardinalità dell'intersezione tra le *feature* presenti nel profilo e quelle dell'oggetto nel catalogo, moltiplicata per $2$ e divisa per la somma totale delle *feature* dei due insiemi.
Avendo:
- $u$: utente
- $b$: oggetto
- $k_{u}$: insieme delle *feature* dell'utente
- $k_{b}$: insieme delle *feature* dell'oggetto
$$sim(u,b)=\frac{2|k_{u}\cap k_{b}|}{|k_{u}|+|k_{b}|}$$
![[Pasted image 20261208193053.png]]
![[Pasted image 20261208192915.png]]
>[!ERROR] Attenzione: Errata corrige
>Le *feature* del libro *The Night of the Gun* sono $8$ e non $9$, basta contarle.

Guardando lo schema possiamo capire cosa viene raccomandato al primo utente.

Da notare però che con questo approccio tutte le colonne della tabella hanno la stessa importanza; ciò ovviamente non ci permette di dare **pesi diversi** alle categorie.
Un altro problema è legato ai **valori numerici**: il libro raccomandato nell'esempio ha un prezzo totalmente sproporzionato rispetto a quello gradito dall'utente, mentre con qualche *matching* in meno si sarebbe avuto un libro con un prezzo già più simile a quello iniziale.
#### Caso non strutturato: Vector Space Model e centroide
Visti i limiti del caso strutturato sui pesi uguali e sui valori numerici, con questo tipo di approccio ci serve quindi qualcosa di molto più **flessibile**.
La soluzione per rendere questo sistema più flessibile è passare al **contenuto non strutturato** tramite l'aggiunta del **testo**, andando quindi a implementare dei Recommender System *Content-Based* seguendo la struttura del **Vector Space Model**: dato che funziona con l'*Information Retrieval*, funzionerà anche per l'*Information Filtering*.
Usando questa nuova implementazione avremo sempre una matrice, solo che non sarà più *termine-documento* ma **termine-oggetto**.
Ciascun oggetto del catalogo sarà usato come se fosse il testo di un documento.
Possiamo ereditare tutte le definizioni, le tecniche e le specifiche dell'IR anche nell'ambito dei Recommender System *Content-Based*. Al posto delle *query* avremo i **profili** e al posto dei documenti avremo gli **oggetti**.

Sulle righe andranno quindi i generi, i *tag*, gli autori e tutto ciò che può aiutare a descrivere l'oggetto.
Andremo così ad avere una matrice nello spazio vettoriale in cui ogni colonna sarà un **vettore**.
![[Pasted image 20261208194406.png]]
In questo caso *Matrix* sarà: $v_{1}=(1.204,0.903,0,0.125,0)^T$, e così via per ognuno.
Essendo vettori, possiamo porli nello spazio.
![[Pasted image 20261208194534.png]]
Nello spazio, i film simili saranno quindi più vicini tra loro.

In questo scenario il profilo dell'utente viene creato tramite il **centroide**, ovvero il vettore medio che fonde tra di loro i diversi vettori.
Supponiamo di avere un utente che gradisce *Matrix* e *Ritorno al Futuro*: il suo vettore avrà il valore medio tra quei due punti.
![[Pasted image 20261208194736.png]]
Non creo più un insieme di parole chiave (*keyword*), ma creo un vettore che si pone a metà tra tutte le preferenze.

Una volta fatto ciò, bisogna rappresentarlo nello spazio: per farlo usiamo lo stesso ragionamento dell'*Information Retrieval*, ponendo quindi il **profilo utente** come se fosse la *query* e gli **oggetti** come se fossero i documenti; dobbiamo quindi trovare la **similarità** tra essi e ciò che si avvicina di più sarà la **raccomandazione**.
![[Pasted image 20261208195101.png]]
### Approcci alternativi
#### kNN
Un'altra metodologia è il **kNN Content-Based**, dove $k$ è una costante a nostra scelta e *NN* sta per *Nearest Neighbor*. Questa metodologia fa sempre riferimento al **Vector Space Model** e pone nello spazio sia gli oggetti che ho votato sia quelli che non ho votato.
Per valutare gli oggetti che non sono stati votati, si vanno a cercare nello spazio i $k$ oggetti (già votati) più vicini.
Per **vicinanza** non si intende il voto, ma le **caratteristiche testuali**.
Se i $3$ più vicini (ponendo $k=3$) non sono stati graditi, allora anche l'oggetto in esame si presume che non sia gradito, e viceversa.
![[Pasted image 20261208195800.png]]
Gli oggetti sconosciuti nello spazio ereditano l'etichetta delle preferenze che gli stanno attorno.
#### Rocchio
Un altro approccio alternativo è l'**algoritmo di Rocchio**. Questo perché nei metodi visti finora (tranne il *kNN*) non andavamo a dare peso alle cose non piaciute, ma solo a quelle che piacciono, cosa che invece nel *Collaborative Filtering* si faceva. Rocchio quindi ci permette di creare un **centroide** degli oggetti graditi a partire da ciò che piace (come visto prima per il contenuto) e uno per quelli non graditi (come visto nella *Text Categorization*). In questo modo creiamo due vettori diversi e quindi due centroidi, estendendo il *Vector Space Model* classico. Rocchio viene applicato in modo abbastanza simile al precedente *kNN*: gli oggetti ignoti più vicini al centroide delle preferenze positive diventano *like*, mentre quelli più vicini al centroide dei *dislike* vengono posti tra i non piaciuti.
![[Pasted image 20261208200907.png]]
## Recommendation as Text Classification
Dobbiamo classificare un documento in una categoria: quando vogliamo costruire un **classificatore** per la raccomandazione, dobbiamo classificare gli oggetti nelle due classi a noi disponibili, *like* e *dislike*, sulla base delle loro descrizioni.
Partiamo dalla matrice dei nostri documenti (immaginandoli come *item*).
![[Pasted image 20261208203258.png]]
Definiamo il **vocabolario**, le **preferenze** e infine andiamo a introdurre il problema della classificazione, ovvero aggiungiamo la colonna del *training set*. Voglio predire, sulla base delle caratteristiche presenti, se l'utente preferisce o meno l'oggetto 6.
![[Pasted image 20261208203455.png]]
Da qui vediamo che l'utente preferisce gli oggetti 1, 3, 4 e non preferisce il 2 e il 5.

Sto costruendo un **classificatore di testo** per un utente specifico: questo porta a un problema, perché costruire questo classificatore per ogni utente diventa dispendioso, specialmente dovendolo calcolare per ogni preferenza.

Per comprendere cosa va nella *Label6* usiamo la **probabilità bayesiana**. Applico il **teorema di Bayes** per calcolare la probabilità che la *label* sia $1$ oppure $0$ dato il documento.
Spacchetto il documento nelle *feature* che lo rappresentano, andando quindi a calcolare la probabilità che ogni singola *feature* (*recommender*, *intelligent*, *learning*, *school*) sia $1$ o $0$ data la classe.
![[Pasted image 20261208203813.png]]
- Andiamo a vedere quante volte *recommender* è $1$ quando la *label* è $1$ (la *label* $1$ appare 3 volte): ci dà probabilità 3 su 3.
- Stessa cosa per *intelligent*: appare 2 volte su 3.
- *Learning*, seguendo lo stesso passaggio, sarà 1 su 3, ovvero quante volte *learning* è $0$ quando la *label* è $1$.
- Anche *school* nella riga 6 è $0$, quindi vediamo quante volte appare lo $0$ in corrispondenza della *label* $1$: è 2 su 3.

Andando a fare il prodotto delle singole probabilità otteniamo la probabilità associata al valore $1$, che è la **probabilità complessiva**.

Ripetiamo la stessa procedura per la *label* a $0$.
![[Pasted image 20261208204324.png]]
L'**etichetta** sarà $1$ se $A > B$, altrimenti sarà $0$, dove $A$ corrisponde al calcolo per *like* e $B$ a quello per *dislike*.
Come si evince, la probabilità che sia $1$ è maggiore rispetto a quella che sia $0$: allora il nostro classificatore assegnerà $1$ nel punto che stavamo scoprendo.

Alcuni esercizi di *Text Classification*, quindi, potranno essere applicati anche alla *Recommendation*.
### Problemi e cambiamenti
Questi approcci *Content-Based* sono basilari ed è vero che risolvono alcuni problemi del *Collaborative Filtering*, ma hanno anche degli **svantaggi**:
- **Feature Coverage**: trovare del testo è problematico e non è semplice raccogliere il testo disponibile con l'*analyzer*.
- **Sovraspecializzazione (*Overspecialization*)**: i recommender sono *Content-Based* e cadono nel problema di andare a consigliare sempre cose simili e mai nuove.
- **User Cold Start**: come nel *Collaborative Filtering*, anche qui abbiamo problemi nella raccomandazione iniziale; per gli *item* abbiamo visto che non si pone questo problema, ma per quanto riguarda un utente nuovo, alla creazione del suo profilo non ho *feature* che possano farmi capire cosa può interessargli.
- **Scarsa comprensione del testo**: per quanto questi modelli lavorino sul testo, proprio questo è il problema alla loro base, come si comprende dall'esempio sottostante:
  ![[Pasted image 20261208205237.png]]
  Come si evince, molte parole sono trattate con leggerezza: *Python* è sì il linguaggio di programmazione ma anche l'animale, così come *Java*, che può essere anche una marca di caffè.
  Supponiamo che l'utente sia interessato alla programmazione: avrà dei pesi alti nelle parole chiave *code*, *java*, *python*, *programming* e $0$ per il caffè e i rettili.
  
  Eseguendo la **similarità del coseno** avremo un *match* sbagliato, poiché *Python* sarà trattato come semplice stringa e non con un significato alle spalle.
  ![[Pasted image 20261208205739.png]]
#### Soluzione
La soluzione per andare in controtendenza rispetto al problema della comprensione del testo è passare ad approcci più intelligenti, chiamati **Knowledge-Aware**: ci si sposta quindi in un altro paradigma rispetto ai **Content-Based**.
Non ci si basa più sulle *keyword* ma sui **concetti**: ogni parola chiave ha una sua **semantica**, così da non avere casi ambigui come quello precedente. Tuttora questa è la frontiera più moderna su cui sta ancora avanzando la ricerca informatico-tecnologica.
