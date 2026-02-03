# E2E-005: Creazione Nuova Squadra

## Metadata
- **Priorità**: ALTA
- **Modulo**: Gestione Squadre
- **Requisito**: FR-012 (CRUD Squadre)
- **Tempo stimato**: 4 minuti
- **Dipendenze**: E2E-002 (Login) deve passare

## Precondizioni

### Ambiente
- Frontend attivo su `http://localhost:8081`
- Backend attivo su `http://localhost:3001`

### Utente Test
- **Telefono**: +390001000001
- **Ruolo**: OWNER (può creare squadre)
- **Organizzazione**: "ASD Test Roma" (già esistente)

### Dati Test
- **Nome squadra**: "Under 15 Test"
- **Categoria**: "Under 15"
- **Stagione**: deve esistere almeno una stagione attiva

### Stato iniziale richiesto
- Utente deve essere già loggato (eseguire E2E-002 prima)
- Oppure: eseguire login come parte di questo test

---

## Scenario

Un OWNER vuole creare una nuova squadra per la propria organizzazione.
Accede alla sezione squadre, clicca "Nuova squadra", compila il form e salva.
La squadra appare nella lista.

---

## Steps

### Step 1: Assicura login (se necessario)

**Obiettivo**: Verificare che l'utente sia loggato, altrimenti eseguire login

**Azione**: verifica e condizionale
**Dettaglio**:
1. Controlla se URL contiene "/dashboard" o "/home"
2. SE sì → procedi a Step 2
3. SE no → esegui login completo (vedi E2E-002)

**Verifica**:
- L'utente è sulla dashboard
- È visibile menu di navigazione

---

### Step 2: Naviga alla sezione Squadre

**Obiettivo**: Raggiungere la pagina di gestione squadre

**Azione**: trova e clicca
**Elemento target**:
- Descrizione: "voce di menu o link per accedere alla gestione squadre"
- Tipo: link o button
- Testo visibile (uno di questi):
  - "Squadre"
  - "Teams"
  - "Gestione Squadre"
- Posizione: menu laterale sinistro OPPURE barra navigazione top OPPURE card in dashboard
- Icona possibile: persone/gruppo/team

**Attesa dopo**: 2 secondi

**Verifica**:
- La pagina squadre si carica
- È visibile una lista (vuota o con squadre esistenti)
- È visibile un bottone "Nuova squadra" o "+" o "Aggiungi"

**Screenshot**: `E2E-005-step2-lista-squadre.png`

**Errore comune**:
- Menu non visibile → potrebbe essere collassato, cercare hamburger icon
- Link non trovato → l'utente potrebbe non avere permessi, verificare ruolo

---

### Step 3: Clicca "Nuova Squadra"

**Obiettivo**: Aprire il form di creazione squadra

**Azione**: clicca
**Elemento target**:
- Descrizione: "bottone per creare una nuova squadra"
- Tipo: button
- Testo visibile (uno di questi):
  - "Nuova squadra"
  - "Aggiungi squadra"
  - "Crea squadra"
  - "+" (con contesto squadre)
  - "New team"
- Posizione: in alto a destra della lista OPPURE bottone floating in basso
- Fallback testId: `create-team-button` OPPURE `add-team-button`

**Attesa dopo**: 2 secondi

**Verifica**:
- Si apre un form o modal
- Sono visibili campi da compilare (nome, categoria, etc.)

**Screenshot**: `E2E-005-step3-form-squadra.png`

**Errore comune**:
- Bottone non visibile → scroll down, potrebbe essere sotto la lista
- Bottone disabled → verificare permessi utente o limiti piano

---

### Step 4: Compila nome squadra

**Obiettivo**: Inserire il nome della nuova squadra

**Azione**: compila
**Elemento target**:
- Descrizione: "campo per inserire il nome della squadra"
- Tipo: input
- Label associata: "Nome" OPPURE "Nome squadra" OPPURE "Team name"
- Placeholder possibile: "Inserisci nome squadra"
- Posizione: primo campo del form
- Fallback testId: `team-name-input`

**Input**: `Under 15 Test`
**Attesa dopo**: 0.3 secondi

**Verifica**:
- Il campo contiene "Under 15 Test"
- Nessun errore di validazione

---

### Step 5: Seleziona categoria

**Obiettivo**: Scegliere la categoria della squadra

**Azione**: seleziona
**Elemento target**:
- Descrizione: "dropdown o select per scegliere la categoria"
- Tipo: select OPPURE dropdown custom
- Label associata: "Categoria" OPPURE "Category" OPPURE "Fascia d'età"
- Fallback testId: `team-category-select`

**Valore da selezionare**: "Under 15" OPPURE "U15" OPPURE opzione che contiene "15"

**Attesa dopo**: 0.5 secondi

**Procedura per dropdown custom (React Native)**:
1. Clicca sul campo select per aprire dropdown
2. Attendi che appaiano le opzioni
3. Cerca e clicca l'opzione "Under 15"
4. Verifica che il campo mostri la selezione

**Verifica**:
- Il campo mostra "Under 15" o simile
- Dropdown si è chiuso

**Errore comune**:
- Dropdown non si apre → potrebbe richiedere click su icona freccia
- Opzioni non visibili → scroll nel dropdown

---

### Step 6: Seleziona stagione (se richiesto)

**Obiettivo**: Associare la squadra a una stagione

**Azione**: seleziona (se campo presente)
**Elemento target**:
- Descrizione: "dropdown per scegliere la stagione"
- Tipo: select
- Label: "Stagione" OPPURE "Season"
- Fallback testId: `team-season-select`

**Valore**: Selezionare la prima stagione disponibile o quella attiva

**Verifica**:
- Una stagione è selezionata
- Se campo obbligatorio, non mostra errore

**Nota**: Questo campo potrebbe non esistere in tutti i flussi. Se non trovato, procedere.

---

### Step 7: Salva la squadra

**Obiettivo**: Confermare la creazione della squadra

**Azione**: clicca
**Elemento target**:
- Descrizione: "bottone per salvare/confermare la creazione della squadra"
- Tipo: button
- Testo visibile (uno di questi):
  - "Salva"
  - "Crea"
  - "Conferma"
  - "Save"
  - "Create"
- Posizione: fine del form, tipicamente a destra
- Stile: bottone primario (colore evidenziato)
- Fallback testId: `save-team-button` OPPURE `submit-button`

**Attesa dopo**: 3 secondi (chiamata API + aggiornamento UI)

**Verifica**:
- Il form si chiude o la pagina cambia
- NON appaiono errori
- Appare messaggio successo OPPURE si torna alla lista

**Screenshot**: `E2E-005-step7-dopo-salvataggio.png`

**Errore comune**:
- Errore validazione → campi obbligatori mancanti, tornare indietro
- Errore API → controllare console/network

---

### Step 8: Verifica squadra nella lista

**Obiettivo**: Confermare che la squadra è stata creata

**Azione**: verifica
**Dettaglio**:
1. Se non già sulla lista squadre, navigare ad essa
2. Cercare "Under 15 Test" nella lista

**Elemento da trovare**:
- Descrizione: "la squadra appena creata nella lista"
- Testo: "Under 15 Test"
- Posizione: lista squadre

**Verifica**:
- Il testo "Under 15 Test" è visibile nella pagina
- La squadra appare con la categoria corretta

**Screenshot**: `E2E-005-step8-squadra-creata.png`

**Errore comune**:
- Squadra non in lista → la creazione potrebbe essere fallita silenziosamente
- Lista vuota → refresh pagina e ricontrollare

---

## Verifiche Finali

- [ ] La squadra "Under 15 Test" appare nella lista squadre
- [ ] La categoria mostrata è "Under 15" o simile
- [ ] Nessun messaggio di errore visibile
- [ ] È possibile cliccare sulla squadra per vedere dettagli (opzionale)

---

## Cleanup (Opzionale)

Per non inquinare i dati, alla fine del test:
1. Eliminare la squadra creata
2. OPPURE: il database viene resettato tra i test

---

## Correzione Errori

### Se Step 2 fallisce: Menu "Squadre" non trovato

**Sintomo**: Non si trova il link per accedere alle squadre

**Diagnosi**:
1. `screenshot` → vedere layout attuale
2. `read_page filter="interactive"` → elencare tutti i link/bottoni
3. Cercare menu hamburger se layout mobile

**Causa probabile A**: Menu collassato
- **Verifica**: C'è un'icona hamburger (☰) o freccia
- **Fix test**: Cliccare su hamburger prima di cercare "Squadre"

**Causa probabile B**: Nome diverso
- **Verifica**: Guardare screenshot per testo esatto menu
- **Fix test**: Aggiornare testi in elemento target

**Causa probabile C**: Utente senza permessi
- **Verifica**: Menu "Squadre" non esiste per questo ruolo
- **Fix test**: Usare utente con ruolo OWNER o ADMIN
- **Fix codice**: Verificare permessi in `navigation.config.ts`

---

### Se Step 3 fallisce: Bottone "Nuova squadra" non trovato

**Sintomo**: Sulla pagina squadre non c'è modo di crearne una nuova

**Diagnosi**:
1. `screenshot` → stato pagina squadre
2. Scroll down per vedere se bottone è fuori viewport
3. Cercare FAB (floating action button) in basso a destra

**Causa probabile A**: Bottone è un FAB
- **Verifica**: C'è un cerchio con "+" in basso a destra
- **Fix test**: Cercare per icona "+" invece di testo

**Causa probabile B**: Limite squadre raggiunto
- **Verifica**: Messaggio "Hai raggiunto il limite" o bottone disabled
- **Fix**: Eliminare una squadra esistente prima del test

**Causa probabile C**: Permessi insufficienti
- **Verifica**: Il ruolo dell'utente può creare squadre?
- **Fix test**: Usare utente OWNER

---

### Se Step 7 fallisce: Salvataggio non riuscito

**Sintomo**: Dopo click su "Salva", appare errore o nulla succede

**Diagnosi**:
1. `screenshot` → vedere errori visuali
2. `read_console_messages pattern="error"` → errori JS
3. `read_network_requests urlPattern="/team"` → risposta API

**Causa probabile A**: Campo obbligatorio mancante
- **Verifica**: Messaggio "Campo obbligatorio" vicino a un input
- **Fix test**: Compilare il campo mancante
- Campi tipici: nome, categoria, stagione, colore

**Causa probabile B**: Nome duplicato
- **Verifica**: Errore "Squadra già esistente"
- **Fix test**: Usare nome univoco (aggiungere timestamp)
- Esempio: "Under 15 Test 20240115103000"

**Causa probabile C**: Errore API
- **Verifica**: Network mostra errore 4xx/5xx
- **Fix codice**: Verificare endpoint POST /api/teams nel backend
- **File**: `server/src/routes/teams.ts`

---

### Se Step 8 fallisce: Squadra non in lista

**Sintomo**: Dopo salvataggio ok, la squadra non appare nella lista

**Diagnosi**:
1. `screenshot` → vedere lista attuale
2. Refresh pagina con `navigate` allo stesso URL
3. Verificare filtri attivi sulla lista

**Causa probabile A**: Lista non aggiornata
- **Verifica**: Fare refresh manuale
- **Fix codice**: Invalidare cache/refetch dopo creazione
- **File**: `app/screens/TeamsScreen.tsx`

**Causa probabile B**: Filtro attivo
- **Verifica**: C'è un filtro stagione o categoria selezionato
- **Fix test**: Rimuovere filtri o filtare per la categoria giusta

**Causa probabile C**: Creazione fallita silenziosamente
- **Verifica**: Controllare response API nel network log
- **Fix codice**: Aggiungere error handling in frontend

---

## Note per Claude Code

### Form in React Native Web
- I form potrebbero non usare `<form>` HTML standard
- Ogni campo è indipendente, non c'è submit con Enter
- Scroll potrebbe essere necessario per vedere tutti i campi

### Dropdown custom
- I select nativi HTML raramente funzionano in RN Web
- Aspettarsi dropdown custom con lista di opzioni
- Potrebbe richiedere: click per aprire → attesa → click su opzione

### Validazione
- Errori potrebbero apparire solo dopo blur del campo
- Errori potrebbero apparire solo al submit
- Controllare sia messaggi inline che toast/snackbar

### Unicità dati
- Per evitare conflitti, usare nomi univoci con timestamp
- Esempio: `Under 15 Test ${Date.now()}`
- Oppure: cleanup alla fine del test
