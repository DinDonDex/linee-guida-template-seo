# Tipologie di template per intento di ricerca

Linea guida SEO per la progettazione dei template in base all'intento di ricerca dominante in SERP.
Per ogni template sono definiti gli elementi **ATF** (Above The Fold), gli elementi **BTF** (Below The Fold), i **dati strutturati** consigliati, i segnali **E-E-A-T** e le ottimizzazioni per **AI Overview / SGE**.

> Regola di base: il template deve rispecchiare il **template dominante in SERP** per la query target. Prima di progettare, analizza i primi 10 risultati e individua il pattern ricorrente (elementi, lunghezza, formato, SERP feature attivate: featured snippet, PAA, sitelink, immagini, ecc.).

---

## 0. Principi trasversali (validi per tutti i template)

Elementi e regole che devono essere rispettati indipendentemente dal tipo di pagina.

### 0.1 Indicizzabilità
- **Immagine in evidenza mai in `background-image` CSS**: deve essere un `<img>` con `alt`, `width`/`height`, `loading` e formato moderno (WebP/AVIF). Un'immagine in background non è indicizzabile da Google Immagini né utilizzabile come thumbnail.
- Contenuto critico **renderizzato lato server** (no contenuto che appare solo dopo interazione JS).
- Un solo `<h1>` per pagina, gerarchia dei heading coerente (`h1 → h2 → h3`, senza salti).
- Testo reale nel DOM, non dentro immagini.

### 0.2 ATF senza layout shift (CLS)
- Immagini e slot pubblicitari con `width`/`height` o `aspect-ratio` per evitare CLS.
- **LCP element** (di norma l'immagine in evidenza o l'H1) ottimizzato: `fetchpriority="high"`, preload, dimensioni corrette.
- Nessun elemento che spinge il contenuto verso il basso dopo il caricamento (cookie banner, sticky, font swap).

### 0.3 E-E-A-T (trasversale, essenziale su YMYL)
- **Autore cliccabile** che rimanda alla pagina autore con bio, foto, competenze, link social e altri articoli.
- **Data di pubblicazione** e **data di ultima modifica** visibili e coerenti con `datePublished`/`dateModified` nello schema.
- Fonti citate e link esterni autorevoli dove pertinente.
- Informazioni su editore/organizzazione (`Organization`/`Publisher` schema, pagina "Chi siamo", contatti).

### 0.4 Ottimizzazione per AI Overview / SGE
- **Breve riassunto/answer in ATF** (40–60 parole) che risponde subito alla query: aumenta la probabilità di citazione in AI Overview e featured snippet.
- Struttura **question-based**: H2/H3 formulati come domande, risposte concise nei primi 1–2 paragrafi sotto ogni heading.
- Contenuto **estraibile**: liste, tabelle, definizioni in `<dl>`, passaggi numerati.
- Coerenza semantica entità ↔ contenuto (schema, menzioni, link interni).

### 0.5 Dati strutturati (baseline)
- `BreadcrumbList` su ogni template con breadcrumb.
- `Organization` + `WebSite` (con `SearchAction`) a livello sito.
- Schema specifico per template (vedi ogni sezione).

### 0.6 Elementi di navigazione e conversione
- **Breadcrumb** in ATF (fondamentale per orientamento, UX e SERP).
- Link interni contestuali verso pillar/cluster correlati.
- CTA coerente con l'intento (leggi / confronta / acquista / contatta).

---

## 1. Intento INFORMAZIONALE

L'utente cerca informazioni, risposte, spiegazioni. Non è pronto ad acquistare.
SERP tipiche: featured snippet, People Also Ask, AI Overview, immagini, video.

### 1.1 Blog post / Articolo (post page)

**ATF**
- Breadcrumb
- H1 (titolo articolo, allineato al title/query)
- Immagine in evidenza indicizzabile (`<img>`, non background)
- Breve riassunto / key takeaway (40–60 parole) — critico per AI Overview
- Autore cliccabile (→ pagina autore)
- Data di pubblicazione + data di ultima modifica
- (Opzionale) tempo di lettura, categoria/tag

**BTF**
- Introduzione dell'articolo
- **TOC (Table of Contents)** con anchor link (favorisce sitelink e jump-to nelle SERP)
- Corpo del testo con H2/H3 semantici, paragrafi brevi, liste, tabelle
- Immagini di supporto con alt descrittivi
- FAQ finale (con schema `FAQPage` se pertinente e conforme alle policy)
- **Box autore**: foto, breve bio, link alla pagina autore, link ai social
- **Articoli correlati** (stesso cluster tematico)
- Data di aggiornamento ripetuta / disclosure fonti

**Dati strutturati**: `Article` / `BlogPosting` (con `author`, `datePublished`, `dateModified`, `image`, `publisher`), `BreadcrumbList`, opzionale `FAQPage`.

### 1.2 Pillar page / Guida completa

Copre un topic ampio e fa da hub verso gli articoli di cluster.

**ATF**: come blog post + posizionamento chiaro come "guida completa/definitiva".
**BTF specifici**:
- TOC estesa e persistente (sticky) — la guida è lunga
- Sezioni modulari, ognuna con link al cluster di approfondimento (internal linking hub-and-spoke)
- Elementi di sintesi: tabelle riepilogative, checklist scaricabili
- Aggiornamento evidente (le guide devono risultare "fresche")

**Schema**: `Article`/`Guide`, `BreadcrumbList`, `FAQPage`.

### 1.3 How-to / Tutorial

**ATF**: breadcrumb, H1 orientato all'azione ("Come fare X"), immagine/video del risultato, riassunto del risultato atteso, autore, date.
**BTF**:
- Prerequisiti / materiali / tempo richiesto (in ATF o subito sotto)
- **Passaggi numerati** con immagine per step (contenuto altamente estraibile)
- Video incorporato con trascrizione
- Errori comuni / troubleshooting
- FAQ

**Schema**: `HowTo` (con `step`, `tool`, `supply`, `totalTime`), `VideoObject` se presente video, `BreadcrumbList`.
> Nota: verifica lo stato corrente del rich result `HowTo` (Google ne ha ridotto la visibilità); mantieni comunque il markup per gli assistenti AI.

### 1.4 News / Articolo editoriale

**ATF**: breadcrumb/sezione, H1, **timestamp preciso** (data e ora) + autore/testata, immagine in evidenza, sommario/occhiello.
**BTF**: struttura a piramide invertita (info chiave prima), aggiornamenti datati, articoli correlati/approfondimenti, tag di attualità.
**Schema**: `NewsArticle` (+ eventuale `LiveBlogPosting` per liveblog), `BreadcrumbList`. Requisiti Google News/Top Stories.

### 1.5 Glossario / Definizione

Target: query "cos'è X", "significato di X".

**ATF**: breadcrumb, H1 (il termine), **definizione secca in 1–2 frasi** subito (ideale per featured snippet/AI Overview).
**BTF**: definizione estesa, esempi, sinonimi/termini correlati, link a glossario e articoli, FAQ.
**Schema**: `DefinedTerm` / `Article`, `BreadcrumbList`.

### 1.6 FAQ / Pagina domande

**ATF**: breadcrumb, H1, eventuale barra di ricerca interna.
**BTF**: domande come H2/H3, risposte concise, raggruppamento per tema, link agli approfondimenti.
**Schema**: `FAQPage` (rispettando le linee guida Google sull'ammissibilità del rich result).

---

## 2. Intento COMMERCIAL INVESTIGATION

L'utente sta valutando prima di acquistare: confronta, cerca "migliori", legge recensioni.
SERP tipiche: risultati con prezzo/rating, sitelink, immagini prodotto, AI Overview comparativa.

### 2.1 Comparazione (X vs Y)

**ATF**: breadcrumb, H1 ("X vs Y: quale scegliere"), **verdetto sintetico / vincitore in breve** (per snippet e AI Overview), autore/data (E-E-A-T sulla recensione), immagine dei due prodotti.
**BTF**:
- **Tabella comparativa** (feature per feature) — altamente estraibile
- Sezioni pro/contro per ciascuna opzione
- "Scegli X se… / Scegli Y se…"
- Prezzi aggiornati + CTA/link affiliati (con `rel` corretto e disclosure)
- Metodologia di test (E-E-A-T)
- FAQ, alternative correlate

**Schema**: `Article`/`Review`, eventuale `Product` per gli item confrontati, `BreadcrumbList`.

### 2.2 Best-of / Listicle ("migliori X")

**ATF**: breadcrumb, H1 ("I migliori X del [anno]"), **top pick / vincitore evidenziato**, aggiornamento evidente (anno/data), autore, metodologia in breve.
**BTF**:
- Elenco numerato di prodotti/servizi, ciascuno con: nome, immagine, rating, pro/contro, "ideale per", prezzo, CTA
- Tabella riassuntiva in cima (comparativa)
- Criteri di selezione / come abbiamo testato
- FAQ, guida all'acquisto correlata

**Schema**: `ItemList`, `Review`/`Product` per item, `BreadcrumbList`.

### 2.3 Recensione prodotto/servizio

**ATF**: breadcrumb, H1, **rating/voto complessivo** visibile, verdetto in breve, immagine reale del prodotto, autore/data (esperienza diretta = E-E-A-T).
**BTF**: pro/contro, analisi per criterio, foto/prove originali, confronto con alternative, prezzo e disponibilità + CTA, FAQ.
**Schema**: `Review` con `Rating`, `Product`, `BreadcrumbList`.
> Nota: i rich result con rating richiedono un giudizio di prima parte genuino (evita review self-serving non conformi).

---

## 3. Intento TRANSAZIONALE

L'utente è pronto ad agire: acquistare, iscriversi, richiedere.
SERP tipiche: risultati e-commerce con prezzo/disponibilità/rating, Shopping, sitelink.

### 3.1 Product page (PDP)

**ATF**
- Breadcrumb (categoria → prodotto)
- H1 = nome prodotto
- Galleria immagini indicizzabili (`<img>`, zoom, più angolazioni)
- **Prezzo, disponibilità, rating/numero recensioni**
- CTA primaria (Aggiungi al carrello / Acquista)
- Varianti (taglia, colore), spedizione/resi in breve
- USP chiave / bullet benefici

**BTF**
- Descrizione estesa e unica (no testo duplicato dal produttore)
- Specifiche tecniche (tabella)
- **Recensioni utenti** (UGC) con rating aggregato
- FAQ prodotto
- Prodotti correlati / cross-sell / "spesso acquistati insieme"
- Informazioni di reso, garanzia, spedizione dettagliate

**Schema**: `Product` (con `offers`, `price`, `availability`, `aggregateRating`, `review`), `BreadcrumbList`. Feed Merchant Center coerente.

### 3.2 Category / Listing page (PLP)

**ATF**
- Breadcrumb
- H1 = nome categoria
- **Breve testo introduttivo indicizzabile** in alto (contesto + keyword)
- Filtri e ordinamento (con gestione SEO delle faccette: canonical/noindex sui parametri non utili)
- Griglia prodotti con immagine, nome, prezzo, rating

**BTF**
- Paginazione crawl-friendly (link reali, non solo scroll infinito)
- **Testo SEO di categoria** in fondo (approfondimento, non keyword stuffing)
- Link a sottocategorie e guide correlate
- FAQ di categoria

**Schema**: `ItemList` / `CollectionPage`, `BreadcrumbList`, `Product` sugli item.
> Attenzione a canonical, gestione filtri/faccette, paginazione e contenuto duplicato.

### 3.3 Local landing / Pagina servizio locale

Target: "servizio + città", intento local/near me.

**ATF**: breadcrumb, H1 con servizio + località, **NAP (nome, indirizzo, telefono)**, CTA (chiama / prenota / preventivo), mappa, orari, rating.
**BTF**: descrizione servizio, area servita, recensioni locali, foto reali, team, FAQ locali, link a servizi correlati e altre sedi.
**Schema**: `LocalBusiness` (sottotipo specifico), `BreadcrumbList`, `Service`, `Review`/`aggregateRating`. Allineamento con Google Business Profile.

---

## 4. Intento NAVIGAZIONALE

L'utente cerca un brand/sito/pagina specifica.
SERP tipiche: sitelink, knowledge panel, brand box.

### 4.1 Homepage

**ATF**: logo/brand chiaro, H1/value proposition, navigazione principale, CTA primaria, elemento visivo forte (indicizzabile), trust signal (rating, loghi clienti).
**BTF**: sezioni servizi/prodotti principali, prove sociali, blocchi verso hub di contenuto (blog, categorie), footer completo (contatti, legal, sitemap HTML).
**Schema**: `Organization` (logo, sameAs social), `WebSite` con `SearchAction` (sitelink searchbox), `BreadcrumbList` non necessario.

### 4.2 Brand / About / Chi siamo

**ATF**: H1 brand, mission in breve, immagine team/sede.
**BTF**: storia, valori, team con foto e ruoli (E-E-A-T), riconoscimenti, dati aziendali, contatti, link social.
**Schema**: `Organization` / `AboutPage`.

### 4.3 Contatti

**ATF**: H1, NAP, form/CTA di contatto, mappa.
**BTF**: orari, canali (email, telefono, chat), sedi multiple, FAQ di contatto.
**Schema**: `Organization` / `ContactPage`, `LocalBusiness` se pertinente.

---

## 5. Matrice riepilogativa intento → template → schema

| Intento | Template | Elemento ATF distintivo | Schema principale |
|---|---|---|---|
| Informazionale | Blog post | Riassunto + autore + date | `Article`/`BlogPosting` |
| Informazionale | Pillar/Guida | TOC sticky + freshness | `Article` |
| Informazionale | How-to | Risultato atteso + step | `HowTo` |
| Informazionale | News | Timestamp preciso | `NewsArticle` |
| Informazionale | Glossario | Definizione secca | `DefinedTerm` |
| Informazionale | FAQ | Elenco domande | `FAQPage` |
| Commercial | Comparazione | Verdetto/vincitore | `Article`/`Review` |
| Commercial | Best-of | Top pick + anno | `ItemList`/`Review` |
| Commercial | Recensione | Rating complessivo | `Review`/`Product` |
| Transazionale | Product (PDP) | Prezzo + disponibilità + CTA | `Product` |
| Transazionale | Category (PLP) | Testo intro + griglia + filtri | `ItemList`/`CollectionPage` |
| Transazionale | Local landing | NAP + CTA + mappa | `LocalBusiness` |
| Navigazionale | Homepage | Value proposition + CTA | `Organization`/`WebSite` |
| Navigazionale | About | Team + storia | `Organization`/`AboutPage` |
| Navigazionale | Contatti | NAP + form | `ContactPage` |

---

## 6. Checklist di validazione template (pre-pubblicazione)

- [ ] Il template scelto rispecchia quello dominante in SERP per la query target
- [ ] Un solo H1, gerarchia heading corretta
- [ ] Breadcrumb presente + `BreadcrumbList`
- [ ] Immagine in evidenza come `<img>` indicizzabile (mai in background), con alt e dimensioni
- [ ] Riassunto/answer in ATF (40–60 parole) per AI Overview
- [ ] Autore cliccabile + pagina autore completa (E-E-A-T)
- [ ] Data di pubblicazione + data di modifica visibili e coerenti con lo schema
- [ ] TOC per contenuti lunghi
- [ ] Box autore + articoli correlati nel BTF
- [ ] Dati strutturati specifici del template validati (Rich Results Test)
- [ ] Nessun CLS in ATF; LCP element ottimizzato
- [ ] Contenuto renderizzato lato server e presente nel DOM
- [ ] Internal linking coerente (hub-and-spoke / cluster)
- [ ] CTA allineata all'intento
