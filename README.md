# Progetto Risparmio

> App per cercare e confrontare le offerte sui prodotti e vedere come cambiano i prezzi nel tempo.

## Descrizione

**Progetto Risparmio** è un'applicazione che aiuta gli utenti a risparmiare mostrando le offerte disponibili sui prodotti. Ogni offerta è legata a un prodotto (con la sua marca e la sua categoria) e a una posizione geografica; di ogni offerta viene conservato lo storico dei prezzi, così l'utente può capire se un prezzo è davvero conveniente.

Il progetto è attualmente nella fase di **analisi e progettazione**: sono stati realizzati il diagramma dei casi d'uso, il diagramma delle classi e lo schema entità-relazione (ER). L'app non è ancora stata implementata.

## Funzionalità

- **Registrazione e login** dell'utente
- **Visualizzazione delle offerte** disponibili
- **Ricerca dinamica**: filtra le offerte per trovare solo ciò che interessa
- **Filtro per marca**
- **Ordinamento per prezzo**
- **Visualizzazione dei prezzi nel tempo** (storico dei prezzi)
- **Visualizzazione della posizione** tramite GPS (inclusa nella visualizzazione delle offerte)

> Le funzioni principali (visualizzazione delle offerte, ricerca, filtro per marca, ordinamento per prezzo) sono riservate agli utenti registrati. L'utente non registrato può solo registrarsi, accedere e visualizzare i prezzi nel tempo.

## Attori del sistema

| Attore | Ruolo |
|--------|-------|
| **Cliente non registrato** | Può registrarsi/effettuare il login e vedere i prezzi nel tempo. Non ha dati salvati |
| **Cliente registrato** | Eredita le funzioni del cliente non registrato; può visualizzare e cercare le offerte, filtrarle per marca e ordinarle per prezzo |
| **GPS** | Sistema esterno che fornisce la posizione |

## Modello dei dati

### Diagramma delle classi

| Classe | Attributi | Metodi |
|--------|-----------|--------|
| **Cliente** | – | `registrazione()`, `login()`, `visualizzaStoricoPrezzi()` |
| **ClienteRegistrato** (estende Cliente) | nome, cognome, email, password | `visualizzaOfferte()`, `cercaOfferte(testo)`, `ordinaPerPrezzo()`, `filtraPerMarca(marca)` |
| **Offerta** | descrizione, prezzo | – |
| **StoricoPrezzo** | data, prezzo | – |
| **Prodotto** | nome, descrizione | – |
| **Categoria** | nome | – |
| **Marca** | nome | – |
| **Posizione** | latitudine, longitudine | – |
| **GPS** | – | `getPosizione()` |

Relazioni principali:

- Un **ClienteRegistrato** è associato a più **Offerte** (molti a molti)
- Un'**Offerta** ha più record di **StoricoPrezzo** (composizione 1 → *)
- Un'**Offerta** riguarda un **Prodotto** (molte offerte per un prodotto)
- Un **Prodotto** appartiene a una **Categoria** e a una **Marca**
- Un'**Offerta** è associata a una **Posizione**
- Il **GPS** fornisce le **Posizioni**

### Schema ER

Entità e chiavi primarie: CLIENTE_REGISTRATO (`id_cliente`), OFFERTA (`id_offerta`), PRODOTTO (`id_prodotto`), MARCA (`id_marca`), CATEGORIA (`id_categoria`), STORICO_PREZZO (`id_storico`), POSIZIONE (`id_posizione`), GPS (`id_gps`).

| Relazione | Entità collegate | Cardinalità |
|-----------|------------------|-------------|
| consulta | Cliente registrato – Offerta | N : N |
| riguarda | Offerta – Prodotto | N : 1 |
| prodotto_di | Prodotto – Marca | N : 1 |
| classificazione | Prodotto – Categoria | N : 1 |
| ha_storico | Offerta – Storico prezzo | 1 : N |
| localizzata_in | Offerta – Posizione | N : 1 |
| fornisce | GPS – Posizione | 1 : N |

## Struttura del repository

- `documenti/` – diagrammi in LaTeX (`DiagrammaCasiUso.tex`, `DiagrammaClassi.tex`, `Schema_ER_Buizza.tex`) e relativi PDF
- `draft/` – bozze

## Requisiti

- Git
- Distribuzione LaTeX con TikZ e il pacchetto `tikz-uml` (solo per compilare la documentazione)
- _Requisiti dell'app (linguaggio, framework, database): da definire quando inizia l'implementazione_

## Analisi SWOT

| | Aspetti positivi | Aspetti negativi |
|---|---|---|
| **Interni** | **Punti di forza**<br>• Idea semplice e utile<br>• Lo storico prezzi la distingue dalle altre app<br>• Progettazione ordinata e coerente | **Debolezze**<br>• Un solo sviluppatore, poco tempo<br>• Tecnologie non ancora scelte<br>• Serve qualcuno che inserisca le offerte |
| **Esterni** | **Opportunità**<br>• Molte persone vogliono risparmiare<br>• Possibili avvisi quando un prezzo scende<br>• Possibile mappa delle offerte vicine | **Minacce**<br>• Esistono già app di volantini e comparatori<br>• Le offerte scadono: i dati invecchiano<br>• La posizione dell'utente è un dato delicato |