# Principi SOLID

La struttura di **Survival RPG** è stata progettata applicando i 5 principi **SOLID** della programmazione orientata agli oggetti, con l'obiettivo di mantenere il codice modulare, leggibile, semplice da estendere e da mantenere.
***
### Quadro Riepilogativo

| Principio | Significato | Applicazione concreta in *Survival RPG* |
| :--- | :--- | :--- |
| **S — Single Responsibility** | Ogni classe deve avere una sola responsabilità | Separazione netta tra `Player` (statistiche), `Inventory` (oggetti), `GameController` (turni), `JsonSaveManager` (file I/O) e singole `Action` |
| **O — Open/Closed Principle** | Aperto alle estensioni, chiuso alle modifiche | Aggiunta di nuove azioni (`Action`) o nuovi oggetti (`AbstractItem`) senza modificare `GameController` |
| **L — Liskov Substitution** | Le sottoclassi devono essere sostituibili ai tipi base | `Food`, `Water` e `Material` sono intercambiabili come `Item`; tutte le azioni sono intercambiabili come `Action` |
| **I — Interface Segregation** | Interfacce piccole e mirate, non generiche | Contratti essenziali: `Action` (2 metodi), `Item` (3 metodi), `SaveManager` (3 metodi) |
| **D — Dependency Inversion** | Dipendere da astrazioni, non da classi concrete | `GameController` e `Inventory` lavorano su `Action`, `Item` e `SaveManager` anziché sulle implementazioni concrete |
***
### Clean Code — pratiche adottate

Durante lo sviluppo di **Survival RPG** sono state applicate diverse pratiche di *Clean Code* per mantenere il codice leggibile, sicuro e facilmente manutenibile:
***
### 1 - Le costanti 
I valori chiave delle regole di gioco non sono sparsi come numeri letterali nel codice, ma sono definiti come costanti con nome esplicito all'interno della classe responsabile:

| Costante | Valore | Classe | Significato |
| :--- | :---: | :--- | :--- |
| `REQUIRED_WOOD` | `4` | `BuildOars` | Unità di legna necessarie per costruire i remi e vincere |
| `DAILY_HUNGER_INCREASE` | `8` | `GameController` | Incremento passivo base della fame ad ogni cambio turno |
| `DAILY_THIRST_INCREASE` | `10` | `GameController` | Incremento passivo base della sete ad ogni cambio turno |
| `ENERGY_COST` | `15` | `Fish` | Energia richiesta per pescare |
| `ENERGY_COST` | `20` | `Scavenge` | Energia richiesta per andare alla ricerca di risorse |
| `ENERGY_GAIN` | `25` | `Rest` | Energia recuperata riposando |
***
### 2 - Nomi espressivi
Ogni metodo esprime chiaramente la propria responsabilità senza effetti collaterali nascosti (`isAlive()`, `isDead()`, `reduceEnergy()`, `reduceHunger()`, `reduceThirst()`, `advanceDay()`, `performAction()`, `checkGameOver()`, `hasItem()`). 
Il codice risulta **autoesplicativo**, limitando la presenza di commenti alle sole zone ove necessari, per spiegare un metodo o il comportamento di una classe.
***
### 3 - Fail-fast
Le classi verificano subito i parametri in ingresso e bloccano gli stati invalidi tramite eccezioni mirate:
* **`IllegalArgumentException`:** sollevata dai costruttori e dai metodi quando vengono passati riferimenti `null` o valori fuori dominio (ad esempio parametri vitali fuori dall'intervallo `[0, 100]` in `Player`, nomi vuoti o pesi negativi in `AbstractItem`, valori di ripristino non positivi in `Food` e `Water`, oppure `currentDay < 1` in `GameState`).
* **`IllegalStateException`:** sollevata dalle azioni concrete (`BuildOars`, `FishingRod`, `CookingFish`, `Fish`, `Scavenge`, `Eat`, `Drink`) quando il giocatore non dispone di energia o materiali sufficienti per eseguire l'operazione.
* **Vincolo dei limiti (`Math.clamp`):** in `Player`, ogni modifica a salute, fame, sete ed energia è vincolata automaticamente nell'intervallo `[0, 100]`.
***
### 4 - Immutabilità e incapsulamento
* **Attributi `final`:** le proprietà intrinseche degli oggetti di gioco (`name` e `weight` in `AbstractItem`, `hungerRestore` in `Food`, `thirstRestore` in `Water`) e i riferimenti strutturali (`items` in `Inventory`, `gson` in `JsonSaveManager`) sono dichiarati `private final` per impedirne la riassegnazione.
* **Copia difensiva:** il metodo `Inventory.getItems()` restituisce `new ArrayList<>(items)` anziché il riferimento diretto alla lista interna, impedendo a classi esterne di alterare l'inventario senza passare dai metodi controllati `addItem` e `removeItem`.
***
### 5 - Principio DRY (*Don't Repeat Yourself*)
* **Fattorizzazione nella gerarchia degli oggetti:** `AbstractItem` centralizza campi, controlli di validazione e getter comuni a `Food`, `Water` e `Material`, evitando duplicazioni tra le sottoclassi.
* **Riuso delle regole di dominio:** `Player.isAlive()` delega direttamente a `!isDead()`, `GameController.checkGameOver()` riutilizza `player.isAlive()`, e `Player.updateStats()` centralizza il calcolo del calo di salute e di energia.

