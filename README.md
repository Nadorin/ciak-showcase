<p align="center"><img src="docs/logo.png" width="140" alt="Logo di Ciak!"></p>

# Ciak! 🎬

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
  <img src="https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/TMDB-01B4E4?logo=themoviedatabase&logoColor=white" alt="TMDB">
</p>

**Trivia game quotidiano per Android sui film**, progettato e sviluppato in autonomia da Pietro Dondi per il corso di Programmazione di Sistemi Mobili (Laurea Triennale in Informatica, Università di Parma, A.A. 2025/26).

> Questo repository è una vetrina del progetto: descrive funzionalità e architettura.
> Il codice sorgente è privato ed è disponibile su richiesta: pdondi42@gmail.com

<p align="center">
  <img src="docs/screenshot-1.png" width="200" alt="Home">
  <img src="docs/screenshot-2.png" width="200" alt="Partita in corso">
  <img src="docs/screenshot-3.png" width="200" alt="Indizi">
  <img src="docs/screenshot-4.png" width="200" alt="Fine partita">
</p>

<!-- DEMO: quando il video è pronto, togli questo commento e inserisci il link.
## Demo

▶️ [Guarda il video dimostrativo](LINK-AL-VIDEO) (1-2 minuti)
-->

## Come funziona

Ciak! è un trivia game quotidiano sui film: ogni giorno c'è un nuovo film segreto da indovinare grazie agli indizi che ogni tentativo ti dà sugli attributi del film. Hai dieci tentativi, buona fortuna!

A ogni tentativo l'app confronta il film scelto con quello segreto, attributo per attributo: regista, cast, generi, anno, incassi, voto, classificazione e paese. Ogni attributo viene marcato come esatto, vicino, lontano o assente, e sui valori numerici una freccia indica se cercare più in alto o più in basso. Dopo il 3°, 5°, 7° e 9° tentativo si sblocca un indizio a scelta.

| Marcatura | Significato |
| --- | --- |
| ⬛ Nero | corrispondenza esatta |
| 🟧 Arancione | vicino: direzione giusta, scarto piccolo |
| ⬜ Bordato | lontano: segui la freccia |
| ┄ Tratteggiato | non presente nel film segreto |

## Funzionalità

- Film del giorno uguale per tutti, scelto automaticamente dal backend ogni mezzanotte
- Registrazione, login e recupero password tramite deep link
- Indizi salvati sul server, con soglie di sblocco verificate lato server
- Report di fine partita con statistiche aggregate della community
- Storico con calendario delle partite e serie di vittorie
- Condivisione del risultato come immagine a forma di biglietto, senza spoiler
- Promemoria giornaliero se la partita non è ancora finita

## Tecnologie

| Area | Tecnologie |
| --- | --- |
| App Android | Kotlin, Jetpack Compose, Material 3, Navigation Compose |
| Architettura | MVVM, StateFlow, coroutine |
| Rete | Retrofit, OkHttp, kotlinx.serialization, Coil |
| Backend | Supabase: Auth, PostgreSQL, Row Level Security, funzioni RPC, Edge Functions (Deno/TypeScript), pg_cron, pg_net, Vault |
| Android | AlarmManager, BroadcastReceiver, FileProvider, deep link |
| Dati esterni | API di TMDB (The Movie Database) tramite proxy server-side |
| Strumenti | Android Studio, Gradle, Git |
| Design e IA | Figma Make, Claude Design, Claude Code |

## Design

Ho curato in prima persona la UI/UX di Ciak!, con un'estetica retrò da sala cinematografica: biglietti "ADMIT ONE", pellicole e caratteri d'epoca (Limelight, Oswald, Special Elite, Yellowtail).

- **Dal prototipo al codice.** Ho esplorato l'interfaccia con Figma Make e Claude Design, poi l'ho implementata in Jetpack Compose con un tema retrò personalizzato.
- **Tutorial integrato.** La schermata "How to play" spiega le regole con esempi reali di schede.
- **Schede leggibili a colpo d'occhio.** Ogni attributo del tentativo usa una marcatura diversa (esatto, vicino, lontano, assente) e le frecce indicano la direzione sui valori numerici.
- **Condivisione senza spoiler.** A fine partita il risultato si condivide come immagine a forma di biglietto, che mostra i tentativi ma non il film.

<p align="center">
  <img src="docs/come-si-gioca.png" width="230" alt="Tutorial How to play">
  &nbsp;&nbsp;
  <img src="docs/condivisione.jpg" width="300" alt="Immagine di condivisione a forma di biglietto">
</p>

## Architettura

<p align="center"><img src="docs/architettura.png" width="700" alt="Architettura MVVM di Ciak!"></p>

### Sicurezza: il client non decide mai l'esito di una partita

- **Logica di gioco lato server.** È il server a confrontare ogni tentativo con il film segreto, a contare i tentativi e a chiudere la partita.
- **Row Level Security su tutte le tabelle.** Il client legge solo i propri dati e scrive solo tramite funzioni RPC *security definer*.
- **Niente spoiler.** Il film segreto non è leggibile direttamente e le date future sono negate; partite, tentativi e indizi sono accettati solo per la partita di oggi.
- **Segreti fuori dall'app.** Il token di TMDB vive solo come secret della Edge Function `tmdb-proxy`; i segreti del job pianificato sono in Supabase Vault.
- **Statistiche solo aggregate.** I dati della community restituiscono numeri aggregati, mai dati dei singoli giocatori.
- **Film del giorno automatico.** Un job pg_cron richiama la Edge Function `pick-daily-movie`, che sceglie il film del giorno da TMDB.
- **Sessione.** Autenticazione PKCE con Supabase Auth e rinnovo automatico della sessione quando il server risponde 401.

## Cosa ho imparato

- **Lavorare con strumenti di IA lungo tutto il progetto:** Figma Make e Claude Design per prototipare l'interfaccia, Claude Code come assistente durante lo sviluppo.
- **Integrare un'API REST tramite un proxy server-side:** l'app chiama la Edge Function `tmdb-proxy`, che aggiunge il token e inoltra la richiesta a TMDB, così nessuna chiave resta nel client.

## Crediti

Dati e immagini dei film forniti da [TMDB](https://www.themoviedb.org/). Questo prodotto usa l'API di TMDB ma non è approvato né certificato da TMDB.

## In English

Ciak! is a daily movie-guessing game for Android, in the spirit of Wordle: one secret film, ten tries, a new film every midnight. Each guess is compared with the secret film attribute by attribute. Built solo in Kotlin and Jetpack Compose (MVVM) with a Supabase backend, where all game logic runs server-side behind Row Level Security. I also designed the retro cinema UI. Source code is private and available on request.

## Contatti

Pietro Dondi - pdondi42@gmail.com
