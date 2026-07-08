# Linea guida SEO — Tipologie di template per intento di ricerca

Analisi **sul campo** dei template che dominano la SERP per ogni intento di ricerca: per ognuno, la query reale, gli elementi **above/below the fold** documentati con screenshot, i **dati strutturati** consigliati e una **checklist**.

Metodo: si parte sempre dalla **SERP reale** → screenshot annotati → dati strutturati → verdetto → checklist.

> 📄 Le pagine qui sotto sono in Markdown e si leggono direttamente su GitHub. Ogni pagina ha link di navigazione (indice ⇄ deep dive, precedente/successivo). Esistono anche le versioni **HTML** autonome e grafiche in [`html/`](html/) (immagini incorporate, si aprono nel browser anche offline).

---

## 🔵 Informazionale
L'utente cerca risposte e spiegazioni. Vince il contenuto strutturato ed estraibile (AI Overview, PAA, featured snippet).

| # | Template | Esemplare | Lezione chiave |
|---|---|---|---|
| 01.1 | **[Blog post / Articolo](template/01-blog-post.md)** | Auxologico (IRCCS) | Autore medico + doppia data = E-E-A-T |
| 01.2 | **[Pillar page / Guida](template/02-pillar.md)** | Fondazione Veronesi | La lezione della freshness (data 2011 su contenuto vivo) |
| 01.3 | **[How-to / Tutorial](template/03-howto.md)** | Chanteclair | Passaggi in alto, strutturati e con schema `HowTo` |
| 01.4 | **[News / Editoriale](template/04-news.md)** | Sky TG24 | Timestamp preciso + piramide invertita |
| 01.5 | **[Glossario / Definizione](template/05-glossario.md)** | Banca d'Italia | Definizione secca; il paradosso: ranka senza schema |
| 01.6 | **[FAQ / Pagina domande](template/06-faq.md)** | INPS | Il rich result FAQ resta solo per gov/salute |

## 🟠 Commercial investigation
L'utente valuta prima di comprare: confronta, cerca "migliori", legge recensioni. SERP con ads, prezzi e stelle.

| # | Template | Esemplare | Lezione chiave |
|---|---|---|---|
| 02.1 | **[Comparazione (X vs Y)](template/07-comparazione.md)** | Hostinger | Tabella + verdetto + "scegli X se…"; schema completo |
| 02.2 | **[Best-of / Listicle](template/08-bestof.md)** | Aranzulla | Criteri ottimi, ma manca `ItemList`/top pick/rating |
| 02.3 | **[Recensione](template/09-recensione.md)** | ToolTester | Voto + voti per criterio + autori con metodologia |

## 🟢 Transazionale
L'utente è pronto ad agire: acquistare, richiedere. SERP con Shopping, Local Pack, prezzi e disponibilità.

| # | Template | Esemplare | Lezione chiave |
|---|---|---|---|
| 03.1 | **[Product page (PDP)](template/10-pdp.md)** | HOKA Clifton 9 | Galleria + varianti + AR/3D; la lacuna: 0 recensioni |
| 03.2 | **[Category / Listing (PLP)](template/11-plp.md)** | Zalando | Faccette + internal linking; governance delle URL |
| 03.3 | **[Local landing](template/12-local.md)** | Clinica Crocetta | NAP + `LocalBusiness` + coerenza Google Profile |

## 🟣 Navigazionale
L'utente cerca un brand o una pagina specifica. SERP con sitelink, knowledge panel e searchbox.

| # | Template | Esemplare | Lezione chiave |
|---|---|---|---|
| 04.1 | **[Homepage](template/13-homepage.md)** | SEOZoom | Domina la query di brand; `Organization`/`WebSite`/`SearchAction` |
| 04.2 | **[About / Chi siamo](template/14-about.md)** | NUR Digital Marketing | Nutre l'entità brand; team con foto/ruoli, storia |
| 04.3 | **[Contatti](template/15-contatti.md)** | NUR Digital Marketing | Alimenta scheda telefono + AI Overview; form GDPR, NAP |

---

## Tassonomia sintetica

La visione d'insieme (matrice intento → template → schema) è in **[`tipologie-template-serp.md`](tipologie-template-serp.md)**.

## Principi trasversali

Validi per ogni template:

- **Immagine in evidenza indicizzabile** — sempre `<img>` con `alt`, mai in `background-image` CSS.
- **Riassunto in ATF** (40–60 parole) per AI Overview e featured snippet.
- **Autore cliccabile** + pagina autore; **data di pubblicazione e modifica** coerenti con lo schema.
- **Breadcrumb** in ATF + `BreadcrumbList` su ogni template.
- **No CLS** in ATF, LCP element ottimizzato, contenuto renderizzato lato server.
- **Dati strutturati** specifici del template, validati col Rich Results Test.

## Pattern emersi

1. **Il "paradosso schema"** — molti siti autorevoli (Banca d'Italia, INPS, Aranzulla) rankano *senza* dati strutturati; i migliori (Hostinger, ToolTester, Crocetta, NUR) li implementano a fondo.
2. **Feed > schema on-page nel transazionale** — la visibilità Shopping/Local passa dal Merchant Center e dal Google Business Profile.
3. **L'ATF vince** quando anticipa la decisione (verdetto/voto/prezzo/NAP) e mostra chi c'è dietro (autore/direttore + metodologia).

## Struttura del repository

```
README.md                      # questo indice (hub)
tipologie-template-serp.md     # tassonomia sintetica + matrice
template/                      # i 15 deep dive in Markdown (con link interni)
screenshots/                   # screenshot sorgente (SERP + pagine)
html/                          # le stesse pagine in HTML autonomo (immagini incorporate)
```

> Rilevazioni effettuate a luglio 2026; SERP e pagine possono cambiare nel tempo. Gli screenshot ritraggono SERP e siti di terzi, usati a scopo di analisi.
