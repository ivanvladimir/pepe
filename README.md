# PEPE — Programa de Entrenamiento con Pacientes Estandarizados

PEPE is a virtual patient for training psychology students in brief interventions
on mental health and addictions. The student plays the psychologist; PEPE plays
**José González**, a 30-year-old delivery driver who comes to a first session
worried about his drinking. When the conversation ends, PEPE writes an
evaluation of how the student did.

It is a bot project for [chatvoice](https://github.com/ivanvladimir/chatvoice),
developed by [UMIIBA](https://sites.google.com/view/umiiba/inicio)
([Facultad de Psicología](https://www.psicologia.unam.mx/)) and
[IIMAS](https://www.iimas.unam.mx), UNAM, within the project PAPIIT-TA300124.

All content (prompts, pages, messages) is in Spanish.

## How it works

The dialogue is defined in `main.yaml`:

1. **Greeting** — PEPE introduces himself (`GREET` in `resources/messages.yaml`).
2. **Main loop**, repeated until the conversation is finished:
   - listen to the student (`intervencion_doctor`);
   - build a summary of what PEPE has already told the student
     (`build_shared_info` in `plugins/filters.py`, from the `mentioned` slot);
   - answer in character with the `main` prompt, which holds the patient's
     story, the information already shared, and how he should move through the
     session;
   - run the `extract_info` prompt over the student's turn to update the state
     and decide whether the session is over (`_finished`).
3. **Farewell.**
4. **Cleanup** — the `evaluation` prompt scores the conversation against 10
   brief-intervention criteria (introduction, risk screening, consumption
   pattern, consequences, reinforcing change, strategies, action plan,
   follow-up appointment…) and saves the result as an "Evaluación" document the
   student can read under *Mis conversaciones*.

The patient's biography lives in the `bio` slot of `main.yaml`; change it there
and in `content/ficha.md` to create a different case.

## Layout

```
config.toml           chatvoice project config (template and content dirs)
main.yaml             dialogue script: strategies, slots, script, cleanup
plugins/filters.py    helper functions callable from the script (.keyword, .build_shared_info)
resources/prompts.yaml  LLM prompts: main (patient), extract_info, evaluation
resources/messages.yaml canned messages (GREET)
content/              Markdown pages shown in the site:
  main.md               welcome / login
  ficha.md              patient record the student reads before the session
  information.md        experiment information
  help.md               FAQ
  about.md              credits
  aviso_privacidad_*.md privacy notices
templates/            overrides of chatvoice's front and API templates
static/               logos
```

## Running

PEPE runs inside a chatvoice installation. Follow chatvoice's
[installation guide](https://github.com/ivanvladimir/chatvoice/blob/main/docs/installation.md),
and set an LLM in its `.env` (e.g. `LLM_PROVIDER=google` and `GOOGLE_API_KEY`).

Then put this repository in chatvoice's `conversations/` directory:

```bash
cd chatvoice
git clone git@github.com:ivanvladimir/pepe.git conversations/pepe
```

Try it in the terminal:

```bash
uv run python -m chatvoice.main console conversations/pepe
```

Or serve it on the web, where it is available at `/chat/pepe`:

```bash
uv run python -m chatvoice.main server
```

Access is limited to invited users; create their accounts from chatvoice's
administration (see its
[administration guide](https://github.com/ivanvladimir/chatvoice/blob/main/docs/administration.md)).

See chatvoice's
[writing bots guide](https://github.com/ivanvladimir/chatvoice/blob/main/docs/writing-bots.md)
for the script syntax used in `main.yaml`.
