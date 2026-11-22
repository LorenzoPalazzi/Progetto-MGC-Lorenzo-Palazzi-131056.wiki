# Funzionalità

**Survival RPG** è un gioco di sopravvivenza a turni ambientato in mezzo al mare: l'obiettivo del giocatore è gestire le proprie risorse fisiche e i materiali raccolti per costruire dei **Remi** (`BuildOars`) e fuggire prima che muoia.
***
### 1 - Parametri Vitali e Regole di Sopravvivenza (`Player`)

Il personaggio è caratterizzato da quattro indicatori numerici vincolati nell'intervallo `[0, 100]` tramite `Math.clamp`:

| Parametro | Valore Iniziale | Effetto e Regole di Gioco |
| :--- | :---: | :--- |
| **Salute (`health`)** | `100` | Indicatore dello stato di salute generale del naufrago; viene monitorato da `Player` (`isDead()` verifica `health <= 0`) e mostrato nella UI, risultando già predisposto per future meccaniche di danno ambientale o medicazione. | |
| **Energia (`energy`)** | `100` | Viene consumata per svolgere attività fisiche (`Scavenge`, `CollectWater`, `Fish`) e recuperata tramite il riposo (`Rest`). |
| **Fame (`hunger`)** | `0` | Aumenta ad ogni cambio giorno (`+8` base) e con lo sforzo fisico. Se raggiunge `100` provoca la morte del giocatore (`isDead()`). |
| **Sete (`thirst`)** | `0` | Aumenta ad ogni cambio giorno (`+10` base) e durante le attività. Se raggiunge `100` provoca la morte del giocatore (`isDead()`). |

***
### 2 - Ciclo dei Turni e Sistema Meteorologico (`Weather`)

Ad ogni azione eseguita tramite `GameController.performAction()`, il sistema aggiorna lo stato della sessione (`GameState`), fa avanzare i turni (`nextTurn()`) e sorteggia le condizioni meteorologiche giornaliere tramite l'enum `Weather`:

* **`SUNNY` (Soleggiato):** il caldo intenso accelera la disidratazione, applicando un malus aggiuntivo alla sete (`+8`) al cambio turno. Raccogliere acqua in queste condizioni è molto sfavorevole, costa `15` energia e permette di ottenere solo `1` unità
* **`RAINY` (Piovoso):** favorisce la raccolta dell'acqua piovana; l'azione `CollectWater` permette di ottenere **2 unità** di `Acqua` consumando solo **5 punti energia**.
* **`STORMY` (Tempesta):** le intemperie aumentano il dispendio calorico, applicando un malus aggiuntivo alla fame (`+7`) al cambio turno.
***
### 3 - Risorse, Azioni e Crafting (`actions` e `model`)

Le risorse sono suddivise in tre categorie (`Food`, `Water`, `Material`) e vengono impiegate dalle azioni del giocatore:

| Azione | Costo / Requisiti | Risultato / Effetto |
| :--- | :--- | :--- |
| **`Scavenge`** | `20` Energia | Esplora il mare circostante ottenendo casualmente `Legna`, `Rete` oppure nessun oggetto |
| **`CollectWater`** | `5` Energia (`RAINY`/`STORMY`) / `15` (`SUNNY`) | Aggiunge `2` o `1` unità di `Acqua` (`thirstRestore = 25`) all'inventario |
| **`FishingRod`** | `2` `Legna` + `1` `Rete` | Costruisce lo strumento `Canna da Pesca` |
| **`Fish`** | `Canna da Pesca` + `15` Energia | Pesca `1` unità di `Pesce crudo` |
| **`CookingFish`** | `1` `Legna` + `1` `Pesce crudo` | Cucina `1` unità di `Pesce cotto` (`hungerRestore = 40`) |
| **`Eat`** | Almeno un `Food` nell'inventario | Consuma l'alimento più nutriente disponibile riducendo la fame |
| **`Drink`** | Almeno una `Water` nell'inventario | Consuma un'unità di `Acqua` riducendo la sete di `25` punti |
| **`Rest`** | Nessun requisito | Recupera `+25` punti energia |
| **`BuildOars`** | `4` `Legna` | Costruisce i `Remi` e determina la **Vittoria** della partita |
***
### 4 - Ciclo di Vita della Sessione (`Modalita`)

L'enum `Modalita` rappresenta gli stati logici attraversati dall'applicazione:
1. **`AVVIO_CON_JSON`:** caricamento di una partita precedentemente salvata in un file JSON tramite `SaveManager`. I parametri vitali, le risorse presenti nell'inventario, il contatore dei giorni e il meteo vengono ripristinati.
2. **`INIZIO_PARTITA`:** inizializzazione di una nuova sessione dal Giorno 1 con parametri vitali al massimo.
3. **`IN_PARTITA`:** svolgimento attivo dei turni, gestione inventario, crafting e avanzamento giorni.
4. **`PARTITA_SALVATA`:** serializzazione dello stato corrente (`GameState`) su disco all'interno del file **`savegame.json`**.
5. **`FINE_PARTITA`:** conclusione della partita, può avvenire tramite: 
* costruzione dei `Remi` (**vittoria**) 
* esaurimento dei parametri vitali, morte del `Player` (**sconfitta**).
