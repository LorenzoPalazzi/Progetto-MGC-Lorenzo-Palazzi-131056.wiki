# Interfacce e Astrazioni

In **Survival RPG**, interfacce e classi astratte vengono utilizzate per definire contratti chiari tra i componenti, eliminare duplicazioni di codice e sfruttare il **polimorfismo**, applicando i principi **Open/Closed (OCP)**, **Interface Segregation (ISP)** e **Dependency Inversion (DIP)**.

***
### Quadro Riepilogativo

| Astrazione | Tipo | Package | Ruolo nel sistema |
| :--- | :---: | :--- | :--- |
| **`Action`** | Interfaccia | `actions` | Contratto polimorfico per tutte le mosse eseguibili dal giocatore (*Pattern Command*) |
| **`Item`** | Interfaccia | `model` | Contratto base per qualsiasi oggetto gestibile nell'inventario |
| **`AbstractItem`** | Classe Astratta | `model` | Fattorizza attributi (`name`, `weight`), getter e validazioni comuni alle sottoclassi di `Item` |
| **`SaveManager`** | Interfaccia | `persistence` | Astrae le operazioni di salvataggio e caricamento dal formato fisico utilizzato |
***
### 1 - `Action` (Pattern Command)

L'interfaccia `Action` modella ogni azione del gioco come un comando autonomo, esponendo soltanto due metodi essenziali, invece di concentrare la logica di tutte le mosse dentro `GameController` o creare interfacce gonfie:

```java
public interface Action {
    void execute(Player player, Inventory inventory);
    String getName();
}
```
* `void execute(Player player, Inventory inventory)` — verifica i prerequisiti dell'azione (energia o materiali richiesti), aggiorna lo stato del giocatore e modifica l'inventario;
* `String getName()` — restituisce il nome leggibile dell'azione.

**Uso del polimorfismo:** `GameController.performAction(Action action)` riceve un riferimento al tipo astratto `Action` e invoca `action.execute(...)` senza conoscere quale classe concreta (`Scavenge`, `CollectWater`, `Fish`, `Eat`, `BuildOars`, ecc.) stia eseguendo. Questo evita catene di `if/else` o `switch` nel controller e permette di introdurre nuove azioni senza modificare il motore di gioco.
***

### 2 - `Item` e `AbstractItem`

La gerarchia degli oggetti combina un'interfaccia snella con una classe astratta intermedia per condividere la logica comune:
```java
public interface Item {
    String getName();
    double getWeight();
    ItemType getType();
}
```
```java
public abstract class AbstractItem implements Item {
    private final String name;
    private final double weight;
    // Costruttore con validazione fail-fast e getter comuni
}
```
* **Interfaccia `Item`:** dichiara esclusivamente i tre metodi comuni a ogni oggetto (`getName()`, `getWeight()`, `getType()`), evitando di imporre metodi legati alla nutrizione o all'idratazione agli oggetti non commestibili.
* **Classe astratta `AbstractItem`:** implementa `Item` centralizzando i campi `private final` condivisi (`name` e `weight`), i relativi getter e i controlli di validazione *fail-fast* nel costruttore (rifiutando nomi nulli/vuoti e pesi negativi), secondo il principio **DRY**.
* **Classi concrete (`Food`, `Water`, `Material`):** estendono `AbstractItem` specializzando unicamente il proprio `ItemType` e le proprietà specifiche (`hungerRestore` per `Food`, `thirstRestore` per `Water`).

**Uso del polimorfismo:** `Inventory` gestisce un'unica lista polimorfica `List<Item>` capace di contenere contemporaneamente cibi, acqua e materiali. Allo stesso modo, azioni come `Eat` scorrono la collezione trattando gli elementi tramite il tipo astratto `Item` e selezionando dinamicamente le istanze di `Food` più nutrienti.
***
### 3 - `SaveManager` (Dependency Inversion)

L'interfaccia `SaveManager` isola la logica di persistenza dietro un contratto minimale:
```java
public interface SaveManager {
    void save(GameState state, String filePath);
    GameState load(String filePath);
    boolean deleteSaveFile(String filePath);
}
```

* `void save(GameState state, String filePath)`
* `GameState load(String filePath)`
* `boolean deleteSaveFile(String filePath)`

L'applicazione dialoga esclusivamente con `SaveManager` anziché dipendere dalla classe concreta `JsonSaveManager`, mantenendo l'intero dominio e l'interfaccia grafica completamente indipendenti dalla libreria **Gson** e dal formato JSON.