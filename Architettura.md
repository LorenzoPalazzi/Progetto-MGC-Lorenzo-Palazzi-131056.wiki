# Architettura del Sistema

L'architettura di **Survival RPG** è progettata seguendo il pattern **Model-View-Controller (MVC)**, con l'obiettivo di separare nettamente la logica di dominio e le regole di gioco dall'interfaccia grafica JavaFX e dal meccanismo di persistenza su file.

***
### Applicazione del Pattern MVC

Il sistema è suddiviso in 5 macro-aree con responsabilità ben definite:
```
* model/         → Stato e regole del dominio (NESSUN import javafx.*)
* actions/       → Incapsulamento delle azioni di gioco (Pattern Command, NESSUN import javafx.*)
* controller/    → Orchestrazione: gestione turni, stato partita e coordinamento
* view/          → JavaFX: rendering dell'interfaccia e cattura dell'input utente
* persistence/   → Salvataggio e caricamento dello stato su disco (SaveManager + Gson)
```

### Model
Nel package **`model`** nessuna classe contiene import di `javafx.*`: la logica di dominio è completamente indipendente dall'interfaccia grafica. Il package racchiude tutte le entità fondamentali del gioco, tra cui 
* **`Player`** (gestione dello stato e dei parametri vitali del giocatore), 
* **`Inventory`** (gestione della collezione di oggetti e delle operazioni di aggiunta e rimozione), 
* **`Food`** e **`Water`** (risorse consumabili con i rispettivi valori di ripristino di fame e sete) e l'enumerazione 
* **`Weather`** (definizione delle condizioni meteorologiche e dei relativi effetti sul consumo di risorse).

### View
Nel package **`view`** sono raccolte le classi responsabili della presentazione grafica in **JavaFX**, completamente prive di logica di dominio: 
* **`AppLauncher`** (punto di ingresso dell'applicazione che avvia il runtime JavaFX evitando problemi di risoluzione dei moduli)
* **`GameApp`** (sottoclasse di `javafx.application.Application` che inizializza lo `Stage` principale, coordina il passaggio tra le schermate e collega il **`GameController`** alle viste)
* **`StartMenuView`** (interfaccia del menu iniziale per avviare una nuova partita, caricare un salvataggio o selezionare la modalità di gioco)
* **`GameView`** (schermata principale di gioco che definisce il layout, gestisce gli eventi dei pulsanti e aggiorna gli indicatori visivi leggendo lo stato aggiornato dal controller).

### Controller
Nel package **`controller`** risiede la logica applicativa che funge da intermediario tra il `model` e la `view`, mantenendo i due strati disaccoppiati e privo di qualsiasi import di JavaFX. All'interno del package troviamo due classi:
* **`GameState`** — incapsula l'intero stato corrente della partita (`Player`, `Inventory`, condizioni meteorologiche, giorno corrente e contatore delle azioni), occupandosi della sua inizializzazione ed esponendo i metodi di accesso e aggiornamento utilizzati sia dal controller sia dal sistema di salvataggio.
* **`GameController` (Pattern Facade)** — funge da punto d'accesso unico e semplificato per la `View` (nascondendo la complessità del sottosistema di dominio), gestisce un'istanza di `GameState` e orchestra il flusso di gioco: coordina l'esecuzione delle azioni (`Action`), gestisce l'avanzamento dei turni e dei giorni, verifica le condizioni di vittoria o game over e delega la persistenza su disco al `SaveManager`.

### Actions
Nel package **`actions`** risiedono le classi che incapsulano le singole operazioni eseguibili dal giocatore secondo il pattern **Command** (`Action`, `Eat`, `Drink`, `Fish`, `BuildOars`, `CookingFish`, `CollectWater`, `FishingRod`, `Rest`, `Scavenge`). Logicamente appartiene allo strato di dominio (è anch'esso privo di import `javafx.*`) e agisce direttamente su `Player` e `Inventory`.

### Persistence
Nel package **`persistence`** è isolata la gestione del salvataggio su disco, articolata su due componenti per disaccoppiare il dominio dal formato dei dati: 
* l'interfaccia **`SaveManager`**, che definisce il contratto astratto dichiarando le firme dei metodi per salvare, caricare ed eliminare una partita (`save`, `load`, `deleteSaveFile`)
* la classe concreta **`JsonSaveManager`** che implementa l'interfaccia occupandosi delle operazioni di lettura/scrittura su file (`FileReader`, `FileWriter`, `File`) e configurando l'istanza `Gson` con `ItemAdapter` (approfondito in **[[Persistenza]]**).
***

### Il flusso delle azioni: come dialogano gli stati
```
UTENTE
     │ click / input
     ▼
  VIEW (GameView) ──────chiama──────► CONTROLLER (GameController → GameState)
     ▲                                        │               │
     │                                        │ esegue        │ salva/carica
     │                                        ▼               ▼
     │                              ACTIONS & MODEL      PERSISTENCE
     │                          (Action, Player, Item)  (SaveManager)
     │                                        │
     └────────── aggiorna UI (lettura) ───────┘
```
1. **Input utente:** l'utente clicca su un'azione nella `GameView` (es. *Mangia*, *Pesca* o *Costruisci Remi*).
2. **Delega al Controller:** la `GameView` invoca il metodo corrispondente sul `GameController`.
3. **Esecuzione sul Dominio:** il `GameController` esegue `action.execute(player, inventory)` e aggiorna il `GameState` (avanzamento azioni/turni, consumo risorse in base al `Weather`, verifica vittoria/sconfitta).
4. **Aggiornamento della Vista:** al termine dell'operazione, la `GameView` legge i nuovi valori da `GameState` (`Player` e `Inventory`) e aggiorna barre di stato, elenco oggetti e messaggi a schermo.
***
### Gestione del Game Loop a Turni

Il flusso di Survival RPG è governato da un **ciclo a turni** orchestrato da `GameController` sui dati di `GameState`:

* **Progressione temporale:** ogni azione eseguita incrementa il contatore dei turni (`actionCount`); al raggiungimento della soglia prevista avanza il giorno corrente (`currentDay`) e vengono ricalcolate le condizioni meteorologiche (`Weather`).
* **Impatto dinamico:** `Weather` modula il consumo passivo di fame, sete ed energia di `Player`.
* **Condizioni di terminazione:** ad ogni turno il controller verifica automaticamente sia la sconfitta (esaurimento dei parametri vitali) sia la vittoria (costruzione dei remi tramite `BuildOars`).
***
### I Design Pattern in sintesi

Ogni pattern adottato nel progetto risponde a un'esigenza progettuale precisa. Di seguito la mappa d'insieme con i collegamenti alle pagine di approfondimento:

| Pattern | Dove | Scopo | Approfondimento |
| :--- | :--- | :--- | :--- |
| **Command** | `Action` + 9 azioni concrete (`Eat`, `Drink`, `Fish`, `BuildOars`, ...) | Incapsulare ogni azione del giocatore come oggetto eseguibile e polimorfico | **[[Interfacce e Astrazioni\|Interfacce-e-Astrazioni]]** |
| **Template Method** | `AbstractItem` + sottoclassi (`Food`, `Water`, `Material`) | Condividere attributi comuni (`name`, `weight`) lasciando alle sottoclassi la definizione di `ItemType` | **[[Interfacce e Astrazioni\|Interfacce-e-Astrazioni]]** |
| **Strategy / DIP** | `SaveManager` + `JsonSaveManager` | Disaccoppiare il controller dal formato concreto di salvataggio su disco | **[[Persistenza]]** |
| **Adapter** | `ItemAdapter` (`JsonSerializer`, `JsonDeserializer`) | Gestire la serializzazione e deserializzazione polimorfica degli oggetti (`Item`) in Gson | **[[Persistenza]]** |
| **Facade** | `GameController` + `GameState` | Esporre alla View un'interfaccia semplificata per orchestrare turni, meteo e azioni | `questa pagina` |
