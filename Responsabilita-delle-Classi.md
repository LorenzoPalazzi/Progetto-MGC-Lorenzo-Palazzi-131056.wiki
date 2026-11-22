# Responsabilità delle Classi

In **Survival RPG**, ogni classe è progettata attorno a un unico compito ben definito e con metodi coerenti al proprio ruolo, applicando in modo pratico il **Single Responsibility Principle (SRP)**.

> *Per la descrizione dei contratti astratti (`Item`, `Action`, `SaveManager`) si rimanda a **[[Interfacce-e-Astrazioni]]**, mentre il funzionamento del salvataggio su file è approfondito in **[[Persistenza]]***.

## Le responsabilità individuate nel dominio

Requisito fondamentale per la creazione di un buon progetto è distinguere i compiti necessari al funzionamento del gioco, assegnandoli a componenti separati anziché concentrarli in poche classi tuttofare:

* **Gestire i parametri vitali e la sopravvivenza** (`Player`)
* **Custodire e proteggere gli oggetti posseduti** (`Inventory`)
* **Rappresentare le categorie di oggetti e i loro valori** (`AbstractItem`, `Food`, `Water`, `Material`)
* **Incapsulare le singole azioni e regole di crafting** (`Action` e le 9 implementazioni concrete)
* **Mantenere lo stato corrente della partita** (`GameState`)
* **Orchestrare turni, meteo e fine partita** (`GameController`)
* **Convertire gli oggetti in JSON e gestire i file su disco** (`ItemAdapter`, `JsonSaveManager`)
* **Presentare lo stato a schermo e raccogliere i comandi** (`StartMenuView`, `GameView`, `GameApp`)

## Il caso emblematico: `Player` NON è una classe **tuttofare**

Anziché progettare una classe `Player` monolitica che gestisce contemporaneamente statistiche, inventario, meteo e salvataggi, `Player` è stato mantenuto snello e focalizzato esclusivamente sullo **stato fisiologico del naufrago**, collaborando con componenti specializzati:

| Classe | Unica responsabilità | Metodi coerenti |
| :--- | :--- | :--- |
| **`Player`** | Gestire salute, fame, sete, energia e condizioni di morte nell'intervallo `[0, 100]` | `isAlive()`, `isDead()`, `consumeResorces()`, `updateStats()`, `reduceEnergy()`, `reduceHunger()`, `reduceThirst()`, `addEnergy()` |
| **`Inventory`** | Custodire gli oggetti del giocatore proteggendo la lista interna | `addItem()`, `removeItem()`, `hasItem()`, `getItems()` |
| **`Action` (implementazioni)** | Eseguire una singola operazione verificando prerequisiti, costi ed effetti | `execute(Player, Inventory)`, `getName()` |
| **`GameState`** | Raccogliere lo stato complessivo della sessione (giocatore, inventario, giorno, meteo) | `getPlayer()`, `getInventory()`, `getCurrentDay()`, `advanceDay()`, `getCurrentWeather()`, `incrementActionCount()` |
| **`GameController`** | Coordinare l'esecuzione delle azioni, il cambio turno e il controllo di *Game Over* | `performAction()`, `nextTurn()`, `checkGameOver()`, `getGameState()` |

---
## Responsabilità per package

### Package radice (`it.unicam.cs.mpgc.rpg131056`) — avvio testuale

Contiene l'entry point da console dedicato ai test funzionali in isolamento, completamente privo di dipendenze grafiche:

| Classe | Responsabilità | Metodi principali |
| :--- | :--- | :--- |
| **`Main`** | Entry point da riga di comando per verificare il funzionamento del motore di gioco (`GameController` e `Player`) senza interfaccia grafica | `main(String[])` |

---

### `model` — entità di dominio, risorse e adattamento dati

Contiene le regole del dominio e le strutture dati, completamente prive di dipendenze da `javafx.*`:

| Classe / Enum | Responsabilità | Metodi principali |
| :--- | :--- | :--- |
| **`Player`** | Gestire i quattro parametri vitali, il loro vincolo tramite `Math.clamp` e la verifica della morte | `isAlive()`, `isDead()`, `updateStats()`, `consumeResorces()`, `increaseHunger()`, `increaseThirst()` |
| **`Inventory`** | Gestire la collezione polimorfica `List<Item>` restituendo copie difensive | `addItem()`, `removeItem()`, `hasItem()`, `getItems()` |
| **`AbstractItem`** | Centralizzare nome, peso e controlli di validazione comuni a tutti gli oggetti | `getName()`, `getWeight()` |
| **`Food`** | Rappresentare un alimento e il relativo potere saziante | `getType()`, `getHungerRestore()` |
| **`Water`** | Rappresentare una riserva d'acqua e il relativo potere dissetante | `getType()`, `getThirstRestore()` |
| **`Material`** | Rappresentare risorse grezze e strumenti costruibili (`Acqua`, `Cibo`, `Materiale`) | `getType()` |
| **`ItemAdapter`** | Serializzare e deserializzare polimorficamente gli `Item` preservando il tipo concreto nel JSON | `serialize()`, `deserialize()` |
| **`Weather` / `Modalita`** | Enumerazioni type-safe per le condizioni meteo (`SUNNY`, `RAINY`, `STORMY`) e le fasi della partita (`AVVIO_CON_JSON, INIZIO_PARTITA, IN_PARTITA, PARTITA_SALVATA, FINE_PARTITA`, ) | `values()`, `valueOf()` |

---

### `actions` — singole meccaniche di gioco (Pattern Command)

Ogni classe incapsula le regole di una singola azione, evitando catene condizionali nel controller:

| Classe | Responsabilità | Metodi principali |
| :--- | :--- | :--- |
| **`Scavenge`** | Esplorare l'area circostante consumando energia (`20`) per ottenere casualmente `Legna`, `Rete` o nulla | `execute()`, `getName()`, `getUltimoEsito()` |
| **`CollectWater`** | Raccogliere `Acqua` modulando resa ed energia spesa in base al meteo corrente | `execute()`, `getName()` |
| **`FishingRod`** | Consumare `2` unità di `Legna` e `1` `Rete` per costruire la `Canna da Pesca` | `execute()`, `getName()` |
| **`Fish`** | Verificare la presenza della `Canna da Pesca`, consumare `15` energia e pescare `Pesce crudo` | `execute()`, `getName()` |
| **`CookingFish`** | Consumare `1` `Legna` e `1` `Pesce crudo` per ottenere `Pesce cotto` (`+40` sazietà) | `execute()`, `getName()` |
| **`Eat`** | Individuare il `Food` più nutriente nell'inventario, rimuoverlo e ridurre la fame | `execute()`, `getName()` |
| **`Drink`** | Consumare un'unità di `Water` dall'inventario riducendo la sete di `25` punti | `execute()`, `getName()` |
| **`Rest`** | Permette al giocatore di riposare recuperando `+25` punti energia | `execute()`, `getName()` |
| **`BuildOars`** | Consumare `4` unità di `Legna` per costruire i `Remi`, determinando la vittoria | `execute()`, `getName()` |

---

### `controller` — stato della sessione e orchestrazione

Coordina il flusso di gioco fungendo da intermediario tra l'interfaccia utente e il modello:

| Classe | Responsabilità | Metodi principali |
| :--- | :--- | :--- |
| **`GameState`** | Contenere e validare tutti i dati mutabili della partita in corso | `getPlayer()`, `getInventory()`, `getCurrentDay()`, `advanceDay()`, `getCurrentWeather()`, `setCurrentWeather()`, `incrementActionCount()` |
| **`GameController`** | Eseguire le azioni, far avanzare i turni col meteo e verificare il *Game Over* | `performAction(Action)`, `nextTurn()`, `checkGameOver()`, `getGameState()`, `setGameState()` |

---

### `persistence` — salvataggio e caricamento su file

Disaccoppia il formato di archiviazione dal resto dell'applicazione:

| Classe | Responsabilità | Metodi principali |
| :--- | :--- | :--- |
| **`JsonSaveManager`** | Implementare `SaveManager` configurando `Gson` con `ItemAdapter` ed eseguendo l'I/O su file JSON | `save()`, `load()`, `deleteSaveFile()` |

---

### `view` — avvio e presentazione grafica JavaFX

Raggruppa tutte le classi dipendenti da JavaFX, isolando sia il bootstrap dell'applicazione sia le due schermate dell'interfaccia utente:

| Classe | Responsabilità | Metodi / Funzioni principali |
| :--- | :--- | :--- |
| **`AppLauncher`** | Punto d'ingresso principale che avvia JavaFX evitando problemi di configurazione sul *module-path* | `main(String[])` |
| **`GameApp`** | Estende `Application`, configura lo `Stage` JavaFX, istanzia controller e persistenza e gestisce il passaggio tra menu e partita | `start(Stage)`, `main(String[])` |
| **`StartMenuView`** | Gestire la schermata iniziale per avviare una nuova partita o caricare un salvataggio esistente | Costruzione del menu iniziale e gestione avvio/caricamento |
| **`GameView`** | Creazione e gestione interfaccia di gioco | `update, createHeaderPane, createInventoryPane` |