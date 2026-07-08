[⬅ Indice](../README.md)  ·  **Intento: Informazionale**

[← Blog post / Articolo](01-blog-post.md) · [How-to / Tutorial →](03-howto.md)

# Pillar page / Guida completa

> La pillar è un contenuto lungo che copre un topic ampio e fa da *hub* verso il cluster di articoli. Analisi sul campo di una guida che è 1º risultato organico ed è citata in AI Overview: cosa la rende una pillar e — soprattutto — la lezione sulla **freshness**.

`query: "dieta mediterranea"` · `esemplare: fondazioneveronesi.it` · `rilevato: 08.07.2026`


## 1. Cosa mostra la SERP

Per un topic ampio come "dieta mediterranea" la SERP premia autorità e struttura. L'esemplare scelto lo dimostra: **è citato nell'AI Overview ed è il 1º risultato organico**, e il suo *deck* viene usato da Google come snippet.


![SERP dieta mediterranea](../screenshots/serp-dieta-mediterranea.png)

***google.it/search?q=dieta+mediterranea** — nel pannello fonti dell'AI Overview compaiono *Fondazione Veronesi* e Wikipedia; sotto, Veronesi è il 1º organico con il *deck* "…Com'è composta la piramide?…" usato come snippet (e la data 4 lug 2011); poi il box "Le persone hanno chiesto anche".*

- **AI Overview (12 siti)** — Cita fonti autorevoli. La pillar deve avere **risposte estraibili** e struttura chiara per entrarci: qui il deck a domande funziona.
- **People Also Ask** — "Cosa si mangia con la dieta mediterranea?", "…a colazione?". La pillar deve coprire queste sotto-domande come sezioni H2/H3.
- **Deck = snippet** — Il sommario introduttivo diventa la meta description mostrata. Scriverlo bene è SEO diretta.
- **Chip di raffinamento** — "Per dimagrire 10 kg", "Settimanale", "Piramide", "Storia"… sono i sotto-temi del cluster che la pillar deve linkare.


## 2. Anatomia dell'ATF

L'ATF di una pillar deve dichiarare subito topic, promessa e struttura. Ecco gli elementi, numerati sullo screenshot.


![ATF pillar Veronesi](../screenshots/ver-atf.jpeg)

***fondazioneveronesi.it/…/dieta-mediterranea-una-piramide-di-salute** — l'ATF (overlay rimossi per la cattura).*

1. **Eyebrow di categoria**  ✅ ok  
   "ALIMENTAZIONE" come link alla sezione. Colloca la pillar nel suo silo tematico; surrogato del breadcrumb (che però manca in forma completa).
2. **H1 ampio e tematico**  ✅ ok  
   "Dieta Mediterranea: una piramide di salute". Chiaro, evocativo, allineato al topic-hub più che a una long-tail.
3. **Deck / riassunto a domande**  ✅ ideale  
   "La dieta mediterranea è uno stile alimentare. Com'è composta la piramide? Quali sono i benefici?" Risponde all'intento, aggancia le PAA ed è ciò che Google usa come snippet. È il "riassunto per AI Overview" fatto bene.
4. **Hero infografica pertinente**  ✅ ok ⚠️ alt vuoto  
   La piramide alimentare come **<img>** (JPG, 954px), non in background. Visual esplicativo e potenziale thumbnail. Neo: `alt` vuoto — va descritto.


## 3. Ciò che la rende una pillar : TOC, hub-and-spoke, cluster

Un articolo diventa pillar quando guida la lettura di un contenuto lungo e fa da snodo verso il cluster. Qui i tre segnali distintivi.


![TOC sticky In questa pagina con voce attiva evidenziata, riga autore Di Redazione 04.07.20](../screenshots/ver-author.jpeg)

***Corpo** — la *TOC sticky* "In questa pagina" segue lo scroll evidenziando la sezione attiva; nel testo, link contestuali al cluster ("piramide alimentare"); in sidebar il *TAG*. In alto la riga *autore + data*.*

1. **TOC sticky con sezione attiva**  ✅ ok  
   "In questa pagina" resta visibile e segnala dove sei. Su contenuti lunghi migliora scansione e tempo di permanenza; abilita i jump-link in SERP.
2. **Hub-and-spoke: link al cluster**  ✅ ok  
   ~15 link interni al magazine + link contestuali in-text. La pillar distribuisce autorità verso i sotto-articoli e li raccoglie: è la sua funzione di snodo.
3. **Tag tematico**  ✅ ok  
   "dieta mediterranea" come tag. Aggrega tutti i contenuti del topic in un archivio navigabile.
4. **Autore + data**  ⚠️ debole  
   "Di Redazione ● 04.07.2011". Autore generico (non un esperto nominato) e data unica del 2011 — vedi il problema freshness qui sotto.


![Sezione Articoli correlati con griglia di card](../screenshots/ver-correlati.jpeg)

***Fine pagina** — "Articoli correlati": griglia di card (immagine, categoria, titolo, *data recente: 2025*) e link "Vai al magazine" verso l'hub. È lo *spoke* che rimanda al cluster.*


> ❗ **La lezione della pillar — freshness** — La guida mostra **una sola data, 04.07.2011**, e nessun "aggiornato". Eppure l'immagine è stata ricaricata nel 2025 e gli articoli correlati sono del 2025: il contenuto *vive*, ma la pagina **non lo comunica**. Una pillar evergreen deve esporre una **data di aggiornamento recente** (`dateModified`) e revisioni periodiche: è un segnale forte per utente, SERP e AI. Questo è il singolo miglioramento con più impatto.


> ⚠️ **Altri interventi** — **Autore esperto e nominato** al posto di "Redazione" (E-E-A-T su YMYL) con revisione medica; **breadcrumb** completo + `BreadcrumbList`; **alt** dell'infografica; **TOC più granulare** (qui solo 3 voci per un contenuto lungo).


## 4. Dati strutturati

Per la pillar contano `Article` con **date corrette**, `BreadcrumbList` per il percorso e, opzionale, `FAQPage` se copri le PAA in una sezione dedicata.


```json
// JSON-LD — Article/pillar
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Dieta Mediterranea: una piramide di salute",
  "description": "Com'è composta la piramide e quali sono i benefici…",  // il deck
"image": "https://…/piramide_1-1.jpg",                // infografica, con alt
"datePublished": "2011-07-04",
  "dateModified": "2026-…",                     // ← DA AGGIORNARE e mostrare in pagina
"author": {
    "@type": "Person",                          // non "Organization/Redazione"
"name": "Nome Esperto",
    "url": "https://…/redazione/…"
  },
  "reviewedBy": { "@type":"Person", "name":"Medico revisore" },  // YMYL
"publisher": {
    "@type": "Organization",
    "name": "Fondazione Umberto Veronesi ETS",
    "logo": { "@type":"ImageObject", "url":"https://…/logo.png" }
  }
}

// + BreadcrumbList: Home › Magazine › Alimentazione › Dieta mediterranea
```


> ℹ️ **Regola** — `dateModified` a schema deve **coincidere con una data di aggiornamento visibile** in pagina e con modifiche reali del contenuto. Aggiornare lo schema senza toccare il contenuto (o senza mostrarlo) non è una buona pratica.


## 5. Verdetto


**✅ Fa bene (da pillar)**

- Deck a domande: risponde, aggancia le PAA, è usato come snippet
- TOC sticky con sezione attiva
- Hub-and-spoke: ~15 link al cluster + "Articoli correlati"
- Hero infografica pertinente come <img>
- Tag tematico + eyebrow di categoria
- Long-form autorevole, citato in AI Overview e 1º organico

**⚠️ Migliorerei (in ordine di impatto)**

- **Freshness**: data di aggiornamento recente + revisioni
- Autore esperto nominato + `reviewedBy` (YMYL)
- Breadcrumb completo + `BreadcrumbList`
- Compilare l'**alt** dell'infografica
- TOC più granulare su un contenuto lungo


## 6. Checklist del template Pillar page

- [ ] **ATF** · Breadcrumb completo + `BreadcrumbList` (oltre all'eyebrow di categoria)
- [ ] **ATF** · H1 ampio sul topic-hub, allineato al title
- [ ] **ATF** · Deck/riassunto a domande di 40–60 parole (aggancio AI Overview + PAA)
- [ ] **ATF** · Immagine/infografica in evidenza come `<img>` con **alt compilato**
- [ ] **ATF** · Autore esperto nominato + data pubbl. *e* aggiornamento
- [ ] **Pillar** · **TOC sticky** con sezione attiva, granulare
- [ ] **Pillar** · **Hub-and-spoke**: link ai sotto-articoli del cluster + link contestuali in-text
- [ ] **Pillar** · Sezioni H2/H3 che coprono le PAA del topic
- [ ] **Pillar** · **Freshness**: aggiornamento periodico visibile + `dateModified` coerente
- [ ] **Pillar** · Tag/archivio tematico
- [ ] **BTF** · "Articoli correlati" del cluster con card
- [ ] **BTF** · Elementi di sintesi (tabelle, checklist) su un contenuto lungo
- [ ] **Schema** · `Article` + `reviewedBy` (YMYL) + `BreadcrumbList` validati


---

[← Blog post / Articolo](01-blog-post.md) · [⬆ Indice](../README.md) · [How-to / Tutorial →](03-howto.md)
