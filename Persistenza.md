# Persistenza

Il sistema di persistenza di **Survival RPG** permette di salvare su disco lo stato completo di una sessione di gioco in formato **JSON** (`savegame.json`) e di riprenderla in un secondo momento. Tutta la logica di lettura e scrittura è isolata nel package **`persistence`** (affiancato da `ItemAdapter` nel package `model`), mantenendo completamente disaccoppiato il dominio dal formato di memorizzazione.
***
### Perché serializzare `GameState` con un adattatore polimorfico

A differenza di architetture in cui le entità del modello contengono listener grafici o riferimenti all'interfaccia utente, in **Survival RPG** `GameState`, `Player` e `Inventory` contengono **esclusivamente dati puri di dominio**, privi di qualsiasi riferimento a `javafx.*`. Di conseguenza, `GameState` funge già da fotografia completa e pulita della partita senza richiedere strati intermedi ridondanti.

L'unico problema tecnico da risolvere nella serializzazione diretta riguarda l'inventario (`Inventory`): gli oggetti del giocatore sono memorizzati in una lista polimorfica `List<Item>`. Poiché `Item` è un'interfaccia, **Gson** da solo non può istanziarla in fase di caricamento né sapere se un elemento salvato nel JSON fosse in origine un `Food`, una `Water` o un `Material`.
***
### Disaccoppiamento del salvataggio: Strategy / DIP (`SaveManager`)

Per evitare che il controller e l'interfaccia grafica dipendano direttamente dalla libreria **Gson** o dalla gestione dei file su disco, la persistenza applica il pattern **Strategy** e il **Dependency Inversion Principle (DIP)**:

- **`SaveManager` (interfaccia):** definisce il contratto astratto per salvare, caricare ed eliminare una partita (`save`, `load`, `deleteSaveFile`), rappresentando la strategia di salvataggio intercambiabile.
- **`JsonSaveManager` (implementazione concreta):** incapsula la configurazione di `Gson` e le operazioni di lettura/scrittura su file JSON. In questo modo il resto dell'applicazione dialoga esclusivamente con l'astrazione `SaveManager` e sarebbe possibile sostituire o affiancare un diverso formato di salvataggio senza modificare il controller o la UI
***
### La soluzione: `ItemAdapter` (`JsonSerializer` e `JsonDeserializer`)

Per risolvere il polimorfismo senza alterare le classi del dominio, è stato implementato **`ItemAdapter`**, che interviene automaticamente ogni volta che Gson incontra un oggetto di tipo `Item`:

* **In salvataggio (`serialize`):** oltre agli attributi specifici dell'oggetto (`name`, `weight`, `hungerRestore` o `thirstRestore`), l'adattatore aggiunge nel `JsonObject` la proprietà esplicita `"type"` ricavata da `item.getType().name()` (`"FOOD"`, `"WATER"` o `"MATERIAL"`).
* **In caricamento (`deserialize`):** prima di istanziare l'oggetto Java, l'adattatore legge il campo `"type"`, seleziona tramite uno `switch` su `ItemType` la classe concreta corrispondente (`Food.class`, `Water.class` o `Material.class`) e delega al contesto di deserializzazione la ricostruzione dell'istanza originale.
***
### Il flusso completo di salvataggio e caricamento

```text
                  gson.toJson (con ItemAdapter)             FileWriter
GameState  ─────────────────────────────────────────►  JSON  ──────────►  savegame.json
 (Dominio)               (JsonSaveManager)

GameState  ◄─────────────────────────────────────────  JSON  ◄──────────  savegame.json
 (Dominio)       gson.fromJson (con ItemAdapter)            FileReader
```

Il diagramma illustra il percorso bidirezionale dei dati tra il modello di dominio e il file system. 
* In fase di salvataggio, la fotografia completa della partita raccolta in `GameState` (`Player`, `Inventory`, giorno, meteo e contatore delle azioni) viene passata attraverso l'interfaccia `SaveManager` a `JsonSaveManager`: quest'ultimo la traduce in testo formattato (come quello dell'esempio [Esempio di file di salvataggio `Json`](#esempio-di-file-di-salvataggio-json)) tramite `gson.toJson()` — avvalendosi di `ItemAdapter` per aggiungere il discriminatore `"type"` (`FOOD`, `WATER`, `MATERIAL`) a ogni oggetto polimorfico dell'inventario — e la scrive su disco in `savegame.json` mediante un `FileWriter` aperto in *try-with-resources*. 
* In fase di caricamento si compie il cammino inverso: `FileReader` legge il file JSON e `gson.fromJson()` ricostruisce l'intero `GameState` ripristinando le esatte sottoclassi originali di `Item`.
***
### Esempio di file di salvataggio `Json` 

```json
{
  "player": {
    "health": 100,
    "hunger": 16,
    "thirst": 20,
    "energy": 80
  },
  "inventory": {
    "items": [
      {
        "name": "Legna",
        "weight": 2.0,
        "type": "MATERIAL"
      },
      {
        "name": "Acqua",
        "weight": 1.0,
        "thirstRestore": 25,
        "type": "WATER"
      },
      {
        "name": "Pesce cotto",
        "weight": 1.0,
        "hungerRestore": 40,
        "type": "FOOD"
      }
    ]
  },
  "currentWeather": "SUNNY",
  "currentDay": 2,
  "actionCount": 3
}
```

Da questo estratto di `savegame.json` si osservano tre aspetti chiave del sistema di persistenza:

* **Fotografia completa della sessione (`GameState`):** un unico file raccoglie i quattro parametri vitali del giocatore (`player`), la lista degli oggetti posseduti (`inventory`) e lo stato dell'ambiente e dei turni (`currentWeather`, `currentDay`, `actionCount`).
* **Gestione del polimorfismo (`ItemAdapter`):** all'interno dell'array `items` convivono oggetti di classi concrete diverse (`Material`, `Water`, `Food`). Grazie all'adattatore custom, ogni elemento conserva sia i propri attributi specifici (`thirstRestore` per l'acqua, `hungerRestore` per il cibo) sia il campo discriminatore `"type"`, che consente a `JsonSaveManager.load()` di ricostruire l'esatta istanza originale.
* **Leggibilità del file (`setPrettyPrinting()`):** l'indentazione strutturata rende il salvataggio facilmente ispezionabile anche manualmente durante i test e il debug.