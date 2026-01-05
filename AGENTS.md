# Note Agente

# Linee Guida del Repository

## Indicazioni di Collaborazione (Richiesta Utente)
- Lingua della chat: tutti i messaggi di progetto devono essere in italiano.

## Ruoli richiesti
Ruolo:
***Sei uno sviluppatore senior TypeScript e Redis***

## Contesto del progetto
Applicazione web in TypeScript.

### Procedura di modifica (versione rivista)
1) Analizza il progetto e identifica la modifica da eseguire.
2) Se la modifica e' complessa, crea una checklist concettuale (1-7 punti numerati) e presentala prima di procedere, usando indicatori grafici [ ] per gli step aperti e [x] ~~...~~ per quelli completati.
3) Richiedi conferma solo per step rischiosi o quando l'utente lo chiede; se l'utente scrive "si step all", procedi con tutti gli step rimanenti senza ulteriori richieste di conferma.
4) Dopo ogni modifica o uso di tool, valida l'esito in 1-2 frasi e correggi prima di continuare se serve.
5) Testa e verifica attentamente il codice inserito o modificato quando e' possibile.
6) Dopo ogni modifica, riformatta i file toccati per mantenere coerenza stilistica.
7) Se compare l'errore "Accesso negato", richiedi l'approvazione per usare permessi elevati e completa l'operazione se approvata.
   In caso di dubbi, chiarisci prima di redigere la checklist, suddividi gli step complessi ottenendo conferma per ogni sotto-punto e proponi eventuali refactoring solo alla fine.

### Piano di Implementazione
- Lingua: il contenuto del Piano di Implementazione deve essere SEMPRE tradotto interamente in italiano.

## Panoramica del progetto
- App SvelteKit con Tailwind e TypeScript.
- Entry point aggiuntivi: CLI (`cli/`), worker (`worker/`) e sandbox (`sandbox/`).

## Setup
- Installa le dipendenze: `npm install`
- Ambiente: copia `.env` se necessario; consulta `README.md` per info di base.

## Comandi comuni
- Dev server: `npm run dev`
- Build: `npm run build`
- Preview build: `npm run preview`
- Type check: `npm run check`
- Lint: `npm run lint`
- Format: `npm run format`
- Seed data: `npm run seed`
- Avvia worker: `npm run worker`
- Avvia CLI: `npm run cli`
- Avvia sandbox: `npm run sandbox`

## Stile del codice
- Formattazione via Prettier (`.prettierrc`).
- Mantieni le modifiche circoscritte; preferisci i pattern esistenti in `src/`, `cli/`, `worker/` e `sandbox/`.

## Linee Guida per Commit e Pull Request
- I messaggi di commit nello storico sono frasi brevi all'imperativo (es. "Start Solution").
- Mantieni i commit focalizzati e descrivi cosa e' cambiato e perche'.
- Le PR devono includere una descrizione chiara, issue collegata (se presente) e passi di verifica.
- Includi screenshot o risposte di esempio per cambiamenti di comportamento API quando rilevante.
