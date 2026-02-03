# Guida pratica: costruire sistemi agentici con OpenClaw

> Obiettivo: darti una “mappa mentale” + un percorso operativo per progettare, costruire e far girare **sistemi agentici** usando OpenClaw: un agente che vive in un workspace, usa strumenti (tools), impara procedure tramite skills e può lavorare in modo **reattivo**, **proattivo** (heartbeat/cron) e **orchestrato** (multi-agent, sub‑agents, workflow deterministici con approvazioni).

---

## 1) Cos’è un “sistema agentico” (in pratica)

Un sistema agentico è più di un chatbot: è un loop continuo che combina:

1. **Input / Trigger**  
   Messaggi (WhatsApp/Telegram/Slack…), eventi (cron), segnali (webhooks/hooks), oppure un comando da terminale.
2. **Ragionamento + piano** (LLM)  
   Decide cosa fare e in quale ordine.
3. **Azioni** (Tools)  
   Esegue operazioni nel mondo: file, shell/exec, web, messaggistica, ecc.
4. **Stato e memoria**  
   Conserva contesto e regole in file e/o memoria su disco.
5. **Output**  
   Risponde, crea artefatti, invia messaggi, aggiorna note.

OpenClaw ti dà “la piattaforma” per mettere insieme questi pezzi: Gateway (orchestrazione), workspace (stato), tools (azioni), skills (procedure), scheduling (heartbeat/cron) e coordinamento (multi-agent/sub-agent).

---

## 2) Anatomia di OpenClaw (componenti che userai sempre)

### 2.1 Gateway (il “runtime”)
- Riceve input (chat, CLI, web UI) e avvia “run” dell’agente.
- Applica routing, policy, sandboxing, autorizzazioni, scheduling (cron) e tool policy.

Vedi Getting Started per onboarding/daemon e avvio Gateway.  
Riferimento: https://docs.openclaw.ai/start/getting-started

### 2.2 Workspace (la “casa” dell’agente)
Il workspace è la directory principale: lì vivono file di identità/istruzioni e (spesso) la memoria.  
OpenClaw inietta automaticamente alcuni file bootstrap nel prompt di sistema all’inizio di ogni sessione (AGENTS.md, SOUL.md, TOOLS.md, IDENTITY.md, USER.md, HEARTBEAT.md, ecc.).  
Riferimenti:
- Agent workspace e mappa file: https://docs.openclaw.ai/concepts/agent-workspace  
- Workspace bootstrap injection: https://docs.openclaw.ai/concepts/system-prompt  
- Agent runtime: https://docs.openclaw.ai/concepts/agent

### 2.3 Tools vs Skills (differenza fondamentale)
- **Tools** = capacità “primitive” (es.: exec, read/write, cron, browser, message, session tools, ecc.).  
- **Skills** = cartelle con `SKILL.md` che insegnano *come* usare tool e binari in modo ripetibile. Le skill non sono “eseguibili”: sono istruzioni + convenzioni.

Riferimento: https://docs.openclaw.ai/tools/skills

### 2.4 Sessioni e contesto
OpenClaw gestisce sessioni e compaction (quando il contesto cresce troppo). È utile capire cosa entra nel contesto: system prompt + cronologia + tool results + allegati.  
Riferimenti:
- Context: https://docs.openclaw.ai/concepts/context  
- Compaction: https://docs.openclaw.ai/concepts/compaction

---

## 3) Tre livelli di “agenticità” che puoi costruire

### Livello A — Reattivo (chat-driven)
L’agente risponde ai messaggi. È il punto di partenza.

**Quando usarlo:** chatbot operativo, helpdesk, “assistente personale” on-demand.

### Livello B — Proattivo (heartbeat + cron)
- **Heartbeat**: run periodico nella sessione principale, pensato per “awareness” e check batchati (email, calendario, task, ecc.).  
- **Cron**: scheduler preciso per run a orari esatti o one-shot reminder; può girare in sessione isolata.

Riferimenti:
- Cron jobs: https://docs.openclaw.ai/automation/cron-jobs  
- Cron vs Heartbeat: https://docs.openclaw.ai/automation/cron-vs-heartbeat

### Livello C — Orchestrato (multi-agent, sub-agents, workflow deterministici)
- **Sub-agents**: run in background “spawnati” da una run principale per parallelizzare lavoro o isolare task lunghi.  
  Riferimento: https://docs.openclaw.ai/tools/subagents
- **Multi-agent**: più agenti (ognuno con workspace e auth separati) con routing deterministico.  
  Riferimento: https://docs.openclaw.ai/concepts/multi-agent
- **Lobster**: workflow shell deterministico con *approval gates* e resume token (ottimo per azioni con side effects).  
  Riferimento: https://docs.openclaw.ai/tools/lobster

---

## 4) Setup consigliato per sviluppare “bene” (sviluppo + sicurezza)

### 4.1 Installazione e onboarding
1. Installa CLI  
2. Esegui onboarding wizard (imposta provider LLM, canali, token gateway, workspace, skills, daemon)  
3. Avvia Gateway e apri dashboard/Control UI per test rapido.

Riferimento (comandi e prereq Node >= 22, onboarding, dashboard):  
https://docs.openclaw.ai/start/getting-started

### 4.2 Prima regola: metti guardrail *prima* delle automazioni
OpenClaw espone tool potenti (es. exec). Non affidarti solo a prompt in AGENTS.md: usa anche **sistema di autorizzazione, sandboxing e policy**.

Cose pratiche:
- DM safety / pairing: approvare i nuovi DM prima che vengano processati (setup wizard).  
- Gruppi: richiedi mention e usa allowlist dei gruppi se possibile.  
  Riferimento: https://docs.openclaw.ai/groups
- Sandbox: abilita sandbox per sessioni non-main o per tutti; limita accesso al workspace.  
  Riferimento: https://docs.openclaw.ai/gateway/sandboxing  
- Security overview / command authorization: https://docs.openclaw.ai/gateway/security

---

## 5) Progettare l’agente: file bootstrap che contano davvero

Dentro il workspace (default `~/.openclaw/workspace`), i file più importanti sono:

- **AGENTS.md**: regole operative, priorità, “come lavoro”, gestione memoria.  
- **SOUL.md**: tono, persona, confini.  
- **USER.md**: chi sei tu e preferenze (es. come chiamarti).  
- **TOOLS.md**: note su tool locali e convenzioni.  
- **HEARTBEAT.md**: checklist sintetica per heartbeat (deve essere breve).  

Riferimento: https://docs.openclaw.ai/concepts/agent-workspace

### 5.1 Template suggerito per AGENTS.md (operativo)
Esempio (puoi copiare e adattare):

- Missione: “aiutarmi a X”
- Vincoli hard:
  - non inviare denaro / non fare azioni irreversibili senza conferma esplicita
  - non eseguire `exec` “distruttivi” senza spiegare e chiedere ok
  - non salvare segreti in chiaro nel workspace
- Policy tool:
  - preferisci tool nativi typed (cron, browser, message) rispetto a shell “creativa”
  - logga sempre cosa stai per cambiare
- Definizione di DONE
- Regole memoria: quando scrivere note in `memory/` e come strutturarle

> Nota: i guardrail migliori sono quelli enforce‑ati da policy e sandbox, non solo da testo.

---

## 6) Skills: come costruire “capability modules” riutilizzabili

### 6.1 Dove vivono e precedenza
OpenClaw carica skills da:
1) bundle (install)  
2) `~/.openclaw/skills` (managed/local)  
3) `<workspace>/skills` (per‑workspace, massima precedenza)

Se una skill ha lo stesso nome in più posti: vince workspace → managed/local → bundled.  
Riferimento: https://docs.openclaw.ai/tools/skills

### 6.2 Struttura minima di una skill custom
Crea una cartella:

```
<workspace>/skills/mia-skill/
  SKILL.md
  (altri file opzionali)
```

Esempio `SKILL.md` (minimo pratico):

```md
---
name: mia-skill
description: "Descrive cosa fa e quando usarla."
version: 0.1.0
---

# Scopo
- Cosa risolve
- Output atteso

# Quando usarla
- Trigger tipici
- Anti-pattern (quando NON usarla)

# Procedura
1. …
2. …

# Sicurezza
- Richiedi conferma prima di …
- Non eseguire comandi distruttivi
```

**Tip utile:** OpenClaw non inietta automaticamente il contenuto della skill nel prompt; inietta solo una lista compatta. Il modello deve leggere `SKILL.md` quando serve.  
Riferimento: https://docs.openclaw.ai/concepts/context

---

## 7) Scheduling: heartbeat e cron (proattività controllata)

### 7.1 Heartbeat
- Run periodico nel main session.
- Pro: batching, contesto conversazionale, “smart suppression” (se non c’è nulla da dire, può restare silenzioso).  
Riferimento: https://docs.openclaw.ai/automation/cron-vs-heartbeat

Esempio `HEARTBEAT.md` minimalista:

```md
# Heartbeat checklist

- Se ci sono email urgenti, segnala solo le top 3 (con motivo).
- Controlla eventi nelle prossime 2 ore.
- Se ci sono job cron falliti o in errore, avvisa.
- Se nulla è importante, rispondi HEARTBEAT_OK.
```

### 7.2 Cron (scheduler)
Cron è integrato nel Gateway e persiste i job su disco (`~/.openclaw/cron/`), quindi sopravvive ai restart.  
Supporta:
- one-shot (`--at`)
- ripetuto (`--every`)
- cron expression (`--cron` con timezone)  
e due modalità:
- **main**: inserisce un system event e gira nel prossimo heartbeat
- **isolated**: sessione dedicata `cron:<jobId>` con output opzionale verso un canale

Riferimento: https://docs.openclaw.ai/automation/cron-jobs

Esempi CLI (dal doc):
- one-shot reminder in main
- daily brief in isolated con delivery

---

## 8) Coordinamento: sub-agents e multi-agent

### 8.1 Sub-agents (parallelismo leggero)
I sub-agents sono run in background in sessioni separate (`agent:<agentId>:subagent:<uuid>`) e poi “annunciano” il risultato alla chat che li ha richiesti.  
Utile per:
- ricerca parallela
- task lunghi che non vuoi blocchino il main
- isolare contesti

Riferimento: https://docs.openclaw.ai/tools/subagents

Best practice:
- configura un modello più economico per sub-agents (`agents.defaults.subagents.model`) se fai molte ricerche ripetitive.

### 8.2 Multi-agent (specializzazione forte)
Quando vuoi “più cervelli” con:
- workspace separati
- auth separati
- routing deterministico verso canali/peer/accountId

Riferimento + esempi config: https://docs.openclaw.ai/concepts/multi-agent

Pattern tipici:
- `chat` (veloce, quotidiano) + `opus` (deep work)
- `home` + `work` (split per accountId WhatsApp)
- agente “family” super-limitato (sandbox all + deny tool pericolosi)

---

## 9) Workflow deterministici + approvazioni: Lobster

Se stai costruendo automazioni “serie” con side effects (invii, modifiche, deploy), Lobster ti evita di far orchestrare ogni step al modello.

Caratteristiche:
- una tool call invece di molte
- pause su approval gate
- resume con token, senza ripetere tutto
- pipeline auditabile e deterministica

Riferimento: https://docs.openclaw.ai/tools/lobster

Abilitazione consigliata (additiva):
```json
{
  "tools": { "alsoAllow": ["lobster"] }
}
```

Esempio di concetto (dal doc): pipeline con `approve` e poi `resume`.

---

## 10) Osservabilità e debug (come non impazzire)

Comandi e superfici utili:
- `openclaw status`, `openclaw health`, `openclaw security audit --deep` (quick verify)  
  Riferimento: Getting Started https://docs.openclaw.ai/start/getting-started
- `/context list` e `/context detail` per capire costo dei tool schema e bootstrap files  
  Riferimento: https://docs.openclaw.ai/concepts/system-prompt e https://docs.openclaw.ai/concepts/context
- `openclaw cron list`, `openclaw cron runs`, `openclaw cron run <id> --force`  
  Riferimento: https://docs.openclaw.ai/automation/cron-jobs e https://docs.openclaw.ai/cli/cron
- `/subagents list` + `/subagents log ...`  
  Riferimento: https://docs.openclaw.ai/tools/subagents
- Hooks: `command-logger` e `session-memory` per audit e memoria su file  
  Riferimento: https://docs.openclaw.ai/hooks

---

## 11) Integrare OpenClaw con il TUO software (custom bot / UI)

Se vuoi “usare OpenClaw come backend agentico” per un tuo bot/app:
- puoi interagire via chat (canali)
- oppure via CLI (`openclaw agent`, `openclaw message send`, ecc.)
- oppure esporre (se vuoi) un endpoint HTTP OpenAI‑compatibile per Chat Completions (disabilitato di default)

Riferimento: https://docs.openclaw.ai/gateway/openai-http-api

> Questo è comodo se vuoi costruire una UI o un servizio tuo che invoca l’agente, ma mantenere in OpenClaw routing/policy/sandbox.

---

## 12) Roadmap consigliata (da 0 a “sistema agentico”)

1. **Reattivo semplice**  
   - Onboarding + Control UI  
   - AGENTS/SOUL/USER puliti  
2. **Sicurezza baseline**  
   - pairing DM, group mention gating, sandbox non-main  
3. **Skills personalizzate**  
   - una skill per integrare un tuo servizio/API  
4. **Proattività**  
   - HEARTBEAT.md minimalista  
   - 1–2 cron isolated ben mirati  
5. **Scalare**  
   - sub-agents per parallelizzare  
   - multi-agent per separare contesti/ruoli  
6. **Workflow robusti**  
   - Lobster + approval gates per azioni sensibili

---

## Appendice A — Checklist “anti disastri” (molto pratica)

- [ ] Non esporre dashboard/Gateway su internet senza auth forte (token + rete privata/VPN).
- [ ] Sandbox almeno per sessioni non-main (gruppi/canali esterni).
- [ ] In gruppi: requireMention + allowlist.
- [ ] Non dare `exec` libero ad agenti “pubblici” (famiglia/gruppi).
- [ ] Usa Lobster/approvals per side effects (invii, modifiche, deploy).
- [ ] Backup privato del workspace (git privato) ma **non committare segreti**.

---

## Se vuoi, prossimo passo
Dimmi che tipo di agente vuoi costruire (esempi: “assistente per email”, “bot che gestisce ticket”, “agent per ricerca e scrittura doc”, “bot che parla con un tuo backend/API”) e ti preparo:
- struttura workspace pronta (AGENTS/SOUL/USER/HEARTBEAT)
- 1 skill custom “starter”
- 2 cron job + 1 heartbeat checklist coerenti con quel caso d’uso
- (opzionale) schema Lobster con approvazioni.
