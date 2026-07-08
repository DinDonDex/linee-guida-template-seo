[⬅ Indice](../README.md)  ·  **Intento: Transazionale**

[← Product page (PDP)](10-pdp.md) · [Local landing — servizio + città →](12-local.md)

# Category / Listing page (PLP)

> Il template che regge il traffico e-commerce: raccoglie i prodotti di una categoria e li rende filtrabili. Vince con **faccette utili**, griglia scansionabile, **internal linking** forte e una gestione tecnica impeccabile delle URL. Analisi del 1º organico per una query di categoria.

`query: "sneakers uomo"` · `esemplare: zalando.it` · `rilevato: 08.07.2026`


## 1. Cosa mostra la SERP

Per una query di categoria la SERP mette in cima lo **shopping**, ma il 1º organico è la **PLP**: è lì che si gioca il traffico. I chip di raffinamento anticipano le faccette che la pagina deve offrire.


![SERP sneakers uomo](../screenshots/serp-sneakers.png)

***google.it/search?q=sneakers+uomo** — chip "Formale/Casuale/Adidas/Nike…", carosello Shopping, e il *1º organico è la PLP di Zalando* ("Sneakers da uomo | Online su Zalando", con "Spedizione rapida e reso gratuito"). Sotto, la PAA.*

- **Chip = faccette** — "Nike", "Casuale", "Sportiva": i raffinamenti suggeriti sono le faccette che la PLP deve avere (e linkare).
- **Snippet della categoria** — "Spedizione rapida e reso gratuito": la meta description vende assortimento e servizio.
- **Local & Shopping** — Google mostra area e Shopping: la PLP compete con le schede prodotto sopra di sé.
- **Intento ampio** — Chi cerca la categoria vuole esplorare: la PLP deve far **filtrare e scoprire** in fretta.


## 2. Anatomia dell'ATF

L'ATF di una PLP deve orientare (dove sono), far filtrare (faccette) e mostrare l'assortimento (griglia). Ecco gli elementi, numerati.


![ATF PLP Zalando](../screenshots/zal-atf.jpeg)

***zalando.it/sneakers-uomo** — l'ATF della PLP (banner cookie/lingua rimossi per la cattura).*

1. **Breadcrumb + H1**  ✅ ok  
   "Uomo › Scarpe › Sneaker", H1 "Sneakers da uomo". Colloca la categoria e dichiara l'oggetto della pagina (ottimo per SEO).
2. **Sidebar sottocategorie**  ✅ ok  
   Sneaker basse/alte, skate, sportive… Internal linking verso le sotto-PLP e navigazione dell'assortimento.
3. **Faccette ricche + ordinamento**  ✅ ideale  
   Brand, Taglia, Colore, Funzione, Prezzo, Materiale, Chiusura, Tipo di tacco… + "Ordina". Il cuore della PLP: fa trovare in fretta. Attenzione alla loro gestione SEO (vedi sezione 4).
4. **Contatore risultati**  ✅ ok  
   "16.046 articoli". Segnala la profondità dell'assortimento.
5. **Griglia prodotti**  ✅ ok  
   Card con immagine, wishlist, badge (Promo, "Tra i più amati"), brand, nome, prezzo. Scansionabile; ogni card è un ingresso alla PDP.
6. **Testo introduttivo indicizzabile**  ⚠️ assente  
   Nessun breve testo sotto l'H1. Un paragrafo introduttivo (contesto + keyword) aiuterebbe la rilevanza topica.


## 3. Internal linking & paginazione

In fondo la PLP non ha un classico "testo SEO", ma qualcosa di più potente: blocchi di link verso le PLP long-tail.


![Blocchi di internal linking in fondo alla PLP Zalando](../screenshots/zal-seo.jpeg)

***Fondo pagina** — "Più brand" e "Più ispirazione": decine di link a PLP specifiche (Adidas Stan Smith, Nike Air Max 90, Puma Suede, Vans Old Skool…). Non un testo SEO, ma un *hub di internal linking*.*

1. **Internal linking hub**  ✅ ideale  
   Grandi blocchi di link verso categorie/modelli. Distribuisce link equity e crea PLP long-tail indicizzabili: strategia SEO scalabile.
2. **Paginazione crawl-friendly**  ✅ ok  
   Pagine con URL reali (non solo scroll infinito). Permette a Google di scoprire tutti i prodotti; evita di "nascondere" l'assortimento.
3. **Testo SEO prosaico**  ⚠️ scelta  
   Assente: Zalando punta sui link, non sul testo. Valido; ma un breve testo può aggiungere contesto semantico su categorie competitive.


## 4. Tecnica & dati strutturati — il vero campo di battaglia

Sulla PLP la partita SEO è soprattutto **tecnica**: gestione delle faccette e delle URL. Lo schema aiuta ma è secondario.


> ❗ **Il problema delle faccette** — 16.046 prodotti × decine di filtri (brand, taglia, colore, prezzo…) generano un numero enorme di combinazioni URL. Senza governance si **brucia crawl budget** e si crea **contenuto duplicato**. Servono: **canonical** verso la versione pulita, **noindex** sulle faccette non utili, e **indicizzazione selettiva** solo delle combinazioni con domanda (es. "sneakers Nike uomo").


> ℹ️ **Riscontro** — In pagina è presente solo `BreadcrumbList`. Manca `ItemList`/`CollectionPage` per descrivere la lista prodotti.


```json
// JSON-LD consigliato — ItemList della griglia + BreadcrumbList (già presente)
{
  "@context": "https://schema.org",
  "@type": "ItemList",
  "numberOfItems": 16046,
  "itemListElement": [
    { "@type":"ListItem", "position":1, "url":"https://…/nike-shox-nz.html" },
    { "@type":"ListItem", "position":2, "url":"https://…/nike-air-max-90.html" }
  ]
}
// Robots/canonical: indicizza le faccette con domanda, noindex le altre.
```


## 5. Verdetto


**✅ Fa bene**

- Breadcrumb + H1 chiari
- Sidebar sottocategorie + faccette ricche + ordinamento
- Contatore risultati e griglia scansionabile
- Internal linking hub verso PLP long-tail
- Paginazione crawl-friendly
- Snippet che vende servizio (spedizione/reso)

**⚠️ Migliorerei**

- Governance faccette: canonical/noindex, indicizzazione selettiva
- Aggiungere `ItemList`/`CollectionPage`
- Breve testo introduttivo indicizzabile sotto l'H1
- CWV: griglia pesante, molti script
- Ridurre attrito dei popup (lingua) all'ingresso


## 6. Checklist del template Category/PLP

- [ ] **ATF** · Breadcrumb + `BreadcrumbList`
- [ ] **ATF** · H1 = nome categoria
- [ ] **ATF** · Breve testo introduttivo indicizzabile
- [ ] **ATF** · **Faccette/filtri** utili + ordinamento (gestiti in SEO)
- [ ] **ATF** · Griglia prodotti: immagine, nome, prezzo, rating, badge
- [ ] **BTF** · **Paginazione crawl-friendly** (link reali, non solo scroll)
- [ ] **BTF** · Internal linking a sottocategorie / PLP long-tail
- [ ] **BTF** · (Opz.) testo SEO di categoria in fondo + FAQ
- [ ] **Tech** · **Governance faccette**: canonical, noindex, indicizzazione selettiva
- [ ] **Schema** · `ItemList`/`CollectionPage` + `BreadcrumbList`


---

[← Product page (PDP)](10-pdp.md) · [⬆ Indice](../README.md) · [Local landing — servizio + città →](12-local.md)
