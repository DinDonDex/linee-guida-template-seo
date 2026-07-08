[⬅ Indice](../README.md)  ·  **Intento: Commercial investigation**

[← Best-of / Listicle — "i migliori X"](08-bestof.md) · [Product page (PDP) →](10-pdp.md)

# Recensione prodotto/servizio

> Il template del giudizio: chi ha provato e vota. Vince con un **voto complessivo** chiaro, pro/contro onesti, valutazioni per criterio e — decisivo — **esperienza diretta verificabile**. Analisi di una recensione best-in-class con schema completo.

`query: "recensione shopify"` · `esemplare: tooltester.com/it` · `rilevato: 08.07.2026`


## 1. Cosa mostra la SERP

Per "recensione X" la SERP mostra ancora le **stelle** (rich result `Review`/`AggregateRating`): un vantaggio visivo forte. Convivono giudizi utenti aggregati ed editoriali — spesso molto divergenti.


![SERP recensione shopify](../screenshots/serp-recensione-shopify.png)

***google.it/search?q=recensione+shopify** — Trustpilot con *stelle 1,3 (4.830)* (aggregato utenti), poi le PAA, e Mobile Transaction con *recensione editoriale 4,5★ "di Adriana Capasso"*. In fondo l'AI Overview sintetizza il sentiment ("costi crescenti, rigidità del codice…").*


> ⚠️ **Insight — utenti vs editoriale** — Enorme divergenza tra il voto **utenti (Trustpilot 1,3)** e quello **editoriale (Mobile Transaction 4,5 · ToolTester 4,7)**. Google mostra entrambi: la recensione editoriale deve essere **credibile e trasparente** per reggere il confronto con la voce degli utenti.

- **Stelle in SERP** — Il rich result rating funziona per le recensioni: serve schema `Review`/`AggregateRating` coerente col voto in pagina.
- **People Also Ask** — "Quanto è affidabile X?", "Per chi è adatto X?": la recensione deve rispondere a queste.
- **AI Overview sentiment** — Google riassume il sentiment delle recensioni: conta l'analisi onesta di pro e contro reali.


## 2. Anatomia dell'ATF

L'ATF di una recensione deve dare subito il verdetto (voto + pro/contro + prezzo) e la prova di chi l'ha scritta. Ecco gli elementi, numerati.


![ATF ToolTester](../screenshots/tt-raw.jpeg)

***tooltester.com/it/opinioni/shopify** — l'ATF della recensione.*

1. **Voto complessivo**  ✅ ideale  
   Punteggio "4.7" in evidenza nella card in cima. Il verdetto sintetico che l'utente cerca; da marcare come `Rating`.
2. **Vantaggi / Svantaggi a colpo d'occhio**  ✅ ok  
   "VANTAGGI: Design, Flessibilità · SVANTAGGI: Struttura URL, Multilingue". Riassunto scansionabile subito sotto il voto.
3. **Prezzo + CTA**  ✅ ok  
   "A partire da 21€/mese" + "PROVALO GRATIS!". Informazione decisiva + azione, coerenti con l'intento commerciale.
4. **Data + changelog**  ✅ ok  
   "Ultimo aggiornamento: 12 Febbr 2024 · VEDI GLI AGGIORNAMENTI". Freschezza + trasparenza sulle revisioni.
5. **Autori nominati + metodologia**  ✅ ideale  
   Josep Garcia (Autore ✔) e Robert Brandl (Ricercatore ✔) con foto + link alla metodologia. Massima E-E-A-T: chi ha testato, il suo ruolo, come è stato valutato.
6. **TOC sticky + tab Recensione/Prezzi**  ✅ ok  
   Indice laterale e tab. Naviga una recensione lunga (30k px) e separa recensione da prezzi.


## 3. Pro/contro e valutazioni per criterio

Il corpo della recensione: analisi bilanciata e voti dettagliati, con il verdetto sempre a portata d'occhio.


![Sezione Pro e Contro con tab, elenco pro (facilità d'uso, design, flessibilità, scaling) e](../screenshots/tt-procon.jpeg)

***Sezione "Pro e Contro"** — tab Pro/Contro con voci dettagliate; in alto la *barra voto sticky* (4.7) che segue lo scroll, così il verdetto è sempre visibile.*


![Sezione Dettagli Giudizio con valutazioni a stelle per criterio](../screenshots/tt-giudizio.jpeg)

***Sezione "Dettagli Giudizio"** — *valutazioni a stelle per criterio* (Facilità d'uso ★★★★½, Design ★★★★★, SEO ★★★★½, Presentazione prodotto ★★★★★) con spiegazione.*

1. **Pro/Contro dettagliati**  ✅ ok  
   Non solo elenco: ogni voce spiegata. Dimostra analisi reale, non marketing.
2. **Voti per criterio**  ✅ ideale  
   Stelle su facilità, design, SEO, ecc. Scompone il voto complessivo: trasparente e scansionabile.
3. **Verdetto sempre visibile**  ✅ ok  
   Barra voto sticky. Riduce il carico cognitivo su una recensione lunga.
4. **Localizzazione delle etichette**  ⚠️ bug  
   Alcuni criteri sono in spagnolo ("FACILIDAD DE USO", "POSICIONAMIENTO WEB") sulla pagina IT. QA di localizzazione: stringhe non tradotte danneggiano fiducia e coerenza.


## 4. Dati strutturati — completo

Lo schema più ricco visto finora: `Article`, `Product`, `FAQPage`, `ItemList`, `BreadcrumbList`. Il rating va marcato per puntare alle stelle in SERP.


> ✅ **Riscontro** — Presenti **Article, Product, FAQPage, ItemList, BreadcrumbList, ImageObject**. Per una recensione editoriale il cuore è `Review` con `reviewRating` e `author`: coerente col voto 4.7 e con le firme visibili.


```json
// JSON-LD — Review editoriale (rating + autore + item recensito)
{
  "@context": "https://schema.org",
  "@type": "Review",
  "itemReviewed": { "@type":"SoftwareApplication", "name":"Shopify" },
  "reviewRating": { "@type":"Rating", "ratingValue":"4.7", "bestRating":"5" },
  "author": { "@type":"Person", "name":"Josep Garcia" },   // firma reale
"datePublished": "2024-02-12",
  "positiveNotes": { "@type":"ItemList" },     // pro
"negativeNotes": { "@type":"ItemList" }      // contro
}
// Regola: il ratingValue a schema DEVE coincidere col voto visibile.
```


## 5. Verdetto


**✅ Fa bene**

- Voto complessivo in evidenza (4.7)
- Vantaggi/svantaggi e prezzo a colpo d'occhio in ATF
- Autori nominati + ruolo + metodologia (E-E-A-T)
- Pro/contro dettagliati + voti per criterio
- Verdetto sticky + tab Recensione/Prezzi
- Conclusioni + "è la scelta giusta per te?" + FAQ
- Schema ricco: Article, Product, FAQPage, ItemList, Breadcrumb

**⚠️ Migliorerei**

- Marcare esplicitamente `Review` + `reviewRating`
- QA di localizzazione (etichette in spagnolo)
- Allineare la data reale al "2026" del title
- Prove originali (screenshot/test propri, non stock)
- Disclosure affiliazione ben visibile


## 6. Checklist del template Recensione

- [ ] **ATF** · Breadcrumb + `BreadcrumbList`
- [ ] **ATF** · H1 "Recensione X" / "X: opinioni"
- [ ] **ATF** · **Voto complessivo** visibile + verdetto in breve
- [ ] **ATF** · Pro/contro a colpo d'occhio + prezzo + CTA
- [ ] **ATF** · **Autore nominato + esperienza diretta/metodologia** (E-E-A-T)
- [ ] **ATF** · Data di aggiornamento (e changelog)
- [ ] **Corpo** · Analisi per criterio con **voti dettagliati**
- [ ] **Corpo** · **Foto/prove originali** (screenshot, test propri)
- [ ] **Corpo** · Confronto con alternative + "per chi è adatto"
- [ ] **Corpo** · FAQ (copre le PAA) + disclosure affiliazione
- [ ] **Schema** · `Review` + `reviewRating` + `author` coerenti col voto visibile


---

[← Best-of / Listicle — "i migliori X"](08-bestof.md) · [⬆ Indice](../README.md) · [Product page (PDP) →](10-pdp.md)
