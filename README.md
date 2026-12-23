# Passaparola

**Assistenza clienti con AI per piccole attività, modulo Laraxot.**

Passaparola è il modulo di dominio del progetto
[base_passaparola_fila5](https://github.com/laraxot/base_passaparola_fila5):
aiuta una piccola attività a rispondere ai clienti con risposte approvate
dall'attività stessa, passando a un operatore umano quando necessario.

Usa i mattoni agnostici del
[modulo AI](https://github.com/laraxot/module_ai_fila5): base di conoscenza,
generazione della risposta, passaggio a una persona e report.

## Stato

Modulo in sviluppo dentro un'applicazione Laraxot (Laravel modulare,
Filament 5): struttura standard con `app/`, `config/`, `database/`,
`lang/`, `resources/`, `routes/` e `tests/`. Dipendenza dichiarata in
`composer.json`: `laravel/mcp`.

## Documentazione

- [Indice della documentazione](docs/00-INDEX.md)
- [Progetto base](https://github.com/laraxot/base_passaparola_fila5)

## Sviluppo

- Branch di lavoro: `dev`
- I test del modulo vivono in `tests/` e girano nel contesto
  dell'applicazione ospite.

## Contribuire

Apri una issue su [GitHub](https://github.com/laraxot/module_passaparola_fila5/issues)
per proporre modifiche.

## Licenza

MIT, come dichiarato in `composer.json`.

## Confini
Assistenza clienti AI con risposte approvate e passaggio a operatore: notifiche/canali in Notify, clienti in Customer, documenti in Media.

## Documentazione
Manuali per tipo di utente in [`docs/manuals/`](docs/manuals/).
