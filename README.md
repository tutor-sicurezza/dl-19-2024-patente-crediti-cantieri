# dl-19-2024-patente-crediti-cantieri

[![License: CC BY-SA 4.0](https://img.shields.io/badge/Data-CC--BY--SA%204.0-blue.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![License: MIT](https://img.shields.io/badge/Code-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Italy](https://img.shields.io/badge/country-Italy-008c45.svg)](https://it.wikipedia.org/wiki/Patente_a_punti_per_le_imprese_edili)

Dataset normativo strutturato sulla **patente a crediti per chi opera nei cantieri**, introdotta dall’art. 27 del DL 2 marzo 2024 n. 19 (convertito con modificazioni dalla L. 56/2024) e attuata con il DM Min. Lavoro 18 settembre 2024 n. 132. Operativa dal **1° ottobre 2024**.

## English summary

Structured dataset on the Italian "construction site licence with credits" — a new compliance system introduced by Decree-Law 19/2024 (converted into Law 56/2024) and implemented by Ministerial Decree 132/2024. Construction firms and self-employed workers operating on construction sites must hold a digital licence starting with 30 credits; sanctions for safety violations subtract credits, and falling below 15 prevents site operation. Data CC-BY-SA 4.0, code MIT.

## Cosa contiene il dataset

| File | Contenuto |
|---|---|
| `data/violazioni-decremento.json` | 20 violazioni mappate al decremento di crediti (1-20 cad.), con riferimento all’articolo del D.Lgs 81/08 e alla sanzione del TUS |
| `data/soggetti-obbligati.json` | Ambito di applicazione: chi è incluso (imprese edili, lavoratori autonomi, imprese UE), chi è escluso (SOA III+, fornitori puri, professionisti) |
| `data/timeline-applicazione.json` | Cronologia normativa con date GU, milestone di entrata in vigore, parametri base (30 crediti iniziali, soglia 15) |
| `data/recupero-crediti.json` | Meccanismi di premialità (fino +35) e recupero crediti (frequenza corsi RSPP/MC, MOG, ISO 45001) |

## Sintesi normativa

- **Fonte**: art. 27 DL 19/2024 → L. 56/2024 → DM 132/2024.
- **Chi è obbligato**: tutte le imprese e lavoratori autonomi che operano in cantieri ex Titolo IV D.Lgs 81/08 (Allegato X).
- **Chi è escluso**: imprese con attestazione SOA classifica III o superiore (art. 27 c. 2 DL 19/2024); fornitori senza posa in opera; professionisti intellettuali nelle loro mansioni.
- **Credito iniziale**: 30 crediti al rilascio.
- **Soglia di operatività**: 15 crediti. Sotto tale soglia scatta il divieto di operare in cantiere (con eccezione per il completamento di lavori già iniziati, previa autorizzazione INL).
- **Credito massimo con premialità**: 100 crediti.
- **Decurtazione massima per evento**: 20 crediti (es. infortunio mortale con accertata responsabilità).
- **Rilascio**: telematico via portale INL (Ispettorato Nazionale del Lavoro).

## Tabella sintetica violazioni → crediti decurtati

| Violazione | Riferimento TUS | Crediti -- |
|---|---|---|
| Omessa redazione DVR | art. 29 → art. 55 c. 1 lett. a) | 5 |
| Mancata designazione RSPP | art. 17 → art. 55 c. 1 lett. b) | 3 |
| Mancata formazione lavoratori | art. 37 → art. 55 c. 5 lett. c) | 2 |
| Mancato PSC (CSP) | art. 91 → art. 157 c. 1 lett. a) | 5 |
| Mancato POS | art. 96 → art. 159 c. 2 lett. a) | 5 |
| Cadute dall’alto (no parapetti/imbragature) | artt. 111-115 → art. 159 c. 2 lett. c) | 10 |
| Scavi senza armature | art. 119 → art. 159 c. 2 lett. c) | 8 |
| Amianto senza piano notificato | artt. 249-256 → art. 262 c. 2 | 10 |
| Lavoratori in nero oltre 20% | art. 14 | 15 |
| Infortunio mortale con responsabilità accertata | art. 589 c.p. → art. 300 TUS | 20 |

Per la tabella completa di 20 violazioni vedere [`data/violazioni-decremento.json`](data/violazioni-decremento.json).

## Esempi d’uso

### JavaScript

```js
const violazioni = require('./data/violazioni-decremento.json');

// Violazioni più gravi (decurtazione >= 10 crediti)
const gravi = violazioni.filter(v => v.creditiDecurtati >= 10);

// Simula consumo crediti
let credito = 30;
const eventi = ['v-cadute-alto', 'v-omessa-formazione-lavoratori'];
for (const id of eventi) {
  const v = violazioni.find(x => x.id === id);
  credito -= v.creditiDecurtati;
}
console.log(`Credito residuo: ${credito}`); // 18 -> ancora sopra soglia
```

### Python

```python
import json

with open('data/violazioni-decremento.json', encoding='utf-8') as f:
    violazioni = json.load(f)

decremento_max = sum(v['creditiDecurtati'] for v in violazioni)
print(f"Decremento cumulativo teorico: {decremento_max} crediti")
```

## Use case

Per consulenza professionale sulle implicazioni operative della patente a crediti per imprese edili, commercialisti e consulenti del lavoro: <https://123formazione.com/guide/commercialisti-d-lgs-81-08-cosa-sapere>.

## Note legali

- Dataset a fini **informativi e di ricerca**. Non costituisce consulenza legale.
- I valori del decremento sono ricavati dal combinato disposto del DL 19/2024 art. 27 (commi 6-9) e dal DM 132/2024 (allegato delle violazioni). Possono essere oggetto di interpretazione amministrativa successiva da parte dell’INL.
- Verificare sempre le circolari INL più recenti (es. Circolare INL n. 4/2024 e successive).

## Citation

```
123Formazione (2026). dl-19-2024-patente-crediti-cantieri: dataset normativo
sulla patente a crediti per i cantieri (DL 19/2024 + DM 132/2024). Versione 1.0.0.
https://github.com/tutor-sicurezza/dl-19-2024-patente-crediti-cantieri
```

Vedi anche [`CITATION.cff`](./CITATION.cff).

## License

- **Dati** (`data/*.json`): [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **Codice / testo esplicativo**: [MIT License](./LICENSE)

## Related repositories

- [italian-sanzioni-dlgs-81-08](https://github.com/tutor-sicurezza/italian-sanzioni-dlgs-81-08) — dataset sanzioni TUS
- [dlgs-81-08-testo-unico](https://github.com/tutor-sicurezza/dlgs-81-08-testo-unico) — testo TUS
- [dlgs-81-08-glossario](https://github.com/tutor-sicurezza/dlgs-81-08-glossario) — glossario terminologico
- [accordi-stato-regioni-sicurezza-lavoro](https://github.com/tutor-sicurezza/accordi-stato-regioni-sicurezza-lavoro) — Accordi SR formazione
- [scadenze-formazione-calculator](https://github.com/tutor-sicurezza/scadenze-formazione-calculator) — calcolatore scadenze
- [verifiche-periodiche-inail-attrezzature](https://github.com/tutor-sicurezza/verifiche-periodiche-inail-attrezzature) — verifiche INAIL
- [italian-ateco-database](https://github.com/tutor-sicurezza/italian-ateco-database) — codici ATECO
- [italian-province-regioni-dataset](https://github.com/tutor-sicurezza/italian-province-regioni-dataset) — province/regioni
- [comuni-italiani-istat](https://github.com/tutor-sicurezza/comuni-italiani-istat) — comuni ISTAT
- [haccp-italia-normativa-regionale](https://github.com/tutor-sicurezza/haccp-italia-normativa-regionale) — HACCP
- [chrome-extension-italian-workplace-safety](https://github.com/tutor-sicurezza/chrome-extension-italian-workplace-safety) — Chrome ext.
- [mcp-italian-workplace-safety](https://github.com/tutor-sicurezza/mcp-italian-workplace-safety) — server MCP
- [123consulenza-open-data](https://github.com/tutor-sicurezza/123consulenza-open-data) — open data SSL
- [awesome-legaltech](https://github.com/tutor-sicurezza/awesome-legaltech) — legal-tech
