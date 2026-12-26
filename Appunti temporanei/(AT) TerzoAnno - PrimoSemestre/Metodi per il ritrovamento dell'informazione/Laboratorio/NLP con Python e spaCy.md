# Natural Language Processing (NLP) con Python e spaCy

## Introduzione a spaCy e alla Pipeline NLP

**spaCy** è una libreria open-source in Python per il **Natural Language Processing (NLP)** progettata per l'uso pratico e industriale; uno dei suoi principali punti di forza è l'ottimizzazione su CPU (tramite Cython), che consente di eseguire le analisi linguistiche velocemente **senza richiedere necessariamente una GPU**.

Il fulcro dell'analisi è costituito da un **modello linguistico pre-addestrato** scelto tra quelli messi a disposizione dalla libreria. È possibile scegliere se usare un modello più accurato ma più pesante, oppure uno più leggero e veloce ma meno accurato:

- il modello `'sm'` (*small*, es. `en_core_web_sm`) pesa circa **12.8 MB** (non include vettori di parole statici);
- il modello `'lg'` (*large*, es. `en_core_web_lg`) pesa circa **400 MB** (include centinaia di migliaia di *word vectors* pre-addestrati).

```powershell
python -m spacy download en_core_web_sm
```

![[Python_0.png]]

> Installazione del modello *small*.

```powershell
python -m spacy download en_core_web_lg
```

![[Python_1.png]]

> Installazione del modello *large*.

Un altro punto di forza di spaCy è la naturale integrazione con l'ecosistema Python, che rende semplice estendere le classi native e implementare componenti personalizzate.

Una volta scaricato il modello, lo si carica invocando `spacy.load()` e si possono ispezionare i moduli attivi tramite `nlp.pipe_names`:

```python
import spacy

nlp = spacy.load('en_core_web_lg')
nlp.pipe_names
```

Il metodo restituisce una **pipeline** (catena sequenziale di elaborazione) le cui componenti sono:

![[Python_2.png]]

1. `tok2vec`: trasforma ogni token in una rappresentazione vettoriale numerica sensibile al contesto (usata come input dai moduli successivi);
2. `tagger`: predice il POS tag *fine-grained* (`tag_`, standard Penn Treebank, es. `NN`, `VBZ`) di ogni token sfruttando il contesto;
3. `parser`: predice l'analisi sintattica a dipendenze (`dep_`, `head`) e, di conseguenza, individua anche i confini tra le frasi (*sentence segmentation*);
4. `attribute_ruler`: applica regole deterministiche che assegnano o sovrascrivono attributi dei token; in particolare ricava `pos_` (Universal POS) a partire dal `tag_` predetto dal `tagger`;
5. `lemmatizer`: assegna a ogni token il suo `lemma_` (forma base o canonica del dizionario);
6. `ner`: riconosce le entità nominate (*Named Entity Recognition*: persone, organizzazioni, luoghi, date, ecc.) e le salva in `doc.ents`.
## Tokenizzazione
La **tokenizzazione** (suddivisione del testo grezzo in unità elementari dette *token*, come parole e segni di punteggiatura) è un componente speciale che viene **eseguito sempre per primo**, ancora prima dei moduli elencati in `nlp.pipe_names`. Proprio perché è un passaggio preliminare obbligatorio per costruire l'oggetto `Doc`, non compare in `nlp.pipe_names`: lo si dà per **scontato**.

Un primo esempio di tokenizzazione è il seguente:

```python
text = "Hello World!"
doc = nlp(text)

for i, token in enumerate(doc):
    print(f"Token {i}: {token.text}")
```

Alla pipeline `nlp` viene passato un testo grezzo (una stringa) e viene restituito `doc`, un oggetto della classe `Doc` che rappresenta il documento elaborato. Un `Doc` si comporta come una sequenza ordinata di oggetti di classe `Token`, ciascuno arricchito dagli attributi calcolati lungo la pipeline.

Iterando su `doc` possiamo osservare i singoli token (si noti come il punto esclamativo `!` venga separato come token autonomo):

![[Python_3.png]]

> [!WARNING] Tokenizzazione non distruttiva
> Nonostante `doc` sia stato suddiviso e processato, spaCy adotta una **tokenizzazione non distruttiva**: l'oggetto `Doc` conserva sempre tutte le informazioni del testo di partenza (inclusi spazi bianchi e punteggiatura), permettendo di ricostruire esattamente la stringa originale in qualsiasi momento.

È infatti possibile ricostruire il testo originale usando l'attributo `.text_with_ws` di ciascun token, che restituisce il testo del token seguito dall'eventuale spazio bianco adiacente originale:

```python
print("".join([token.text_with_ws for token in doc]))

doc[0].text_with_ws
```

che stamperà:

![[Python_4.png]]

*(Nella seconda riga dell'output si nota `'Hello '` con lo spazio finale preservato, mentre `doc[1].text_with_ws` vale `'World'` senza spazio perché nel testo originale è seguito direttamente da `'!'`).*

### Principali attributi di un `Token`
Ogni oggetto `Token` espone diversi attributi utili per l'analisi linguistica:

- `.text`: la stringa del token così come compare nel testo originale;
- `.i`: l'indice (posizione intera `0, 1, 2, ...`) del token all'interno del `Doc`;
- `.idx`: l'offset in caratteri dell'inizio del token rispetto al testo originale;
- `.lemma_`: il token nella sua forma canonica (quella riportata nel dizionario);
- `.is_punct`: booleano che indica se il token è un segno di punteggiatura;
- `.is_space`: booleano che indica se il token è composto da soli spazi bianchi;
- `.shape_`: pattern che riassume la forma ortografica del token sostituendo le lettere maiuscole con `X`, le minuscole con `x` (fino a un massimo di 4 simboli uguali consecutivi) e le cifre con `d` (es. `"January"` → `"Xxxxx"`, `"12th"` → `"ddxx"`);
- `.pos_`: **Universal POS tag** ([Universal Dependencies POS](https://universaldependencies.org/u/pos/)), che indica la categoria grammaticale generale del token (es. `NOUN`, `VERB`, `ADP`, `PROPN`);
- `.tag_`: **Penn Treebank POS tag** ([Penn Treebank POS](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html)), più specifico rispetto a `.pos_`. Ad esempio, distingue i tempi e le persone verbali (`VBP`, `VBG`, `VB`, `VBZ`) e i sostantivi singolari da quelli plurali (`NN` vs `NNS`).

Ecco un esempio che stampa in forma tabellare gli attributi dei token di una frase:

```python
text = "On January 12th, I am going to eat apples"
doc = nlp(text)

print("text\ti\tidx\tlemma_\tis_punct\tis_space\tshape_\tpos_\ttag_")
print("-" * 80)
for token in doc:
    print("{0}\t{1}\t{2}\t{3}\t\t{4}\t\t{5}\t{6}\t{7}\t{8}".format(
        token.text,
        token.i,
        token.idx,
        token.lemma_,
        token.is_punct,
        token.is_space,
        token.shape_,
        token.pos_,
        token.tag_
    ))
```

che produrrà la tabella:

![[Python_5.png]]
## Sentence Segmentation
La **sentence segmentation** è il processo che individua i confini tra le frasi all'interno di un testo (determinati in spaCy dal dependency `parser`), permettendo di analizzare ciascuna frase singolarmente.

Per accedere alle frasi di un oggetto `Doc` si utilizza l'attributo `.sents`, il quale restituisce un **generatore** di oggetti di classe `Span` (dove uno `Span` rappresenta una porzione contigua di token di un `Doc`, ovvero `doc[start:end]`):

```python
text = "This is a sentence. This is another sentence."
doc = nlp(text)

for i, sent in enumerate(doc.sents):
    print(f"Sentence {i}: {sent}")
```

![[Python_6.png]]

Poiché ogni `Span` è a sua volta una sequenza di oggetti `Token`, da ciascuna frase è possibile ricavare tutte le informazioni dei singoli token viste in precedenza.
## Gestione delle Stopword e Filtraggio dei Token
Come studiato nella parte teorica di Information Retrieval, le **stopword** sono parole funzionali molto frequenti ma a basso contenuto informativo (articoli, preposizioni, pronomi, congiunzioni, verbi ausiliari, come *the, a, is, to, that*). Nella fase di pre-processing è spesso utile rimuoverle (insieme ad altri token non informativi come punteggiatura o spazi) per ridurre il rumore e concentrare l'analisi sui termini semanticamente rilevanti.

Questa scelta rientra nel **feature engineering** (più precisamente nella *feature selection*) durante lo sviluppo di un modello di Machine Learning o di IR, poiché seleziona i segnali su cui l'algoritmo dovrà basarsi.

> [!NOTE] Attenzione al dominio: punteggiatura e stopword nella Sentiment Analysis
> La pulizia del testo **non va mai applicata alla cieca**, ma dipende dal task:
> - **Rischio di correlazioni spurie**: se per puro caso, in un training set sbilanciato, tutte le frasi che parlano di "pizza" contengono una virgola, un modello addestrato senza filtrare la punteggiatura potrebbe imparare erroneamente la regola *"virgola implica pizza"*.
> - **Utilità espressiva della punteggiatura**: al contrario, nella *sentiment analysis* (analisi del tono emotivo e delle opinioni in un testo), la punteggiatura può trasportare informazione cruciale sull'intensità:
>   *"Sono molto felice."* vs *"Sono molto felice!!!!!"*

Per filtrare i token in spaCy si combinano diversi attributi booleani del `Token`:

- `.is_stop`: indica se il token appartiene alla lista delle stopword della lingua;
- `.is_punct`: indica se il token è punteggiatura;
- `.is_alpha`: indica se il token è composto esclusivamente da caratteri alfabetici;
- `.is_digit`: indica se il token è composto da cifre numeriche;
- `.is_space`: indica se il token è uno spazio.

Vediamo un esempio pratico di esclusione delle stopword tramite `.is_stop`:

```python
text = "The movie I saw last night was not that good"
doc = nlp(text)

clean_text = [token.text for token in doc if not token.is_stop]
print("Tokens without stopwords:", clean_text)
```

Lo script produce i seguenti token:

![[Python_7.png]]

Osservando l'output `['movie', 'saw', 'night', 'good']` emergono subito **due problemi legati al contesto**:
1. La negazione **`"not"`** fa parte delle stopword predefinite di spaCy ed è stata **rimossa**, ribaltando il senso della recensione da negativo (*"not that good"*) a apparentemente positivo (`'good'`)!
2. Il verbo **`"saw"`** è rimasto perché non è una stopword generica dell'inglese, ma in un dataset di recensioni cinematografiche (*"I saw a movie"*) è un termine scontato e privo di potere discriminante.

Le stopword non sono quindi universali, ma dipendono dalla lingua e dal dominio applicativo. In spaCy è possibile personalizzare il vocabolario aggiungendo o rimuovendo stopword:

```python
# Aggiunta di una stopword specifica di dominio
nlp.vocab["saw"].is_stop = True

# Rimozione di una stopword fondamentale per preservare le negazioni
nlp.vocab["not"].is_stop = False
```

*(Rieseguendo il filtro dopo questa modifica, l'output diventerà `['movie', 'night', 'not', 'good']`).*
## Lemmatizzazione e Stemming
Come visto nella teoria di IR, **stemming** e **lemmatizzazione** hanno l'obiettivo di ricondurre le varianti flesse o derivate di una parola a una forma comune, riducendo la dimensione del vocabolario:

- **Stemming** → taglia in modo euristico prefissi e suffissi applicando regole fisse per ottenere una radice morfologica (*stem*), che può anche non essere una parola reale del dizionario (es. *"correre"* → *"corr"*, *"studies"* → *"studi"*);
- **Lemmatizzazione** → riconduce la parola alla sua forma grammaticale canonica (*lemma*, voce del dizionario), sfruttando vocabolario e analisi morfosintattica (es. *"correndo"* → *"correre"*, *"studies"* → *"study"*).

La lemmatizzazione è computazionalmente più onerosa dello stemming perché richiede di conoscere il ruolo grammaticale (POS) con cui la parola compare nella frase:

> [!NOTE] Disambiguazione grammaticale nella lemmatizzazione
> In italiano: *"lui **legge**"* (verbo → lemma *leggere*) vs *"la **legge**"* (sostantivo → lemma *legge*). Uno stemmer applicherebbe la stessa regola cieca a entrambe le occorrenze; un lemmatizzatore le distingue grazie al POS tag.
### Lemmatizzazione in spaCy
In spaCy la lemmatizzazione è integrata nativamente nella pipeline tramite l'attributo `.lemma_`:

```python
text = "The studies showed that the mice were running."
doc = nlp(text)

lemmas = [token.lemma_ for token in doc]
print("Lemmas:", lemmas)
```

![[Python_8.png]]

### Stemming con NLTK (`PorterStemmer`)
Lo stemming, invece, **non è supportato nativamente da spaCy** (che privilegia la lemmatizzazione). Per effettuarlo si ricorre alla libreria **Natural Language Toolkit (NLTK)**, che implementa il classico algoritmo di **Porter**.

Una volta installata la libreria:

```powershell
pip install nltk
```

possiamo applicare il `PorterStemmer` agli stessi token del documento precedente:

```python
from nltk.stem import PorterStemmer

stemmer = PorterStemmer()

stems = [stemmer.stem(token.text) for token in doc]
print("Stems:", stems)
```

![[Python_9.png]]

> [!TIP] Confronto diretto sugli output (`Python_8` vs `Python_9`)
> Confrontando i due risultati sulla frase `"The studies showed that the mice were running."` si nota chiaramente la differenza:
> - `'studies'` diventa `'study'` con la lemmatizzazione, mentre viene troncato in `'studi'` dallo stemmer;
> - le forme irregolari `'mice'` (plurale di *mouse*) e `'were'` (passato di *be*) vengono ricondotte correttamente ai lemmi `'mouse'` e `'be'` da spaCy, mentre rimangono invariate (`'mice'`, `'were'`) con il `PorterStemmer`, che opera solo per taglio di suffissi regolari.
## Part-Of-Speech (POS) Tagging
Il **POS tagging** è il processo di analisi grammaticale automatica che assegna a ciascun token la propria categoria morfosintattica (sostantivo, verbo, aggettivo, articolo, preposizione, ecc.), fornendo informazioni essenziali sulle relazioni tra le parole e sul loro significato nel contesto.
>[!TIP] POS
>Nel modo più generico possibile, indica semplicemente la **categoria grammaticale** di una parola: è l'equivalente informatico della classica **analisi grammaticale** che si fa a scuola (sostantivo, verbo, aggettivo, articolo, avverbio, preposizione, ecc.).

Come anticipato, spaCy mette a disposizione due livelli di granularità tramite gli attributi `.pos_` (Universal POS tag, più generico) e `.tag_` (Penn Treebank POS tag, più dettagliato):

```python
text = "The quick brown fox jumps over the lazy dog."
doc = nlp(text)

print([(token.text, token.pos_) for token in doc])
print([(token.text, token.tag_) for token in doc])
```

```text
[('The', 'DET'), ('quick', 'ADJ'), ('brown', 'ADJ'), ('fox', 'PROPN'), ('jumps', 'VERB'), ('over', 'ADP'), ('the', 'DET'), ('lazy', 'ADJ'), ('dog', 'NOUN'), ('.', 'PUNCT')]

[('The', 'DT'), ('quick', 'JJ'), ('brown', 'JJ'), ('fox', 'NNP'), ('jumps', 'VBZ'), ('over', 'IN'), ('the', 'DT'), ('lazy', 'JJ'), ('dog', 'NN'), ('.', '.')]
```

*(Si noti fin da ora un'imprecisione statistica del modello su `'fox'`, etichettato come nome proprio `PROPN`/`NNP` anziché comune `NOUN`/`NN`: vedremo nella sezione sul **Dependency Parsing** come correggerla tramite `attribute_ruler`).*
## Named Entity Recognition (NER)
La **Named Entity Recognition (NER)** è il processo di estrazione di informazioni strutturate da testi non strutturati che consiste nell'individuare e classificare le **entità nominate** (nomi propri di persone, aziende, luoghi, date, importi monetari, percentuali, ecc.), fondamentale in applicazioni come il monitoraggio delle notizie o l'analisi di recensioni.

I modelli inglesi di spaCy riconoscono le seguenti categorie di entità:

- **PERSON**: persone reali o immaginarie;
- **NORP**: nazionalità, gruppi religiosi o politici;
- **FAC**: infrastrutture ed edifici (aeroporti, autostrade, ponti, ecc.);
- **ORG**: aziende, agenzie, istituzioni, testate giornalistiche, ecc.;
- **GPE**: entità geopolitiche (stati, città, regioni);
- **LOC**: località geografiche non geopolitiche (catene montuose, fiumi, mari);
- **PRODUCT**: oggetti fisici, veicoli, alimenti, ecc. (esclusi i servizi);
- **EVENT**: uragani, battaglie, guerre, eventi sportivi con nome proprio;
- **WORK_OF_ART**: titoli di libri, canzoni, opere d'arte;
- **LAW**: documenti normativi e leggi;
- **LANGUAGE**: lingue;
- **DATE**: date o periodi assoluti o relativi;
- **TIME**: indicazioni orarie inferiori al giorno;
- **PERCENT**: percentuali (incluso il simbolo `%`);
- **MONEY**: valori monetari, inclusa l'unità di valuta;
- **QUANTITY**: misurazioni fisiche (peso, distanza, ecc.);
- **ORDINAL**: numeri ordinali (*"first"*, *"second"*, ecc.);
- **CARDINAL**: valori numerici cardinali che non ricadono nelle altre categorie.

L'attributo `doc.ents` restituisce una tupla di oggetti `Span` corrispondenti alle entità rilevate. Di ciascuna entità `ent` possiamo leggere:
- `ent.text`: la stringa dell'entità;
- `ent.label_`: l'etichetta della categoria (es. `DATE`, `GPE`);
- `ent.start_char` ed `ent.end_char`: gli offset di carattere nel testo originale secondo lo *slicing* standard di Python (`text[ent.start_char:ent.end_char]`), dove `start_char` è l'indice del primo carattere (incluso) ed `end_char` è l'indice immediatamente successivo all'ultimo carattere (escluso).

```python
text = "On January 12th, I will be in Rome."
doc = nlp(text)

for ent in doc.ents:
    print(f"Entity text: {ent.text} \t Label: {ent.label_} \t Start index: {ent.start_char}  \t End index: {ent.end_char}")
```

```text
Entity text: January 12th 	 Label: DATE 	 Start index: 3  	 End index: 15
Entity text: Rome 	 Label: GPE 	 Start index: 30  	 End index: 34
```
### Notazione IOB (Inside, Outside, Beginning)
Mentre `doc.ents` raggruppa già le entità multi-parola in oggetti `Span`, a livello di singolo `Token` si usa lo standard **IOB** per indicare se un token appartiene a un'entità e in quale posizione si trova:
- **I** (*Inside*) → indica un token **successivo al primo** all'interno di un'entità composta da più parole (es. `week` in `Next week` → `I-DATE`);
- **O** (*Outside*) → indica che il token **non appartiene** ad alcuna entità.
- **B** (*Beginning*) → indica il **primo** token di un'entità nominata (anche quando l'entità è formata da una sola parola, es. `Madrid` → `B-GPE`);

In spaCy si accede al tag IOB tramite `token.ent_iob_` e al tipo di entità tramite `token.ent_type_`:

```python
text = "Next week I'll be in Madrid."
doc = nlp(text)

iob_tagged = [
    (
        token.text,
        token.tag_,
        "{0}-{1}".format(token.ent_iob_, token.ent_type_) if token.ent_iob_ != 'O' else token.ent_iob_
    ) for token in doc
]
print(iob_tagged)
```

```text
[('Next', 'JJ', 'B-DATE'), ('week', 'NN', 'I-DATE'), ('I', 'PRP', 'O'), ("'ll", 'MD', 'O'), ('be', 'VB', 'O'), ('in', 'IN', 'O'), ('Madrid', 'NNP', 'B-GPE'), ('.', '.', 'O')]
```

### Visualizzazione grafica con `displaCy`
Ogni modello di spaCy riconosce specifici tipi di entità. Per ispezionare visivamente le entità o le relazioni sintattiche in un testo, spaCy include il modulo grafico **displaCy**:

- `displacy.render(...)`: funzione che genera la visualizzazione;
- `doc`: l'oggetto `Doc` elaborato;
- `style='ent'`: evidenzia nel testo le entità nominate con le relative etichette colorate;
- `jupyter=True`: renderizza l'output direttamente all'interno di una cella Jupyter Notebook.

```python
from spacy import displacy

text = "I just bought 2 shares at 9 a.m. because the stock went up 30% in just 2 days, according to the WSJ"
doc = nlp(text)

displacy.render(doc, style='ent', jupyter=True)
```

![[Python_10.png]]

## Estrazione dei Noun Chunk
Si definisce **noun chunk** (sintagma nominale base) un gruppo di parole che gravita attorno a un sostantivo principale, comprendendo tipicamente articoli, aggettivi o altri sostantivi modificatori (es. *"an interesting piece"*, *"large language models"*).

L'attributo `doc.noun_chunks` permette di iterare sui noun chunk riconosciuti nel documento (restituiti come oggetti `Span`). Di ciascun chunk possiamo estrarre:
- `chunk.text`: l'intero sintagma nominale;
- `chunk.root.text`: la parola **radice** del sintagma, ovvero il sostantivo principale da cui dipendono gli altri modificatori del gruppo.

```python
text = "Wall Street Journal just published an interesting piece on large language models"
doc = nlp(text)

for chunk in doc.noun_chunks:
    print(chunk.text)
    print(f"Root: {chunk.root.text} \n")
```

![[Python_11.png]]
## Dependency Parsing
Il **dependency parsing** è l'analisi sintattica a dipendenze (analoga all'analisi logica) che individua le relazioni grammaticali tra le parole di una frase (es. soggetto, verbo principale, complemento). Ogni frase viene strutturata come un **albero orientato** in cui ogni token dipende da un singolo token reggente detto **head**, ad eccezione del verbo/elemento principale della frase (`ROOT`), che ha come `head` se stesso.

Gli attributi principali di `Token` per ispezionare l'albero delle dipendenze sono:

- `token.head.text`: il testo della *head* (la parola reggente da cui il token corrente dipende);
- `token.dep_`: l'etichetta della relazione di dipendenza che lega il token alla sua *head*;
- `token.head.tag_`: il POS tag (Penn Treebank) della *head*.

```python
text = "The quick brown fox jumps over the lazy dog."
doc = nlp(text)

for token in doc:
    print("{0}/{1} <--{2}-- {3}/{4}".format(
        token.text, token.tag_, token.dep_, token.head.text, token.head.tag_))
```

![[Python_12.png]]

Legenda delle etichette presenti nell'esempio:

**Part-of-Speech Tags** `(token.tag_)`
- `DT` → Determiner (articolo/determinante)
- `JJ` → Adjective (aggettivo)
- `NNP` → Proper noun, singular (nome proprio singolare)
- `NN` → Noun, singular or mass (nome comune singolare)
- `VBZ` → Verb, 3rd person singular present (verbo alla 3ª persona singolare presente)
- `IN` → Preposition or subordinating conjunction (preposizione o congiunzione subordinante)
- `.` → Punctuation mark, sentence closer (punteggiatura di fine frase)

**Dependency Labels** `(token.dep_)`
- `det` → Determiner (articolo legato al sostantivo)
- `amod` → Adjectival modifier (aggettivo che modifica il sostantivo)
- `nsubj` → Nominal subject (soggetto nominale del verbo)
- `ROOT` → Radice sintattica dell'intera frase (`jumps`, la cui head punta a se stesso)
- `prep` → Prepositional modifier (modificatore preposizionale retto dal verbo)
- `pobj` → Object of preposition (complemento oggetto retto dalla preposizione `over`)
- `punct` → Punctuation (punteggiatura)

Anche per il dependency parsing è possibile ottenere una rappresentazione grafica dell'albero con **displaCy** impostando `style='dep'` (nel grafico gli archi partono dalla *head* e puntano verso il token dipendente):

```python
from spacy import displacy

text = "The quick brown fox jumps over the lazy dog."
doc = nlp(text)

displacy.render(doc, style='dep', jupyter=True)
```

![[Python_13.png]]

### Correzione di errori del modello tramite `attribute_ruler`
Osservando l'output (`fox/NNP` e `PROPN` nel grafico), si nota un errore del modello statistico: nella frase *"The quick brown fox..."*, la parola *fox* non è un nome proprio (`NNP` / `PROPN`), bensì un nome comune (`NN` / `NOUN`).

Possiamo correggere questo comportamento aggiungendo una regola deterministica al componente `attribute_ruler` della pipeline, dicendogli di rimappare `fox` a `TAG="NN"` e `POS="NOUN"` ogni volta che viene erroneamente etichettato come `NNP`:

```python
ruler = nlp.get_pipe("attribute_ruler")

patterns = [[{"TEXT": "fox", "TAG": "NNP"}]]
attrs = {"TAG": "NN", "POS": "NOUN"}
ruler.add(patterns=patterns, attrs=attrs)

# Rieseguendo nlp(text), l'attribute_ruler applicherà la correzione sul nuovo Doc
doc = nlp(text)
```
## Sentiment Analysis con VADER
La **sentiment analysis** è una tecnica di NLP volta a identificare e quantificare l'orientamento emotivo (positivo, negativo o neutro) e l'intensità delle opinioni espresse in un testo.

Poiché spaCy non include nativamente un analizzatore di sentiment predefinito, si affianca spesso la libreria **VADER** (*Valence Aware Dictionary and sEntiment Reasoner*), uno strumento basato su lessico e regole euristiche particolarmente efficace su recensioni e testi brevi in lingua inglese:

```powershell
pip install vaderSentiment==3.3.2
```

Vediamo un primo esempio applicando VADER a una recensione composta da due frasi di polarità opposta:

```python
from vaderSentiment.vaderSentiment import SentimentIntensityAnalyzer

sentiment_analyzer = SentimentIntensityAnalyzer()

text = "The product quality is excellent, it is a really good product. Unfortunately, I'm disappointed because the delivery was very slow."
sentiment = sentiment_analyzer.polarity_scores(text)

print("Sentiment Analysis:", sentiment)
```

![[Python_14.png]]

Il dizionario restituito da `polarity_scores()` contiene quattro metriche:
- **`neg`**, **`neu`** e **`pos`** (ciascuna nel range `[0, 1]`, con somma pari a `1.0`): indicano la proporzione del testo che esprime rispettivamente valenza negativa, neutra o positiva (un `neu` elevato indica che molte parole sono puramente descrittive/funzionali e prive di carica emotiva);
- **`compound`** (nel range `[-1, 1]`): è lo score complessivo normalizzato che sintetizza il sentiment dell'intero testo (tipicamente `>= 0.05` positivo, `<= -0.05` negativo, altrimenti neutro).

> [!NOTE] Perché combinare spaCy e VADER a livello di singola frase?
> Analizzando l'intera recensione in blocco (`Python_14`), il giudizio entusiasta sul prodotto e quello negativo sulla spedizione si compensano, producendo un `compound` complessivo debolmente positivo (`0.2799`) che nasconde il problema della consegna.
> Sfruttando la *sentence segmentation* di spaCy (`doc.sents`) e calcolando il sentimento frase per frase, riusciamo invece a isolare con precisione i due aspetti!

```python
doc = nlp(text)

for sent in doc.sents:
    sent_sentiment = sentiment_analyzer.polarity_scores(sent.text)
    print(f"Sentiment for '{sent.text}': {sent_sentiment}")
```

![[Python_15.png]]

*(Ora la prima frase sul prodotto risulta nettamente positiva con `compound: 0.7841`, mentre la seconda sulla consegna risulta nettamente negativa con `compound: -0.6705`).*
## Estensioni e Componenti Custom in spaCy
spaCy permette di integrare logiche esterne, oltre alle logiche standard di `.pos_`, `.lemma_`, ecc..., (*custom behaviour*) direttamente nei propri oggetti (`Doc`, `Span`, `Token`) secondo due modalità principali: tramite **attributi di estensione con *getter*** oppure tramite **componenti aggiuntive della pipeline**.
### 1. Attributi di estensione su `Span` (esempio con Sentiment Analysis)
Vogliamo fare in modo che ogni frase (`Span`) restituita da `doc.sents` possieda direttamente un attributo personalizzato per calcolare la propria polarità.
Immagina di attaccare un pulsante a ogni frase (`Span`): finché non lo premi, non succede nulla. Quando lo premi, calcola il risultato al momento.

Verifichiamo anzitutto con `next(doc.sents)` che ogni frase è un oggetto `Span`, definiamo la funzione *getter* `compute_sentiment_scores` e registriamo l'estensione `'sentiment_score'` sulla classe `Span` tramite `Span.set_extension()`:

```python
first_sent = next(doc.sents)
print(type(first_sent))  # <class 'spacy.tokens.span.Span'>

def compute_sentiment_scores(sent):
    return sentiment_analyzer.polarity_scores(sent.text)

from spacy.tokens import Span
Span.set_extension('sentiment_score', getter=compute_sentiment_scores, force=True)

doc = nlp(text)
for sent in doc.sents:
    print(f"Sentiment for '{sent.text}': {sent._.sentiment_score}")
```

![[Python_16.png|700]]

- Tutti gli attributi custom registrati dall'utente vengono letti tramite il namespace speciale **`._.`** (es. `sent._.sentiment_score`), così da evitare conflitti di nome con gli attributi nativi di spaCy.
- Il parametro `force=True` consente di sovrascrivere la definizione dell'estensione qualora il codice venga rieseguito più volte (ad esempio nella stessa sessione di un notebook).
### 2. Componenti Custom della Pipeline (esempio con WordNet)
Possiamo anche incapsulare una funzionalità esterna in un vero e proprio **componente aggiuntivo** della pipeline `nlp` di spaCy. Realizziamo ad esempio una componente che arricchisca ogni token con la propria definizione da dizionario tramite **WordNet**.

**WordNet** è un grande database lessicale per la lingua inglese che raggruppa le parole in insiemi di sinonimi detti **synset** (*synonym set*), ciascuno dei quali esprime uno specifico concetto ed è corredato da una definizione e da relazioni semantiche con altri synset.

Per prima cosa importiamo i moduli necessari e scarichiamo la risorsa WordNet tramite NLTK:

```python
import nltk
from nltk.corpus import wordnet as wn
from spacy.tokens import Token
from spacy.language import Language

nltk.download('wordnet')
```

Per cercare i synset corretti di una parola in WordNet occorre specificarne la categoria grammaticale (POS). Tuttavia, a differenza dei tag dettagliati di Penn Treebank usati in `token.tag_`, **WordNet contempla solo 4 macro-categorie lessicali aperte**:
- `'n'` (*Noun* — sostantivi, i cui tag Penn Treebank iniziano per `'N'`: `NN`, `NNS`, `NNP`, `NNPS`);
- `'v'` (*Verb* — verbi, i cui tag iniziano per `'V'`: `VB`, `VBD`, `VBG`, `VBN`, `VBP`, `VBZ`);
- `'a'` (*Adjective* — aggettivi, i cui tag iniziano per `'J'`: `JJ`, `JJR`, `JJS`);
- `'r'` (*Adverb* — avverbi, i cui tag iniziano per `'R'`: `RB`, `RBR`, `RBS`).

Le parole funzionali a classe chiusa (articoli, pronomi, preposizioni) e la punteggiatura non sono presenti in WordNet. Scriviamo quindi una funzione di mappatura da Penn Treebank a WordNet:

```python
# Function to map Penn Treebank POS tags to WordNet POS tags
def penn_to_wordnet(tag):
    if tag.startswith('N'):
        return 'n'  # Noun
    elif tag.startswith('V'):
        return 'v'  # Verb
    elif tag.startswith('J'):
        return 'a'  # Adjective
    elif tag.startswith('R'):
        return 'r'  # Adverb
    return None  # No matching WordNet POS (es. pronomi, articoli, preposizioni, punteggiatura)
```

Testiamo preliminarmente la logica su una frase semplice, cercando per ogni token compatibile il primo synset disponibile (`synsets[0]`) associato al suo `lemma_` e al suo POS convertito:

```python
text = "I love dogs"
doc = nlp(text)

for token in doc:
    # Convert spaCy's POS tag to WordNet POS tag
    wn_pos = penn_to_wordnet(token.tag_)
    if wn_pos is None:
        continue  # Skip tokens with incompatible POS tags (es. "I" -> PRP)
    # Get the first WordNet synset (if available)
    synsets = wn.synsets(token.lemma_, wn_pos)
    if synsets:
        synset = synsets[0]  # Use the first synset
        definition = synset.definition(lang="eng")
        print(f"Token: {token.lemma_}\nDefinition: {definition}\n")
```

![[Python_17.png]]

*(Il pronome `"I"` ha tag `PRP`, quindi `penn_to_wordnet` restituisce `None` e viene saltato; vengono invece estratte le definizioni del verbo `love` e del sostantivo `dog`).*

Trasformiamo ora questa logica in un componente riutilizzabile della pipeline definendo la classe `WordnetDefinition`:
- nel costruttore `__init__` registra sull'oggetto `Token` l'attributo custom `definition` (con valore predefinito `default=None`);
- nel metodo `__call__(self, doc)` — invocato automaticamente da spaCy quando il documento attraversa la pipeline — scorre i token del `Doc`, calcola la definizione per quelli compatibili, la memorizza in `token._.definition` e restituisce il `doc` arricchito.

```python
# Custom spaCy pipeline component to add WordNet synsets
class WordnetDefinition:
    def __init__(self, nlp):
        # Add a custom attribute 'definition' to spaCy's Token object
        Token.set_extension('definition', default=None, force=True)

    def __call__(self, doc):
        for token in doc:
            # Convert spaCy's POS tag to WordNet POS tag
            wn_pos = penn_to_wordnet(token.tag_)
            if wn_pos is None:
                continue  # Skip tokens with incompatible POS tags
            # Get the first WordNet synset (if available)
            synsets = wn.synsets(token.lemma_, wn_pos)
            if synsets:
                synset = synsets[0]  # Use the first synset
                token._.definition = synset.definition(lang="eng")  # Get the definition in English
        return doc
```

Affinché spaCy sappia come istanziare questa classe quando la richiamiamo per nome con `nlp.add_pipe(...)`, dobbiamo registrarla tramite il decoratore `@Language.factory`:

```python
# Register the pipeline component in spaCy
# This is the function that spaCy calls when you add the "wordnet_definition" component to a pipeline
@Language.factory("wordnet_definition")
def create_wordnet_definition_component(nlp, name):
    return WordnetDefinition(nlp)
```

Quando lanci `doc = nlp(text)`, il testo attraversa una catena di montaggio formata da vari moduli in sequenza (prima il _tagger_ per l'analisi grammaticale, poi il _lemmatizer_ per la forma base, ecc.). Qui stai costruendo un **nuovo modulo** da agganciare in fondo a questa catena.

Aggiungiamo ora il componente **in coda** alla pipeline (`last=True` è fondamentale perché `WordnetDefinition` dipende da `token.tag_` e `token.lemma_`, che devono essere già stati calcolati dai moduli `tagger` e `lemmatizer` precedenti):

```python
print("Prima di aggiungere componente custom:")
print(nlp.pipe_names)

print("\nDopo aver aggiunto componente custom:")
nlp.add_pipe("wordnet_definition", last=True)
print(nlp.pipe_names)
```

![[Python_18.png]]

Testiamo infine la pipeline completa su una nuova frase:

```python
text = "Paris is the awesome capital of France."
doc = nlp(text)

for token in doc:
    print(f"Token: {token.lemma_}\nDefinition: {token._.definition}\n")
```

![[Python_19.png]]

> [!WARNING] Osservazione sull'output: limite di `synsets[0]` e Polisemia
> Osservando `Python_19` si notano due aspetti importanti:
> 1. I token funzionali `the` (`DT`), `of` (`IN`) e `.` (`.`) non appartengono alle 4 categorie di WordNet e conservano quindi il valore di default `Definition: None`.
> 2. Per la parola **`capital`**, viene restituita la definizione *"assets available for use in the production of further assets"* (**capitale finanziario**) anziché *"capitale di uno Stato"*! Questo accade perché il POS tag restringe la ricerca ai soli sostantivi (`'n'`), ma una stessa parola con lo stesso POS può avere più significati (**polisemia**): prendendo ingenuamente `synsets[0]` selezioniamo sempre il senso più frequente in WordNet senza tenere conto del contesto semantico della frase (problema noto come **Word Sense Disambiguation - WSD**).
### Confronto architetturale: Estensione con *Getter* (Lazy) vs Componente di Pipeline (Eager)
Qual è il vantaggio di creare un componente di pipeline rispetto a un semplice attributo con *getter* come fatto per la sentiment analysis?

- **Estensione con *getter* (`Span.set_extension(..., getter=...)`) → Computazione *Lazy* (su richiesta)**:
  il valore **non viene salvato** in memoria e la funzione viene **ricalcolata da zero ogni volta** che si accede all'attributo (`sent._.sentiment_score`). È la scelta ideale quando l'attributo serve solo occasionalmente su pochi token o frasi selezionate, evitando calcoli inutili sul resto del documento.
- **Componente della pipeline (`nlp.add_pipe(...)`) → Computazione *Eager* (anticipata)**:
  il calcolo viene eseguito **automaticamente una sola volta** su tutto il documento nel momento in cui si invoca `nlp(text)` e il risultato resta **memorizzato** nell'attributo (`token._.definition`). È la scelta migliore quando il valore va letto ripetutamente per molti o tutti i token/frasi del testo; inoltre, essendo integrato nella pipeline, può sfruttare l'elaborazione batch e la parallelizzazione su grandi collezioni di documenti (`nlp.pipe(texts, n_process=...)`).
![[Pasted image 20261213190951.png]]