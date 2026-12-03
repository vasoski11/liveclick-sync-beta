# LiveClick Sync — BETA

**🇮🇹 Italiano** · [🇬🇧 English](#english)

> ⚠️ **Versione BETA.** Il programma funziona ma è ancora in sviluppo: alcune funzioni cambieranno e potresti
> trovare errori. Ogni aggiornamento arriva da solo, all'avvio del programma.

LiveClick Sync è un programma per Windows per musicisti e band:

- **Click Creator** – da una canzone crea in automatico la traccia per le cuffie in-ear: click a tempo con il brano,
  voce del direttore in inglese («Verse… 1 2 3 4») e una guida sintetica degli strumenti.
- **Regista AI** – una chat in cui chiedi a parole cosa cambiare («alza le chitarre nel ritornello»).
- **Separazione strumenti** – voce, batteria, basso, chitarre, tastiere e altro in tracce separate.
- **Sincronizzazione LIVE/CLICK**, **Editor audio e Studio**, **accordatore**, **metronomo**.

L'audio dei tuoi brani resta sul tuo computer: non viene mai caricato su internet.

## Cosa serve

| | |
|---|---|
| Sistema | Windows 10 o 11 a 64 bit |
| Internet | **sempre**, mentre usi il programma (controllo dell'account) |
| Spazio su disco | circa 1 GB per il programma + 3-5 GB per i motori AI (scaricati una volta sola, al primo uso) |
| Scheda video | facoltativa: con una NVIDIA la separazione è molto più veloce |
| Account | sì: si richiede dal programma (vedi sotto) |

## Installazione

1. Apri la pagina **[Releases](../../releases/latest)** e scarica `LiveClickSync-Setup-<versione>.exe`.
2. Aprilo. Windows potrebbe mostrare **«Windows ha protetto il PC»**: è normale per i programmi nuovi non ancora
   firmati con un certificato a pagamento. Premi **Ulteriori informazioni** → **Esegui comunque**.
3. L'installazione dura un minuto e non chiede la password di amministratore. Sul desktop trovi **LiveClick Sync**.

## Primo avvio: l'account

1. All'avvio si apre la finestra di accesso.
2. Se non hai ancora un account premi **Richiedi accesso…**, scrivi nome, e-mail e due parole su di te.
3. Ricevi subito un'e-mail di conferma. Quando la richiesta viene approvata ti arriva una seconda e-mail con una
   **password temporanea**.
4. Accedi con la tua e-mail e la password temporanea: il programma ti chiede subito di sceglierne una tua.

Il programma funziona solo con internet attivo: se la connessione cade, la finestra si blocca finché non torna.

## Al primo uso delle funzioni AI

La prima volta che separi un brano o crei una click, il programma scarica i suoi motori AI (PyTorch, i modelli di
separazione, la voce del direttore). Ci vogliono alcuni minuti e serve solo **una volta**: lo vedi scritto nella
barra di stato. Le volte successive parte subito.

## Chiave API AI (facoltativa, gratuita)

Tutto funziona anche senza. Con una chiave **Google Gemini** sblocchi la **chat del Regista AI** in Click Creator:
gli scrivi cosa vuoi cambiare negli avvisi e nei volumi, ti risponde e lo applica, e puoi annullare ogni modifica.

Come ottenerla (2 minuti):

1. Vai su **[aistudio.google.com/apikey](https://aistudio.google.com/apikey)** e accedi con un account Google.
2. Premi **Create API key** (Crea chiave API) e copia la chiave (inizia con `AIza…` oppure `AQ.…`).
3. In LiveClick Sync: **Click Creator** → scheda **Regista AI** → incolla la chiave → **Salva**.

Il piano gratuito di Google basta per un uso normale. Al servizio AI vengono inviati solo numeri e nomi delle parti
del brano (tempo, battute, quali strumenti suonano), **mai l'audio**. La chiave resta salvata solo sul tuo computer.

## Privacy

- L'audio dei tuoi brani non lascia mai il computer.
- Per l'account conserviamo nome, e-mail, data di creazione e il numero di computer collegati.
- Con la chiave Gemini, le richieste della chat vanno a Google con la tua chiave (vedi sopra cosa contengono).

## Problemi o domande

Rispondi a una delle e-mail che hai ricevuto da LiveClick Sync.

---

<a name="english"></a>
# LiveClick Sync — BETA (English)

> ⚠️ **BETA version.** The program works but is still being developed: some features will change and you may meet
> bugs. Updates arrive by themselves when the program starts.

LiveClick Sync is a Windows program for musicians and bands:

- **Click Creator** – turns a song into an in-ear guide track automatically: a click that follows the song, an
  English director voice ("Verse… 1 2 3 4") and a synthetic guide of the instruments.
- **AI Director** – a chat where you ask in plain words what to change ("raise the guitars in the chorus").
- **Stem separation** – vocals, drums, bass, guitars, keys and more on separate tracks.
- **LIVE/CLICK sync**, **Audio editor and Studio**, **tuner**, **metronome**.

Your songs' audio stays on your computer: it is never uploaded.

## Requirements

| | |
|---|---|
| System | Windows 10 or 11, 64-bit |
| Internet | **always**, while you use the program (account check) |
| Disk space | about 1 GB for the program + 3-5 GB for the AI engines (downloaded once, on first use) |
| Graphics card | optional: an NVIDIA card makes separation much faster |
| Account | yes: requested from inside the program (see below) |

## Install

1. Open **[Releases](../../releases/latest)** and download `LiveClickSync-Setup-<version>.exe`.
2. Run it. Windows may show **"Windows protected your PC"**: this is normal for new programs that are not signed with
   a paid certificate. Click **More info** → **Run anyway**.
3. Installing takes a minute and needs no administrator password. **LiveClick Sync** appears on your desktop.

## First start: your account

1. The sign-in window opens.
2. No account yet? Click **Request access…**, enter your name, e-mail and a few words about you.
3. You get a confirmation e-mail right away. When the request is approved, a second e-mail brings a **temporary
   password**.
4. Sign in with your e-mail and the temporary password: the program asks you to choose your own straight away.

The program works only while online: if the connection drops, the window locks until it is back.

## First use of the AI features

The first time you separate a song or create a click, the program downloads its AI engines (PyTorch, the separation
models, the director's voice). It takes a few minutes and happens **once**; the status bar shows the progress.

## AI API key (optional, free)

Everything works without it. A **Google Gemini** key unlocks the **AI Director chat** in Click Creator: tell it what
to change in the cues and volumes, it answers and applies it, and every change can be undone.

How to get one (2 minutes):

1. Go to **[aistudio.google.com/apikey](https://aistudio.google.com/apikey)** and sign in with a Google account.
2. Click **Create API key** and copy it (it starts with `AIza…` or `AQ.…`).
3. In LiveClick Sync: **Click Creator** → **AI Director** tab → paste the key → **Save**.

Google's free tier is enough for normal use. Only numbers and part names of the song (tempo, bars, which instruments
play) are sent to the AI service, **never audio**. The key is stored on your computer only.

## Privacy

- Your songs' audio never leaves your computer.
- For your account we keep your name, e-mail, creation date and the number of computers in use.
- With a Gemini key, chat requests go to Google with your key (see above for what they contain).

## Problems or questions

Reply to any e-mail you received from LiveClick Sync.

---

© LiveClick Sync. All rights reserved. This repository contains only the installer and its documentation; the
program's source code is not public. Third-party components keep their own licences (see `COMPONENTI.txt` in the installed
program's folder).
