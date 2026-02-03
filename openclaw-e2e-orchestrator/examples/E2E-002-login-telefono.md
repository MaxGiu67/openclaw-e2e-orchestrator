# E2E-002: Login con Telefono e OTP

## Metadata
- **Priorità**: CRITICA
- **Modulo**: Autenticazione
- **Requisito**: FR-001 (Autenticazione utenti via OTP)
- **Tempo stimato**: 3 minuti
- **Dipendenze**: Nessuna (test indipendente)

## Precondizioni

### Ambiente
- Frontend attivo su `http://localhost:8081`
- Backend attivo su `http://localhost:3001`
- Database con utenti test pre-caricati

### Utente Test
- **Telefono**: +390001000001
- **OTP fisso**: 123456 (configurato in DEV_OTP_CODE)
- **Ruolo**: OWNER
- **Organizzazione**: "ASD Test Roma"

### Verifica Precondizioni
Prima di iniziare, Claude Code deve:
1. Verificare che `curl http://localhost:3001/health` risponda OK
2. Verificare che `curl http://localhost:8081` risponda (HTML)

## Scenario

Un utente esistente vuole accedere all'applicazione usando il proprio numero di telefono.
Il sistema invia un codice OTP (in ambiente test è fisso: 123456).
L'utente inserisce il codice e viene reindirizzato alla dashboard.

---

## Steps

### Step 1: Naviga alla Home/Login

**Obiettivo**: Raggiungere la pagina iniziale dell'applicazione

**Azione**: naviga
**Dettaglio**: Apri http://localhost:8081 nel browser
**Attesa dopo**: 3 secondi (caricamento completo React Native Web)

**Verifica**:
- La pagina si carica senza errori
- È visibile un campo per inserire il numero di telefono
- Non ci sono messaggi di errore

**Screenshot**: Cattura `E2E-002-step1-home.png`

**Errore comune**:
- Se pagina bianca → frontend non avviato o errore JS
- Se 404 → URL errato o routing non configurato

---

### Step 2: Individua il campo telefono

**Obiettivo**: Trovare il campo input per il numero di telefono

**Azione**: trova elemento
**Elemento target**:
- Descrizione: "campo di input per inserire il numero di telefono"
- Tipo: input
- Caratteristiche:
  - Placeholder contiene: "telefono" OPPURE "phone" OPPURE "cellulare" OPPURE "numero"
  - Tipo input: "tel" (se specificato)
  - Posizione: area centrale della pagina, nel form di login
- Fallback testId: `phone-input`
- Fallback CSS: `input[type="tel"]` OPPURE `input[name="phone"]`

**Verifica**:
- L'elemento è stato trovato
- L'elemento è visibile e interagibile
- L'elemento è vuoto (pronto per input)

**Errore comune**:
- Se non trovato con placeholder → provare con testId
- Se non trovato con testId → usare read_page per vedere tutti gli input

---

### Step 3: Inserisci numero di telefono

**Obiettivo**: Compilare il campo con il numero di telefono test

**Azione**: compila
**Elemento**: Campo telefono trovato nello Step 2
**Input**: `+390001000001`
**Attesa dopo**: 0.5 secondi

**Verifica**:
- Il campo contiene esattamente "+390001000001"
- Non ci sono messaggi di errore di validazione
- Il bottone "Invia codice" (o simile) è ora cliccabile

**Note tecniche**:
- Il prefisso +39000 indica numero di test (nessun SMS reale inviato)
- Se il campo non accetta "+", provare solo "390001000001"

**Errore comune**:
- Se validazione fallisce → il formato potrebbe richiedere spazi (es: "+39 000 100 0001")
- Se campo si svuota → possibile problema di focus/blur in React Native Web

---

### Step 4: Trova e clicca "Invia codice"

**Obiettivo**: Richiedere l'invio del codice OTP

**Azione**: clicca
**Elemento target**:
- Descrizione: "bottone per richiedere l'invio del codice di verifica OTP"
- Tipo: button
- Testo visibile (uno di questi):
  - "Invia codice"
  - "Invia OTP"
  - "Continua"
  - "Avanti"
  - "Richiedi codice"
- Posizione: sotto il campo telefono, nel form di login
- Stato: deve essere abilitato (non disabled/grayed out)
- Fallback testId: `send-otp-button` OPPURE `submit-phone-button`

**Attesa dopo**: 4 secondi
- Motivo: il server deve processare la richiesta
- La UI deve navigare alla schermata OTP

**Verifica**:
- Il click è avvenuto (nessun errore)
- La schermata cambia (appare campo OTP)
- OPPURE appare messaggio "Codice inviato"
- NON appare messaggio di errore

**Screenshot**: Cattura `E2E-002-step4-dopo-invio.png`

**Errore comune**:
- Bottone non trovato → React Native Web usa `<div>` non `<button>`, cercare per testo
- Bottone disabled → il telefono non è valido, tornare a Step 3
- Nessuna reazione → verificare console per errori API

---

### Step 5: Attendi schermata OTP

**Obiettivo**: Verificare che la schermata OTP sia apparsa

**Azione**: attendi e verifica
**Attesa**: fino a 10 secondi
**Condizione**: Appare un campo per inserire il codice OTP

**Verifica**:
- È visibile un nuovo campo input (per OTP)
- OPPURE è visibile testo "Inserisci il codice" o simile
- L'URL potrebbe essere cambiato (es: /verify, /otp, /code)

**Diagnosi se fallisce**:
1. Screenshot stato attuale
2. Leggere URL corrente
3. Cercare messaggi di errore visibili
4. Controllare console per errori JavaScript
5. Controllare network per risposta API /auth/send-otp

---

### Step 6: Individua il campo OTP

**Obiettivo**: Trovare il campo input per il codice OTP

**Azione**: trova elemento
**Elemento target**:
- Descrizione: "campo di input per inserire il codice OTP di verifica"
- Tipo: input
- Caratteristiche:
  - Placeholder contiene: "codice" OPPURE "OTP" OPPURE "verifica" OPPURE "code"
  - inputmode: "numeric" (se specificato)
  - maxlength: 6 (tipicamente)
  - Posizione: centro pagina, dopo messaggio "Inserisci codice"
- Fallback testId: `otp-input` OPPURE `code-input` OPPURE `verification-code`
- Fallback CSS: `input[inputmode="numeric"]` OPPURE `input[maxlength="6"]`

**Verifica**:
- L'elemento è stato trovato
- L'elemento è visibile e vuoto
- L'elemento accetta input numerico

**Errore comune**:
- Campo OTP potrebbe essere composto da 6 input separati → cercare il primo o il contenitore
- Se non trovato → la navigazione a schermata OTP non è avvenuta, tornare a Step 4

---

### Step 7: Inserisci codice OTP

**Obiettivo**: Compilare il campo con il codice OTP di test

**Azione**: compila
**Elemento**: Campo OTP trovato nello Step 6
**Input**: `123456`
**Attesa dopo**: 0.5 secondi

**Verifica**:
- Il campo contiene "123456" (o mostra 6 pallini se masked)
- Non ci sono messaggi "codice errato"
- Il bottone "Verifica" è ora cliccabile

**Note tecniche**:
- L'OTP 123456 è configurato in backend come DEV_OTP_CODE
- Funziona solo per numeri con prefisso +39000

**Errore comune**:
- Se "codice errato" appare subito → c'è auto-submit, il codice 123456 non è configurato
- Se campo non accetta 6 cifre → potrebbero essere 6 campi separati, compilare uno alla volta

---

### Step 8: Trova e clicca "Verifica"

**Obiettivo**: Confermare il codice OTP e completare il login

**Azione**: clicca
**Elemento target**:
- Descrizione: "bottone per verificare il codice OTP e completare l'accesso"
- Tipo: button
- Testo visibile (uno di questi):
  - "Verifica"
  - "Conferma"
  - "Accedi"
  - "Entra"
  - "Login"
- Posizione: sotto il campo OTP
- Stato: abilitato
- Fallback testId: `verify-otp-button` OPPURE `submit-otp-button` OPPURE `login-button`

**Attesa dopo**: 5 secondi
- Motivo: verifica OTP + creazione sessione + redirect dashboard

**Verifica**:
- Il click è avvenuto
- La pagina sta caricando o è cambiata
- NON appare "codice errato" o "codice scaduto"

**Screenshot**: Cattura `E2E-002-step8-dopo-verifica.png`

**Errore comune**:
- "Codice non valido" → verificare che DEV_OTP_CODE=123456 in .env backend
- "Codice scaduto" → ripetere da Step 4 (OTP ha timeout)
- Nessuna reazione → verificare console/network

---

### Step 9: Verifica redirect a Dashboard

**Obiettivo**: Confermare che l'utente è ora autenticato e sulla dashboard

**Azione**: attendi e verifica
**Attesa**: fino a 10 secondi
**Condizioni da verificare**:

1. **URL corretto**:
   - URL contiene "/dashboard" OPPURE "/home" OPPURE "/app"
   - URL NON contiene "/login" o "/auth"

2. **Contenuto pagina**:
   - Appare testo "Benvenuto" OPPURE "Dashboard" OPPURE "Home"
   - OPPURE appare il nome dell'organizzazione "ASD Test Roma"
   - OPPURE appare menu/sidebar di navigazione

3. **Sessione attiva**:
   - È visibile avatar utente o menu profilo
   - È visibile bottone logout (indica sessione attiva)

**Screenshot**: Cattura `E2E-002-step9-dashboard.png`

**Verifica aggiuntiva (JavaScript)**:
```javascript
// Verificare che il token sia salvato
localStorage.getItem('token') !== null ||
localStorage.getItem('authToken') !== null ||
localStorage.getItem('jwt') !== null
```

---

## Verifiche Finali

Al termine del test, tutte queste condizioni devono essere vere:

- [ ] L'URL corrente contiene "/dashboard" o "/home"
- [ ] È visibile testo di benvenuto o nome dashboard
- [ ] NON sono visibili messaggi di errore
- [ ] È visibile un elemento che indica utente loggato (avatar, menu, nome)
- [ ] Il token di autenticazione è presente in localStorage
- [ ] La pagina è completamente caricata (no spinner)

---

## Correzione Errori

### Se Step 2 fallisce: Campo telefono non trovato

**Sintomo**: Claude Code non riesce a trovare il campo per il telefono

**Diagnosi**:
1. `screenshot` → vedere stato pagina
2. `read_page filter="interactive"` → elencare tutti gli elementi interattivi
3. `get_page_text` → leggere tutto il testo visibile

**Causa probabile A**: Pagina non caricata completamente
- **Verifica**: Cercare spinner o "Loading"
- **Fix test**: Aumentare attesa in Step 1 a 5 secondi

**Causa probabile B**: Campo ha attributi diversi
- **Verifica**: Controllare output di read_page per vedere gli input
- **Fix test**: Aggiornare descrizione/fallback elemento target

**Causa probabile C**: Pagina richiede login diverso (es: social)
- **Verifica**: Cercare bottoni "Google", "Facebook", "Apple"
- **Fix test**: Cercare link "Accedi con telefono" prima

---

### Se Step 4 fallisce: Bottone "Invia codice" non trovato

**Sintomo**: Il bottone per inviare OTP non viene trovato

**Diagnosi**:
1. `screenshot` → stato attuale
2. `find query="bottone"` → cercare tutti i bottoni
3. `read_page` → vedere struttura DOM

**Causa probabile A**: Testo bottone diverso
- **Verifica**: Guardare screenshot, leggere testo esatto del bottone
- **Fix test**: Aggiungere testo corretto alla lista in "Testo visibile"

**Causa probabile B**: Bottone è disabilitato
- **Verifica**: Il bottone appare grigio o non cliccabile
- **Fix test**: Verificare che Step 3 abbia inserito numero valido
- **Fix codice**: Se validazione troppo restrittiva, modificare regex in `LoginForm.tsx`

**Causa probabile C**: È un link, non un bottone
- **Verifica**: `read_page` mostra `<a>` invece di `<button>` o `<div>`
- **Fix test**: Cercare come "link" invece di "button"

---

### Se Step 5 fallisce: Schermata OTP non appare

**Sintomo**: Dopo click su "Invia codice", nessun campo OTP visibile

**Diagnosi**:
1. `screenshot` → cosa mostra la pagina ora?
2. `javascript_tool` → `window.location.href` per vedere URL
3. Cercare messaggi di errore visibili
4. `read_console_messages pattern="error"` → errori JavaScript
5. `read_network_requests urlPattern="/auth"` → risposta API

**Causa probabile A**: Errore API
- **Verifica**: Network mostra errore 4xx o 5xx su /auth/send-otp
- **Fix codice**: Verificare backend, controllare logs server
- **File**: `server/src/routes/auth.ts`

**Causa probabile B**: Numero non valido per il sistema
- **Verifica**: Messaggio "Numero non valido" o simile
- **Fix test**: Usare numero con formato corretto
- **Fix codice**: Aggiungere +39000 alla whitelist numeri test

**Causa probabile C**: Navigazione client-side non funziona
- **Verifica**: URL non cambia dopo click
- **Fix codice**: Verificare router/navigation in `LoginScreen.tsx`

---

### Se Step 7 fallisce: OTP non accettato

**Sintomo**: Dopo inserimento "123456", appare errore

**Diagnosi**:
1. `screenshot` → leggere messaggio errore esatto
2. `read_network_requests urlPattern="/verify"` → risposta API verifica

**Causa probabile A**: DEV_OTP_CODE non configurato
- **Verifica**: Errore "Codice non valido"
- **Fix codice**:
  - File: `server/.env`
  - Aggiungere: `DEV_OTP_CODE=123456`
  - Riavviare server

**Causa probabile B**: OTP scaduto
- **Verifica**: Errore "Codice scaduto"
- **Fix test**: Ridurre tempo tra Step 4 e Step 7
- **Fix codice**: Aumentare OTP_EXPIRY_MINUTES in config

**Causa probabile C**: Auto-submit su 6° cifra con errore
- **Verifica**: Errore appare immediatamente dopo 6° cifra
- **Fix test**: Il campo potrebbe fare auto-submit, verificare che non ci sia latenza

---

### Se Step 9 fallisce: Dashboard non raggiunta

**Sintomo**: Dopo verifica OTP, utente non su dashboard

**Diagnosi**:
1. `screenshot` → dove si trova l'utente?
2. `javascript_tool` → `window.location.href`
3. `javascript_tool` → `localStorage.getItem('token')`

**Causa probabile A**: Redirect non configurato
- **Verifica**: URL ancora su /verify o /otp
- **Fix codice**:
  - File: `app/screens/OTPScreen.tsx`
  - Dopo verifica OK, aggiungere: `navigation.navigate('Dashboard')`

**Causa probabile B**: Token non salvato
- **Verifica**: `localStorage.getItem('token')` ritorna null
- **Fix codice**:
  - File: `app/services/auth.ts`
  - Dopo risposta API, salvare token: `localStorage.setItem('token', response.token)`

**Causa probabile C**: Errore durante redirect
- **Verifica**: Console mostra errore JavaScript
- **Fix codice**: Verificare che la route '/dashboard' esista nel router

---

## Note per Claude Code

### Timing
- React Native Web è più lento di web standard
- Usare SEMPRE almeno 3 secondi dopo click che causa navigazione
- Usare SEMPRE `waitFor` o attesa esplicita prima di cercare elementi dopo navigazione

### Selettori
- NON usare `getByRole('button')` → in RN Web i bottoni sono `<div>` con `role="none"`
- PREFERIRE sempre ricerca per testo visibile
- I `data-testid` funzionano solo su `<TextInput>`, NON su `<Pressable>`

### Debug
- Screenshot PRIMA e DOPO ogni azione critica
- Se elemento non trovato: `read_page filter="interactive"` per vedere cosa c'è
- Se azione non funziona: `read_console_messages` per vedere errori JS

### Retry
- Se uno step fallisce per timing, riprovare UNA volta con attesa maggiore
- Se fallisce per elemento non trovato, provare selettori alternativi
- Se fallisce per errore applicazione, documentare e passare a correzione codice

### Ordine correzioni
1. Prima provare fix nel test (selettori, timing)
2. Se il problema è nell'app, documentare fix necessario
3. Applicare fix al codice solo se chiaramente identificato
4. Dopo ogni fix, ri-eseguire il test da Step 1
