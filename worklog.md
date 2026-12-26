# Worklog 
Worklog che integra il Data Menagement Plan per il progetto d'esame in _Informatica dei Beni Culturali/ Digital Umanity_.

Il progetto è stato svolto singolarmente da **Ilaria Bucci**, matr. n. 0001222090, laurea magistrale in Beni archeologici, artistici e del paesaggio, curriculum: storico-artistico.

Last updated: 26-12-2026

### 01-12-26
- creazione del mio _repository_ per i file del mio progetto d'esame basato sul template GitHub template repository for CollectionBuilder.
- compilazione del file _README.md_ che verrà aggiornato man mano.
- creazione del _worklog.md_ per tracciare le tappe di progettazione del mio prototipo digitale ogni volta.

Ho deciso di fare il mio prototipo digitale sulla **moda** inteso come _collezione di immagini_, contenute in riviste di moda, che riguardano il modo di vestirsi.

Il nome del progetto è: **Le immagini della moda**

La domanda di ricerca è: **_Come cambia la rappresentazione degli abiti nelle fotografie e nelle illustrazioni delle riviste italiane di DEA e LIDEL nel Novecento?_** 

L'idea è nata perchè, durante il laboratorio di moda del mio corso di laurea magistrale, è stato detto che non esiste un vero e proprio catalogo specifico sulle immagini della moda per lo studio e la ricerca. Ho pensato potesse essere utile permettere ai ricercatori di avere una visione _diretta, semplice e veloce_ solo sulle immagini, prelevate dalla riviste, della moda senza doverle andare a ricercare sfogliando ogni singola pagina della rivista presa in esame, sia dal vivo che dal digitale. (l'immagine riporta informazioni di dove è stata prelevata, cioè l'anagrafica della rivista, quindi la ricerca è completa e si può risalire alla fonte).

(Altre possibili domande di ricerca a cui è utile il mio prototipo digitale: come si evolve lo stile? come cambia la visione della figura femminile nella moda? è possibile confrontare illustrazioni di artisti con le fotografie?). 

Ipoteticamente il progetto potrebbe essere ampliato anche con riviste dell'Ottocento e con altre riviste del Novecento italiano. Nel mio caso mi sono focalizzata solo sulle riviste Dea e Lidel, come caso specifico.

**L'oggetto di ricerca**: 25 immagini che mostrano solo la moda di vestirsi o indossare un abito. Tutto ciò che è pubblicità di altri oggetti o informazioni varie all'interno della rivista non viene contata perchè la ricerca è specifica solo sulla moda e deve saper selezionare l'oggetto di interesse.
- formato:.jpeg
- volume: 7,07 MB

- aggiunta del file **'LICENSE'** nel mio repository per il progetto d'esame selezionando CC0 1.0 Universal. Tutti possono avere libero accesso al mio progetto e i suoi dati essendo che nelle sorgenti da cui le ho prelevate sono ad accesso ed uso libero.
- aggiunta riferimento ai diritti e licenze nel mio file README e scelto per i _metadata_ il CC0 (Public Domain).

### 10-12-26
- creazione della _moda_metadati (csv)_ in confronto con il Dublin Core su google sheets.
1. ho scaricato la tabella 'Metadata template' di CollectionBuilder su google sheet
2. ho selezionato i metadati di interesse sull'immagine, confrontando con i metadati nel google sheets template di CollectionBuilder (obbligatori) e spiegando i rispettivi valori per chiarire la tabella dei dati
3. ho escluso il metadato "lenguage" perchè il mio prototipo è solo sullo studio di immagini di riviste italiane, quindi la lingua è per tutte l'italiano
4. per il _subject_id_ ho scelto Wikidata perchè Nuovo Soggettario mi trovava meno risultati rispetto a _tema_id_ dove ho scelto di usare quest'ultimo

- creazione della _moda_dati (csv)_ su modello della tabella dei metadati e del template di CollectionBuilder.
- RIGHTS DOCUMENTATION: ho verificato di poter usare liberamente i dati e le immagini per il mio progetto tutti presi da AMS Historica e dal sito della Biblioteca Nazionale Centrale di Roma, ed entrambe hanno l'uso libero dei dati CC0, ed io ho citato nella tabella dei dati in _source_ l'URL della fonte da cui ho preso i materiali ed in _relation_ l'URL del proprietario per citarne l'attribuzione:
- **AMSHistorica**: [libero accesso ed utilizzo]  (https://historica.unibo.it/info/end-user-agreement)
- **Biblioteca Nazionale Centrale di Roma**: [libero accesso ed utilizzo ma citando attribuzione] (http://digitale.bnc.roma.sbn.it/tecadigitale/licenzeuso)

   L'attribuzione di ogni singolo oggetto digitale l'ho citata nella tabella con le colonne _source_, _relation_ e _rights_ 
- per le rispettive immagini della moda ho riempito i campi con i valori corrispondenti alle colonne:
1. per i campi in cui il valore non è conosciuto ho inserito N/A (not avaiable). Purtroppo anche se le riviste sono moderne non è possibile sempre avere accesso a tutti i dati e mancando una catalogazione non sono riuscita a verificarne altri
2. per i campi nella colonna _colore_ il valore B/N significa 'bianco e nero' per le immagini non a colori


### 14-12-26
- Ho aggiunto il file 'About.md' con la descrizione del mio sito: la domanda di ricerca e a cosa serve, specificate anche in questo file.
- Ho aggiunto e sistemato le varie parti del README.md che danno le informazioni sul mio progetto.
- Ho corretto la due tabelle di dati e metadati aggiungendo/correggendo i campi obbligatori per Collectionbuilder, in seguito delle indicazioni della lezione 12: _filename_ e _format_. Gli altri li avevo già inseriti

### 15-12-26
Aggiunta del _IA disclosure_ nel file READ.ME per specificare la realizzazione autonoma e senza il supporto dell'IA per la progettazione del protitopo digitale.

Ho deciso di non impiegare l'uso dell'IA, perchè i dati erano già tutti disponibili: ho dovuto fare un lavoro di ricerca delle informazioni (dati) dopo aver stabilito di cosa avevo bisogno e come/dove cercarlo (metadati) ma la ricerca è ciò che so fare dalla mia formazione nella laurea triennale e perfezionata durante questa laurea magistrale. Per quanto riguarda la formulazione del progetto ho seguito le direttive fornite dal Professore nelle lezioni e le istruzioni di Collectionbuilder. Per realizzare le tabelle e il diagramma E/R tanta revisione e pazienza.

### 19-12-26
- ho scaricato e importato il file **mini_dmp.md** su Github e ho compilato la tabella
- ho raccolto le immagini in formato .jpeg e le ho caricate in _objects_

### 20-12-2026
- ho creato su draw.io il **Diagramma E/R** con le relazioni dei degli attributi dei miei dati e l'ho caricato nel mio repository
  
### 26-12-26
- ho scaricato e importato il file **moda_metadati.csv** su GitHub nel repository
- ho scaricato e importato il file **moda_dati.csv** su GitHub in _data. La tabella è stata controllata su Openrefine.
- ho collegato la tabella Moda_dati.csv nel file _config.yml e cambiato i vari parametri per le intestazioni del sito
- ho modificato le colonne in _data/config-metadata.csv per aggiungere quelle personali
- ho cambiato la foto del banner del sito in theme.yml, featured_image: IMG014
- ho creato il mio sito: settings, pages, main e roots, save. Link:  https://ilari03.github.io/progetto_repository/
- creazione e aggiunta del DOI del mio Zenodo record nel README.md

Le tabelle, prima e durante la progettazione, sono state conservate sul mio account di goggle drive, così come il diagramma E/R, mentre le immagini nella cartella sul mio computer 'foto per progetto'.
