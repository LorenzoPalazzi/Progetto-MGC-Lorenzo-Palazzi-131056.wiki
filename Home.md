# Survival RPG — Wiki Tecnica

## Abstract

**Survival RPG** è un videogioco gestionale e di sopravvivenza a turni sviluppato in **Java 25** e **JavaFX 25** per il corso di *Modellazione e Gestione della Conoscenza*. Il giocatore veste i panni di un naufrago chiamato a sopravvivere in un ambiente ostile, gestendo in modo strategico i propri parametri vitali (**salute**, **energia**, **fame** e **sete**) e affrontando condizioni meteorologiche variabili. Attraverso l'esplorazione, la raccolta di risorse, la pesca, la cottura degli alimenti e il crafting di strumenti (come la canna da pesca e i remi per la fuga), l'utente interagisce con un sistema di gioco modulare progettato secondo il pattern architetturale **Model-View-Controller (MVC)** e i principi **SOLID**.

## Obiettivi architetturali

Il progetto è stato progettato ponendo al centro la pulizia del codice, la manutenibilità e la separazione delle responsabilità:
* **Disaccoppiamento tra logica e presentazione (MVC):** il modello di dominio (`model`), le azioni (`actions`) e la logica di controllo (`controller`) sono completamente indipendenti dall'interfaccia grafica JavaFX (`view`), rendendo il motore di gioco testabile in isolamento.
* **Polimorfismo ed estendibilità:** le azioni eseguibili dal giocatore implementano l'interfaccia comune `Action` (pattern *Command*), mentre gli oggetti dell'inventario estendono `AbstractItem` / `Item`, permettendo di introdurre nuove meccaniche e nuovi oggetti senza modificare le classi esistenti, rispettando _l'Open/Closed Principle_.
* **Persistenza disaccoppiata e polimorfica:** il salvataggio e il caricamento dello stato di gioco (`GameState`) sono astratti tramite l'interfaccia `SaveManager` e implementati in JSON (`JsonSaveManager`) mediante un adattatore custom (`ItemAdapter`) per preservare le sottoclassi concrete degli oggetti.
* **Affidabilità verificata tramite unit test:** la correttezza delle regole di dominio, delle azioni e della serializzazione JSON è validata da una suite di test automatici scritta con **JUnit 5** (`SurvivalGameTest`).

---

## Indice della Wiki

* **Home** — Panoramica del progetto, obiettivi architetturali, istruzioni di avvio e stack tecnologico.
* **[[Architettura]]** — Suddivisione in package, applicazione del pattern MVC e flusso di esecuzione tra Controller, Model e View.
* **[[Estendibilità|Estendibilita]]** — Punti di estensione del sistema per l'aggiunta di nuove azioni, oggetti, condizioni meteo e formati di salvataggio.
* **[[Funzionalità|Funzionalita]]** — Descrizione dettagliata delle meccaniche di sopravvivenza, gestione risorse, meteo, modalità di gioco e crafting.
* **[[Interfacce e Astrazioni]]** — Analisi delle interfacce e delle classi astratte (`Action`, `Item`, `AbstractItem`, `SaveManager`) e uso del polimorfismo.
* **[[Interfaccia Grafica]]** — Architettura della UI in JavaFX (`AppLauncher`, `GameApp`, `StartMenuView`, `GameView`) e gestione degli eventi utente.
* **[[Persistenza]]** — Serializzazione e deserializzazione dello stato di gioco (`GameState`) in formato JSON con `JsonSaveManager` e `ItemAdapter`.
* **[[Principi SOLID]]** — Scelte progettuali adottate per rispettare i cinque principi SOLID all'interno del codebase.
* **[[Responsabilità delle Classi|Responsabilita delle Classi]]** — Panoramica strutturata delle responsabilità di ciascuna classe suddivisa per package.
* **[[Uso AI]]** — Documentazione trasparente del supporto fornito dagli strumenti di intelligenza artificiale nello sviluppo, nei test e nella documentazione.

---

## Istruzioni di avvio

### Prerequisiti

### Clonazione

Clonare il repository locale e spostarsi nella directory del progetto Gradle:

```bash
git clone [https://github.com/LorenzoPalazzi/](https://github.com/LorenzoPalazzi/)<nome-repository>.git
cd <nome-repository>/it.unicam.cs.mpgc.rpg131056
```

### ⚙️ Tecnologie Utilizzate

Java 25 — linguaggio di programmazione principale
JavaFX 25 — interfaccia grafica (javafx.controls)
Gradle 9.1.0 — build automation e gestione delle dipendenze
Gson 2.10.1 — serializzazione e deserializzazione JSON per la persistenza
JUnit 5 — testing automatico della logica di gioco
