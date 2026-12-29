# German C1 toolkit

Built with Claude. I defined what each tool should do, tested it in daily use and iterated on it.

Four small web apps that work together as one study routine for learners heading for telc / Goethe C1. Written in plain HTML, CSS and JavaScript, with no build step and no server code.

## How they fit together

```mermaid
flowchart TB
    D["🗓️ <b>Deutsch jeden Tag</b><br/>What do I do today?"]
    W["📚 <b>Wortschatztrainer</b><br/>Learn words and chunks"]
    F["🎯 <b>Fehler-Fokus</b><br/>Fix grammar mistakes"]
    R["💬 <b>Redemittel im Einsatz</b><br/>Use phrases in writing and speech"]
    C["🤖 <b>Claude as tutor (optional)</b><br/>Reviews mistakes, plans the next days"]

    D -->|1. remember| W
    D -->|2. correct| F
    D -->|3. apply| R
    R -.->|my mistakes| F
    W -.-> C
    F -.->|results| C
    R -.-> C
    C ==>|next plan| D

    classDef tool fill:#e8f0fe,stroke:#4a6fa5,color:#1a1a1a
    classDef tutor fill:#fdf0d5,stroke:#c08a2e,color:#1a1a1a
    class D,W,F,R tool
    class C tutor
```

Solid arrows show my daily routine, dotted arrows show what the tools pass on. Practice time is logged in Deutsch jeden Tag. The tutor loop and AI text check are part of my Claude version; the four tools also work without them.

| Tool | Job | What's special |
|---|---|---|
| [Wortschatztrainer](index.html) | Vocabulary | Spaced repetition (FSRS), built-in German audio |
| [Deutsch jeden Tag](tagesplan/index.html) | Daily routine | 15, 60 or 90 minute sessions, streak and calendar |
| [Fehler-Fokus](fehler-fokus/index.html) | Grammar | One rule at a time, with a clear "learned" test |
| [Redemittel im Einsatz](redemittel/index.html) | Active phrases | Short writing and speaking tasks |

## Wortschatztrainer

![Wortschatztrainer](docs/wortschatztrainer.png)

- **Spaced repetition with a memory model (FSRS-4.5):** each word gets its own review interval, so it returns around the time you would forget it
- **Active recall:** gap-fills and building the chunk yourself, not just recognising it
- **Chunks, not single words:** nouns with article and plural, verbs with preposition and case
- **Audio:** built-in Standard German (Hochdeutsch) audio with the Thorsten voice for words, phrases and sentences, or a good system voice if your device has one
- **Frequency first:** common words come before rare ones
- **Exam practice** for telc C1, plus your own words and sentences
- **One-tap daily session** and a bottom tab bar (Heute, Wörter, Üben)

## Deutsch jeden Tag

![Deutsch jeden Tag](docs/tagesplan.png)

- One "today" card in three sizes, so a busy day still counts
- Links straight to the other three tools
- Streak, weekly minutes, calendar heatmap and a countdown to the exam
- This public version starts with an example 150-day plan from your first visit

## Fehler-Fokus

![Fehler-Fokus](docs/fehler-fokus.png)

- 20 grammar topics with short rules, memory aids and exercises
- Each round trains one rule; wrong answers come back the next day
- A topic counts as solved only after 2 clean practice days **and** 2 of your own texts without that mistake

## Redemittel im Einsatz

![Redemittel im Einsatz](docs/redemittel.png)

- Exam phrases grouped by function: opinion, argument, comparison, conclusion and more
- You use them in your own sentences on exam-style topics
- A searchable phrase reference

## Running it

```
python3 -m http.server
```

Then open <http://localhost:8000>. A local server is needed to load the sentence audio from `audio/`.

Progress is saved in your browser (`localStorage`), so it stays on the device you use.

## Public version vs. Claude version

The apps started as Claude artifacts. In this public copy, AI text correction, voice dictation and sync across devices are not available, and the Wortschatztrainer does not send its practice time to the daily plan. Personal study data has been removed.
