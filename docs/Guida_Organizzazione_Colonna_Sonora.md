# Guida all'organizzazione professionale di un progetto di colonna sonora
### Cortometraggio d'animazione (~3 min) — Workflow con Reaper

---

## 1. Struttura delle cartelle

```
NOMEPROGETTO_ColonnaSonora/
├── 00_AMMINISTRAZIONE/
│   ├── Contratto/
│   ├── Cue_Sheet/
│   ├── Fatture_Pagamenti/
│   └── Corrispondenza/
├── 01_MATERIALE_REGIA/
│   ├── Video/
│   │   ├── 00_Bozze_WIP/          ← ogni cut ricevuto, in una sottocartella con data
│   │   └── 01_Locked_Picture/     ← montaggio definitivo
│   ├── Sceneggiatura_Storyboard/
│   ├── Reference_Musicali_Mood/
│   └── Note_e_Feedback_Regia/
├── 02_DIARIO_E_SCADENZE/
│   ├── Diario_di_Progetto.md
│   └── Scadenze_e_Milestone.md
├── 03_REAPER_PROJECT/
│   ├── NOMEPROGETTO_MAIN.RPP
│   ├── 00_Video/
│   ├── 01_Cue_Subprojects/
│   │   ├── M1_NomeScena/
│   │   ├── M2_NomeScena/
│   │   └── ...
│   ├── 02_Media/
│   ├── 03_Render/
│   └── 04_Backup/
├── 04_STEMS_MATERIALE_RICEVUTO/
│   ├── Audio_di_Riferimento/
│   ├── SFX_forniti_dalla_regia/
│   └── Altri_Stems/
├── 05_VERSIONI_CONSEGNATE/
│   └── V1_AAAA-MM-GG/, V2_AAAA-MM-GG/, ...
├── 06_MIX_MASTER/
│   ├── Stems_Export/
│   ├── Mixdown/
│   └── Master/
│       ├── Master_Streaming_-14LUFS/
│       ├── Master_Broadcast_-23-24LUFS/
│       └── Master_Festival_Cinema_-27LUFS/
└── 07_CONSEGNA_FINALE/
    ├── Audio_Finale/
    └── Documentazione_Consegna/
```

**Perché è organizzata così**

La numerazione (00, 01, 02...) non è decorativa: rispecchia l'ordine in cui il materiale entra ed esce dal progetto — amministrazione e materiale ricevuto all'inizio, produzione al centro, consegna alla fine. Questo è il principio che torna in tutti i workflow professionali di post-produzione video/audio (v. risorse §5): tenere il *materiale ricevuto* separato dal *materiale prodotto*, e le *bozze* separate dalle *consegne ufficiali*, evita il problema più comune — non sapere più qual è la versione "vera" di un file.

Punti da notare:
- **01_MATERIALE_REGIA** è a sola lettura per te: qui non modifichi nulla, ci metti solo quello che ricevi. Se devi lavorarci sopra (es. tagliare un reference audio), lavora su una copia altrove.
- **04_STEMS_MATERIALE_RICEVUTO** è distinto da 01 perché contiene specificamente materiale *audio* che potresti dover importare nel progetto Reaper (dialoghi guida, SFX), mentre 01 è più generale (video, script, note).
- **05_VERSIONI_CONSEGNATE** contiene solo le consegne ufficiali alla regia, non ogni bounce che fai per te stesso — quelli restano in 03_REAPER_PROJECT/03_Render.

---

## 2. Convenzione di naming (file e versioni)

Il sistema più diffuso tra compositori professionisti per il cinema (fonte: Ryan Leach, compositore — *"Film Scoring 101: Naming Files for Clarity"*) è:

```
NOMEFILM_[cue]_[titolo breve]_v[versione]_TC[timecode]_[iniziali].wav
```

Esempio: `VOLPE_M2_Risveglio_v3_TC000145_MR.wav`

- **NOMEFILM**: acronimo breve del progetto — sempre lo stesso, ti serve a distanza di anni per ritrovare file nei tuoi archivi.
- **M[cue]**: il numero di cue (M1, M2, M3...). È la convenzione standard del cinema, nata quando i film erano su pellicola e ogni bobina/reel aveva le sue cue numerate — oggi è ancora lo standard perché elimina ogni ambiguità quando tu, la regia o il music editor dovete riferirvi "a quella musica lì" senza equivoci. Per un corto di 3 minuti userai probabilmente 3-8 cue in tutto.
- **Titolo breve**: massimo 2-3 parole (consiglio di un music editor professionista, Shie Rozow: nomi troppo lunghi rendono illeggibili le cue sheet). Se la regia si riferisce già a una scena con un nome ("la scena del risveglio"), usa quello — non inventarne uno tuo.
- **v[versione]**: incrementa *ogni volta* che modifichi il contenuto musicale. Se ristampi lo stesso identico audio (es. per correggere un click nel bounce), usa un punto: v3 ristampato diventa v3.1 — così è chiaro che il contenuto è identico.
- **TC[timecode]**: il timecode di sincronizzazione nel film (es. TC000145 = 00:01:45). Utile come backup anche se il file ha già un timestamp — elimina ambiguità quando la regia guarda "l'ultimo edit".
- **Iniziali**: se sei l'unico compositore non è strettamente necessario, ma è utile se lavori anche con un music editor o co-compositore.

**Naming delle versioni consegnate** (cartella `05_VERSIONI_CONSEGNATE`): usa `V[n]_AAAA-MM-GG` e dentro un piccolo `note.txt` con cosa contiene / cosa è cambiato. Questo — insieme alla data del cut a cui la musica è conformata — è esattamente ciò che consiglia anche l'articolo *Film Scoring Tips* sul superare la revisione dei primi cue con la regia: la causa più comune di incomprensioni è non sapere a quale versione del montaggio corrisponde una data versione della musica.

**Regola pratica per Reaper**: salva versioni incrementali del progetto principale ai passaggi importanti (bozza inviata, revisione, versione bloccata) con `Save As` e suffisso `_v01`, `_v02`... Per il lavoro di routine minuto per minuto, invece, affidati al backup automatico (vedi §4) — non serve salvare manualmente ogni piccola modifica come nuova versione, altrimenti il sistema diventa ingestibile.

---

## 3. Diario e scadenze

Ti ho già creato due file operativi in `02_DIARIO_E_SCADENZE/`:

- **Diario_di_Progetto.md**: una voce per ogni sessione rilevante, con 4 campi fissi (Attività / Materiale ricevuto-inviato / Decisioni prese / Prossimi passi). Serve sia a te — per ricordare *perché* hai fatto una scelta creativa tre mesi dopo — sia come prova scritta verso la regia in caso di incomprensioni su cosa è stato deciso e quando.
- **Scadenze_e_Milestone.md**: una tabella con le tappe principali (spotting, bozze, revisioni, mix, master, consegna) e le relative date.

Puoi tenerli come file di testo/markdown (semplici, versionabili, apribili ovunque) oppure trasferirli su un foglio Google Sheets/Excel se preferisci una vista calendario — l'importante è che siano **un'unica fonte aggiornata**, non sparsi tra email, note sul telefono e post-it.

---

## 4. Workflow Reaper: progetto principale + subproject per ogni cue

Reaper ha una funzione fatta apposta per questo, chiamata **Subproject** (introdotta in Reaper 5.11): permette di trattare un intero progetto Reaper come se fosse un singolo media item dentro un altro progetto. È lo strumento giusto per gestire un cortometraggio: un progetto "MAIN" che contiene il film intero, e ogni cue come sotto-progetto indipendente.

### Come funziona tecnicamente
- Ogni volta che salvi un Subproject, Reaper lo renderizza e salva un file `.RPP-PROX` accanto all'`.RPP` — è quello che senti in playback nel progetto principale.
- Il Media Explorer di Reaper riconosce i file `.RPP-PROX` e li tratta come audio: puoi sfogliarli e ascoltarli come file normali.
- Puoi differire il render (tasto destro sulla tab del progetto → "Defer rendering of subprojects") per non aspettare un render ad ogni salvataggio mentre componi.

### Setup pratico per il tuo corto
1. **Progetto MAIN**: importa il video (bozza o locked picture da `01_MATERIALE_REGIA/Video/`), imposta il frame rate corretto, e segna con dei marker i punti dove entra/esce ogni cue.
2. **Per ogni cue**: `Insert > New Subproject` nel punto del timeline dove entra la musica, oppure seleziona delle tracce già scritte e usa "Move tracks to new Subproject". Salvalo dentro `03_REAPER_PROJECT/01_Cue_Subprojects/M1_NomeScena/`.
3. Doppio click sul Subproject nel MAIN lo apre in una tab separata — lì componi liberamente, con il tuo tempo/metrica indipendenti dal resto del film (fondamentale se un cue ha cambi di tempo che non devono "contaminare" gli altri cue).
4. Attiva "Synchronize any parent projects on playback" + "Run background projects" (tasto destro sulla tab) quando vuoi sentire il cue nel contesto dell'intero film; disattivali quando vuoi lavorare il cue in isolamento.
5. **Template di traccia**: crea un track template con il tuo instrumentation di base (VEPro/librerie/routing) e caricalo in ogni nuovo subproject — ti risparmia di ricostruire il routing per ogni cue da zero (consiglio ricorrente nei thread di compositori professionisti su VI-Control).

### Un'alternativa che alcuni professionisti preferiscono
In discussioni tra compositori professionisti (VI-Control, thread *"Reaper and using sub projects on film projects"*) emerge un'alternativa più "leggera": invece di lasciare i Subproject live agganciati al MAIN (che si possono disallineare se sposti il progetto o cambi il timecode di partenza), si lavora ogni cue come **progetto Reaper separato e indipendente**, e si trascina nel MAIN solo il **wav renderizzato** come riferimento, sostituendolo manualmente ogni volta che il cue cambia. È leggermente meno automatico, ma più semplice da gestire quando i cue sono molti o cambiano spesso timecode. Per un corto di 3 minuti con poche cue, il metodo Subproject "puro" (punti 1-5 sopra) è probabilmente il più comodo — ma sappi che esiste questa alternativa se ti senti più a tuo agio a tenere tutto separato.

### Mix & Master come sotto-progetto
Lo stesso principio dei Subproject si applica al mastering (è uno degli usi "canonici" descritti dalla documentazione tecnica di Reaper): quando ogni cue è finito, esporti lo stem/mixdown finale in `06_MIX_MASTER/Stems_Export/`, poi li importi come Subproject/media item dentro un progetto dedicato in `06_MIX_MASTER/` dove applichi la catena di mix e mastering finale. Il vantaggio: puoi ancora fare doppio click su un cue per un ultimo ritocco, e l'aggiornamento si propaga automaticamente nel progetto di mix — utile nella fase finale quando la regia chiede piccole modifiche dell'ultimo minuto.

---

## 5. Specifiche di consegna (cosa non avevi chiesto, ma è rilevante)

Il target di loudness del master **cambia in base a dove verrà distribuito il corto** — chiedilo alla regia il prima possibile, non alla fine:

| Destinazione | Target loudness | Standard |
|---|---|---|
| Streaming/online generico | circa -14 LUFS integrati | uso comune, poi normalizzato dalla piattaforma |
| Broadcast TV | -23 LUFS (EU) / -24 LUFS (USA) | EBU R128 / ATSC A/85 |
| Proiezione festival/cinema | circa -27 LUFS | standard prossimo al theatrical (es. Netflix) |

Nota importante: **gli stem che consegni non devono avere processing sul master bus** (limiter/compressore finale) — quello lo decide chi farà il mix definitivo del film (dialoghi + musica + effetti). Solo il **mix stereo finale** (se te lo chiedono) va portato al loudness target concordato. Per questo la cartella `06_MIX_MASTER` separa "Stems_Export" (puliti, senza master bus processing) da "Master" (con processing, per target specifici).

Se il corto sarà sottoposto a un mix di dialoghi/effetti/musica insieme (tipico anche per l'animazione), è probabile che ti chiedano lo **stem musica (MX)** separato — tienilo pronto anche se non richiesto esplicitamente da subito.

---

## 6. Risorse professionali (letto e verificato)

### Su Reaper e Subproject/scoring
- **Sound On Sound — "Reaper Subprojects"** (soundonsound.com/techniques/reaper-subprojects): l'articolo tecnico di riferimento, scritto dal team Reaper stesso, con 4 videodemo integrati. Spiega in dettaglio il setup dei Subproject e li applica esplicitamente al caso "music for picture".
- **A Sound Effect — "Reaper for Game Audio, Part III: Project Scopes & Subprojects"** (asoundeffect.com): ottimo anche per l'animazione — spiega l'approccio "per reel" e "per stem" nell'organizzare un progetto lungo con Subproject.
- **VI-Control, thread "Who is using Reaper for Film Scoring?"**: discussione lunga tra compositori professionisti reali che usano Reaper per film, con dettagli pratici su routing VEPro e template per subproject.
- **VI-Control, thread "Reaper and using sub projects on film projects"**: confronto diretto tra l'approccio Subproject "puro" e quello con render manuale — utile per decidere quale preferisci.
- **Keram's Book Report — "Tips, Tricks and Hacks for Scoring With Cockos Reaper"**: oltre ai Subproject, consiglia di tracciare i timecode IN/OUT di ogni cue su un Google Sheet condiviso con l'eventuale music editor — pratica utile anche per un corto piccolo, se lavori a stretto contatto con la regia sul montaggio.

### Video tutorial

Una premessa onesta: **non esiste un unico corso "Reaper per compositori di colonne sonore" completo e organico** — è una nicchia. Il materiale migliore è distribuito tra tutorial generali su Reaper, video mirati su singole funzioni (sync video, subproject), e thread di forum dove compositori professionisti condividono video fatti da loro. Te li organizzo per livello, così sai in che ordine guardarli.

**1. Basi di Reaper (se vuoi essere solido sul programma prima di applicarlo allo scoring)**
- **ReaperMania / Kenny Gioia** (reaper.fm/videos.php, canale YouTube "REAPER Mania"): serie gratuita ufficialmente supportata da Cockos (gli sviluppatori di Reaper) — il riferimento più solido e completo per il programma in generale.
- **"Tutorials Reaper Italiano"** (playlist YouTube) e **REAPERIANI** (canale di Francesco Bonalume, YouTube): se preferisci contenuti in italiano per le basi — routing, editing, registrazione.

**2. Lavorare con il video dentro Reaper (sincronizzazione, frame rate, export)**
- **"The EASIEST way to sync music to picture in REAPER" (Film Composing Tutorial)** — YouTube: breve e diretto, mostra proprio il flusso "importo il video, sincronizzo la musica, esporto" che ti serve per il corto.
- **Emilio Di Donato — "Sonorizzare un video con Reaper"** (PDF/slide, in italiano): guida base ma molto chiara su come importare un video in Reaper, tenerlo agganciato all'audio, ed esportarlo con la nuova colonna sonora — utile soprattutto per capire il rapporto tra frame rate del video e render finale, un punto dove capitano più errori.
- **VI-Control, thread "Reaper and Video Sync"**: se ti serve sincronizzare Reaper con un video player esterno via timecode MTC/MMC (utile solo se lavori con setup multi-computer, altrimenti puoi ignorarlo per un corto di 3 minuti).

**3. Scoring workflow specifico (Subproject, gestione di un intero film)**
- I **4 video-demo integrati nell'articolo Sound On Sound "Reaper Subprojects"** (linkati direttamente nell'articolo, §6 sopra): sono la dimostrazione più autorevole, fatta dal team che ha introdotto la funzione.
- **"Film Scoring in Reaper (Tutorial)"** — YouTube: setup pratico di un progetto di scoring in Reaper da zero.
- I **video di "Caleb"** citati nel thread VI-Control *"Who is using Reaper for Film Scoring?"*: un compositore professionista ha girato due video su richiesta della community — uno sul routing VEPro, uno specifico sui Subproject per lo scoring. Sono linkati dentro il thread stesso (non hanno un canale dedicato, sono video "artigianali" ma con contenuto molto pratico e specifico, raro da trovare altrove).
- **nvk_SUBPROJECT** (tutorial YouTube nel bundle nvk_WORKFLOW): se vuoi velocizzare la creazione dei subproject con uno script invece che a mano.

**4. Mixing/mastering in Reaper**
- **Groove3 — "Reaper Tips & Tricks" e "Mixing in Reaper"** (groove3.com, a pagamento): corsi strutturati di Kenny Gioia, buoni per la fase finale di mix.
- **Manuale online di ReaClassical** (reaclassical.org/manual): oltre al toolkit, è anche una documentazione dettagliata e ben scritta su editing source-destination e mastering in Reaper — vale la pena leggerlo anche solo come materiale didattico, non serve installare per forza il toolkit.

**5. Se vuoi risorse sulla scrittura della colonna sonora in sé (non sul software)**
Visto che la parte più difficile spesso non è Reaper ma capire *cosa* scrivere per le immagini: il corso **"Come comporre una Colonna Sonora"** (vfxwizard.com, in italiano) tratta temi come underscoring, diegetico/extra-diegetico, struttura narrativa applicata alla musica — complementare, non sovrapposto, a tutto il materiale tecnico sopra.

### Script e template avanzati
- **nvk_SUBPROJECT** (parte del bundle nvk_WORKFLOW): script che velocizza la creazione/gestione dei Subproject, con tutorial video su YouTube.
- **ReaClassical** (reaclassical.org): toolkit professionale (quasi-ufficiale) per workflow orchestrale/classico in Reaper — editing source-destination, routing per sezioni orchestrali, mastering. Pensato per registrazioni orchestrali/album classici, ma le tecniche di editing ed export sono ottime da applicare anche alla fase di mix/master della tua colonna sonora.
- **Orchestral Template For Reaper (OTR)** (orchestraltemplateforreaper.com): template orchestrale professionale molto usato e citato nei forum di compositori — buona base se vuoi costruire un template di traccia solido da riusare in ogni Subproject-cue.

### Naming, cue sheet, consegna
- **Ryan Leach — "Film Scoring 101: Naming Files for Clarity"**: la fonte della convenzione di naming proposta sopra.
- **Film Scoring Tips — "5 tips to get (most of) your first cues approved"**: naming legato alle versioni del montaggio, utile per capire come evitare il problema più comune con la regia (musica sincronizzata al cut sbagliato).
- **Shie Rozow — "Quick Tip: Cue Names"**: regole pratiche sulla brevità dei nomi dei cue.
- **ASCAP — Cue Sheet Corner** e **sound-how.com — Cue Sheet Guide (con template gratuito)**: utile per capire come compilare la cue sheet, anche se in Italia il riferimento sarà SIAE piuttosto che ASCAP/BMI — il formato delle informazioni richieste è comunque simile.
- **Tools for Film — "Audio Delivery Standards for Film and Television"** e **Forte — "Post-Production Audio Deliverables Checklist"**: fonte dei target LUFS riportati in §5.
- **VI-Control — "At what audio levels should you deliver your stems/mix for film"**: discussione pratica tra compositori su come impostare i livelli degli stem (nessun master bus processing, stem = mix di riferimento).

### Backup
- **Reaper Backup 101** (promixacademy.com): come configurare i backup automatici timestampati in Reaper (Preferences > Project > Project Saving) — ti consiglio di puntarli sulla cartella `03_REAPER_PROJECT/04_Backup/` creata nel template.

---

## 7. Altre cose emerse dalla ricerca, non richieste ma utili

- **Regola del backup 3-2-1**: almeno 3 copie dei tuoi file, su 2 supporti diversi, di cui 1 fuori sede (es. cloud). I progetti di scoring con librerie orchestrali possono diventare pesanti e un solo hard disk guasto può far perdere mesi di lavoro — vale la pena impostarlo fin dall'inizio, non a lavoro finito.
- **Nomi di file "cross-platform safe"**: evita spazi, accenti, apostrofi e caratteri speciali nei nomi di file/cartelle (usa `_` al posto degli spazi) — ti risparmia problemi se collabori con qualcuno su Mac/Windows o carichi su cloud/server della produzione.
- **Mai sovrascrivere**: la regola d'oro di tutta questa organizzazione è una sola — non sovrascrivere mai un file esistente con una nuova versione. Incrementa sempre il numero di versione. Anche se sei sicuro che la vecchia versione non serva più, tienila: costa pochissimo in spazio disco, costa moltissimo in tempo se ti serve recuperarla.
- **Cue sheet anche per un corto**: se il cortometraggio verrà distribuito (festival, streaming, YouTube con monetizzazione), la cue sheet non è solo burocrazia — è quello che permette a te di essere pagato in diritti se la musica viene eseguita pubblicamente. Vale la pena compilarla man mano, non a ridosso della consegna.
