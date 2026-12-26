# Parte 1 - Language model LLM

## Cos'è un Language Model e previsione probabilistica

>[!NOTE] Definizione di Language Model
>Un **Language Model** è un modello statistico o neurale progettato per prevedere le parole in arrivo: dato l'inizio di una frase, assegna una **probabilità** a ogni possibile parola successiva appartenente al proprio vocabolario.

Il compito fondamentale di un *language model* consiste dunque nella previsione dell'elemento successivo a partire da un contesto dato. Per cogliere intuitivamente questo meccanismo, si possono confrontare due frasi incomplete:
- Di fronte a *"La capitale della Francia è ..."*, quasi chiunque completerebbe la frase con la stessa parola (*"Parigi"*), poiché il contesto vincola fortemente la prosecuzione.
- Al contrario, di fronte a *"Stamattina a colazione ho preso ..."*, le continuazioni plausibili variano sensibilmente da persona a persona (*"un caffè"*, *"un cornetto"*, *"il latte"* e così via).

Un *language model* formalizza esattamente questa intuizione in termini numerici, stimando una **distribuzione di probabilità condizionata** sull'intero vocabolario $V$:

$$P(w_t \mid w_1, w_2, \dots, w_{t-1})$$

Ogni elemento conosciuto dal modello riceve quindi un valore di probabilità — inclusi quelli estremamente improbabili — con il vincolo di normalizzazione che la somma su tutto il vocabolario sia sempre unitaria:

$$\sum_{w \in V} P(w \mid w_1, \dots, w_{t-1}) = 1$$

Ad esempio (ragionando per ora in termini di parole intere, prima di introdurre i *token* nella Parte 3), per la frase *"La capitale della Francia è ..."* il modello potrebbe assegnare:
- una probabilità elevata a *"Parigi"* (ad esempio $0{,}82$);
- probabilità minori a continuazioni comunque sintatticamente possibili come *"una"* ($0{,}05$), *"la"* ($0{,}04$) o *"Lione"* ($0{,}02$);
- il restante $0{,}07$ distribuito su tutte le altre voci del vocabolario.

Estendendo questo principio passo dopo passo mediante la regola della catena (*chain rule*), un *language model* è in grado di attribuire una probabilità anche a un'intera sequenza di $n$ parole:

$$P(w_1, w_2, \dots, w_n) = \prod_{t=1}^{n} P(w_t \mid w_1, \dots, w_{t-1})$$

## Dai Language Model statistici ai Large Language Models (LLM)

Storicamente, i primi *language model* operavano su base puramente **statistica**, contando nei testi quante volte una parola seguiva una determinata sequenza precedente. I moderni **Large Language Models (LLM)** svolgono esattamente lo stesso compito di stima probabilistica, ma lo realizzano mediante una **rete neurale profonda** di grandissime dimensioni.

Il nome stesso descrive i tre aspetti costitutivi di questi sistemi:
- **Language**: indica che il modello opera sul testo in linguaggio naturale, opportunamente suddiviso in unità elementari chiamate **token**.
- **Model**: fa riferimento alla sua architettura matematica interna, ovvero una rete neurale di tipo **Transformer** che calcola le probabilità.
- **Large**: sottolinea l'enorme scala del sistema, dotato di **miliardi di parametri** e addestrato su **migliaia di miliardi di token**.

Nonostante la complessità architetturale e le dimensioni raggiunte, l'obiettivo di base di un LLM rimane invariato rispetto a quello di un classico *language model*: **prevedere il token successivo**. Resta però aperta la questione centrale di come vengano determinate le regole per calcolare tali probabilità.
# Parte 2 - Machine learning e reti neurali

## Regole scritte a mano vs Machine Learning

Per comprendere come un sistema informatico possa apprendere le regolarità del linguaggio, conviene confrontare l'approccio tradizionale basato su **regole scritte a mano** con il paradigma del **Machine Learning**, utilizzando l'esempio classico di un filtro anti-spam per la posta elettronica (già incontrato nell'ambito della *Text Categorization*).

1. **Approccio a regole manuali**: un essere umano analizza il problema e codifica esplicitamente ogni regola decisionale all'interno del programma (ad esempio stabilendo: `SE contiene "viagra" ALLORA spam`).

![[Pasted image 20261210171001.png]]

2. **Paradigma del Machine Learning**: il programmatore non scrive le regole decisionali, ma fornisce alla macchina una grande quantità di esempi già classificati (email etichettate come *spam* o *non spam*). Il processo si divide in due momenti:
   - **Addestramento**: l'algoritmo analizza le email etichettate e ricava automaticamente un **modello**.
   - **Uso**: il modello appreso viene impiegato per valutare e classificare email nuove mai viste in precedenza.

![[Pasted image 20261210171049.png]]
### Limiti delle regole scritte a mano
La debolezza dell'approccio basato su regole manuali emerge non appena l'ambiente cambia: se uno spammer modifica leggermente la grafia scrivendo *"V!agra"* al posto di *"Viagra"*, la regola fissa smette di attivarsi e il filtro fallisce, costringendo un operatore umano a scrivere una nuova regola in una rincorsa senza fine.

Anche un filtro basato su Machine Learning può commettere errori su email nuove, ma un modello ben addestrato riesce spesso a **generalizzare** meglio e a riconoscere varianti simili; soprattutto, per aggiornarlo non occorre riscrivere regole a mano, poiché è sufficiente integrare le nuove email negli esempi e riaddestrare il modello.

Trasportando questo ragionamento al linguaggio naturale, appare evidente perché i *language model* non possano essere programmati manualmente: le regole di una lingua sono troppo numerose, sfumate e ricche di eccezioni per essere formalizzate a mano, e devono pertanto essere **apprese direttamente dai testi**.
## Apprendimento supervisionato
Il filtro anti-spam che apprende da email etichettate è un caso canonico di **apprendimento supervisionato** (*supervised learning*), così chiamato perché per ogni esempio di addestramento la risposta corretta è già nota:
- **Training set**: è l'insieme degli esempi etichettati forniti per l'apprendimento (ciascuna email accompagnata dalla propria classe corretta). Come visto nella *Text Categorization*, la reale capacità di generalizzazione del modello andrà poi verificata su esempi nuovi non presenti nel *training set* (evitando la semplice memorizzazione, o *overfitting*).
- **Feature**: per poter essere elaborata matematicamente, ogni email viene descritta tramite un vettore di numeri detti *feature* (ad esempio il conteggio delle occorrenze di determinate parole).
- **Modello e pesi**: il modello è una funzione matematica che, a partire dalle *feature*, calcola la probabilità che l'email appartenga alla classe *spam*. Nel caso più semplice, quello della **regressione logistica**, la funzione associa un singolo **peso** numerico $w_i$ a ciascuna *feature* $x_i$.
- **Addestramento e classificazione**: durante l'addestramento, l'algoritmo regola iterativamente i valori dei pesi con l'obiettivo di ridurre l'errore commesso sugli esempi del *training set*. Quando il modello riceve un'email nuova, ne calcola la probabilità $P(\text{spam} \mid x)$ e, se questa supera una soglia prefissata (tipicamente $0{,}5$), la classifica come *spam*.

>[!IMPORTANT] Principio chiave dei modelli parametrici
>Il principio fondamentale che accomuna i modelli lineari più semplici alle reti neurali più complesse è che **tutto ciò che il modello ha imparato è racchiuso esclusivamente nei valori numerici dei suoi pesi**.
## Rete neurale: unità, pesi e strati
Una **rete neurale** è una struttura matematica che riceve numeri in ingresso e restituisce numeri in uscita, conservando nei propri pesi tutta la conoscenza appresa.

![[Pasted image 20261210171802.png]]

Dal punto di vista architetturale, la rete è organizzata in uno **strato di ingresso**, uno o più **strati nascosti** (*hidden layers*) e uno **strato di uscita**, ed è costituita da tre elementi fondamentali:
- **Unità (o neuroni artificiali)**: ogni cerchio dello schema rappresenta un'unità, la quale riceve i valori numerici $x_1, \dots, x_m$ dallo strato precedente, ne calcola una somma pesata, aggiunge un termine costante $b$ (detto *bias*) e applica al risultato una funzione non lineare $\sigma$ (detta *funzione di attivazione*, indispensabile per permettere alla rete di apprendere relazioni complesse e non ridursi a un'unica trasformazione lineare):
  $$y = \sigma\left(\sum_{i=1}^{m} w_i x_i + b\right)$$
- **Collegamenti e pesi (parametri)**: ogni connessione tra due unità possiede un proprio **peso** numerico regolabile. L'insieme dei pesi (e dei *bias*) costituisce i **parametri** del modello: affermare che un LLM possiede miliardi di parametri significa letteralmente che la sua rete neurale contiene miliardi di pesi numerici.
- **Strati e Deep Learning**: quando una rete impila numerosi strati nascosti in sequenza, creando una catena in cui ogni strato elabora le rappresentazioni prodotte dallo strato precedente, si parla di **Deep Learning** (*apprendimento profondo*). Le reti reali impiegate nei sistemi moderni possiedono ordini di grandezza in più di unità e di strati rispetto agli schemi illustrativi semplificati.
## Addestramento, inferenza e self-supervision
Il ciclo di vita di una rete neurale si articola in due fasi ben distinte: l'**addestramento** (*training*) e l'**uso** (*inferenza*).

### Fase di addestramento e fase di inferenza

![[Pasted image 20261210172112.png]]

- **Addestramento (*Training*)**: la rete viene esposta ripetutamente a moltissimi esempi. Per ciascuno genera una previsione, la confronta con la risposta corretta quantificando l'**errore** commesso (*loss*) e modifica leggermente i propri pesi per ridurre tale errore nei passaggi successivi. Il meccanismo matematico che calcola in che direzione e di quanto aggiornare ciascun peso è la **backpropagation** (*retropropagazione dell'errore*), combinata con l'algoritmo di ottimizzazione della **discesa del gradiente** (*gradient descent*).

![[Pasted image 20261210172402.png]]

- **Uso (*Inferenza*)**: una volta concluso l'addestramento, i **pesi restano completamente fermi e congelati**. La rete si limita a eseguire i calcoli numerici in avanti (*forward pass*) sul nuovo input per restituire una previsione. Questo è esattamente ciò che avviene ogni volta che si interagisce con un chatbot: il modello non modifica i propri pesi né "impara" in modo permanente dalle domande o dalle correzioni dell'utente, poiché la sua conoscenza parametrica è stata fissata al termine dell'addestramento.
### Apprendimento autosupervisionato (*Self-supervision*)
Un aspetto decisivo per la nascita degli LLM riguarda l'origine degli esempi di addestramento. Etichettare manualmente miliardi di frasi sarebbe impossibile; i *language model* sfruttano quindi il paradigma della **self-supervision** (*apprendimento autosupervisionato*), in cui non servono etichette scritte da esseri umani perché **la risposta corretta è già contenuta nel testo stesso**, coincidendo con la parola immediatamente successiva.

Da una singola frase si ricavano automaticamente tanti esempi di addestramento quante sono le parole da prevedere. Ad esempio, dalla frase *"La capitale della Francia è Parigi"* il sistema estrae cinque coppie $(\text{contesto} \to \text{parola attesa})$:
- *"La"* $\to$ **capitale**
- *"La capitale"* $\to$ **della**
- *"La capitale della"* $\to$ **Francia**
- *"La capitale della Francia"* $\to$ **è**
- *"La capitale della Francia è"* $\to$ **Parigi**

![[Pasted image 20261212110812.png]]

È proprio grazie alla *self-supervision* che è stato possibile addestrare gli LLM su migliaia di miliardi di token estratti direttamente dal Web.
## Gerarchia concettuale: AI, Machine Learning, Deep Learning e LLM
I termini Intelligenza Artificiale, Machine Learning, Deep Learning e LLM non sono sinonimi, ma formano una **gerarchia a insiemi concentrici** in cui ciascun livello rappresenta una specializzazione del precedente:

![[Pasted image 20261210172747.png]]

>[!ERROR] Errata corrige: il livello del Representation Learning
>Nello schema grafico semplificato è stato omesso un livello intermedio presente nella tassonomia classica di Goodfellow, Bengio e Courville (*Deep Learning*, 2016): tra il *Machine Learning* e il *Deep Learning* si colloca infatti il **Representation Learning** (*apprendimento automatico delle rappresentazioni*), ossia la famiglia di metodi in cui il modello apprende automaticamente dai dati grezzi anche *come rappresentare* le informazioni (*feature* o *embedding*), anziché dipendere da *feature* progettate manualmente.

Riepilogando dall'insieme più generale al più specifico:
- **Intelligenza Artificiale (AI)**: l'ambito più ampio, che include tutte le macchine capaci di svolgere compiti che richiedono forme di intelligenza, compresi i sistemi simbolici basati esclusivamente su regole scritte a mano.
- **Machine Learning (ML)**: sottoinsieme dell'AI che riguarda i modelli addestrati automaticamente a partire dai dati.
- **Deep Learning (DL)**: sottoinsieme del Machine Learning (e del *Representation Learning*) costituito dalle reti neurali profonde a molti strati.
- **Large Language Models (LLM)**: specifica categoria di reti profonde del Deep Learning progettate e addestrate su larga scala per prevedere il token successivo.

Poiché una rete neurale è in grado di operare esclusivamente su numeri, occorre ora chiarire come il testo in linguaggio naturale venga tradotto in forma numerica in ingresso e riconvertito in testo in uscita.
# Parte 3 - Token, vocabolario ed embedding

## Dal testo ai numeri: panoramica del flusso
Per far elaborare una frase a una rete neurale è necessario risolvere due problemi fondamentali:
1. stabilire in quali frammenti suddividere il testo;
2. determinare quali numeri associare a ciascun frammento (prevedendo anche il percorso inverso in uscita per tornare dai numeri al testo).

Lo schema seguente illustra l'intero flusso di trasformazione **dal basso verso l'alto**:
1. Il **testo** grezzo viene suddiviso in **token**.
2. Ogni token viene associato al proprio identificativo numerico (**ID**), corrispondente alla riga occupata nel **vocabolario** (circa $200.000$ righe).
3. Ciascun ID viene trasformato in un vettore numerico denso (**vettore del token**, o *embedding*), a cui si somma il **vettore della posizione** occupata nella frase.
4. I vettori risultanti attraversano gli $N$ blocchi del **Transformer**, producendo nuovi **vettori in uscita** arricchiti dal contesto.
5. Dal vettore finale dell'ultimo token si calcolano infine le **probabilità del token successivo** (un numero per ogni riga del vocabolario, ad es. `_Par` $0{,}82$, `_una` $0{,}05$, `_la` $0{,}04$, ecc.).

![[Pasted image 20261210173533.png]]

## Tokenizzazione: caratteri, parole o subword
La scelta dell'unità di segmentazione del testo — ovvero la strategia di **tokenizzazione** — ammette tre alternative principali:

- **Per singoli caratteri** (es. *"tokenizzazione"* divisa in $14$ token):
  - *Vantaggio*: vocabolario piccolissimo e chiuso; nessuna parola resta mai fuori dal vocabolario.
  - *Limite*: il singolo carattere trasporta pochissimo significato autonomo e le sequenze diventano eccessivamente lunghe e onerose da elaborare.
- **Per parole intere** (es. *"tokenizzazione"* come $1$ solo token):
  - *Vantaggio*: ogni unità preserva il significato lessicale completo della parola.
  - *Limite*: il lessico di una lingua è un insieme aperto (compaiono continuamente neologismi, nomi propri, parole composte, flessioni ed errori di battitura), per cui il modello incontrerebbe costantemente termini sconosciuti (*out-of-vocabulary*).
- **Per subword / sottoparole** (la scelta adottata dagli LLM):
  - Soluzione intermedia basata su **frammenti di parola**: le parole molto frequenti restano un singolo token intero, mentre quelle rare o mai viste vengono composte combinando frammenti già noti — ricadendo, nel caso peggiore, fino ai singoli caratteri o byte.

Ad esempio, il tokenizer reale di GPT-4o (`o200k_base`) divide *"tokenizzazione"* in due soli token (`token` + `izzazione`). Osservando due frasi complete tokenizzate dallo stesso sistema, si nota come lo spazio che precede una parola venga inglobato all'inizio del token successivo (indicato visivamente col simbolo `_`):
- *"La capitale della Francia è Parigi"* viene scomposta in **$7$ token**: parole molto comuni come `_capitale` o `_Francia` restano intere, mentre `_Parigi` viene divisa in `_Par` + `igi` (per questo nello schema precedente la previsione del primo passo assegna $0{,}82$ al token `_Par`, a cui seguirà `igi`).
- *"Il ritrovamento dell'informazione"* richiede invece **$8$ token** (`Il`, `_rit`, `rov`, `amento`, `_dell`, `'in`, `form`, `azione`).

Sotto ciascun token nello schema è riportato il suo identificativo numerico (**ID**) nel vocabolario:

![[Pasted image 20261210174519.png]]

## Byte Pair Encoding (BPE) e differenze tra lingue

### L'algoritmo Byte Pair Encoding (BPE)
Il metodo più diffuso per costruire automaticamente un vocabolario di *subword* è l'algoritmo **Byte Pair Encoding (BPE)**, che procede iterativamente come segue:
1. **Inizializzazione**: si parte dall'insieme dei singoli caratteri — o, nei tokenizer reali, dai **$256$ byte** possibili, così da garantire che qualunque sequenza di testo o simbolo Unicode possa sempre essere rappresentata senza caratteri sconosciuti.
2. **Conteggio delle coppie**: su un grande corpus di testi si contano tutte le occorrenze delle coppie di simboli adiacenti, senza mai attraversare i confini tra una parola e l'altra.
3. **Fusione (*Merge*)**: la coppia più frequente viene fusa in un nuovo simbolo unico, che viene aggiunto al vocabolario.
4. **Iterazione**: i passi 2 e 3 vengono ripetuti per un numero prefissato di fusioni (tipicamente decine o centinaia di migliaia nei modelli reali). Il vocabolario finale risulta così composto dai simboli di partenza più un nuovo token per ciascuna unione effettuata.

**Esempio svolto su un piccolo corpus**: consideriamo cinque parole con le rispettive frequenze nel corpus: *gatto* ($5$ volte), *matto* ($4$), *fatto* ($4$), *tetto* ($3$) e *gatti* ($2$). Eseguendo $4$ fusioni successive si ottiene:
1. `t + t` $\to$ **`tt`** ($5 + 4 + 4 + 3 + 2 = 18$ occorrenze)
2. `tt + o` $\to$ **`tto`** ($5 + 4 + 4 + 3 = 16$ occorrenze)
3. `a + tto` $\to$ **`atto`** ($5 + 4 + 4 = 13$ occorrenze)
4. `g + atto` $\to$ **`gatto`** ($5$ occorrenze)

![[Pasted image 20261210175816.png]]

Dopo sole quattro fusioni:
- la parola più frequente (*"gatto"*) è diventata un **unico token** (`gatto`);
- la parola meno frequente (*"gatti"*) resta spezzata in quattro pezzi (`g + a + tt + i`);
- il frammento intermedio `atto` risulta riutilizzabile anche per codificare in modo compatto *"matto"* (`m + atto`) e *"fatto"* (`f + atto`).

### Impatto della tokenizzazione sulle diverse lingue
Questo meccanismo basato sulle frequenze statistiche produce conseguenze dirette sul trattamento delle diverse lingue: poiché diventano token interi soltanto i frammenti più frequenti nei testi usati per addestrare il tokenizer, se tale corpus è composto in larga maggioranza da testi in **inglese**, altre lingue come l'**italiano** subiscono una frammentazione molto più marcata.

![[Pasted image 20261210175947.png]]

Confrontando la stessa frase su modelli di generazioni diverse:
- **GPT-2 (Inglese)**: *"The capital of France is Paris"* $\to$ **$6$ token** (ogni parola è un singolo token).
- **GPT-2 (Italiano)**: *"La capitale della Francia è Parigi"* $\to$ **$11$ token** (quasi tutte le parole vengono spezzate, e la lettera accentata *"è"*, codificata su due byte in UTF-8, viene addirittura divisa in due token distinti `[1/2]` e `[2/2]`).
- **GPT-4o (Italiano)**: grazie a un vocabolario molto più ampio e multilingue, la stessa frase italiana scende a **$7$ token** (e `_è` è un singolo token).

Questo aspetto ha un impatto pratico rilevante: a parità di contenuto informativo, una lingua più frammentata genera sequenze di token più lunghe, comportando un **costo computazionale ed economico maggiore** e consumando più rapidamente la finestra di contesto del modello.
## Il vocabolario, i limiti degli ID e i vettori one-hot
Il **vocabolario** $V$ è l'elenco chiuso e ordinato di tutti i token conosciuti dal modello, in cui l'indice di riga corrisponde all'**ID** del token (ad esempio $|V| = 50.257$ in GPT-2, mentre $|V| \approx 200.000$ in GPT-4o). Viene costruito **una sola volta prima dell'addestramento** e rimane fisso per tutta la vita del modello: l'LLM può leggere e generare esclusivamente token appartenenti a questo elenco.

Dal punto di vista architetturale, il modello utilizza il vocabolario **due volte**:
1. **In ingresso**: per convertire ciascun token letto nell'ID della riga corrispondente.
2. **In uscita**: per assegnare un punteggio di probabilità a ciascuna riga del vocabolario come possibile token successivo.

### Perché non usare direttamente gli ID numerici?
Gli ID del vocabolario **non possono** essere passati direttamente come numeri in ingresso alla rete neurale, poiché sono semplici etichette arbitrarie (del tutto analoghe a numeri di matricola). Nel vocabolario di GPT-4o, ad esempio:
- accanto a `_re` ($\text{ID } 322$) compaiono `im` ($321$) e `_v` ($323$);
- `_Roma` ha $\text{ID } 38309$, mentre `_cane` ha $\text{ID } 81619$.

Poiché la rete neurale esegue somme e moltiplicazioni sui valori ricevuti, fornire gli ID grezzi la indurrebbe a trattare `_cane` come una grandezza numerica circa $250$ volte superiore a `_re`, introducendo un ordinamento e rapporti aritmetici privi di qualsiasi senso linguistico.
### I vettori one-hot e i loro limiti
Un primo tentativo per eliminare l'ordinamento fittizio degli ID consiste nell'usare i **vettori one-hot**: vettori di dimensione $|V|$ (lunghi quanto l'intero vocabolario) composti da tutti $0$ tranne un unico $1$ nella posizione corrispondente alla riga del token considerato.

![[Pasted image 20261212110923.png]]

Anche questa rappresentazione presenta però **due gravi limiti strutturali**:
1. **Alta dimensionalità e sparsità**: con $|V| = 200.000$, ogni singolo token richiede un vettore di $200.000$ componenti quasi tutte nulle, rendendo i calcoli estremamente inefficienti.
2. **Assenza di similarità semantica**: geometricamente, due vettori one-hot distinti sono sempre ortogonali tra loro (prodotto scalare e similarità del coseno sempre pari a $0$, distanza euclidea costante pari a $\sqrt{2}$). Tutti i token risultano quindi **equidistanti e ugualmente diversi**: *"gatto"* dista da *"cane"* esattamente quanto dista da *"Francia"*.

Nei modelli reali, il vettore one-hot $\vec{o}_i$ non viene elaborato direttamente dalla rete, ma rappresenta concettualmente l'operazione di selezione di una riga dalla matrice degli embedding ($\vec{o}_i \cdot E$, implementata in pratica come accesso diretto alla riga tramite ID).
## Embedding, spazio semantico e ipotesi distribuzionale

### Rappresentazione tramite Embedding e spazio geometrico
La soluzione adottata dai moderni modelli neurali è l'**embedding**: un **vettore denso e compatto di numeri reali** (positivi e negativi) $\vec{e}_i \in \mathbb{R}^d$ associato a ciascun token. Rispetto ai $200.000$ elementi sparsi di un vettore one-hot, la dimensione $d$ di un embedding è molto più contenuta, variando da $d = 512$ nel Transformer originale del 2017 fino a diverse migliaia negli LLM attuali.

Tutti gli embedding sono organizzati in una **matrice (tabella) degli embedding** $E \in \mathbb{R}^{|V| \times d}$, contenente una riga per ciascun token del vocabolario: l'ID del token indica semplicemente quale riga estrarre. I valori numerici di questa matrice non sono programmati a mano, ma **inizializzati casualmente e appresi dai dati durante l'addestramento** insieme a tutti gli altri pesi della rete, così da assegnare vettori vicini a token usati in modo simile.

Geometricamente, ogni embedding corrisponde a un punto nello spazio $\mathbb{R}^d$. Proiettando idealmente questo spazio in due dimensioni, si osserva che parole dal significato o dall'uso affine tendono a raggrupparsi in regioni vicine:
- le capitali (*Roma*, *Parigi*, *Berlino*) in una zona;
- gli stati (*Italia*, *Francia*, *Germania*) in un'altra;
- i cibi (*pizza*, *pasta*, *pane*) e gli animali (*gatto*, *cane*, *cavallo*) in rispettivi cluster semantici.

Questa proprietà è divenuta celebre nel 2013 con **word2vec**, che mostrò come vettori di poche centinaia di dimensioni appresi su miliardi di parole catturassero efficacemente la struttura semantica del lessico.

![[Pasted image 20261212110947.png]]

### Analogie vettoriali e bias nei dati
In uno spazio di embedding ben addestrato, alcune relazioni semantiche o morfologiche si traducono in **direzioni geometriche regolari** (spostamenti paralleli), permettendo di risolvere **analogie tramite aritmetica vettoriale**. Se il vettore differenza $\vec{v}_{\text{Parigi}} - \vec{v}_{\text{Francia}}$ codifica la relazione *"capitale di"*, sommando lo stesso spostamento al vettore di *Italia* si atterra in prossimità di *Roma*:

$$\vec{v}_{\text{Parigi}} - \vec{v}_{\text{Francia}} + \vec{v}_{\text{Italia}} \approx \vec{v}_{\text{Roma}}$$

Un altro esempio classico della letteratura è:

$$\vec{v}_{\text{re}} - \vec{v}_{\text{uomo}} + \vec{v}_{\text{donna}} \approx \vec{v}_{\text{regina}}$$

![[Pasted image 20261212111015.png]]

Occorre tuttavia non idealizzare eccessivamente questa proprietà:
- le analogie lineari funzionano bene soprattutto per parole frequenti e relazioni molto regolari (capitali, plurali, tempi verbali), ma falliscono su molte altre coppie concettuali più sfumate;
- poiché gli embedding vengono appresi direttamente dai testi prodotti dagli esseri umani, essi **assorbono e riflettono anche gli stereotipi e i bias** presenti nei dati di addestramento (ad esempio associazioni di genere legate alle professioni).

### L'ipotesi distribuzionale
Come riesce il modello a scoprire autonomamente che *"gatto"* e *"cane"* hanno significati affini pur non possedendo alcuna conoscenza del mondo fisico? La spiegazione risiede nell'**ipotesi distribuzionale**, formulata in linguistica negli anni Cinquanta (Harris, Firth):

>[!NOTE] Ipotesi distribuzionale
>*Parole che compaiono in contesti simili tendono ad avere significati simili.*

Considerando contesti frasali come:
- *"Ho dato da mangiare al `[?]`"*
- *"`[?]` dorme sul divano"*
- *"Porto il `[?]` dal veterinario"*

sia *"gatto"* sia *"cane"* risultano continuazioni coerenti e frequenti, mentre una parola come *"tavolo"* non lo è. Poiché la rete neurale viene addestrata a prevedere i token a partire dal contesto riducendo l'errore di previsione, l'ottimizzazione dei pesi porta naturalmente ad assegnare vettori molto vicini a token che ricoprono ruoli intercambiabili negli stessi contesti linguistici.
## Il vettore della posizione e il limite degli embedding statici
Per completare la rappresentazione di ingresso, all'embedding $\vec{e}_i \in \mathbb{R}^d$ di ciascun token viene sommato, componente per componente, un secondo vettore della stessa dimensione chiamato **vettore della posizione** (*positional encoding*) $\vec{p}_i \in \mathbb{R}^d$, che dipende esclusivamente dalla posizione $i$ occupata dal token nella sequenza:

$$\vec{x}_i = \vec{e}_i + \vec{p}_i$$

- Nel Transformer originale del 2017 i vettori posizionali venivano calcolati analiticamente tramite funzioni trigonometriche **seno e coseno** a diverse frequenze.
- In molte architetture successive vengono invece **appresi durante l'addestramento** come normali parametri (o applicati direttamente nel meccanismo di attenzione).

Grazie a questa somma, la stessa parola collocata in due posizioni diverse della frase entra nella rete con due vettori differenti, preservando l'informazione sull'**ordine delle parole**.

![[Pasted image 20261212111039.png]]
### Il limite degli embedding statici: la polisemia
Nonostante la loro espressività, gli embedding estratti dalla tabella di ingresso presentano un limite intrinseco: a ogni token del vocabolario corrisponde un unico vettore **statico** (fisso), identico in qualunque frase esso compaia. Nel linguaggio naturale, però, moltissime parole sono **polisemiche** (come già visto nei limiti del modello *Bag of Words* in *Information Retrieval*).

Si confrontino ad esempio le due frasi:
1. *"La **porta** è nuova"* $\to$ *"porta"* è un sostantivo (indica un oggetto).
2. *"Marco **porta** la pizza"* $\to$ *"porta"* è una voce verbale (indica un'azione).

In entrambi i casi il tokenizer produce esattamente lo stesso token `_porta` ($\text{ID } 38815$) e la tabella restituisce il medesimo embedding iniziale. Per disambiguare il significato e aggiornare dinamicamente il vettore di ciascun token in funzione del contesto circostante, occorre l'architettura del **Transformer**.
# Parte 4 - Il Transformer
Quando un lettore umano interpreta la parola *"porta"* nelle due frasi precedenti, comprende se si tratti di un oggetto o di un'azione prestando istintivamente maggiore attenzione ad alcune specifiche parole del contesto (*"La"* e *"nuova"* nel primo caso; *"Marco"* e *"pizza"* nel secondo). Il **Transformer** formalizza esattamente questo principio attraverso il meccanismo dell'**attention**.
## Dai limiti delle reti ricorrenti (RNN, LSTM) all'elaborazione in parallelo
Prima dell'introduzione del Transformer nel 2017, le architetture predominanti per l'elaborazione di sequenze testuali erano le **reti neurali ricorrenti (RNN)**. Una RNN legge la frase in modo strettamente sequenziale, un token dopo l'altro, aggiornando a ogni passo $t$ uno stato nascosto $\vec{h}_t$ (che funge da memoria interna) calcolato a partire dallo stato precedente $\vec{h}_{t-1}$ e dal token corrente $\vec{x}_t$:

![[Pasted image 20261212111115.png|603]]

Questa impostazione sequenziale comporta **due limitazioni critiche**:
1. **Lentezza e assenza di parallelismo**: il calcolo del passo $5$ non può iniziare finché non è terminato il passo $4$, rendendo impossibile elaborare contemporaneamente tutti i token della frase in fase di addestramento.
2. **Perdita delle dipendenze a lungo raggio**: affinché un'informazione posta all'inizio di un testo influenzi una parola molto distante, essa deve attraversare l'intera catena degli stati intermedi, finendo progressivamente diluita o "dimenticata" man mano che la memoria viene sovrascritta dai nuovi token. Varianti più evolute come le **LSTM (*Long Short-Term Memory*)** sono state progettate per conservare l'informazione più a lungo, attenuando il problema ma senza eliminare né la degradazione su sequenze lunghe né il collo di bottiglia sequenziale.

Il **Transformer**, introdotto nel 2017 da Vaswani et al. nel celebre articolo *"Attention Is All You Need"*, supera alla radice entrambi i problemi eliminando completamente la ricorrenza e basandosi esclusivamente sull'attenzione:
- grazie alla **self-attention**, ogni token può collegarsi direttamente a qualunque altro token della sequenza in **un singolo passo**, indipendentemente dalla distanza che li separa;
- tutti i token della frase vengono aggiornati **simultaneamente in parallelo**, sfruttando appieno l'architettura matriciale delle moderne GPU (già nel 2017 il Transformer raggiunse lo stato dell'arte nella traduzione automatica con sole $12$ ore di addestramento su $8$ GPU).

![[Pasted image 20261212111136.png]]

## Self-attention ed embedding contestuali
Nel meccanismo di **self-attention** (così chiamata perché ciascun token interagisce con gli altri token appartenenti alla *stessa* sequenza), per aggiornare la rappresentazione di un token il modello:
1. calcola un **peso di attenzione** non negativo verso ciascun token della frase, in modo che la somma dei pesi sia pari a $1$;
2. costruisce il nuovo vettore del token come **media pesata** delle informazioni provenienti dai token osservati.

Applicando questo principio ai due esempi sulla parola *"porta"*, il medesimo embedding statico di partenza viene trasformato in due vettori di uscita profondamente diversi:
- in *"La porta è nuova"*, il token *"porta"* assegna pesi elevati a *"nuova"* ($0{,}45$) e a *"La"* ($0{,}25$), assorbendone i tratti grammaticali e semantici e diventando la rappresentazione di un **oggetto**;
- in *"Marco porta la pizza"*, lo stesso token concentra invece l'attenzione su *"pizza"* ($0{,}40$) e su *"Marco"* ($0{,}35$), assumendo la rappresentazione verbale di un'**azione**.

![[Pasted image 20261212111157.png]]

Si realizza così il passaggio dagli *embedding statici* della tabella iniziale agli **embedding contestuali**, in cui il vettore associato a una parola dipende dinamicamente dall'intera frase in cui è immersa.

>[!NOTE] Self-attention bidirezionale vs causale negli esempi didattici
>Negli schemi illustrativi qui sopra (e in quello successivo sulle teste di attenzione), la *self-attention* è mostrata nella sua forma generale **bidirezionale** (tipica dei modelli *encoder* come BERT), in cui `"porta"` può osservare anche parole che la seguono come `"nuova"` o `"pizza"`. Come vedremo più avanti per gli LLM generativi (*solo decoder*, Parte 5), durante la generazione si applica una **maschera causale** che consente a ogni token di guardare esclusivamente se stesso e i token precedenti (saranno quindi i token successivi, come `"nuova"` o `"pizza"`, a guardare all'indietro verso `"porta"` per disambiguare la frase).
## Query, Key, Value e calcolo dell'attention
Per calcolare concretamente i pesi di attenzione e aggregare le informazioni, da ciascun vettore di token $\vec{x}_i$ il modello ricava **tre distinti vettori** moltiplicandolo per tre matrici di pesi ($W_Q, W_K, W_V$) apprese durante l'addestramento:
- **Query ($Q$)**: rappresenta ciò che il token corrente *sta cercando* negli altri token della sequenza.
- **Key ($K$)**: rappresenta l'etichetta o il profilo che il token *espone al confronto* con le *query* altrui.
- **Value ($V$)**: rappresenta il *contenuto informativo* effettivo che il token trasmette a chi gli presta attenzione.

L'intuizione ricalca da vicino quella di un sistema di **Information Retrieval**: la *query* corrisponde all'interrogazione dell'utente, le *key* equivalgono ai descrittori indicizzati dei documenti con cui confrontare la query, e i *value* rappresentano il contenuto dei documenti stessi. A differenza di un motore di ricerca booleano che restituisce o scarta un documento, l'*attention* opera però in modo "morbido" (differenziabile), prelevando una frazione di ciascun *value* proporzionale al suo punteggio di affinità. Ciò che un token cerca o espone non è codificato a mano, ma emerge interamente nei pesi appresi dai dati.

Operativamente, la **Scaled Dot-Product Attention** si articola in tre passi:

1. **Confronto (punteggi di affinità)**: si calcola il **prodotto scalare** tra il vettore *query* del token considerato e il vettore *key* di ciascun token della sequenza, dividendo il risultato per il fattore di scala $\sqrt{d_k}$ (dove $d_k$ è la dimensione dei vettori *query* e *key*) per evitare che, al crescere di $d_k$, prodotti scalari troppo grandi spingano la successiva *softmax* in regioni con gradienti quasi nulli.
   - Geometricamente, il prodotto scalare è elevato quando *query* e *key* puntano nella stessa direzione: equivale alla *Cosine Similarity* del *Vector Space Model* priva della divisione per le norme dei vettori (per cui anche il modulo dei vettori influisce sul punteggio), ed è stato preferito ad alternative come l'*attention additiva* perché implementabile tramite moltiplicazioni matriciali altamente ottimizzate su GPU.
2. **Normalizzazione dei pesi (Softmax)**: si applica ai punteggi scalati la funzione **softmax**, che trasforma qualsiasi vettore di numeri reali $z = (z_1, \dots, z_n)$ in una distribuzione di pesi strettamente positivi $\alpha_j \in (0, 1)$ a somma unitaria ($\sum_j \alpha_j = 1$):
   $$\alpha_j = \text{softmax}(z)_j = \frac{e^{z_j}}{\sum_{m=1}^{n} e^{z_m}}$$
3. **Somma pesata**: si ottiene il nuovo vettore aggiornato del token sommando i vettori *value* di tutti i token, ciascuno moltiplicato per il rispettivo peso di attenzione $\alpha_j$.

Impilando i vettori *query*, *key* e *value* dell'intera sequenza nelle matrici $Q$, $K$ e $V$, il calcolo simultaneo su tutti i token si riassume nella celebre formula matriciale:

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{Q K^T}{\sqrt{d_k}}\right) V$$

## Multi-Head Attention e importanza dell'ordine delle parole
All'interno di un blocco Transformer l'attenzione non viene calcolata una sola volta, ma **$h$ volte in parallelo** (*Multi-Head Attention*, con $h = 8$ nel Transformer del 2017), dotando ciascuna **testa** (*head*) di un proprio insieme indipendente di matrici $(W_Q^{(i)}, W_K^{(i)}, W_V^{(i)})$. Ogni testa opera su sottospazi di dimensione ridotta ($d_k = d / h$), mantenendo un costo computazionale complessivo paragonabile a quello di una singola attenzione sull'intero vettore; gli output prodotti dalle $h$ teste vengono poi concatenati e riproiettati alla dimensione originale $d$ tramite una matrice $W_O$.

Disporre di più teste permette al modello di seguire **contemporaneamente relazioni linguistiche di natura diversa**. Nella frase *"Marco porta la pizza"*, ad esempio:
- la **Testa 1** può focalizzarsi sul soggetto che compie l'azione (assegnando peso $0{,}70$ a *"Marco"*);
- la **Testa 2** può focalizzarsi sull'oggetto coinvolto nell'azione (assegnando peso $0{,}70$ a *"pizza"*).

*(Questi ruoli hanno valore puramente illustrativo: in una rete reale nessuno assegna compiti predefiniti alle singole teste, che spesso sviluppano comportamenti complessi e non immediatamente traducibili in categorie grammaticali umane).*

![[Pasted image 20261212111222.png]]

### Perché i vettori di posizione sono indispensabili nella Self-Attention
La formula $\text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$ chiarisce definitivamente perché nella Parte 3 fosse essenziale sommare il *positional encoding* agli embedding: il prodotto scalare tra *query* e *key* dipende **esclusivamente dal contenuto dei vettori**, non dalla loro posizione nella sequenza (è invariante rispetto alle permutazioni). Senza l'informazione posizionale, la *self-attention* pura non potrebbe distinguere *"Anna vede Marco"* da *"Marco vede Anna"*. Negli LLM *solo decoder* la maschera causale introduce già un'asimmetria direzionale (chi viene prima non vede chi viene dopo), ma la codifica posizionale rimane comunque un componente strutturale imprescindibile per rappresentare le distanze e i ruoli sintattici tra i token.
## Architettura del blocco Transformer e composizione su $N$ blocchi

### Struttura del singolo blocco e rete Feed-Forward (FFN)

Un singolo **blocco del Transformer** combina in sequenza due sottocomponenti principali:
1. **Multi-Head Self-Attention**: è l'**unico punto del blocco in cui i token interagiscono tra loro**, scambiandosi informazioni contestuali.
2. **Rete Feed-Forward (FFN)**: elabora il vettore di **ciascun token separatamente e indipendentemente** (*un token alla volta*), applicando la stessa trasformazione non lineare a ogni posizione.

Attorno a entrambi i componenti agiscono due elementi architetturali fondamentali per addestrare reti molto profonde:
- **Connessioni residue (*Residual Stream*)**: l'output di ciascun sottocomponente non sostituisce il vettore del token, ma **viene sommato ad esso** ($\vec{h} \leftarrow \vec{h} + \text{Sublayer}(\vec{h})$), creando un "flusso residuo" che ciascuno strato arricchisce progressivamente e lungo il quale i gradienti fluiscono senza svanire.
- **Normalizzazione (*Layer Normalization* / *RMSNorm*)**: applicata prima di ciascun componente negli LLM moderni (o subito dopo la somma residua nel Transformer originale del 2017) per mantenere stabili le scale numeriche delle attivazioni durante l'addestramento.

![[Pasted image 20261212111240.png]]

Esaminando in dettaglio la **rete Feed-Forward**:
- riceve in ingresso il vettore del token di dimensione $d$ (già aggiornato dall'*attention*);
- lo espande tramite una trasformazione lineare e una funzione non lineare in uno **strato nascosto largo** di circa **$4d$ unità** (nel modello del 2017, con $d = 512$, lo strato largo conta $2.048$ unità);
- lo riproietta infine alla dimensione $d$, sommandolo al *residual stream* del token.

Poiché collega $d$ unità a $4d$ unità e viceversa, la FFN concentra da sola **circa due terzi di tutti i parametri** di un blocco Transformer (i suoi pesi sono condivisi tra tutte le posizioni all'interno dello stesso blocco, ma sono distinti da un blocco all'altro).

>[!IMPORTANT] Divisione funzionale dei compiti nel blocco Transformer
>Gli studi di interpretabilità suggeriscono una chiara complementarità tra i due moduli:
>- **L'Attention sposta informazioni tra i token** della sequenza corrente (contestualizzazione).
>- **La rete Feed-Forward agisce come una memoria fattuale parametrica**, richiamando e aggiungendo al vettore di un token conoscenze immagazzinate nei propri pesi durante l'addestramento (ad esempio, riconoscendo il vettore di *"Francia"* e aggiungendovi attributi associati come *"Parigi"*, *"Europa"*, *"francese"*).

![[Pasted image 20261212111259.png]]

### Impilamento di $N$ blocchi e interpretabilità dei meccanismi interni
Un Transformer completo si ottiene impilando **$N$ blocchi identici per struttura ma con pesi propri** ($N = 6$ nel Transformer del 2017, $N = 96$ in GPT-3, fino a $N = 126$ in Llama 3.1 405B). Attraversando la pila dal basso verso l'alto, la rappresentazione vettoriale si evolve gradualmente:
- **Blocchi inferiori (in basso)**: il vettore descrive prevalentemente **il token stesso**, catturando proprietà morfologiche, grammaticali e relazioni sintattiche locali.
- **Blocchi intermedi e superiori (in alto)**: l'*attention* opera su vettori ormai arricchiti dalle reti *feed-forward* precedenti (così, ad esempio, il vettore dell'ultimo token `_è` può prelevare tramite *attention* l'informazione *"Parigi"* depositata nel vettore di `_Francia` da un blocco precedente), componendo astrazioni semantiche via via più complesse finché, all'uscita del **Blocco $N$**, il vettore finale descrive soprattutto **il token successivo da prevedere**.

![[Pasted image 20261212111313.png]]

È tuttavia fondamentale ricordare che questa scomposizione ordinata è una **semplificazione didattica**. Nei modelli reali, decifrare i calcoli interni (*mechanistic interpretability*, ambito studiato intensamente ad esempio da Anthropic) è estremamente arduo per due ragioni:
1. **Rappresentazioni distribuite**: i concetti non risiedono in singole unità isolate ("un neurone per la Francia"), ma sono codificati nell'attivazione congiunta di molte unità.
2. **Polisemanticità**: una singola unità si attiva spesso per concetti totalmente eterogenei (in un piccolo *language model* si è osservata la medesima unità attivarsi per citazioni accademiche, dialoghi in inglese, richieste HTTP e testo in coreano).

Sebbene tecniche di analisi avanzate siano riuscite a ricostruire alcuni circuiti di ragionamento implicito — mostrando ad esempio che, per completare *"la capitale dello Stato in cui si trova Dallas"*, il modello attiva internamente prima il concetto ponte *"Texas"* e da questo ricava *"Austin"* — tali metodi spiegano solo una frazione del calcolo effettivo e richiedono ore di elaborazione anche per frasi di poche decine di parole. L'architettura matematica esterna di un LLM è dunque interamente nota, mentre il dettaglio del funzionamento interno dei suoi miliardi di pesi resta in larga parte una "scatola nera" oggetto di ricerca.
## Dal vettore finale alle probabilità e generazione autoregressiva
All'uscita dell'$N$-esimo blocco del Transformer, per prevedere come proseguire la frase il modello utilizza esclusivamente il **vettore finale dell'ultimo token in ingresso** (nell'esempio, il vettore finale associato a `_è`), poiché il token futuro non esiste ancora:
1. **Calcolo dei logit**: moltiplicando tale vettore finale di dimensione $d$ per una matrice di proiezione sul vocabolario, il modello ottiene circa **$200.000$ punteggi grezzi** (non normalizzati e anche negativi), detti **logit**, uno per ciascuna riga del vocabolario. In molte architetture questa proiezione riutilizza direttamente la trasposta $E^T$ della stessa matrice degli embedding usata in ingresso (*weight tying*, ossia "letta al contrario"), mentre in alcuni modelli di grande scala impiega una matrice di uscita dedicata (*LM head*).
2. **Conversione in probabilità**: applicando la funzione **softmax** al vettore dei logit si ottiene la distribuzione di probabilità finale sull'intero vocabolario (es. `_Par` $0{,}82$, `_una` $0{,}05$, `_la` $0{,}04$, tutti gli altri $0{,}09$).

![[Pasted image 20261212111338.png]]

Una volta selezionato il token successivo (con le strategie di *decoding* che vedremo nella Parte 6), la scrittura del testo prosegue tramite **generazione autoregressiva** — così definita perché il modello prevede ciascun nuovo elemento della sequenza usando come input gli elementi che esso stesso ha già generato:
- **Passo 1**: entra `La _capitale _della _Francia _è` $\to$ esce **`_Par`**.
- **Passo 2**: `_Par` viene accodato all'ingresso; entra `La _capitale _della _Francia _è _Par` $\to$ esce **`igi`**.
- **Passo 3**: `igi` viene accodato all'ingresso; entra `La _capitale _della _Francia _è _Par igi` $\to$ esce **`.`**.

![[Pasted image 20261212111353.png]]

Il ciclo si ripete **un solo token alla volta** (con il vincolo che ogni token osserva solo quelli scritti prima di lui) finché il modello non genera uno speciale **token di fine sequenza** (*End Of Sequence*, es. `<EOS>`), che arresta la generazione.

## Varianti del Transformer e fattori abilitanti degli LLM

Combinando i mattoni architetturali del Transformer si ottengono tre grandi famiglie di modelli:

| Famiglia architetturale | Direzione dell'attenzione | Funzionamento tipico | Esempi principali |
| :--- | :--- | :--- | :--- |
| **Encoder-Decoder** | Bidirezionale nell'*encoder*, causale (+ *cross-attention*) nel *decoder* | Legge un'intera sequenza di input per generarne una nuova in output (es. traduzione automatica) | Transformer originale (2017), T5 |
| **Solo Encoder** | **Bidirezionale** (ogni token vede sia i precedenti sia i successivi) | Costruisce rappresentazioni contestuali profonde dell'intero testo (es. indovinando parole mascherate, classificazione, *retrieval*) | **BERT**, RoBERTa |
| **Solo Decoder** | **Causale / unidirezionale** (ogni token vede solo i precedenti) | Genera testo in modo autoregressivo un token alla volta | **GPT**, Llama, Claude, Gemini, Qwen (tutti gli **LLM** conversazionali moderni) |

Sebbene sia le reti neurali sia i *language model* esistessero da decenni, l'affermazione esplosiva degli LLM moderni è nata dalla convergenza simultanea di **tre fattori abilitanti**:
1. **Algoritmo**: l'architettura **Transformer** (2017), addestrabile interamente in parallelo a differenza delle RNN.
2. **Dati**: la disponibilità sul Web di enormi corpora testuali sfruttabili tramite *self-supervision*.
3. **Calcolo**: la diffusione di **GPU** (e acceleratori dedicati) progettati per eseguire in modo massicciamente parallelo le moltiplicazioni tra matrici richieste dalle reti profonde.

L'unione di questi tre pilastri ha reso concretamente addestrabili modelli da centinaia di miliardi di parametri, come i $175$ miliardi di parametri di GPT-3 nel 2020.
# Parte 5 - Addestramento di un LLM

## Le fasi dell'addestramento: panoramica
Prima dell'addestramento, i miliardi di pesi di un LLM sono inizializzati a **valori casuali** (la rete produce puro rumore). Trasformare questa rete grezza in un assistente conversazionale competente e affidabile richiede un percorso articolato in **tre fasi principali**:
1. **Fase 1 — Pre-training** (costruzione del *base model* su testi del Web);
2. **Fase 2 — Instruction Tuning / SFT** (apprendimento del formato istruzione-risposta);
3. **Fase 3 — Apprendimento dalle preferenze** (allineamento a utilità, onestà e sicurezza tramite RLHF o DPO).

*(Nei modelli più recenti si aggiunge spesso una quarta fase dedicata all'addestramento specifico al ragionamento multi-step tramite reinforcement learning su problemi verificabili, qui non approfondita).*
## Fase 1: Pre-training e maschera causale
Il **pre-training** è la fase di gran lunga più lunga, costosa e intensiva dal punto di vista computazionale. Il modello viene addestrato in modalità **autosupervisionata** su migliaia di miliardi di token estratti dal Web (libri, articoli, codice, pagine web), con l'unico obiettivo di **prevedere il token successivo in ogni posizione** della sequenza.

Per ciascuna posizione, la funzione di errore (*cross-entropy loss*, pari a $-\log P(w_{\text{corretto}})$) penalizza il modello tanto più duramente quanto più bassa era la probabilità assegnata al token realmente presente nel testo; tramite *backpropagation*, tutti i parametri della rete — inclusa la matrice degli embedding — vengono aggiornati per minimizzare tale errore.

![[Pasted image 20261212111648.png]]

### Il ruolo della maschera causale (*Causal Mask*)
Durante il pre-training sorge una questione tecnica cruciale: a differenza della generazione reale, in addestramento **l'intera frase è già presente in ingresso** simultaneamente. Nel tentativo di prevedere il token successivo a `_Francia`, se l'*attention* fosse libera di guardare avanti, il modello leggerebbe direttamente la soluzione `_è` nella posizione seguente, copiando la risposta senza imparare nulla (e affidandosi a un'informazione che durante l'inferenza reale non esisterà ancora).

Per impedire questa "sbirciata nel futuro" si applica la **maschera causale** (*causal mask*): nel calcolo dell'*attention*, per ogni posizione $t$ tutti i punteggi verso le posizioni future ($> t$) vengono oscurati (impostati a $-\infty$ prima della *softmax*, così che il loro peso diventi esattamente $0$). In questo modo:
- l'uscita in ogni posizione dipende **esclusivamente dai token precedenti** (da cui l'aggettivo *causale*);
- al tempo stesso, le previsioni e gli errori per **tutte le posizioni della frase vengono calcolati simultaneamente in un unico passaggio parallelo** sul Transformer.

![[Pasted image 20261212111636.png]]

### Risultato della Fase 1: il Modello Base (*Base Model*)
Al termine del pre-training si ottiene un **modello base** (*base model*). Esso incorpora una vastissima conoscenza grammaticale, lessicale e fattuale assorbita dai testi, ma **sa soltanto continuare un documento nel modo statisticamente più verosimile**, non dialogare come un assistente.

Se si fornisce a un modello base il testo *"Qual è la capitale della Francia?"*, esso potrebbe proseguire con *"Parigi."*, ma con altrettanta probabilità potrebbe continuare come se stesse completando la pagina di un test scolastico trovato sul Web: *"E quella della Germania? E quella dell'Italia?"*. Insegnare al modello a rispondere alle richieste dell'utente è il compito delle due fasi successive (*post-training*).
## Fase 2: Instruction Tuning
Nella seconda fase, detta **Instruction Tuning** (o *Supervised Fine-Tuning*, **SFT**), il modello base viene ulteriormente addestrato su dataset curati composti da decine o centinaia di migliaia di coppie **(istruzione, risposta ideale)** — ad esempio l'istruzione *"Riassumi il ciclo dell'acqua in due frasi"* affiancata a un riassunto accurato e ben formattato. Tali dataset possono essere scritti da annotatori umani, ricavati riformulando dataset esistenti o sintetizzati con l'ausilio di altri LLM.

Dal punto di vista algoritmico:
- l'obiettivo matematico resta **identico al pre-training** (prevedere il token successivo);
- l'unica differenza è che l'istruzione funge da contesto iniziale fisso e **l'errore (*loss*) viene calcolato e retropropagato esclusivamente sui token della risposta**.

Pur richiedendo una frazione minima del tempo e del costo computazionale del pre-training, l'*instruction tuning* produce un salto qualitativo netto: il modello non si limita a imparare a memoria gli esempi visti, ma **generalizza la capacità di seguire istruzioni** anche su categorie di compiti tenute deliberatamente fuori dal dataset di addestramento.
## Fase 3: Apprendimento dalle preferenze (RLHF e alternative)
Seguire alla lettera un'istruzione non è ancora sufficiente: un buon assistente deve fornire risposte **utili, oneste e non dannose** (*Helpful, Honest, Harmless*) — evitando ad esempio toni inappropriati, falsità evidenti o istruzioni pericolose. Poiché è molto più facile per un essere umano *confrontare due risposte e indicare la migliore* piuttosto che scrivere da zero la risposta perfetta per ogni sfumatura, la terza fase allinea il modello a partire dalle **preferenze umane**.

La formulazione storica più celebre è l'**RLHF (*Reinforcement Learning from Human Feedback*)**. Nel *reinforcement learning*, un agente compie azioni (qui: genera risposte), riceve un segnale numerico di ricompensa (*reward*) e aggiorna i propri parametri per massimizzare la ricompensa attesa. La pipeline RLHF si articola in **tre stadi**:

1. **Raccolta di giudizi umani**: per uno stesso prompt il modello genera più risposte candidate, e valutatori umani le **ordinano dalla migliore alla peggiore**.
2. **Addestramento del Reward Model**: un secondo modello neurale (*reward model*) viene addestrato su questi confronti umani affinché impari ad assegnare automaticamente un **punteggio scalare di qualità** a qualunque coppia (prompt, risposta).
3. **Aggiustamento dell'LLM**: l'LLM genera continuamente nuove risposte a nuovi prompt e i suoi pesi vengono ottimizzati tramite algoritmi di *reinforcement learning* (come PPO) per ottenere punteggi sempre più alti dal *reward model*.

![[Pasted image 20261212111616.png]]

- **Perché è indispensabile il Reward Model?** Perché durante il terzo stadio l'LLM produce milioni di risposte nuove che nessuna persona ha mai letto: far valutare ogni singola generazione in tempo reale a esseri umani avrebbe tempi e costi insostenibili, per cui il *reward model* agisce da **surrogato automatizzato del giudizio umano**.

Nello studio seminale su **InstructGPT** (Ouyang et al., 2022) che ha consacrato l'RLHF, le risposte del modello allineato sono state preferite a quelle del modello base nell'**$85\%$ dei confronti**. Lo stesso studio ha però evidenziato due aspetti critici:
- anche dopo l'RLHF, il modello **continua a poter inventare fatti inesistenti** (*allucinazioni*) e a commettere errori logici elementari;
- l'RLHF è una procedura **complessa e numericamente instabile**, poiché richiede di addestrare e mantenere in memoria più modelli contemporaneamente gestendo la delicata dinamica del *reinforcement learning*.

Per superare queste complessità sono stati introdotti metodi di allineamento diretto privi di *reward model*, primo fra tutti la **DPO (*Direct Preference Optimization*)**, che riformula matematicamente l'obiettivo permettendo all'LLM di apprendere **direttamente sulle coppie (risposta preferita, risposta scartata)** con una semplice funzione di *loss* analoga all'apprendimento supervisionato, senza né *reward model* né *reinforcement learning*. Sulla stessa scia sono nate numerose varianti recenti, tra cui:
- **IPO** (*Identity Preference Optimization*);
- **KTO** (*Kahneman-Tversky Optimization*);
- **ORPO** (*Odds Ratio Preference Optimization*);
- **SimPO** (*Simple Preference Optimization*).
## Dimensione dei modelli, apertura e staticità dei pesi

### Evoluzione della scala
La dimensione degli LLM è cresciuta di diversi ordini di grandezza in pochi anni:
- **GPT-2 XL** (2019): $1{,}5$ miliardi di parametri;
- **GPT-3** (2020): $175$ miliardi di parametri;
- **Llama 3.1** (2024): versioni da $8$ miliardi fino a $405$ miliardi di parametri;
- **Qwen3-32B** (2025): $32$ miliardi di parametri.

Per i principali modelli commerciali proprietari più recenti il numero esatto di parametri non viene invece divulgato. Poiché ogni parametro è un peso da aggiornare e memorizzare, scalare la dimensione richiede volumi crescenti di dati, memoria GPU, energia e investimenti economici.
### Livelli di apertura: proprietari, open weights e open source
Nel panorama attuale l'aggettivo generico *"open"* è spesso usato in modo improprio e va qualificato distinguendo tre categorie ben precise in base a ciò che viene effettivamente rilasciato:
- **Modelli proprietari / chiusi** (es. *GPT*, *Gemini*, *Claude*): accessibili esclusivamente tramite interfaccia web o API remota; pesi, codice di addestramento e composizione dei dati restano riservati.
- **Modelli open weights** (es. *Llama*, *Qwen*): i **pesi finali addestrati** vengono resi pubblicamente scaricabili ed eseguibili anche in locale, ma il codice completo di addestramento e soprattutto i dataset utilizzati restano chiusi.
- **Modelli open source** in senso stretto (es. *Pythia*, *OLMo*, *T5*): soddisfano il criterio scientifico più rigoroso, rendendo pubblici **pesi, codice di addestramento e documentazione/accesso ai dati** impiegati, garantendo piena riproducibilità.

### Staticità dei pesi durante l'uso

>[!WARNING] I pesi non cambiano durante la conversazione
>Conclusa l'ultima fase di addestramento, i pesi dell'LLM vengono **congelati**. Se oggi un utente corregge un errore del chatbot e domani apre una nuova chat, il modello **non ricorderà la correzione**, perché essa risiedeva unicamente nel testo della conversazione precedente e non ha modificato alcun peso.
>
>Anche le funzioni di *"memoria"* tra conversazioni offerte da alcune piattaforme moderne non riaddestrano la rete: si limitano a salvare appunti testuali sul profilo dell'utente in un database esterno e a **reinserirli automaticamente nel testo di input** delle chat successive. Per la stessa ragione, la conoscenza parametrica interna di un LLM resta ferma alla **data di chiusura dei dati di addestramento** (*knowledge cutoff*).

# Parte 6 - La generazione del testo

## Il processo di decoding
Se si invia esattamente lo stesso prompt — ad esempio *"Scrivi l'inizio di una storia"* — due volte consecutive allo stesso modello, si ottengono quasi sempre due racconti completamente diversi:
- *Prima richiesta*: *"C'era una volta un faro in cima a una scogliera..."*
- *Seconda richiesta*: *"Quella mattina Marta trovò la porta di casa aperta..."*

Eppure, a parità di input iniziale, la rete neurale ha pesi fissi e calcola **esattamente la medesima distribuzione di probabilità** sul primo token. La variabilità nasce nella fase di **decoding**, ossia la strategia algoritmica con cui, a partire dalla distribuzione di probabilità prodotta dal modello, si sceglie concretamente quale token emettere: quando la scelta avviene tramite estrazione casuale pesata (*sampling*), basta estrarre un primo token diverso perché, venendo esso accodato all'ingresso nel passo autoregressivo seguente, tutte le distribuzioni successive cambino facendo divergere l'intero testo.

## Greedy decoding e sampling
Consideriamo l'esempio semplificato della frase *"Il mio animale preferito è il ..."* su un piccolo vocabolario di cinque candidati con le seguenti probabilità stimate dal modello:
- *cane*: $0{,}45$
- *gatto*: $0{,}30$
- *cavallo*: $0{,}12$
- *lupo*: $0{,}08$
- *pinguino*: $0{,}05$

Le due strategie di base si comportano in modo opposto:
1. **Greedy decoding**: seleziona in modo **deterministico** a ogni passo il token avente la probabilità massima ($\arg\max$). Nell'esempio sceglierà *sempre* `"cane"`.
   - *Limite*: pur massimizzando la probabilità locale del singolo passo, produce testi piatti, stereotipati, soggetti a cicli ripetitivi e sempre identici a parità di prompt; per questo negli assistenti conversazionali è raramente usato da solo.
2. **Sampling puro (campionamento casuale)**: estrae a sorte il token successivo con probabilità esattamente proporzionale a quella calcolata dal modello (*"cane"* uscirà circa $45$ volte su $100$, *"gatto"* $30$ su $100$, *"pinguino"* $5$ su $100$), rendendo la generazione varia e naturale.
   - *Limite della coda lunga*: su un vocabolario reale di $200.000$ token esiste una lunghissima **"coda"** di decine di migliaia di token singolarmente quasi impossibili che però, sommati tutti insieme, accumulano una massa di probabilità non trascurabile. Campionando sull'intero vocabolario senza filtri, prima o poi verrebbe estratto per caso un token totalmente incoerente che farebbe deragliare il resto della generazione.

Per ottenere varietà senza perdere coerenza, gli LLM regolano e troncano la distribuzione di probabilità prima del campionamento mediante tre parametri classici: **temperatura**, **top-$k$** e **top-$p$**.
## Temperatura, Top-$k$ e Top-$p$ sampling

### Temperatura ($T$)

La **temperatura** $T$ è un parametro che modula la forma (concentrazione o piattezza) della distribuzione di probabilità. Per qualsiasi $T > 0$, i punteggi grezzi (**logit** $z_i$) vengono divisi per $T$ *prima* di applicare la funzione *softmax*:

$$P(w_i) = \frac{e^{z_i / T}}{\sum_{j \in V} e^{z_j / T}}$$

Al variare di $T$ si distinguono quattro regimi operativi (illustrati sull'esempio dei cinque animali):
- **$T = 1$ (distribuzione originale)**: la divisione per $1$ lascia inalterati i logit e restituisce la distribuzione nativa del modello (*cane* $0{,}45$, *gatto* $0{,}30$, *cavallo* $0{,}12$, *lupo* $0{,}08$, *pinguino* $0{,}05$).
- **$0 < T < 1$ (distribuzione più concentrata e conservativa)**: dividere per un numero minore di $1$ amplifica i divari tra i logit, concentrando la massa di probabilità sui candidati migliori e penalizzando quelli secondari. Con $T = 0{,}5$, *cane* sale a $0{,}64$ mentre *pinguino* scende a $0{,}01$ (e già a $T = 0{,}1$ *cane* raggiunge $0{,}98$): il testo diventa più prevedibile, stabile e focalizzato.
- **$T > 1$ (distribuzione più piatta e creativa/rischiosa)**: dividere per un numero maggiore di $1$ riduce le differenze tra i logit, appiattendo l'istogramma e dando più spazio ai token meno probabili. Con $T = 2$, *cane* scende a $0{,}32$ mentre *pinguino* sale a $0{,}11$: cresce la varietà espressiva, ma aumenta sensibilmente anche il rischio di errori e incoerenze.
- **$T = 0$ (caso limite deterministico)**: gestito in codice come caso speciale senza applicare la formula (per evitare la divisione per zero), coincide per definizione con il **greedy decoding**, assegnando probabilità $1{,}00$ al token più probabile (*cane*) e $0{,}00$ a tutti gli altri.

![[Pasted image 20261212111520.png]]

### Filtraggio della coda: Top-$k$ e Top-$p$ (*Nucleus*) sampling
Mentre la temperatura rimodella l'intera distribuzione senza azzerare alcun token (per $T > 0$), **top-$k$** e **top-$p$ sampling** tagliano esplicitamente fuori la coda dei token improbabili prima dell'estrazione a sorte:

- **Top-$k$ sampling**: si mantengono unicamente i **$k$ token più probabili**, si azzerano le probabilità di tutti gli altri $|V| - k$ token del vocabolario e si **rinormalizzano** i $k$ valori rimasti affinché tornino a sommare a $1$.
- **Top-$p$ sampling** (o ***nucleus sampling***): si ordinano i token per probabilità decrescente e si seleziona il **più piccolo sottoinsieme (*nucleo*) di token la cui probabilità cumulativa raggiunge o supera la soglia $p$** (con $0 < p \le 1$), azzerando i restanti e rinormalizzando le probabilità sul nucleo selezionato.

>[!TIP] Vantaggio adattivo del Top-$p$ rispetto al Top-$k$
>Mentre il *top-$k$* ammette sempre un numero fisso $k$ di candidati (rischiando di includere token assurdi quando uno solo domina nettamente, o di tagliare opzioni valide quando molte parole sono quasi equiprobabili), il **top-$p$ è adattivo**: restringe automaticamente il nucleo a pochissimi token quando il modello è molto sicuro (es. *"La capitale della Francia è ..."*) e lo allarga quando il contesto ammette molte prosecuzioni plausibili (es. *"Stamattina a colazione ho preso ..."*).

Nell'esempio dei cinque animali (*cane* $0{,}45$, *gatto* $0{,}30$, *cavallo* $0{,}12$, *lupo* $0{,}08$, *pinguino* $0{,}05$), impostare **$k = 3$** oppure **$p = 0{,}85$** produce il medesimo taglio: vengono conservati i primi tre candidati (*cane*, *gatto*, *cavallo*, la cui somma cumulativa raggiunge $0{,}45 + 0{,}30 + 0{,}12 = 0{,}87 \ge 0{,}85$), mentre *lupo* e *pinguino* vengono scartati prima della rinormalizzazione e del sorteggio. Nella pratica, temperatura, *top-$k$* e *top-$p$* vengono spesso applicati in combinazione (scalatura dei logit con $T \to$ softmax $\to$ filtro *top-$k$* / *top-$p$* con rinormalizzazione $\to$ estrazione casuale).

![[Pasted image 20261212111507.png]]
# Parte 7 - Prompt, conversazione e contesto

## Struttura del prompt: Zero-shot e Few-shot prompting
Dal punto di vista matematico del modello, anche un dialogo articolato con un chatbot non è altro che una **continuazione autoregressiva di testo**: l'intera sequenza testuale fornita in ingresso prende il nome di **prompt**, e l'LLM si limita a calcolare e aggiungere i token successivi.

Un prompt efficace combina tipicamente fino a tre elementi, concatenati in un'unica sequenza in ingresso:
1. **Istruzione**: specifica il compito richiesto (es. *"Riassumi questo testo in due frasi"*).
2. **Esempi** *(opzionali)*: mostrano concretamente il formato, il registro o il criterio desiderato.
3. **Materiale**: fornisce i dati su cui lavorare (un documento, una tabella, un estratto di codice o un brano).

Modificare il prompt sposta il contesto iniziale che condiziona le probabilità $P(w_t \mid \text{prompt}, \dots)$, ma **lascia sempre invariati i pesi del modello**.

In base alla presenza o meno di esempi dimostrativi nel prompt si distingue tra:
- **Zero-shot prompting**: il prompt contiene esclusivamente l'istruzione (e l'eventuale materiale), senza alcun esempio svolto.
- **Few-shot prompting** *(in-context learning)*: il prompt include alcuni esempi di coppie $(\text{input} \to \text{output})$ prima della richiesta effettiva (quando l'esempio è uno solo si parla anche di *one-shot prompting*). Pochi esempi ben scelti guidano con grande efficacia la struttura della risposta, ma tale adattamento vale **esclusivamente all'interno della finestra corrente** e svanisce non appena si apre una nuova sessione.
## System prompt, turni della conversazione e finestra di contesto
La trasformazione di un modello di completamento testuale in un'applicazione conversazionale a turni si ottiene tramite un preciso schema di formattazione della sequenza di input:
1. **System prompt**: posto in testa alla sequenza, è un'istruzione di sistema scritta dallo sviluppatore dell'applicazione (normalmente invisibile all'utente finale) che definisce identità, ruolo, vincoli e stile dell'assistente (es. *"Sei l'assistente della segreteria studenti. Rispondi in breve."*).
2. **Cronologia dei turni**: di seguito al *system prompt* vengono concatenati, in ordine cronologico e delimitati da appositi marcatori speciali, tutti i messaggi scambiati finora (`Utente` $\to$ `Assistente` $\to$ `Utente` $\to \dots$).

A ogni nuovo messaggio inviato dall'utente, **l'intera conversazione dall'inizio viene rispedita in ingresso al modello**, il quale genera semplicemente il turno successivo dell'assistente: un LLM "ricorda" ciò che si è detto due messaggi prima **solo perché lo rilegge da capo a ogni turno**.

L'insieme complessivo di tutti i token elaborati dal modello in un passo — comprensivo di *system prompt*, cronologia della conversazione, eventuali documenti allegati e risposta in corso di generazione — prende il nome di **contesto**, e la sua capienza massima misurata in token è la **finestra di contesto** (*context window*).

![[Pasted image 20261212111446.png]]

L'ampiezza della finestra di contesto è cresciuta drasticamente nel tempo, passando dai circa $1.000$–$2.000$ token dei modelli del 2019 a **centinaia di migliaia o milioni di token** nei modelli attuali. Tuttavia, operare su contesti molto estesi comporta due vincoli importanti:
- **Costo computazionale quadratico**: poiché nella *self-attention* ciascun token deve confrontarsi con tutti quelli che lo precedono nella sequenza di lunghezza $n$, il numero di confronti nella matrice di attenzione cresce quadraticamente come **$\mathcal{O}(n^2)$**, aumentando tempi di risposta e consumo di memoria.
- **Perdita fuori finestra**: quando la somma tra conversazione e documenti supera la capienza massima della *context window*, l'applicazione deve troncare (o riassumere) la parte più vecchia del testo; tutto ciò che esce a sinistra dalla finestra di contesto **diventa totalmente invisibile al modello** e cessa di esistere per la generazione corrente.

## Limiti di un modello senza strumenti esterni e ponte con l'Information Retrieval
Nonostante la padronanza linguistica e l'ampiezza delle conoscenze enciclopediche acquisite nel pre-training, un LLM utilizzato **isolatamente** (senza accesso a motori di ricerca o basi di dati esterne) presenta limiti strutturali invalicabili. Immaginando un modello privo di strumenti esterni il cui addestramento si sia concluso un anno fa:
- risponderà agevolmente a *"Qual è la capitale della Francia?"* (fatto stabile e ampiamente presente nel pre-training);
- fallirà o tirerà a indovinare su *"Chi ha vinto la partita di ieri sera?"*;
- non potrà conoscere la risposta a *"Quante ferie prevede il contratto interno della vostra azienda?"*.

Questi casi mettono in luce i **tre limiti fondamentali di un LLM isolato**:
1. **Fatti recenti (*Knowledge Cutoff*)**: la conoscenza parametrica è cristallizzata alla data di chiusura del dataset di addestramento; qualsiasi evento, norma o scoperta successiva è ignoto al modello.
2. **Documenti privati o locali**: archivi aziendali, email personali, cartelle cliniche o database interni non facevano parte dei testi pubblici di addestramento e sono pertanto inaccessibili ai pesi della rete.
3. **Allucinazioni (*Hallucinations*)**: il modello può produrre affermazioni fattualmente false — inventando date, biografie, articoli di legge o citazioni bibliografiche inesistenti — esponendole però con **assoluta padronanza linguistica e tono autorevole**, e senza fornire un legame verificabile con le fonti. In uno studio del 2024 condotto su quesiti di ambito giuridico, i tassi di allucinazione rilevati sui modelli testati spaziavano dal **$69\%$ all'$88\%$**, a conferma che la fluidità e la sicurezza stilistica di una risposta non costituiscono mai una garanzia di veridicità.

>[!WARNING] Perché gli LLM tendono ad allucinare anziché rispondere «non lo so»
>Un LLM non possiede un meccanismo nativo di verifica della verità fattuale: per costruzione, è addestrato a **proseguire un testo nel modo linguisticamente e statisticamente più plausibile**. Poiché esiste sempre una continuazione ben formata e verosimile nella forma, di fronte a una lacuna informativa il modello rischia di generare una risposta plausibile ma inventata anziché dichiarare la propria ignoranza.

### Conclusione: il collegamento con l'Information Retrieval
Dall'analisi congiunta dell'architettura e dei limiti degli LLM discende una conclusione operativa fondamentale che collega direttamente questi modelli ai sistemi di **Information Retrieval** (alla base di paradigmi moderni come il *Retrieval-Augmented Generation*, **RAG**): poiché i pesi della rete sono statici e la sua memoria parametrica è limitata, non verificabile e ferma nel tempo, **qualsiasi informazione aggiornata, privata o da citare con precisione di cui l'LLM ha bisogno per rispondere in modo affidabile deve essere prima recuperata da una sorgente esterna e inserita esplicitamente nella sua finestra di contesto**.

# Parte 8 - Retrieval-Augmented Generation (RAG)

## Idea di base del RAG
Stabilito che le informazioni aggiornate o private devono entrare nella finestra di contesto (Parte 7), resta aperta una domanda pratica: **come si scelgono, tra migliaia di documenti disponibili, quelli giusti da inserire nel prompt?**

Di questo si occupa il **RAG** (*Retrieval-Augmented Generation*, generazione potenziata dal recupero). L'idea di base è semplice:

>[!NOTE] Principio alla base del RAG
>**Il modello resta lo stesso** (i suoi pesi non vengono modificati né riaddestrati): prima della generazione, un sistema di ricerca recupera da una collezione esterna i passaggi più rilevanti per la richiesta e li inserisce nella componente di *materiale* del prompt, così che l'LLM risponda appoggiandosi alle fonti recuperate anziché alla sola conoscenza incamerata durante il *training*.

Trovare in modo rapido e accurato i documenti rilevanti da passare al modello non è altro che il problema centrale dell'**Information Retrieval**, ovvero esattamente ciò su cui si basano le lezioni del corso di MRI.

## Le due fasi di un sistema RAG
Il funzionamento di un sistema RAG si divide in due momenti distinti:
1. **Indicizzazione** (eseguita offline, **una sola volta** prima dell'uso): si raccolgono i documenti della collezione, li si suddivide in porzioni più piccole (*passaggi* o *chunk*) e si costruisce l'**indice** su cui verranno effettuate le ricerche.
2. **Interrogazione** (eseguita a ogni domanda dell'utente): ricevuta la richiesta, il sistema cerca nell'indice i primi $k$ passaggi più pertinenti e li inserisce nel prompt assieme alla domanda originale; a quel punto l'LLM genera la risposta appoggiandosi ai passaggi ricevuti. Nella generazione è molto utile istruire il modello a **citare le fonti**, così che l'utente possa risalire al documento esatto da cui proviene ciascuna informazione e verificarne l'attendibilità.

Questo approccio risolve anche il problema dell'aggiornamento delle conoscenze: se ad esempio cambia un presidente o viene aggiornato un regolamento aziendale, in un sistema RAG **pesi e modello restano invariati**; basta aggiornare i documenti nell'indice e, dalla domanda successiva, il nuovo passaggio verrà recuperato ed entrerà automaticamente nel prompt portando alla risposta aggiornata.
# Parte 9 - Chunking, Retrieval e Reranking

## Il chunking (suddivisione in passaggi)
Prima dell'indicizzazione, i documenti lunghi (come un manuale o un regolamento) non vengono indicizzati per intero, ma vengono divisi in pezzi brevi chiamati **passaggi** o **chunk**. Questo è necessario perché la qualità delle risposte di un LLM peggiora se si riempie il contesto con lunghe porzioni di testo irrilevanti (oltre a consumare inutilmente spazio nella *context window*): la ricerca restituisce quindi singoli passaggi e nel prompt entrano solo quelli selezionati.

Il metodo più semplice consiste nel tagliare il documento fissando una **dimensione massima in token** per ogni *chunk*, ad esempio blocchi fissi da $100$ token o, più in generale, di **qualche centinaio di token** (spesso con una piccola sovrapposizione tra blocchi adiacenti per non spezzare le frasi a metà). Si può migliorare questa divisione seguendo la struttura dei **paragrafi** o delle sezioni del testo, ma nella pratica attuale i *chunk* di qualche centinaio di token restano la soluzione più usata.

Ogni passaggio viene però indicizzato e cercato **singolarmente**, staccato dal resto del documento di partenza. Questo distacco può causare una **perdita di contesto**: se un *chunk* contiene riferimenti impliciti o pronomi che dipendono da ciò che era scritto nelle pagine precedenti (ad esempio *"Questa tariffa si applica solo nei giorni feriali"*, senza ripetere di quale servizio si parli), rischia di non essere recuperato o di risultare ambiguo.
## Sparse retrieval e Dense retrieval
La ricerca dei passaggi nell'indice può avvenire secondo due approcci principali:
- **Sparse retrieval (ricerca sulle parole)**: si basa sulla corrispondenza lessicale dei termini presenti nel testo (tramite indice invertito e modelli come TF-IDF o BM25, dove i vettori nello spazio del vocabolario sono *sparsi*, cioè composti quasi tutti da zeri). Funziona molto bene quando domanda e passaggio hanno **parole esatte in comune**.
- **Dense retrieval (ricerca sui vettori)**: utilizza un modello neurale di tipo *encoder* (Parte 4) per codificare sia la domanda sia ciascun passaggio in un vettore numerico denso (*embedding*), recuperando i passaggi più vicini per significato nello spazio vettoriale anche quando usano parole diverse.

Dal punto di vista dell'architettura RAG non importa quale modalità di ricerca venga usata a monte, purché restituisca buoni *chunk* da inserire nel prompt; la scelta dipende però fortemente dal caso d'uso:
- **Quando conviene il dense retrieval**: di fronte alla domanda *"Quanto costa mandare un pacco all'estero?"*, il passaggio corretto nel documento potrebbe essere *"Le tariffe per le spedizioni internazionali partono da 12 euro"*. Tra domanda e risposta non ci sono quasi parole significative in comune (*mandare / pacco / estero* contro *tariffe / spedizioni / internazionali*): una ricerca puramente lessicale rischia di mancarlo, mentre il *dense retrieval* cattura la vicinanza semantica.
- **Quando conviene lo sparse retrieval**: se bisogna cercare **codici prodotto, sigle, numeri di articolo o nomi specifici**, il confronto esatto sulle parole dello *sparse retrieval* è molto più preciso.

Non esiste quindi un metodo superiore in assoluto, motivo per cui nei sistemi moderni è spesso vantaggioso **combinarli entrambi** (*hybrid retrieval*), affiancando un indice delle parole e un indice dei vettori.
## Il reranker e l'ordine dei passaggi nel prompt
La prima fase di *retrieval* deve scorrere rapidamente l'intero indice (che può contenere milioni di *chunk*) e restituisce quindi un insieme ampio di candidati, non tutti davvero utili per rispondere alla domanda. Nei sistemi RAG moderni, subito dopo la ricerca si inserisce una fase di **reranking**:
1. La ricerca iniziale estrae un primo gruppo largo di candidati (ad esempio $150$ *chunk*).
2. Il **reranker** (un modello neurale dedicato, più piccolo e indipendente dall'LLM usato per generare la risposta) prende in ingresso **la domanda originale insieme a ciascun passaggio candidato** e assegna un punteggio (*score*) che stima quanto quel passaggio risponda effettivamente alla domanda.
3. I passaggi vengono **riordinati** in base allo *score* e soltanto i migliori (ad esempio i primi $5$–$20$) vengono inseriti nel prompt, posizionando **i più rilevanti in cima**.

Anche la posizione dei passaggi nel prompt conta molto: un esperimento del 2023 ha mostrato che, fornendo a un LLM $20$ passaggi di cui uno solo contiene la risposta corretta, il modello risponde bene se quel passaggio è messo **nelle prime posizioni** (o proprio in fondo), mentre se finisce **nel mezzo** della lista l'efficacia cala drasticamente, arrivando in certi casi a risultati quasi equivalenti al non inserire affatto i passaggi.

Per valutare questa prima parte del sistema (la sola qualità del recupero, prima della generazione) si usano le metriche classiche viste nelle lezioni di MRI, in particolare **Recall@$k$** e **Precision@$k$**.
# Parte 10 - Valutazione di un sistema RAG

## Fedeltà e pertinenza
Come si valuta invece la qualità della **risposta finale** generata da un sistema RAG?
Se per le domande di test disponiamo già di una risposta corretta di riferimento (*ground truth*), possiamo confrontare l'output del sistema con quella risposta attesa. Quando invece una risposta di riferimento non esiste, il valutatore è spesso **un altro LLM** (*LLM-as-a-Judge*), che scompone la valutazione su tre aspetti:

- **Fedeltà ai passaggi (*Faithfulness*)**: misura se il modello si è attenuto alle fonti recuperate senza inventare informazioni. L'LLM giudice divide la risposta generata in singole affermazioni elementari e controlla, per ciascuna, se è effettivamente supportata dai passaggi presenti nel contesto:
  $$\text{Fedeltà} = \frac{\#\,\text{affermazioni supportate dai passaggi}}{\#\,\text{affermazioni totali nella risposta}}$$
  Ad esempio, se una risposta contiene $3$ affermazioni e solo $2$ trovano riscontro nei passaggi forniti (mentre una è aggiunta o inventata dal modello), la fedeltà è pari a $2/3 \approx 0{,}67$.
- **Pertinenza della risposta (*Answer Relevance*)**: verifica che la risposta centri davvero la domanda posta dall'utente (una risposta potrebbe infatti essere fedele ai passaggi ma fuori tema o parziale). A partire dalla sola risposta generata, un LLM giudice formula a ritroso alcune possibili domande a cui quel testo potrebbe rispondere: più queste domande ricostruite assomigliano alla **domanda originale** dell'utente, più la risposta è pertinente.
- **Pertinenza del contesto (*Context Relevance*)**: misura quanto i passaggi recuperati siano puliti e focalizzati rispetto alla richiesta. L'LLM giudice individua quali frasi all'interno dei passaggi servono davvero per rispondere alla domanda:
  $$\text{Pertinenza del contesto} = \frac{\#\,\text{frasi utili nei passaggi}}{\#\,\text{frasi totali nei passaggi recuperati}}$$

### Diagnosticare gli errori di un sistema RAG
Quando un sistema RAG fornisce una risposta sbagliata, guardare solo l'output finale non basta perché l'errore può essere nato in due punti diversi della catena:
1. **Ha sbagliato il retrieval**: la ricerca non ha recuperato i *chunk* giusti (oppure ha portato nel prompt troppo rumore), quindi l'LLM non aveva nel contesto i dati necessari per rispondere. Ce ne accorgiamo da valori bassi di *Recall@$k$* o di *pertinenza del contesto*.
2. **Ha sbagliato l'LLM in generazione**: i passaggi corretti erano presenti nel prompt, ma il modello li ha ignorati, li ha confusi o ha aggiunto dettagli non presenti nelle fonti (*allucinazione*). Ce ne accorgiamo quando il recupero è buono ma calano la *fedeltà* o la *pertinenza della risposta*.

Per capire dove intervenire si combinano quindi tre livelli di controllo: le **metriche sul retrieval** (quando abbiamo un set di test annotato), la **valutazione automatica tramite LLM giudice** (utile per analizzare rapidamente centinaia di risposte) e l'**ispezione manuale a campione** dei passaggi inseriti nel prompt, indispensabile perché anche l'LLM usato come giudice può a sua volta sbagliare valutazione.
# Parte 11 - Limiti del RAG classico, Tool Calling e Agentic RAG

## Domande multi-hop e limiti del RAG classico
Nel RAG classico visto finora viene eseguita **una sola ricerca** prima di generare la risposta. Ma una singola ricerca è sempre sufficiente?
Consideriamo una domanda come:
> *"Quanti abitanti ha la città in cui è nato l'autore de «Il nome della rosa»?"*

Una ricerca unica con questa frase difficilmente troverà un singolo passaggio che contenga già la risposta pronta. Per rispondere occorre concatenare più passaggi logici:
1. cercare chi è l'autore de *Il nome della rosa* $\to$ **Umberto Eco**;
2. cercare in quale città è nato Umberto Eco $\to$ **Alessandria**;
3. cercare quanti abitanti ha Alessandria.

Le richieste di questo tipo, in cui bisogna collegare più informazioni intermedie dove il risultato di una ricerca serve a formulare la successiva, si chiamano domande **multi-hop**. Nel RAG classico a singolo passaggio (*ricerca $\to$ reranking $\to$ prompt $\to$ risposta*) questa catena non può avvenire.

Più in generale, il **RAG classico** presenta tre limiti pratici:
- **Cerca sempre, anche quando non serve**: esegue automaticamente il *retrieval* a ogni messaggio (anche se l'utente scrive *"Ciao"* o chiede di riformulare una frase già presente in chat).
- **Fa una sola ricerca usando la domanda così com'è**: non scompone domande complesse né riformula query scritte male dall'utente, portando spesso a recuperare passaggi poco centrati e a generare risposte lunghe e inconcludenti.
- **Sensibilità al rumore**: se l'unica ricerca recupera passaggi fuori tema o mal ordinati, la qualità della risposta finale peggiora sensibilmente (e il modello non ha modo di fare un secondo tentativo).
## Tool calling e passaggio all'Agentic RAG
Di per sé un LLM sa solo **scrivere token**. Un **tool** (strumento) è una funzione esterna che il modello può chiedere di usare per interagire col mondo esterno, come interrogare un motore di ricerca, eseguire operazioni sul PC tramite terminale o leggere file locali; anche la compattazione automatica della conversazione in Claude quando il contesto si riempie è gestita tramite un tool invocato in background.

L'uso di un tool avviene attraverso un ciclo in quattro passaggi:
1. **Descrizione**: nel contesto iniziale vengono descritti al modello gli strumenti disponibili (nome, cosa fanno e quali parametri accettano), così che l'LLM possa capire quale tool richiamare in base alla richiesta.
2. **Chiamata al tool**: quando decide che gli serve un'informazione o un'azione esterna, il modello genera una richiesta strutturata di invocazione (normalmente nascosta all'utente finale).
3. **Esecuzione**: il software esterno esegue concretamente la funzione richiesta (ad esempio lancia la ricerca) e raccoglie l'output.
4. **Restituzione del risultato**: il risultato ottenuto dal tool viene inserito nel contesto del modello, che lo legge e decide se invocare un altro tool o rispondere all'utente.

Se si dispone già di un motore di ricerca o di un servizio pronto, esporlo all'LLM come *tool* è molto immediato e dà vita al cosiddetto **Agentic RAG**, invece di subire una ricerca fissa a monte, **è il modello stesso a decidere quando cercare, come riscrivere la query e se effettuare più ricerche in sequenza** (risolvendo così le domande *multi-hop* e scartando eventuali risultati inutili per riprovare con termini migliori).
### Costi: RAG classico vs Agentic RAG
Usare un approccio basato su *tool* e agenti non è però sempre la scelta migliore rispetto al RAG classico; poiché il modello ragiona in più turni, riscrive le query, fa più tentativi e rilegge a ogni passo il contesto accumulato, **consuma molti più token ed è più lento**.
In termini pratici, rispetto a una pipeline RAG classica, un sistema *agentic* arriva a richiedere mediamente circa:
- **$3{,}3\times$ token in ingresso**;
- **$1{,}9\times$ token in uscita**;
- **$1{,}5\times$ tempo di risposta**.

Nella progettazione reale, quindi, la soluzione migliore consiste nel **dosare in modo consapevole entrambi gli approcci**, usando il RAG classico per ricerche dirette e veloci e riservando il ciclo *agentic* ai casi più complessi.
## Se i documenti entrano tutti nel contesto, serve ancora la ricerca?
Viste le finestre di contesto attuali da centinaia di migliaia o milioni di token (Parte 7), viene naturale chiedersi se serva ancora la ricerca quando un intero documento può entrare nel prompt. Dipende dal caso d'uso e dalla quantità di dati:
- **Se il documento è contenuto e tutte le pagine servono per rispondere** (ad esempio per riassumere o analizzare per intero un singolo testo): **no**, la ricerca non serve; metterlo direttamente nel contesto è più pratico ed evita la perdita di contesto dovuta al *chunking*.
- **Se la collezione è ampia o servono solo informazioni puntuali**: **sì**, la ricerca resta necessaria. 

Inserire tutto nel contesto a ogni domanda **costa molto di più** in token e tempi di calcolo e riempie il prompt di pagine inutili che peggiorano la risposta.

![[Pasted image 20261214161418.png]]

#### Esempio
Immaginiamo di avere un contratto di 20 pagine da riassumere.
Qui tutte le pagine servono per costruire la risposta.  
Se usassi il RAG, il modello leggerebbe sì e no 2 pagine su 20 e si perderebbe metà delle clausole.  In questo caso fare ricerca è addirittura controproducente: conviene passare direttamente tutto il testo nel prompt, evitando anche di spezzare i concetti a metà col chunking.  

Immaginiamo ora un manuale aziendale da 400 pagine (∼ 250.000 token: entra comunque in una finestra da 1 milione di token!), su cui i dipendenti fanno centinaia di domande puntuali al giorno, la cui risposta sta in mezza pagina (300 token). 
Se invece di usare il RAG si inseriscono tutte le 400 pagine nel prompt a ogni domanda, avremmo tre grossi problemi:
- **Costo spropositato**: a ogni domanda il modello deve rileggere 250.000 token invece dei ∼ 1.500 token che gli passeresti col RAG. Spenderemmo 100+ volte. Tanto in token (e memoria GPU) per una risposta che stava in dieci righe.                                                                                 
- **Lentezza**: far digerire 400 pagine al modello prima che inizi a rispondere richiede molti secondi; cercare in un indice e passargli 5 passaggi richiede invece pochi decimi di secondo. 
- **Peggioramento della risposta** (troppa "spazzatura" nel contesto): se la risposta giusta è di 10 righe ma tu la anneghi in mezzo a 399 pagine che parlano magari di altri sensori simili, l'attenzione del modello si disperde (è lo stesso effetto dell'esperimento del 2023 sui passaggi finiti "nel mezzo"). Il RAG invece gli toglie dagli occhi tutto il rumore e gli lascia solo i paragrafi pertinenti.

>[!WARNING] In sintesi (regola pratica da esame):
> • Testo contenuto che va considerato tutto insieme (riassunto, revisione completa) → diretto nel contesto, niente ricerca.  
> 
 • Collezione grande oppure domande specifiche/ripetute su una piccola parte dei dati →
 serve il RAG, perché risparmia token, risponde molto più in fretta ed evita di distrarre il modello con pagine inutili.


