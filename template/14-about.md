[⬅ Indice](../README.md)  ·  **Intento: Navigazionale**

[← Homepage](13-homepage.md) · [Contatti →](15-contatti.md)

# About / Chi siamo

> Il template della fiducia: chi c'è dietro il brand. Il suo lavoro SEO è nutrire l'**entità del brand** (che alimenta knowledge panel e AI Overview) e trasmettere **E-E-A-T** con storia, team e prove. Analisi di un'agenzia con un Chi siamo completo.

`query: "nur digital marketing chi siamo"` · `esemplare: nur.it/chi-siamo` · `rilevato: 08.07.2026`


## 1. Cosa mostra la SERP

Il Chi siamo è una pagina navigazionale (sitelink sotto il brand), ma ha un ruolo SEO cruciale: **è la fonte da cui Google e l'AI ricostruiscono l'entità aziendale**.


![SERP nur chi siamo](../screenshots/serp-nur.png)

***google.it/search?q=nur+digital+marketing+chi+siamo** — l'AI Overview *ricostruisce l'entità* ("agenzia italiana fondata nel 1999… sedi a Mantova e Milano… oltre 50 professionisti") attingendo dal Chi siamo e da LinkedIn; la pagina chi-siamo è 1º organico.*


> ℹ️ **Il ruolo SEO dell'About** — I dati che scrivi qui — anno di fondazione, sedi, numeri, persone — diventano i "fatti" che alimentano **knowledge panel, AI Overview e knowledge graph**. Un Chi siamo ricco e coerente (con LinkedIn, Wikidata, Google Business) rafforza l'intera entità del brand.

- **Entità brand** — L'About definisce chi sei per Google. Coerenza con le altre fonti = knowledge panel solido.
- **E-E-A-T** — Team, storia e riconoscimenti trasmettono esperienza e autorevolezza, utili a tutto il sito.
- **Sitelink** — "Chi siamo" compare tra i sitelink di brand: dev'essere chiaro e ben nominato.


## 2. Anatomia dell'ATF

L'ATF deve dichiarare identità e **mostrare le persone**. Ecco gli elementi, numerati.


![ATF Chi Siamo NUR](../screenshots/nur-atf.jpeg)

***nur.it/chi-siamo** — l'ATF (banner cookie rimosso per la cattura).*

1. **Sotto-navigazione dell'area**  ✅ ok  
   Chi Siamo · Blog · Team · Certificazioni · Lavora con noi · Innovazione. Organizza l'universo "brand" e distribuisce l'utente (e i link).
2. **Breadcrumb + H1**  ✅ ok  
   "Home › Chi Siamo", H1 "Chi Siamo". Chiaro e navigazionale; il title tag aggiunge le keyword ("Digital marketing agenzia").
3. **Statement di visione/cultura**  ✅ ok  
   "Crescere non è solo una questione di numeri… generare valore autentico… la cultura che rende NUR ciò che è". Comunica missione e valori, non solo servizi.
4. **Fondatori nominati con foto e ruolo**  ✅ ideale  
   Rinaldo Zambello (Owner), Stefano Violi (Owner) con foto. Il segnale E-E-A-T più forte dell'About: volti e responsabilità reali.


## 3. Storia, numeri e prove

Sotto, l'About costruisce credibilità con dati verificabili e riconoscimenti.


![Sezione credibilità NUR](../screenshots/nur-team.jpeg)

***Sezione storia/credibilità** — *numeri* (50+ professionisti, 430+ clienti, 3 sedi, dal 1999), *brand clienti* (Mercedes, Bonfiglioli, Alfasigma), *valori/CSR* e partner (EY, HubSpot, Confindustria), con foto reale dei founder.*

1. **Numeri e heritage**  ✅ ok  
   "Da oltre 25 anni", 50+ professionisti, 430+ clienti, sedi. Dati concreti = credibilità; diventano fatti d'entità in SERP.
2. **Brand clienti (social proof)**  ✅ ok  
   Mercedes, Bonfiglioli, Alfasigma… Riprova sociale di alto livello.
3. **Valori / CSR + partnership**  ✅ ok  
   Iniziative CSR, partner EY/HubSpot/Confindustria. Autorevolezza per associazione e coerenza di valori.
4. **Foto reali del team**  ✅ ok  
   Immagine autentica dei founder (non stock). Umanizza il brand e rafforza la fiducia.


> ⚠️ **Da rafforzare** — Il team completo è su una pagina `/team` separata; nel Chi siamo si vedono i founder + un'anteprima. Su un About "ideale" aggiungerei **riconoscimenti/certificazioni inline** e link diretti ai profili (sameAs) delle persone chiave.


## 4. Dati strutturati

Lo schema chiave dell'About è `Organization` (l'entità), con `BreadcrumbList`. Opzionale `AboutPage`; per le persone, `Person` con `sameAs`.


> ✅ **Riscontro** — Presenti **Organization, LocalBusiness, WebSite, BreadcrumbList**. Ottima base d'entità; si può arricchire con `founder` (Person) e `sameAs`.


```json
// JSON-LD — Organization con founder e sameAs (entità brand)
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "NUR Digital Marketing",
  "url": "https://www.nur.it/",
  "logo": "https://…/logo.png",
  "foundingDate": "1999",
  "founder": [
    { "@type":"Person", "name":"Rinaldo Zambello", "jobTitle":"Owner" },
    { "@type":"Person", "name":"Stefano Violi", "jobTitle":"Owner" }
  ],
  "numberOfEmployees": "50",
  "sameAs": [ "https://linkedin.com/company/…", "https://…" ]   // coerenza entità
}
// + AboutPage (opzionale) + BreadcrumbList (già presente)
```


## 5. Verdetto


**✅ Fa bene**

- Alimenta l'entità brand (AI Overview la ricostruisce)
- Breadcrumb + H1 + sub-nav dell'area brand
- Statement di visione/cultura, non solo servizi
- Fondatori nominati con foto e ruolo (E-E-A-T)
- Numeri, heritage e brand clienti (social proof)
- Valori/CSR + partnership autorevoli
- Schema Organization + LocalBusiness + Breadcrumb

**⚠️ Migliorerei**

- `founder` (Person) + `sameAs` nello schema
- Riconoscimenti/certificazioni inline
- Team completo (o forte anteprima) nella pagina stessa
- Link ai profili delle persone chiave (E-E-A-T)


## 6. Checklist del template About

- [ ] **ATF** · Breadcrumb + H1 "Chi siamo" (title con keyword di settore)
- [ ] **ATF** · Statement di **mission/vision/valori**
- [ ] **Corpo** · **Storia** (anno di fondazione, tappe)
- [ ] **Corpo** · **Team con foto e ruoli** (E-E-A-T); founder nominati
- [ ] **Corpo** · Numeri e riconoscimenti/certificazioni
- [ ] **Corpo** · Prove sociali (brand clienti, partner) + foto reali
- [ ] **Corpo** · Dati aziendali + link a contatti/carriere
- [ ] **Schema** · `Organization` (logo, foundingDate, founder, sameAs) + `BreadcrumbList`
- [ ] **Entità** · Coerenza con LinkedIn, Google Business, Wikidata


---

[← Homepage](13-homepage.md) · [⬆ Indice](../README.md) · [Contatti →](15-contatti.md)
