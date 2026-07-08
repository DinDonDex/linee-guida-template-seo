[⬅ Indice](../README.md)  ·  **Intento: Transazionale**

[← Recensione prodotto/servizio](09-recensione.md) · [Category / Listing page (PLP) →](11-plp.md)

# Product page (PDP)

> Il template dove si compra. Vince chi mette in ATF **galleria, prezzo, disponibilità, varianti e CTA** senza attriti, e sostiene la decisione con specifiche, prove e recensioni. Analisi della PDP ufficiale di un brand.

`query: "hoka clifton 9"` · `esemplare: hoka.com/it` · `rilevato: 08.07.2026`


## 1. Cosa mostra la SERP

Una query di prodotto è la più commerciale che esista: la SERP è quasi tutta **shopping**. Contano prezzo, disponibilità, spedizione e rating — e la maggior parte arriva dal feed Merchant Center, non dalla pagina.


![SERP hoka clifton 9](../screenshots/serp-hoka.png)

***google.it/search?q=hoka+clifton+9** — in cima "Prodotti sponsorizzati" (Shopping): ogni card ha *immagine, prezzo, negozio, "Gratis", rating negozio, resi*. HOKA ufficiale è il 1º organico; a destra il *product knowledge panel* con rating **4,4★ (866)**, galleria e offerte dei merchant. Tab "Recensioni / Negozi / Dettagli".*

- **Shopping domina** — Il feed Merchant Center (prezzo, disponibilità, GTIN) è decisivo. La PDP deve avere dati prodotto perfetti e coerenti.
- **Prezzo & disponibilità** — Sono i primi segnali confrontati dall'utente. Vanno esposti e marcati con `Offer`.
- **Rating del prodotto** — Il knowledge panel mostra le stelle: le recensioni (aggregate) contano per conversione e visibilità.
- **Spedizione & resi** — "Gratis", "Resi 30 giorni": elementi di fiducia da rendere evidenti in pagina.


## 2. Anatomia dell'ATF

Nell'ATF di una PDP tutto serve a decidere e comprare: immagine, prezzo, varianti, disponibilità, CTA. Ecco gli elementi, numerati.


![ATF PDP HOKA](../screenshots/hoka-pdp-atf2.jpeg)

***hoka.com/it/…/clifton-9-gore-tex** — l'ATF della PDP (popup newsletter e cookie rimossi per la cattura).*

1. **Galleria immagini indicizzabili**  ✅ ideale  
   Più viste del prodotto come **<img>** (laterale, dall'alto, dettagli). Riducono l'incertezza e alimentano Google Immagini/Shopping.
2. **Breadcrumb + H1 + badge**  ✅ ok  
   "Uomo | Strada", H1 "Clifton 9 GORE-TEX", badge "Impermeabile". Contesto, nome prodotto e USP in evidenza.
3. **Prezzo**  ✅ ok  
   "170 €" ben visibile. Il dato più confrontato; da marcare con `Offer.price`.
4. **Rating + "Scrivi una recensione"**  ⚠️ 0 recensioni  
   "☆☆☆☆☆ (0)". Il meccanismo c'è, ma senza UGC manca la riprova sociale e l'`aggregateRating` per le stelle in SERP.
5. **Varianti: colore + taglia**  ✅ ok  
   Swatch colore e griglia taglie (con "esaurita → lista d'attesa"). Selezione chiara; gestire URL/canonical delle varianti lato SEO.
6. **Esperienza virtuale (AR + 3D)**  ✅ plus  
   "Prova" (AR) e "Visualizza in 3D". Riduce i resi e aumenta la fiducia: un di più rispetto al template base.
7. **CTA + wishlist**  ✅ ok  
   "Aggiungi al carrello" prominente + salvataggio. L'azione principale, chiara e ripetuta (barra sticky nel BTF).


## 3. Specifiche, prove e acquisto persistente

Sotto l'ATF la PDP deve chiudere la vendita: descrizione unica, dati tecnici, e la CTA sempre a portata.


![Sezione tecnica PDP](../screenshots/hoka-pdp-descr.jpeg)

***Sezione tecnica** — dati chiave (*Peso 273 g, Drop 5 mm*) e scale visive di *Stabilità* (Neutra) e *Ammortizzazione* (Morbida); in basso la *barra "Aggiungi al carrello" sticky*.*

1. **Specifiche tecniche**  ✅ ok  
   Peso, drop, scale stabilità/ammortizzazione. Dati decisivi per la nicchia (runner); scansionabili e comparabili.
2. **Barra acquisto sticky**  ✅ ok  
   Nome + prezzo + "Aggiungi al carrello" sempre visibili. Riduce l'attrito: si compra da qualsiasi punto della pagina.
3. **Descrizione unica del prodotto**  ✅ ok  
   Testo proprietario (non copiato). Evita il duplicato e supporta il ranking sulla query di prodotto.
4. **Recensioni UGC**  ❌ assenti  
   Nessuna recensione su questo prodotto. Aggiungerle è il singolo intervento a più alto impatto su conversione e stelle in SERP.


> ⚠️ **Altri elementi attesi nel BTF** — Su una PDP completa: **FAQ prodotto**, **cross-sell** ("completa il look" / "spesso acquistati insieme"), **dettagli su reso, spedizione e garanzia**, e prodotti correlati. Qui la parte social/UGC è la più debole.


## 4. Dati strutturati

La PDP ha `Product` (a differenza della pagina di listing, che non aveva schema). Va completato con `offers`, disponibilità e — quando ci saranno recensioni — `aggregateRating`.


```json
// JSON-LD — Product completo per una PDP
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "HOKA Clifton 9 GORE-TEX",
  "image": ["https://…/clifton9-1.jpg", "https://…/clifton9-top.jpg"],
  "sku": "197634406848", "gtin": "197634406848",   // per Shopping
"brand": { "@type":"Brand", "name":"HOKA" },
  "offers": {
    "@type": "Offer",
    "price": "170.00", "priceCurrency": "EUR",
    "availability": "https://schema.org/InStock",       // disponibilità
"shippingDetails": "…", "hasMerchantReturnPolicy": "…"
  }
  // "aggregateRating" + "review": SOLO quando ci sono recensioni reali
}
```


> ℹ️ **Regola** — Prezzo, disponibilità e recensioni a schema devono **coincidere con la pagina e col feed** Merchant Center. Non marcare `aggregateRating` se non ci sono recensioni reali (rischio penalizzazione).


## 5. Verdetto


**✅ Fa bene**

- Galleria ricca di <img> indicizzabili
- Prezzo, varianti colore/taglia, CTA chiari in ATF
- Esperienza virtuale (AR "Prova" + 3D)
- Barra "Aggiungi al carrello" sticky
- Specifiche tecniche utili e scansionabili
- Trust: consegna/reso gratuiti, prova 30 giorni
- Schema `Product` presente

**⚠️ Migliorerei**

- Raccogliere **recensioni UGC** (riprova sociale + stelle)
- Completare `Offer` (availability, shipping, return) + `gtin`
- Aggiungere FAQ prodotto e cross-sell
- Ridurre attrito del popup newsletter all'ingresso
- Gestione SEO delle varianti (canonical/URL)


## 6. Checklist del template Product page

- [ ] **ATF** · Breadcrumb (categoria → prodotto) + `BreadcrumbList`
- [ ] **ATF** · H1 = nome prodotto
- [ ] **ATF** · **Galleria immagini** come `<img>` (più viste, zoom), con alt
- [ ] **ATF** · **Prezzo · disponibilità · rating** + CTA "Aggiungi al carrello"
- [ ] **ATF** · Varianti (taglia, colore) + gestione esaurito
- [ ] **ATF** · Spedizione/resi in breve + USP
- [ ] **BTF** · Descrizione unica (no testo del produttore) + specifiche
- [ ] **BTF** · **Recensioni utenti (UGC)** + rating aggregato
- [ ] **BTF** · FAQ prodotto + cross-sell / correlati
- [ ] **BTF** · Reso, garanzia, spedizione in dettaglio
- [ ] **Schema** · `Product` + `Offer` (price, availability) + `aggregateRating` (se recensioni reali)
- [ ] **Feed** · Merchant Center coerente con la pagina (prezzo, GTIN, disponibilità)


---

[← Recensione prodotto/servizio](09-recensione.md) · [⬆ Indice](../README.md) · [Category / Listing page (PLP) →](11-plp.md)
