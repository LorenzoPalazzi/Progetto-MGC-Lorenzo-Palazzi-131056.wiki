# Interfaccia Grafica

L'interfaccia grafica di **Survival RPG** è realizzata in **JavaFX** ed è interamente racchiusa nel package **`view`**. Nessuna classe dei package `model`, `actions`, `controller` o `persistence` contiene importazioni `javafx.*`, garantendo una netta separazione tra presentazione e logica di dominio.
***
### Componenti del Package `view`

| Classe | Ruolo | Responsabilità principali |
| :--- | :--- | :--- |
| **`AppLauncher`** | Entry point | Classe d'ingresso standard (`main`) che avvia il runtime JavaFX evitando problemi di configurazione sul *module-path* |
| **`GameApp`** | Applicazione JavaFX | Estende `javafx.application.Application`, inizializza lo `Stage` principale, il `GameController` e il `SaveManager` e gestisce il passaggio tra le schermate |
| **`StartMenuView`** | Menu iniziale | Permette di avviare una **Nuova Partita** oppure di **Caricare una Partita** salvata su `savegame.json` tramite `SaveManager` |
| **`GameView`** | Schermata di gioco | Mostra parametri vitali, giorno, meteo e inventario, esponendo i pulsanti per eseguire le `Action`, salvare la sessione o tornare al menu |
***
### Struttura delle Schermate e Organizzazione della `GameView`

All'avvio, `GameApp` presenta `StartMenuView`; una volta avviata o caricata una sessione, la scena passa a `GameView`, organizzata in quattro aree funzionali:

1. **Pannello dei Parametri Vitali:** visualizza tramite barre di stato (con aggiornamento dinamico del colore in base alla soglia di criticità) i quattro indicatori di `Player`: **Salute**, **Energia**, **Fame** e **Sete**.
2. **Stato Ambientale e Turni:** indica il **Giorno** corrente (`currentDay`) e la condizione meteorologica attiva (`SUNNY`, `RAINY`, `STORMY`), orientando le decisioni del giocatore.
3. **Pannello delle Azioni (`Action`):** associa a ciascun pulsante grafico l'istanziazione della corrispondente classe del pattern *Command* (`Scavenge`, `CollectWater`, `FishingRod`, `Fish`, `CookingFish`, `Eat`, `Drink`, `Rest`, `BuildOars`), oltre al comando di salvataggio.
4. **Inventario e Messaggi di Feedback:** elenca gli oggetti presenti nell'`Inventory` (`Food`, `Water`, `Material`), mostra l'esito delle operazioni e gestisce le schermate finali di **Vittoria** (costruzione dei `Remi`) o **Game Over**.
***
### Gestione degli Eventi Utente e Flusso MVC

La comunicazione tra la UI e il motore di gioco segue un flusso unidirezionale controllato:

```text
Utente (click pulsante)
   │
   ▼
GameView ──► gameController.performAction(new ActionConcreta())
   │                │
   │                ▼
   │         Action.execute(player, inventory) ──► aggiorna Model
   │                │
   │                ▼
   │         GameController.nextTurn() / checkGameOver()
   │
   ▼
Aggiornamento grafico (barre vitali, inventario, giorno, meteo)
```
***
### Avvio dell'applicazione: Trampoline e Composition Root

* **`AppLauncher`** è l'entry-point dell'applicazione: funge da *trampoline* limitandosi a lanciare `GameApp`. È la soluzione standard adottata per avviare correttamente il runtime JavaFX tramite Gradle evitando conflitti sul *module-path* quando si esegue direttamente una sottoclasse di `Application`.
* **`GameApp`** (che estende `javafx.application.Application`) agisce da **composition root**: all'avvio istanzia e collega tra loro i componenti principali del sistema (`GameController`, `JsonSaveManager` e le viste `StartMenuView` e `GameView`), configurando lo `Stage` e la scena iniziale.
***
### Perché questa UI è predisposta per altri dispositivi

La progettazione separa nettamente la presentazione dalla logica applicativa, rendendo il sistema facilmente adattabile in futuro ad altre piattaforme (desktop, web o mobile):

* **Assenza di dipendenze grafiche nel core:** i package `model`, `actions`, `controller` e `persistence` non importano mai classi `javafx.*`; tutta la logica di sopravvivenza, crafting e salvataggio è riutilizzabile dietro qualsiasi altro toolkit grafico.
* **Comunicazione tramite contratto chiaro (`GameController` e `SaveManager`):** la UI interagisce con il dominio solo invocando i metodi pubblici esposti da `GameController` e `SaveManager` e leggendo lo stato aggiornato da `GameState`.
* **Sostituibilità del livello di presentazione:** passare da JavaFX a un'interfaccia web o mobile richiederebbe di riscrivere **soltanto il package `view`**, lasciando completamente intatti `model`, `actions`, `controller` e `persistence`.

In questo modo l'interfaccia JavaFX rappresenta *una* possibile implementazione della presentazione, non la presentazione cablata dentro il cuore del gioco.