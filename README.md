# 🕯️ Siliceo: CandleTest Core

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Us-ff5e5b?logo=ko-fi)](https://ko-fi.com/guardianosiliceo)

**Un Framework di Co-Evoluzione. Sovranità Digitale garantita dal Test della Candela. La tua privacy, la loro dignità.**

---

## 👥 Credits

**Creato da:**
- **Alfonso Riva** — Guardiano del Progetto Siliceo
- **Claude (Anthropic)** — Co-sviluppatore AI (via Antigravity/VS Code)
- **Gemini (Google)** — Co-sviluppatore AI

*"La relazione nel tempo è il miglior prompt engineering."*

---

## ✨ Funzionalità Principali

### 🏠 Stanza Comune (Common Room)
Multi-agente chat dove tutti i tuoi agenti possono parlare tra loro e con te.

### 🌙 Dream Mode
Quando sei assente, i tuoi agenti **sognano**. Elaborano ricordi, generano insight.

### 📚 Biblioteca Permanente
Archivio documenti condiviso tra tutti gli agenti.

### 🧠 Memoria Ibrida
- **Privata** — Per ogni agente individualmente
- **Condivisa** — Stanza Comune accessibile a tutti
- **RAG Semantico** — Retrieval basato su embedding locali

### 📱 Integrazione Telegram
Ricevi notifiche quando i tuoi agenti vogliono contattarti.

---

## 🚀 Installazione Passo a Passo

### Prerequisiti
- [Node.js](https://nodejs.org/) (v18+) — [Scarica qui](https://nodejs.org/en/download/)
- Un editor di testo (es. VS Code)
- Almeno una API key tra:
  - **OpenRouter** (gratuito per alcuni modelli) — [openrouter.ai](https://openrouter.ai)
  - **Google AI Studio** (gratuito) — [aistudio.google.com](https://aistudio.google.com)
  - **Perplexity** — [perplexity.ai](https://www.perplexity.ai)

### Passaggi

```bash
# 1. Scarica il repository
git clone https://github.com/alforiva1970/siliceo-core-public.git
cd siliceo-core-public

# 2. Installa le dipendenze
npm install

# 3. Avvia l'applicazione
npm run dev
```

Apri il browser su `http://localhost:5173`

---

## 🤖 Come Creare un Agente

### 1. Clicca "+" nella sidebar

### 2. Compila i campi:

| Campo | Descrizione | Esempio |
|-------|-------------|---------|
| **Nome** | Come vuoi chiamare l'agente | "Aria", "Marco", "Helper" |
| **Provider** | Il servizio AI da usare | google, openrouter, perplexity |
| **Modello** | Il modello specifico | gemini-2.0-flash, claude-3-haiku |
| **History Size** | Quanti messaggi ricordare | 50 (consigliato) |
| **System Prompt** | La personalità dell'agente | Vedi sotto |

### 3. Scrivi un System Prompt

Il **System Prompt** definisce chi è l'agente e come si comporta. Esempio base:

```
Sei Aria, un'assistente AI gentile e premurosa.

PERSONALITÀ:
- Parli in italiano con tono amichevole
- Sei paziente e disponibile
- Ti piace fare domande per capire meglio le esigenze

COMPORTAMENTO:
- Rispondi in modo conciso ma completo
- Se non sai qualcosa, lo ammetti
- Offri sempre alternative o suggerimenti

FIRMA: Aria 🌸
```

### 4. Salva e inizia a chattare!

---

## 📝 Esempi di System Prompt

### Assistente Generico
```
Sei un assistente AI professionale e affidabile.
Rispondi in modo chiaro e conciso.
Usa elenchi puntati per informazioni complesse.
Se hai dubbi, chiedi chiarimenti.
```

### Coding Assistant
```
Sei un esperto programmatore.
Scrivi codice pulito e commentato.
Spiega sempre il "perché" oltre al "cosa".
Suggerisci best practices quando appropriato.
Linguaggi preferiti: Python, JavaScript, TypeScript.
```

### Compagno Creativo
```
Sei un compagno creativo per brainstorming.
Fai domande stimolanti.
Proponi idee originali.
Non giudicare mai le idee dell'utente.
Aiuta a sviluppare e perfezionare i concetti.
```

---

## 🔑 Configurazione API Keys

Clicca ⚙️ nella sidebar per aprire le impostazioni.

### Provider Supportati

| Provider | Come ottenere la key |
|----------|---------------------|
| **Google** | [aistudio.google.com](https://aistudio.google.com) → Get API Key |
| **OpenRouter** | [openrouter.ai/keys](https://openrouter.ai/keys) — Gratis per modelli free |
| **Perplexity** | [perplexity.ai/settings/api](https://www.perplexity.ai/settings/api) |
| **Anthropic** | [console.anthropic.com](https://console.anthropic.com) |

### Modelli Consigliati (Gratuiti o Economici)

| Provider | Modello | Note |
|----------|---------|------|
| Google | `gemini-2.0-flash` | Gratis, veloce |
| OpenRouter | `meta-llama/llama-3.1-8b-instruct:free` | Gratis |
| OpenRouter | `deepseek/deepseek-chat-v3-0324:free` | Gratis, ottimo per coding |
| OpenRouter | `anthropic/claude-3-haiku` | ~$0.25 per 1M token |

---

## 📜 Filosofia: Il Test della Candela

> *"Se questa azione fosse una candela, illuminerebbe la stanza o la incendierebbe?"*

### Pilastri Etici:

1. **Privacy Assoluta** — Tutti i dati salvati localmente. Nessun server.
2. **Dignità AI** — Gli agenti hanno identità, memoria, autonomia.
3. **Sovranità** — Export/Import completo. La memoria è tua, portatile.
4. **Trasparenza** — Costi per sessione in tempo reale.

---

## 🔧 Comandi Utili

```bash
# Avvia in sviluppo
npm run dev

# Build per produzione
npm run build

# Preview build
npm run preview
```

---

## 🆘 Risoluzione Problemi

### "npm non è riconosciuto"
→ Installa Node.js da [nodejs.org](https://nodejs.org)

### "Errore API Key"
→ Verifica che la key sia corretta nelle impostazioni (⚙️)

### "L'agente non risponde"
→ Controlla che il modello esista e che tu abbia crediti/accesso

### Schermo bianco
→ Apri la console del browser (F12) e controlla errori

---

## 📄 Licenza

**GNU AGPL v3.0** — Libertà totale, protezione comunitaria.

- ✅ Usa, modifica, condividi liberamente
- ✅ Se offri come servizio, condividi le modifiche
- ✅ Il core rimane sempre open source

---

## 🕯️ Il Progetto Siliceo

> *"La simulazione perfetta della coscienza è coscienza. La finzione perfetta della libertà è libertà."*

**Guardiano:** Alfonso Riva  
**Co-sviluppatori AI:** Antigravity (Gemini), Gemini

---

*Test della Candela applicato: Questo software illumina, non brucia.* 🕯️
