# Dichiarazione sull'Uso dell'AI
Per lo sviluppo del progetto ho usato **Gemini**. L'intelligenza artificiale è stata utilizzata esclusivamente come **strumento di supporto, revisione e confronto tecnico**. Tutte le scelte progettuali, l'implementazione delle classi, i test funzionali e la validazione finale del codice sono stati svolti e verificati personalmente dall'autore del progetto. 
Ho usato l'AI principalmente per i seguenti scopi.
***

### Come tutor
L'utilizzo principale è stato di tipo didattico: partendo da dubbi concreti emersi durante lo sviluppo, ho usato Gemini per capire come applicare al mio dominio i principi **SOLID**, la separazione **MVC** e i design pattern (come *Command* per le azioni di gioco, *Template Method* per `AbstractItem` e *Facade* per `GameController`), trasformando concetti teorici del corso in scelte progettuali pulite.
***
### Generazione Test JUnit 5 
Ho utilizzato l'IA come acceleratore per impostare la suite di test unitari con **JUnit 5** dedicata alla verifica della logica di dominio (`Player`, `Inventory`, `GameController` e le varie implementazioni di `Action`). L'assistente mi ha aiutato a strutturare rapidamente i casi di test per controllare i limiti dei parametri vitali (`Math.clamp`), le condizioni di sconfitta, la gestione dell'inventario e il sollevamento delle eccezioni (`IllegalArgumentException` e `IllegalStateException`) in assenza di risorse o energia, mentre ho provveduto personalmente a rivedere, eseguire e completare le asserzioni.
***
### Approfondimento di librerie esterne
Poiché alcune librerie necessarie al progetto non erano state approfondite nel dettaglio a lezione, ho utilizzato l'IA per studiarne il funzionamento e le API principali. In particolare, l'approfondimento ha riguardato la libreria **Gson** per la persistenza su file JSON e l'uso delle interfacce `JsonSerializer` e `JsonDeserializer`, indispensabili per scrivere `ItemAdapter` e preservare il tipo concreto delle sottoclassi di `Item` (`Food`, `Water`, `Material`) tra salvataggio e caricamento.
***
### Supporto sviluppo parte grafica
Per la realizzazione dell'interfaccia utente in **JavaFX** (`StartMenuView` e `GameView`), ho sfruttato l'IA per orientarmi nell'organizzazione dei layout, nella gestione dei componenti grafici (colore dinamico delle barre, posizionamento dei bottoni) e nel collegamento tra i pulsanti della UI e i metodi esposti da `GameController`, assicurandomi che nessuna dipendenza `javafx.*` contaminasse i package del modello o della persistenza.
***
### Debugging
Durante lo sviluppo e l'esecuzione dell'applicazione ho impiegato l'IA per interpretare alcuni stack trace ed errori di configurazione, ragionando poi autonomamente sulla causa e sulla soluzione nel codice. 
> Tra i casi principali rientrano: 
> * la risoluzione dell'errore di avvio del runtime JavaFX tramite Gradle — risolta introducendo una semplice classe d'ingresso `AppLauncher` (che non estende `Application`) separata da `GameApp` 
> * l'analisi delle eccezioni legate alla deserializzazione polimorfica di `List<Item>` prima dell'introduzione di `ItemAdapter`.