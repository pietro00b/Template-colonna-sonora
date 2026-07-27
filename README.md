# 🎬 Template — Organizzazione Colonna Sonora per Cortometraggio (Reaper)

Repository template per organizzare in modo professionale la scrittura di una colonna sonora per cortometraggio, con workflow basato su Reaper (progetto principale + subproject per ogni cue). Guida completa in [`docs/Guida_Organizzazione_Colonna_Sonora.md`](docs/Guida_Organizzazione_Colonna_Sonora.md).

Questo repository resta su GitHub come **copia master del template**. Per ogni nuovo progetto scaricare una copia in locale e lavorare lì — non serve creare un nuovo repository GitHub ogni volta.

---
 

## Struttura

```
├── 00_AMMINISTRAZIONE/        contratto, cue sheet, fatture, corrispondenza
├── 01_MATERIALE_REGIA/        video ricevuti, sceneggiatura, reference, note/feedback
├── 02_DIARIO_E_SCADENZE/      diario di progetto + tabella scadenze
├── 03_REAPER_PROJECT/         progetto MAIN + un subproject per ogni cue
├── 04_STEMS_MATERIALE_RICEVUTO/  audio ricevuto da terzi (SFX, dialoghi guida...)
├── 05_VERSIONI_CONSEGNATE/    consegne ufficiali alla regia, per versione+data
├── 06_MIX_MASTER/             stem export, mixdown, master per streaming/broadcast/festival
├── 07_CONSEGNA_FINALE/        consegna definitiva alla produzione
└── docs/Guida_Organizzazione_Colonna_Sonora.md   spiegazione completa + risorse
```

Ogni cartella contiene un `LEGGIMI.md` che spiega cosa ci va dentro.

## Cosa personalizzare ad ogni nuovo progetto

- Rinomina le sottocartelle placeholder in `03_REAPER_PROJECT/01_Cue_Subprojects/` (es. `M1_NomeScena`) con i cue reali definiti nella sessione di spotting — **un cue è un tratto continuo di musica**, non una scena del montaggio (vedi guida per l'esercizio di spotting).
- Compila `02_DIARIO_E_SCADENZE/Scadenze_e_Milestone.md` con le date reali del progetto.
- Sostituisci "NOMEFILM" negli esempi di naming file (vedi guida, §2) con l'acronimo del tuo progetto.
