# Organisational App

[English](#english) | [Italiano](#italiano)

## English

A React learning project for organizing collaborators into teams. It uses forms and reusable components to display people by team and experiment with interactive state management.

### Features

- Create teams with a name and a color.
- Add collaborators with a name, role, photo URL and team.
- Display collaborators in team sections and change the color of a displayed team.
- UI controls for marking collaborators as favorites and removing them; see the limitation below for newly added entries.

### Technology

React 18, JavaScript, CSS, Create React App, React Icons and UUID. Application state is held in React; no backend or persistent storage is configured.

### Run locally

~~~sh
npm ci
npm start
~~~

Open `http://localhost:3000/`. Use `npm run build` to create a production build.

### Current limitations

- Teams, collaborators and other changes are lost on page reload.
- New collaborators are added without an ID. Since removal and favorites use IDs, those actions can affect multiple newly added collaborators at once.
- Teams only appear when they contain at least one collaborator.
- The default test in `src/App.test.js` still expects the original Create React App text and needs updating. Build and tests were not run during this documentation review.

## Italiano

Progetto React di apprendimento per organizzare collaboratori in team. Utilizza moduli e componenti riutilizzabili per mostrare le persone per squadra e sperimentare la gestione interattiva dello stato.

### Funzionalità

- Creazione di team con nome e colore.
- Inserimento di collaboratori con nome, ruolo, URL della foto e team.
- Visualizzazione dei collaboratori per team e modifica del colore di un team visualizzato.
- Controlli per contrassegnare i collaboratori come preferiti e rimuoverli; per i nuovi inserimenti vedi la limitazione seguente.

### Tecnologie

React 18, JavaScript, CSS, Create React App, React Icons e UUID. Lo stato è gestito in React; non sono configurati backend o archiviazione persistente.

### Avvio locale

~~~sh
npm ci
npm start
~~~

Apri `http://localhost:3000/`. Usa `npm run build` per creare una build di produzione.

### Limitazioni attuali

- Team, collaboratori e altre modifiche vengono persi quando la pagina viene ricaricata.
- I nuovi collaboratori vengono aggiunti senza ID. Poiché rimozione e preferiti usano gli ID, queste azioni possono coinvolgere più collaboratori appena aggiunti contemporaneamente.
- I team vengono mostrati solo se contengono almeno un collaboratore.
- Il test predefinito in `src/App.test.js` cerca ancora il testo originale di Create React App e deve essere aggiornato. Build e test non sono stati eseguiti durante questa revisione della documentazione.
