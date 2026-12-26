Dal punto di vista dei fornitori di servizi (*service provider*), gli obiettivi principali che spingono a implementare un **Recommender System** sono due:
- **Persuasione**
- **Predizione**

La **persuasione** punta a far vendere più prodotti (specialmente quelli legati a un pagamento diretto per il servizio) oppure a incrementare la fidelizzazione dei clienti (*customer retention*), ad esempio spingendo l'utente a sottoscrivere un abbonamento che offre funzionalità migliori rispetto a un servizio già funzionante di base. Questi obiettivi si raggiungono solo se vengono raccomandati oggetti (*item*) realmente significativi per il profilo dell'utente.

La **predizione**, invece, consiste nello studiare le caratteristiche dell'utente per prevederne il comportamento, anche al fine di anticiparne le scelte senza mostrare necessariamente una raccomandazione esplicita. Ciò serve ad esempio ad aumentare la quota di mercato (*share*) di determinati oggetti — come avviene con la spedizione veloce di Amazon Prime per i prodotti la cui domanda è già prevista dal sistema — facendo così crescere l'interesse e l'affezione verso il servizio o l'applicazione, in modo che l'utente sia portato a rinnovare l'abbonamento.

La predizione si articola quindi in tre ambiti operativi:
- **Dimensionamento (*Sizing*):** stabilire quanti articoli tenere in magazzino per soddisfare la domanda prevista.
- **Definizione dei prezzi (*Pricing*):** calibrare prezzi e spazi commerciali in base al pubblico atteso (ad esempio, durante un programma seguito da molte persone, inserire una pubblicità che otterrà sicuramente un elevato *share*).
- **Marketing:** comprendere meglio ciò che l'utente desidera.
## Come misurare un Recommender System
Il successo a livello aziendale di un sistema di raccomandazione si misura in modo:
- **Diretto:** tramite il **tasso di conversione** (*conversion rate*), ovvero quanto si è venduto grazie al sistema di raccomandazione, definito come il rapporto tra il numero di vendite concluse grazie alle raccomandazioni e il numero totale di raccomandazioni mostrate.
- **Indiretto:** tramite il **fattore di incremento** (*lift factor*), osservando l'aumento complessivo delle vendite; se prima si vendeva $x$ e ora si vende $x+k$ (con $k > 0$), allora il *recommender* ha funzionato.

Dal **lato utente**, invece, un sistema di raccomandazione permette di:
- trovare alcuni oggetti (*item*) validi;
- individuare tutti gli oggetti rilevanti consigliabili;
- trovare un pacchetto (*bundle*) o una sequenza ordinata di prodotti;
- comprendere se uno specifico oggetto soddisfi effettivamente il proprio interesse;
- ecc.
## Come funziona un Recommender System
![[Pasted image 20261209164634.png|542]]
Come mostrato nello schema, il sistema riceve in ingresso le **interazioni tra utenti e contenuti** (*signals*), i **dati demografici degli utenti** e i **metadati dei contenuti** per generare le raccomandazioni attraverso diverse famiglie di algoritmi:
![[Pasted image 20261209164744.png]]
Gli algoritmi **non personalizzati** sono basati tipicamente sulla **popolarità**, proponendo quindi a tutti gli utenti gli oggetti più famosi.
Quelli **personalizzati**, invece, li abbiamo già affrontati nella lezione 7 (vedi anche il [[7 - Information Filtering e Recomander System.pdf|PDF della lezione 7]]).
### Lo spazio di progettazione (*Design Space*)
Essendo a tutti gli effetti un prodotto software, un *Recommender System* presenta sia **requisiti funzionali** sia **requisiti non funzionali**:
- I **requisiti funzionali** riguardano gli obiettivi e le finalità che il sistema deve raggiungere.
- I **requisiti non funzionali** riguardano invece aspetti qualitativi e architetturali del sistema, come l'adattabilità, il tempo di risposta, la scalabilità, le prestazioni (*performance*) e la sicurezza.
#### Requisiti non funzionali
- **Adattabilità (*Adaptability*):** è la capacità di reagire tempestivamente ai cambiamenti che riguardano le preferenze degli utenti, la disponibilità degli oggetti (*item*) e i parametri contestuali. Viene misurata in termini di **qualità delle raccomandazioni** per nuovi utenti, oggetti, segnali di interazione e contesti, e dipende dall'efficienza sia della **fase di addestramento** (*training phase*) sia della **fase di raccomandazione online** (*online recommendation phase*). Il sistema deve infatti conoscere l'utente e sapersi adattare alle sue evoluzioni: per questo motivo la **qualità** è un aspetto centrale.
- **Tempo di risposta (*Response Time*):** è fondamentale per non perdere clienti. Al momento della ricerca o dell'apertura della pagina, la risposta deve arrivare entro circa **3 secondi**: diversi studi dimostrano infatti che oltre questa soglia l'utente perde interesse, trasformando un potenziale cliente in un utente insoddisfatto propenso a dare un feedback negativo.
- **Scalabilità (*Scalability*):** come già visto nelle lezioni precedenti, è essenziale per riuscire a sostenere un numero elevato di utenti collegati contemporaneamente, mantenendo il servizio stabile e senza latenze. Può essere misurata come il **numero massimo di raccomandazioni online che il sistema riesce a eseguire al secondo**.

>[!NOTE] Tempo di risposta vs Scalabilità
>Un basso tempo di risposta **non è né necessario né sufficiente** per garantire la scalabilità:
>- Un *Recommender System* con tutta la logica integrata **lato client** (*client-side*) può impiegare $100\text{ ms}$ per fornire raccomandazioni indipendentemente dal numero di utenti (**scalabile**).
>- Un *Recommender System* con tutta la logica **lato server** (*server-side*) potrebbe richiedere appena $10\text{ ms}$ per servire un singolo utente, ma arrivare a impiegare $10\text{ s}$ per raccomandare contenuti a $1000$ utenti contemporaneamente (**non scalabile**).

- **Prestazioni (*Performance*):** a livello infrastrutturale è importante disporre di CPU, memoria e spazio di archiviazione (*storage*) dimensionati in modo ottimale, così da far girare il servizio online in maniera fluida e senza problemi di sistema.
- **Sicurezza e privacy:** la **sicurezza** va gestita in modo molto delicato. Concedere a un *Recommender System* accesso indiscriminato a tutti i comparti e dati aziendali porterebbe ad anomalie, errori operativi e, nei sistemi moderni che si appoggiano a un **LLM**, a un aumento incontrollato del consumo e del costo dei **token**, col rischio di esaurirli e lasciare il servizio bloccato in attesa a livello aziendale. Una solida sicurezza aumenta inoltre la **robustezza agli attacchi** esterni. Sul fronte della **privacy**, solo determinate tipologie di informazioni sull'utente possono essere raccolte e memorizzate, altrimenti si incorre in violazioni normative. Bisogna prestare molta attenzione perché le regole variano da software a software e da paese a paese in base alle leggi sulla privacy: ad esempio, se un utente ritiene che i propri dati siano a rischio, può richiedere (come previsto anche dalla legislazione statunitense, oltre che europea) la comunicazione o la rimozione di tali dati.
#### Dominio
La progettazione di un *Recommender System* varia sensibilmente a seconda del **dominio applicativo**: ad esempio, un sistema di raccomandazione per generi alimentari non dovrebbe continuare a consigliare un prodotto che risulta esaurito.

Un'altra forte dipendenza dal dominio riguarda **il modo in cui gli oggetti vengono generati e cambiano con il passare del tempo**: nel caso delle notizie (*news*), ad esempio, un articolo perde rapidamente attualità col passare del tempo e non ha senso continuare a riproporlo quando è ormai datato.

Anche il **contesto** dipende strettamente dal dominio: per esempio, filtrare o raccomandare un ristorante dipende da molteplici fattori contestuali, come l'orario, la compagnia, il luogo in cui ci troviamo e così via.
### Perché abbiamo bisogno di raccogliere i feedback
La raccolta dei feedback (*rating elicitation*) è fondamentale soprattutto per affrontare il problema dell'**avvio a freddo** (*cold start*), declinandosi secondo due obiettivi principali:
- **Utilità per la community:** si sollecitano valutazioni per gli oggetti che ne possiedono ancora poche (*item cold start*). Raccogliendo questi dati, l'algoritmo impara a individuare correlazioni tra i prodotti (ad esempio comprendendo che a un utente a cui piace $A$ probabilmente piacerà anche $B$), migliorando così il servizio per l'intera piattaforma.
- **Profilazione del nuovo utente:** si sollecitano valutazioni dai nuovi iscritti (*user cold start*) per acquisirne rapidamente le preferenze iniziali. A questo scopo possono essere poste domande su prodotti molto **popolari**, poiché è più probabile che l'utente li abbia già visti o li conosca rispetto ad altri; una volta raccolte queste informazioni, l'algoritmo può eseguire la fase di **raccomandazione** applicando le relative regole (ad esempio: se emerge che a Paolo piacciono i film di fantascienza, *sci-fi*, i suggerimenti si baseranno su quel genere).

A questa ricerca di informazioni e preferenze si possono affiancare due diverse modalità di raccolta:
- **Feedback espliciti:** richieste dirette rivolte all'utente, come il gradimento tramite stelle, le recensioni o i commenti in testo libero (da cui estrarre informazioni testuali per comprendere il giudizio espresso sul prodotto), ecc.
- **Feedback impliciti:** segnali dedotti indirettamente dal comportamento dell'utente, come gli acquisti effettuati.

Si può notare quindi che il processo di raccolta delle preferenze (*elicitation*) dipende sia dagli **obiettivi** (*community* vs *nuovo utente*) sia dalle **strategie** adottate (*feedback espliciti* vs *impliciti*).

Anche la scelta della migliore **scala di valutazione** (*rating scale*) — ad esempio una scala discreta a 5 o a 10 valori, un giudizio testuale oppure una scelta binaria — non è banale: esistono studi specifici per individuare la scala più efficace da adottare sulla singola piattaforma attraverso degli **A/B test**, proponendo a diversi gruppi di utenti, vari modelli di valutazione e osservando come interagiscono con ciascuno di essi.

![[Pasted image 20261209180511.png]]
## Qualità di un Recommender System
La qualità di un sistema di raccomandazione è fondamentale e si articola su quattro livelli:
- **Qualità dei dati (*Data quality*):** bontà e completezza dei metadati degli oggetti e delle informazioni del profilo utente.
- **Qualità degli algoritmi:** corretto funzionamento ed efficacia dei modelli di raccomandazione.
- **Qualità della presentazione:** modo in cui i suggerimenti vengono mostrati e offerti all'interazione con l'utente.
- **Qualità percepita (*Perceived quality*):** valore e soddisfazione effettivamente percepiti dall'utente finale.

I primi due livelli, da soli, non sono però sinonimo di ottimi risultati: la presentazione e l'interazione rappresentano infatti una componente decisiva, che incide per circa il **45%** sul successo complessivo del prodotto. Anche in presenza di un algoritmo molto efficace, se le raccomandazioni vengono presentate male l'utente finirà comunque per abbandonare il sito.
### Indicatori della qualità di un Recommender System
- **Rilevanza (*Relevance*):** indica quanto gli oggetti consigliati piacciano effettivamente all'utente e quanto risultino interessanti rispetto al suo profilo.
- **Copertura (*Coverage*):** misura la porzione del catalogo che il sistema riesce a consigliare. Una copertura del catalogo bassa rappresenta uno svantaggio, perché porta a proporre sempre gli stessi articoli impedendo di valorizzare e vendere il resto dei prodotti disponibili.
- **Diversità (*Diversity*):** misura quanto siano vari tra loro i suggerimenti proposti. È chiaro, ad esempio, che se a un utente piacciono i primi tre capitoli (o volumi) di un libro sarà già interessato ai successivi; consigliare invece oggetti diversi tra loro ma affini a quel genere risulta molto più utile, perché offre una scelta più ampia.
- **Serendipità (*Serendipity*):** la capacità di sorprendere positivamente l'utente, permettendogli di cercare qualcosa e imbattersi in un altro contenuto sconosciuto ma ancora più interessante.
- **Stabilità (*Stability*):** coerenza delle predizioni e dei suggerimenti forniti dal sistema nel tempo.
- ecc.
### Compromessi progettuali (*Design Trade-offs*)
Nella progettazione di un sistema di raccomandazione emerge una tensione fondamentale:
- da un lato, il sistema deve raccogliere informazioni sufficienti per apprendere le preferenze dell'utente e migliorare l'utilità delle raccomandazioni;
- dall'altro, raccogliere informazioni comporta un onere (*burden*) per l'utente e può influire negativamente sulla sua esperienza d'uso (*user experience*).

![[Pasted image 20261209182020.png]]
Occorre quindi trovare un equilibrio (*trade-off*) tra la **qualità delle raccomandazioni** e diversi fattori di costo:
- lo **sforzo richiesto per la raccolta dei feedback** (*elicitation effort*);
- il **costo di arricchimento dei dati** (*cost of data enrichment*);
- la **complessità computazionale** (*computational complexity*);
- ecc.
#### Esempio: lunghezza del profilo vs soddisfazione dell'utente
Questo esperimento mostra concretamente il compromesso tra la **quantità di informazioni richieste all'utente** (*profile length*, ovvero il numero di oggetti da valutare nella fase iniziale di profilazione) e la **soddisfazione percepita**.

![[Pasted image 20261209182105.png|616]]![[Pasted image 20261209182120.png|618]]
Osservando i primi due grafici messi a confronto (ed evidenziati dalle frecce nella seconda immagine), emergono due andamenti opposti al crescere della lunghezza del profilo (*profile length*):
- **Accuratezza (*Accuracy*, grafico a sinistra — freccia verde in salita):** confrontando diversi algoritmi (*PureSVD*, *AsySVD* e *DirectContent*), all'aumentare del numero di valutazioni fornite dall'utente (da $5$ fino a $40$) l'accuratezza delle raccomandazioni **aumenta**, crescendo rapidamente tra $5$ e $15$-$20$ oggetti per poi stabilizzarsi gradualmente (rendimenti decrescenti).
- **Soddisfazione per il processo di raccolta (*Satisfaction of the elicitation process*, grafico a destra — freccia rossa in discesa):** chiedendo all'utente di valutare più oggetti (passando da un profilo di $5$ a uno di $10$ elementi), la soddisfazione verso la fase di inserimento dei feedback **cala sensibilmente** (la mediana su scala $1$-$5$ scende da $3$ a $2$), poiché aumenta la fatica e il fastidio percepito dall'utente (*burden*).

![[Pasted image 20261209182142.png|599]]![[Pasted image 20261209182158.png|571]]
Valutando infine la **soddisfazione globale** (*Global satisfaction*) dell'utente con l'algoritmo *PureSVD* al variare della lunghezza del profilo ($5$, $10$ e $20$ valutazioni), si ottiene un caratteristico **andamento a campana** (evidenziato dalla curva arancione):
- **Profilo corto ($5$ oggetti):** lo sforzo richiesto all'utente è minimo, ma le informazioni raccolte sono ancora poche e le raccomandazioni risultano meno accurate, portando a una soddisfazione complessiva moderata (mediana intorno a $3.6$).
- **Lunghezza ottimale ($10$ oggetti):** si raggiunge il **picco di soddisfazione globale** (mediana pari a $4$), poiché l'accuratezza cresce in modo netto senza ancora affaticare eccessivamente l'utente.
- **Profilo lungo ($20$ oggetti):** nonostante l'accuratezza algoritmica sia leggermente più alta rispetto al caso con $10$ oggetti, lo sforzo eccessivo richiesto nella fase di profilazione penalizza l'esperienza d'uso e fa **scendere nuovamente la soddisfazione globale** (mediana di nuovo intorno a $3.6$).

>[!NOTE] Conclusione
>Massimizzare la sola **accuratezza algoritmica** non equivale a massimizzare la **soddisfazione complessiva dell'utente**: oltre una certa soglia (nell'esempio $10$ valutazioni), il peso imposto all'utente per raccogliere nuovi feedback supera il piccolo guadagno marginale nella qualità delle predizioni.
## Valutazione di un Recommender System
Una volta definiti lo spazio di progettazione, gli indicatori di qualità e i relativi compromessi (*trade-off*), occorre stabilire come **valutare concretamente** un **Recommender System**. La valutazione può avvenire secondo due approcci principali:
- **Valutazione offline:** è centrata sul sistema (*system-centric*) e si basa su un dataset storico, senza il coinvolgimento attivo degli utenti in tempo reale, sfruttando preferenze raccolte in precedenza da utenti reali (seppur resi anonimi).
- **Valutazione online:** viene effettuata tramite l'interazione diretta degli utenti mentre il servizio è attivo e funzionante (un esempio sono le playlist personalizzate di Spotify che, a seconda che vengano ascoltate o meno dall'utente per cui sono state generate, permettono di raccogliere segnali sull'efficacia dei suggerimenti). Questo approccio è ovviamente più complesso e oneroso, poiché richiede un sistema già operativo in produzione e un numero elevato di utenti attivi.
### Valutazione online
Interagendo con un sistema in produzione, l'utente genera informazioni utili alla valutazione secondo le due modalità già viste per l'*elicitation* (il metodo di raccolta dei giudizi di rilevanza):
- **Feedback espliciti:** raccolti tramite sondaggi e interviste rivolti agli utenti.
- **Feedback impliciti:** ricavati indirettamente tramite l'analisi dei log di interazione.

Un'altra metodologia fondamentale di sperimentazione online è rappresentata dagli **A/B test** (già citati per la scelta della scala di valutazione), in cui tramite sondaggi, interviste o metriche oggettive di utilizzo, si confrontano due varianti del sistema sottoponendo a gruppi distinti di utenti le raccomandazioni generate dall'una o dall'altra.
### Valutazione offline
La valutazione offline è detta *system-centric* poiché il sistema viene testato a partire da un dataset statico di preferenze espresse in passato, confrontando le stime prodotte dall'algoritmo con i giudizi reali presenti nei dati.

>[!NOTE] Assenza di interazione diretta
>Nella valutazione offline **l'utente non interagisce con il sistema** durante la fase di test.

Il processo parte da una **ground truth**, ovvero un insieme di preferenze reali raccolte dagli utenti, che viene impiegato in parte per addestrare il modello e per la parte restante come riferimento durante i test.
![[lez8_image 3.png]]
Come evidenziato nello schema, all'interno del dataset complessivo sono noti solo un sottoinsieme di oggetti **rilevanti** (*Relevant*) e uno di oggetti **irrilevanti** (*Irrelevant*), mentre per una vasta porzione del catalogo (indicata con `?`) la preferenza dell'utente non è nota; l'insieme degli oggetti **raccomandati** dal sistema (*Recommended*, riquadro giallo) può quindi intersecare tutte e tre queste regioni.

Esattamente come visto nei sistemi di *Information Retrieval* (vedi la lezione 3 su [[3 - System oriented evaluation|System-oriented evaluation]]) e di *Text Categorization*, il dataset viene partizionato in un **Training set** ($Tr$) e in un **Test set** ($Te$), con la differenza che i dati non esprimono più la rilevanza rispetto a una *query*, bensì le preferenze degli utenti sugli oggetti (*item*). In generale il dataset viene suddiviso in tre sottoinsiemi:
- **Training set ($Tr$):** utilizzato per addestrare il modello di raccomandazione.
- **Test set ($Te$):** utilizzato per valutare la bontà delle predizioni e delle raccomandazioni confrontandole con la *ground truth*.
- **Tuning set (o *Validation set*):** nel caso di algoritmi dotati di **iperparametri**, si utilizza una partizione distinta sia da $Tr$ sia da $Te$ per individuare la configurazione ottimale dei parametri. Si pensi ad esempio al *Collaborative Filtering*: variare il numero $k$ di vicini (*neighbors*) modifica sensibilmente sia la complessità computazionale sia la qualità dei risultati; analogamente, anche la scelta della **funzione di similarità** (es. Pearson o coseno) rappresenta un parametro variabile da calibrare sui dati di *tuning*.

>[!WARNING] Disgiunzione tra Training e Test
>**Training set** e **Test set** devono essere rigorosamente **disgiunti** ($Tr \cap Te = \emptyset$), altrimenti la valutazione risulterebbe falsata.

Per partizionare la matrice utenti-oggetti (*URM*, *User-Rating Matrix*) è possibile adottare tre tecniche principali:
- **Hold-out**;
- **K-Fold**;
- **Leave-one-out**.
#### Hold-out
![[lez8_image 4.png]]
Si sceglie arbitrariamente una percentuale $x\%$ delle valutazioni disponibili da destinare al *Training set*, riservando il restante $(100 - x)\%$ al *Test set*.
Se applicata campionando casualmente sull'intera matrice *URM*, questa strategia risulta però poco equa: per alcuni utenti potrebbero infatti finire nel *Training set* molte meno valutazioni rispetto ad altri, causando prestazioni peggiori per tali profili in fase di test.
#### K-Fold
![[lez8_image 5.png]]
Riferendosi alla matrice *URM*, si potrebbe pensare di suddividere il dataset in $K$ partizioni tagliando lungo le righe orizzontali: $K - 1$ partizioni vengono impiegate per il *training* e la partizione rimanente ($1$ parte) per il *test*, ripetendo l'esperimento a rotazione. Poiché però nella *URM* le righe corrispondono agli utenti, questa suddivisione comporta che per gli utenti inclusi nella partizione di test non siano affatto presenti informazioni nel *Training set* (o comunque ce ne siano troppo poche per profilarli).
#### Leave-one-out
Durante la fase di test, per ciascun utente si estrae e si testa **un singolo oggetto (*item*) alla volta**, di cui è nota la valutazione reale, inserendolo nel *Test set* e mantenendo tutte le restanti valutazioni dell'utente nel *Training set*.

>[!NOTE] Riproducibilità dei risultati e uso delle librerie
>Quando si implementano operazioni di partizionamento e valutazione offline, è fondamentale affidarsi a **librerie consolidate** che le abbiano già implementate correttamente, così da garantire la **riproducibilità** sperimentale.
### Metriche di valutazione offline
Riprendendo gli indicatori concettuali di qualità introdotti nella prima parte della lezione, in un'analisi offline è possibile tradurli nei seguenti **indicatori quantitativi misurabili**:
- **Accuratezza (*Accuracy*):** quantifica quanto le stime del sistema si avvicinino alle preferenze reali (ovvero quanto poco il sistema sbagli), confrontando l'output dell'algoritmo con le valutazioni note ma nascoste nel *Test set*. A seconda dello specifico *task* del *Recommender System*, viene declinata in metriche di:
  - **errore** (scostamento numerico tra il voto reale dell'utente e quello predetto);
  - **classificazione** (capacità di distinguere se un *item* è di interesse o meno);
  - **ordinamento (*ranking*)** (capacità di posizionare in alto gli *item* migliori);
- **Confidenza (*Confidence*)**;
- **Copertura (*Coverage*)**;
- **Diversità (*Diversity*)**;
- **Novità (*Novelty*)**;
- **Serendipità (*Serendipity*)**;
- **Stabilità e consistenza (*Stability & Consistency*)**.

>[!NOTE] I due task principali della raccomandazione
>Nella valutazione dei *Recommender System* si distinguono due compiti (*task*) fondamentali:
>- **Predizione del voto (*Rating prediction*):** stimare un valore numerico puntuale $\hat{r}_{ui}$ che rappresenta il gradimento dell'utente $u$ per l'oggetto $i$.
>- **Raccomandazione Top-$k$ (*Top-$k$ recommendation*):** generare una lista ordinata dei $k$ oggetti più adatti al profilo dell'utente.
#### Accuratezza (*Accuracy*): errore, classificazione e ordinamento
Per il task di *rating prediction*, l'**errore di predizione** viene misurato tramite **MAE** (*Mean Absolute Error*) e **RMSE** (*Root Mean Square Error*):
$$\text{MAE} = \frac{\sum_{(u,i) \in T} \vert{}r_{ui} - \hat{r}_{ui}\vert{}}{\vert{}T\vert{}} \qquad \qquad \text{RMSE} = \sqrt{\frac{\sum_{(u,i) \in T} (r_{ui} - \hat{r}_{ui})^2}{\vert{}T\vert{}}}$$
![[lez8_image 6.png]]
dove:
- $T$: insieme delle coppie utente-oggetto presenti nel *Test set* (con cardinalità $\vert{}T\vert{}$);
- $r_{ui}$: valutazione reale espressa dall'utente $u$ per l'oggetto $i$;
- $\hat{r}_{ui}$: valutazione stimata dal sistema per la coppia $(u, i)$.

Il **MAE** misura lo scostamento medio assoluto tra voti stimati e reali, mentre l'**RMSE**, elevando gli scarti al quadrato prima della media, penalizza ed evidenzia maggiormente gli **errori più grossolani**. Nella pratica moderna queste metriche sono meno utilizzate rispetto a quelle di *ranking*, poiché per l'utente finale conta soprattutto ricevere una buona lista di suggerimenti (*top-$k$*) più che la stima esatta del singolo valore numerico.

Per valutare la raccomandazione come problema di **classificazione** (rilevante vs irrilevante), si utilizzano invece **Precision**, **Recall** e **Fallout**:
$$\text{Precision} = \frac{\#\,\text{item rilevanti raccomandati}}{\#\,\text{item raccomandati}}$$
$$\text{Recall} = \frac{\#\,\text{item rilevanti raccomandati}}{\#\,\text{item rilevanti nel test}}$$
$$\text{Fallout} = \frac{\#\,\text{item irrilevanti raccomandati}}{\#\,\text{item irrilevanti nel test}}$$
![[lez8_image 7.png|596]]
Oltre a *Precision* e *Recall* (già studiate nell'*Information Retrieval*), il **Fallout** misura la frazione di oggetti irrilevanti che vengono erroneamente raccomandati rispetto al totale degli oggetti irrilevanti presenti nel test (è una metrica poco usata).

Considerando la *Precision* e prendendo come riferimento un servizio come Netflix, sorge però un problema pratico cruciale: è possibile che un utente abbia valutato l'intero catalogo? Ovviamente no, e ciò vale per qualunque piattaforma reale con un catalogo ampio (la regione `?` vista nello schema del dataset della foto precedente). La gestione dei **dati mancanti** (valutazioni non osservate) e la **trasparenza** sulle scelte sperimentali adottate (come la strategia per i voti mancanti, la soglia per definire un *item* rilevante e le metriche scelte) sono quindi determinanti, poiché cambiano radicalmente le prestazioni misurate.

Una strategia diffusa per trattare le valutazioni mancanti è l'ipotesi **AMAN (*All-Missing-As-Negative*)**, che considera tutti gli oggetti privi di valutazione nota come **irrilevanti** per l'utente: si tratta evidentemente di una **stima pessimistica** della precisione (poiché tra gli oggetti non ancora visti potrebbero essercene molti graditi all'utente).

Per sintetizzare *Precision* e *Recall* in un unico indice, esattamente come in IR, si impiega la misura **$F_1$** (*F-measure*), definita come la loro media armonica:
$$F_1 = \frac{2 \times \text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$$
![[lez8_image 8.png]]
La valutazione dell'**ordinamento (*ranking*)**, infine, verifica che il sistema posizioni gli *item* più rilevanti nelle prime posizioni della lista proposta all'utente. A questo scopo si confronta la lista generata con un ordinamento di riferimento tramite tre metriche principali:
- **NDCG (*Normalized Discounted Cumulative Gain*):** già analizzata nella lezione 3, rapporta il guadagno cumulato scontato ottenuto dal sistema ($\text{DCG}$) a quello dell'ordinamento ideale ($\text{DCG}_{\text{IDEAL}}$), pesando maggiormente le prime posizioni:
  $$\text{NDCG} = \frac{\text{DCG}}{\text{DCG}_{\text{IDEAL}}}$$
  ![[lez8_image 9.png]]
- **Coefficiente $\rho$ di Spearman (*Spearman's Rho*):** misura la correlazione lineare tra i ranghi reali e quelli stimati mediando sugli utenti:
  $$\rho = \frac{1}{\#\,\text{users}} \frac{\sum_{i} (r_{ui} - \bar{r})(r'_{ui} - \bar{r}')}{\text{std}(r_{ui})\,\text{std}(r'_{ui})}$$
  ![[lez8_image 10.png]]
  dove $r_{ui}$ è la posizione (*rank*) reale dell'oggetto $i$ per l'utente $u$; $r'_{ui}$ è la posizione stimata dal sistema, mentre $\bar{r}, \bar{r}'$ e $\text{std}(\cdot)$ indicano rispettivamente medie e deviazioni standard dei ranghi. Il suo limite principale è che **non gestisce bene gli ordinamenti parziali o deboli** (*weak orderings*, presenza di pari merito).
- **Coefficiente $\tau$ di Kendall (*Kendall's Tau*):** valuta la concordanza relativa tra tutte le coppie di oggetti nell'ordinamento:
  $$\tau = \frac{C - D}{\sqrt{(C + D + I)(C + D + I')}}$$
  ![[lez8_image 11.png]]
  dove $C$ è il numero di coppie concordanti, $D$ il numero di coppie discordanti, $I$ il numero di coppie con lo stesso rango nell'ordinamento reale e $I'$ il numero di coppie stimate con lo stesso rango. Il suo difetto nei problemi di raccomandazione è che **non distingue la posizione in classifica**: uno scambio tra la posizione $1$ e la $2$ viene penalizzato esattamente quanto uno scambio in fondo alla lista tra la posizione $1000$ e la $1001$.
#### Copertura (*Coverage*)
Come anticipato tra gli indicatori di qualità, la **copertura** (*coverage*, denominata in letteratura anche *aggregate diversity*) misura la frazione di *item* su cui il sistema riesce a operare, con l'obiettivo di valorizzare la porzione più ampia possibile del catalogo. In fase di valutazione si distinguono due metriche:
- **Copertura di predizione (*Prediction coverage*):** percentuale di contenuti per i quali il sistema è potenzialmente in grado di generare una predizione o raccomandazione. Dipende direttamente dal modello adottato: ad esempio, il *Collaborative Filtering* puro non può raccomandare oggetti privi di valutazioni (*item cold start*), così come un algoritmo *Content-Based* non può raccomandare oggetti privi di metadati descrittivi.
- **Copertura del catalogo (*Catalogue coverage*):** percentuale di *item* del catalogo che vengono **effettivamente raccomandati** almeno una volta; si calcola considerando l'unione delle liste di raccomandazione generate per tutti gli utenti del test.

Forzare il sistema ad avere una *coverage* molto elevata tende inevitabilmente a ridurne l'accuratezza media.
#### Diversità (*Diversity*)
Per quantificare la **diversità** dei suggerimenti (evitando liste composte da oggetti quasi identici e proponendo invece alternative variegate, come affiancare *Harry Potter* e *Il Signore degli Anelli*), una prima metrica calcola la **distanza media a coppie** (*intra-list diversity*) tra gli $N$ oggetti della lista raccomandata:
$$\text{diversity} = \frac{\sum_{i, j} \text{distance}(i, j)}{N(N - 1)}$$
![[lez8_image 12.png]]
La funzione $\text{distance}(i, j)$ misura la dissimilarità tra gli oggetti $i$ e $j$ (e non coincide necessariamente con la misura di similarità interna usata dall'algoritmo di raccomandazione). Anche per questo indicatore vale un compromesso progettuale: spingere troppo sulla diversità può **penalizzare l'accuratezza**.

Una seconda formulazione valuta invece la **diversità temporale tra liste**, confrontando la nuova lista di $N$ raccomandazioni ($L_{\text{NOW}}$) con quella mostrata in precedenza all'utente ($L_{\text{PREVIOUS}}$):
$$\text{diversity} = \frac{\vert{}L_{\text{NOW}} \setminus L_{\text{PREVIOUS}}\vert{}}{N}$$
![[lez8_image 13.png]]
Questa metrica permette di verificare quanto i suggerimenti si rinnovino da una sessione all'altra (si pensi alle schermate di Netflix, le cui liste proposte non cambiano mai del tutto a ogni accesso).
#### Novità (*Novelty*), Serendipità (*Serendipity*) e *Popularity Bias*
La **novità (*novelty*)** misura la capacità del sistema di proporre contenuti che l'utente percepisce come nuovi, ossia oggetti **rilevanti ma precedentemente sconosciuti**. Essendo difficile verificare offline cosa l'utente conosca già al di fuori della piattaforma, viene tipicamente stimata a partire dall'**inverso della popolarità** degli oggetti raccomandati con successo (*hits*):
$$\text{novelty} = \frac{\sum_{i \in \text{hits}} \log_2\left(\frac{1}{\text{popularity}(i)}\right)}{\#\,\text{hits}}$$
![[lez8_image 14.png]]
La formulazione logaritmica pesa la novità tramite la quantità di informazione associata alla rarità dell'oggetto, ma a livello concettuale è sufficiente ricordare la **relazione inversamente proporzionale**:
$$\text{novelty} = \frac{1}{\text{Popularity}}$$
Strettamente collegata alla novità è la **serendipità (*serendipity*)**, ovvero la capacità di proporre raccomandazioni **inaspettate e sorprendenti** che siano al tempo stesso pertinenti, ma che difficilmente l'utente avrebbe scoperto autonomamente.
![[lez8_image 15.png]]
Come mostra il diagramma insiemistico ($\text{Serendipity} \rightarrow \text{Novelty} \rightarrow \text{Relevance}$), vale una precisa relazione di inclusione: ogni raccomandazione dotata di *serendipity* è necessariamente anche *nuova* (*novel*), e ogni raccomandazione *nuova* (in senso utile) rientra nell'insieme degli oggetti *rilevanti* (*relevant*).

>[!NOTE] Difficoltà di misurazione della serendipità
>A lezione non è stata definita una formula analitica standard per calcolare la *serendipity* offline, poiché la componente di sorpresa soggettiva è complessa da catturare nei soli dataset storici. A titolo di esempio, nel 2004 il prof. Lops ha condotto uno studio sperimentale in cui la *serendipity* veniva stimata rilevando tramite un sensore le **microespressioni facciali** dell'utente di fronte ai suggerimenti.

Un fattore che penalizza fortemente sia la *novelty* sia la *serendipity* è il **Popularity Bias** (*distorsione da popolarità*). Ancora oggi, anche gli algoritmi più sofisticati tendono ad apprendere prevalentemente dagli *item* più votati e popolari, finendo per raccomandarli con frequenza ancora maggiore. Questo fenomeno è dannoso sotto ogni punto di vista: oltre ad abbattere novità e serendipità, risulta inutile sia per gli **utenti** (che ricevono suggerimenti su prodotti già noti) sia per i **fornitori del servizio** (*service provider*), che non riescono a valorizzare la coda lunga del catalogo né ad ampliare la varietà dei prodotti fruiti.
#### Stabilità (*Stability*) e Consistenza (*Consistency*)
Gli ultimi due indicatori valutano la coerenza temporale del comportamento del sistema:
- **Stabilità (*Stability*):** misura il grado di variazione delle valutazioni predette dal sistema per gli oggetti non ancora visti quando l'utente estende il proprio profilo aggiungendo nuove valutazioni.
- **Consistenza (*Consistency*):** misura il grado di coerenza (o variazione) delle raccomandazioni fornite quando vengono introdotti o proposti nuovi contenuti all'utente.

![[lez8_image 16.png]]
Lo schema illustra il meccanismo di valutazione della **stabilità** in due fasi:
- **Phase 1:** a partire dall'insieme iniziale dei voti noti $D$ (*Known Ratings*), il sistema calcola le predizioni sull'insieme degli oggetti non valutati $P_1$ (*Predicted Ratings*).
- **Phase 2:** l'utente esprime nuove valutazioni su un sottoinsieme di oggetti $P \subset P_1$ (*New Ratings*), ampliando il profilo noto a $D' = D \cup P$, e il sistema ricalcola le predizioni sui restanti oggetti $P_2 = P_1 \setminus P$, permettendo così di misurare quanto le stime su $P_2$ siano rimaste stabili rispetto alla prima fase.

Alla fine di tutto, tutte queste informazioni sono in fase di ricerca poiché molto nuove, quindi nessun metodo sarà migliore dell'altro