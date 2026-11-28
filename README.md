# Spotlight
[![main - Bygg, test og deploy](https://github.com/navikt/helse-spotlight/actions/workflows/main.yml/badge.svg)](https://github.com/navikt/helse-spotlight/actions/workflows/main.yml)

Holder oversikt over kommandokjeder som sitter fast i [Spesialist](https://github.com/navikt/helse-spesialist), påminner Spesialist om dem og varsler på Slack.

## Hva appen gjør

- Lagrer kommandokjeder som Spesialist har suspendert, og fjerner dem igjen når de er ferdige eller avbrutt.
- Hver halvtime påminner den Spesialist om kommandokjeder som har stått stille i mer enn en halvtime. Spesialist kan da for eksempel sende et behov på nytt, slik at kjeden kommer videre uten å vente på et nytt godkjenningsbehov fra Spleis.
- Klokka 6 hver hverdag poster den en oversikt over kommandokjedene som sitter fast, på Slack.

## Integrasjoner

- **Mottar** hendelser om kommandokjeder fra Spesialist, og tidshendelser fra [sprute](https://github.com/navikt/helse-sprute), på rapiden.
- **Sender** påminnelser (`kommandokjede_påminnelse`) til Spesialist på rapiden.
- **Poster** meldinger på Slack.

## Format på Commit-meldinger 
I dette repoet skal det commites på dette formatet:
- `[gitmoji] [teksten din]`

  gitmoji finner du her: (https://gitmoji.dev/)
- Eksempel: ✅ Test automatisering uten varsel

NB: Husk å bytte til å bruke unicode characters i stedet for `:<emote>:` notasjon

## Manuell påminnelse
Fyll ut denne og send den fra spout.ansatt.dev.nav.no eller spout.intern.nav.no:
```json
{
  "@event_name": "kommandokjede_påminnelse",
  "@id": "{{uuidgen}}",
  "commandContextId": "<fyll meg ut>",
  "meldingId": "<fyll meg ut>"
}
```
Dataene kan du finne i logger eller databasen til spesialist (eller spotlight).

## Henvendelser
Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

### For NAV-ansatte
Interne henvendelser kan sendes via Slack i kanalen [#sykepenger-værsågod](https://nav-it.slack.com/archives/C019637N90X).
