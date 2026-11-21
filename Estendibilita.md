# Estendibilità

L'architettura di **Survival RPG** è progettata attorno all'**Open/Closed Principle (OCP)** e al **Dependency Inversion Principle (DIP)**: il sistema è aperto all'aggiunta di nuove meccaniche di gioco, oggetti e supporti di persistenza, mantenendo chiuse alle modifiche le classi principali del motore (`GameController`, `Player`, `Inventory`).

---

## Punti di Estensione in sintesi

| Cosa aggiungere | Contratto / Astrazione | Impatto sul codice esistente |
| :--- | :--- | :--- |
| **Nuova azione di gioco** | Interfaccia `Action` | Nessuna modifica a `GameController`, `Player` o `Inventory` |
| **Nuovo cibo, acqua o materiale** | Sottoclassi `Food`, `Water`, `Material` | Nessuna modifica a dominio, inventario o persistenza JSON |
| **Nuova categoria di oggetto** | `AbstractItem` + `ItemType` | Aggiunta costante in `ItemType` e ramo in `ItemAdapter` |
| **Nuova condizione meteo** | Enum `Weather` | Sorteggio automatico tramite `Weather.values()` |
| **Nuovo formato di salvataggio** | Interfaccia `SaveManager` | Nessuna modifica a `GameController` o `GameState` |
| **Nuova interfaccia utente** | API pubblica di `GameController` | Riscrittura del solo package `view` (dominio senza `javafx.*`) |

---

## Estensione 1 - Creazione Rifugio
Grazie al **Pattern Command**, ogni operazione eseguibile dal giocatore è incapsulata in una classe autonoma che implementa l'interfaccia `Action` nel package `actions`. Per introdurre una nuova meccanica di gioco — ad esempio la costruzione di un riparo **Costruisci Riparo** — è sufficiente creare una nuova classe concreta (**`BuildShelter`**) senza modificare in alcun modo `GameController`, `Player` o `Inventory`.

All'interno del metodo `execute(Player, Inventory)` della nuova classe vengono definite le regole specifiche dell'azione: 
* la verifica delle precondizioni (ad esempio la presenza di 3 unità di `Legna` nell'inventario e di energia sufficiente)
* la rimozione delle risorse consumate
* l'applicazione dell'effetto sul giocatore o l'aggiunta del nuovo elemento (come un oggetto `Material` denominato `"Rifugio"`), con possibilità di perdere meno salute durante i temporali (`RAINY`) o le tempeste (`STORMY`)
* il metodo `getName()` restituisce l'etichetta testuale dell'operazione. 

Una volta creata la classe, basta collegarla a un nuovo pulsante nella `GameView` affinché invochi `gameController.performAction(...)` passando un'istanza della nuova azione: il controller la eseguirà in modo completamente polimorfico, rispettando l'**Open/Closed Principle** senza richiedere nuovi costrutti condizionali.

Collegando l'azione a un pulsante in `GameView` con una semplice riga:
``` java
gameController.performAction(new BuildShelter());
```
***

## Estensione 2 - **Sistema di Medicazione**
Ad oggi non esiste ancora nessun metodo per ripristinare la salute, ma in una seconda versione del gioco potrei inserire un **Sistema medico (`Medicine` e `Heal`)** che permetterebbe di curarsi introducendo una nuova sottoclasse di `AbstractItem` (registrata in `ItemType` e `ItemAdapter`) e di una relativa `Action` per ripristinare i punti salute (`health`) persi a causa di fame o sete elevate.

***

## Estensione 3 - Creazione **Rete da pesce**
**Costruzione di una rete da pesca (`BuildFishingNet`):** attualmente la `"Rete"` può essere ottenuta esclusivamente in modo casuale tramite il bottone `Scavenge` ed è impiegata solo come componente per la `Canna da Pesca`. 
* Il gioco può essere esteso introducendo una nuova azione `BuildFishingNet implements Action` nel package **`actions`** che permette di realizzare una `"Rete da pesca"` unendo 3 reti da pesca. 

Una volta presente nell'`Inventory`, creando l'azione `FishWithNet` può aumentare la quantità di pesce pescato a parità di energia spesa. L'estensione sfrutta interamente le astrazioni esistenti (`Action`, `Material`, `Inventory`), lasciando invariati `Player`, `GameController` e `JsonSaveManager`.
***

## Conclusione sull'Estendibilità
Grazie alla struttura del codice, riesco ad aggiungere una classe, come un'azione o un nuovo oggetto, senza la necessità di modificare una classe già esistente, riducendo la possibilità di avere nuovi errori, facilitando l'estensione. In questo modo il codice è chiuso alle modifiche ma aperto all'estensione.
