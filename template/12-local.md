[⬅ Indice](../README.md)  ·  **Intento: Transazionale**

[← Category / Listing page (PLP)](11-plp.md) · [Homepage →](13-homepage.md)

# Local landing — servizio + città

> Il template del business locale: chi cerca un servizio vicino a sé. Vince con **NAP coerente, mappa, orari, recensioni** e schema `LocalBusiness`, allineati al Profilo Google. Analisi di una clinica con local presence forte.

`query: "dentista milano"` · `esemplare: clinicacrocetta.it` · `rilevato: 08.07.2026`


## 1. Cosa mostra la SERP

Per "servizio + città" comanda il **Local Pack**: mappa + attività con rating, NAP, orari e azioni. Il sito proprio deve nutrire (ed essere coerente con) il Profilo Google che alimenta questo box.


![Local Pack per dentista milano](../screenshots/serp-dentista2.png)

***google.it — box "Luoghi" (Local Pack)** — mappa + attività: *Crocetta Odontoiatria 4,8★ (92)*, *Studio San Gottardo 4,9★ (528)*… ognuna con NAP, orari ("Aperto · Chiude 19:30") e azioni *Sito web · Indicazioni*.*

- **Local Pack** — Alimentato dal **Google Business Profile**, non dalla pagina. Ma la coerenza sito↔profilo (NAP, categoria) è decisiva.
- **Rating & recensioni** — Le stelle sono il primo filtro dell'utente. Le recensioni Google contano più di tutto nel local.
- **Prossimità & orari** — "Vicino a me", "Aperti adesso": distanza e orari aggiornati sono segnali di ranking local.
- **Azioni dirette** — Chiama, Indicazioni, Sito: la conversione può avvenire già in SERP.


## 2. Anatomia dell'ATF

L'ATF di una local landing deve dire subito **chi/dove/perché fidarsi** e offrire l'azione (chiama/prenota). Ecco gli elementi.


![ATF Clinica Crocetta](../screenshots/croc-atf.jpeg)

***clinicacrocetta.it** — l'ATF della landing (banner cookie rimosso per la cattura).*

1. **Eyebrow con specialità + città + anzianità**  ✅ ok  
   "Odontoiatria Specialistica · Milano dal 1984". Local relevance e trust (esperienza) in una riga.
2. **H1**  ⚠️ slogan  
   "L'eccellenza clinica, scientifica e odontoiatrica". Il title tag è ottimizzato ("Dentista Invisalign Milano"), ma l'H1 è uno slogan: meglio allinearlo alla query servizio+città.
3. **Sottotitolo con esperienza + luogo**  ✅ ok  
   "oltre 40 anni di esperienza in pieno centro a Milano". Rafforza prossimità e autorevolezza.
4. **Credenziali / certificazioni**  ✅ ok  
   "Provider Invisalign Diamond · Partner Straumann · TAC 3D". E-E-A-T di settore: segnali di competenza verificabili.
5. **CTA immediata (WhatsApp + telefono)**  ✅ ok  
   "WhatsApp Prenota" + numero. Azione a basso attrito, tipica del local.
6. **Immagine hero**  ⚠️ verificare  
   L'hero sembra un'immagine di sfondo. Assicurarsi che il visual principale sia un `<img>` indicizzabile (o aggiungerne uno).


## 3. Il cuore local: NAP, orari e fiducia

Qui si concentra ciò che rende una local landing: coordinate coerenti, orari, responsabile, badge e compliance.


![Area contatti Clinica Crocetta](../screenshots/croc-footer.jpeg)

***Area contatti** — *NAP* di due sedi (Largo della Crocetta 1, 20122 Milano + Varese), *orari*, telefono/WhatsApp, email, *Direttore Sanitario Dr. Matteo Piasente*, badge (Google 4.9★, Invisalign Diamond, Straumann) e disclaimer sanitario.*

1. **NAP completo e coerente**  ✅ ideale  
   Nome, indirizzo (con CAP), telefono, email, per **due sedi** + fermata metro. Deve coincidere *al carattere* col Google Business Profile.
2. **Orari di apertura**  ✅ ok  
   "Lun–Ven 9:00–19:00, Sab 9:00–13:00". Da marcare con `openingHours`; coerenti col profilo Google.
3. **Direttore Sanitario nominato**  ✅ ok  
   "Dr. Matteo Piasente". E-E-A-T su YMYL e requisito legale per le strutture sanitarie.
4. **Trust badge + compliance**  ✅ ok  
   Google 4.9★, certificazioni, **disclaimer pubblicità sanitaria** e dati legali (P.iva, Autorizzazione ATS). Fiducia + conformità alle norme sulla pubblicità sanitaria.
5. **Mappa & recensioni on-page**  ⚠️ da rafforzare  
   C'è l'indirizzo e il badge "Google 4.9★", ma manca una **mappa embed** chiara e un **widget recensioni** renderizzato lato server. Aggiungerli aiuta utente e segnali local.


## 4. Dati strutturati — fatto bene

Ottima implementazione: `LocalBusiness` nel sottotipo corretto, più `FAQPage` e `BreadcrumbList`.


> ✅ **Riscontro** — Presenti **LocalBusiness, Dentist, MedicalClinic, FAQPage, BreadcrumbList, WebSite**. Il sottotipo `Dentist`/`MedicalClinic` è più preciso del generico `LocalBusiness`: ottimo.


```json
// JSON-LD — LocalBusiness (sottotipo specifico) con NAP, orari, geo
{
  "@context": "https://schema.org",
  "@type": "Dentist",                              // sottotipo di LocalBusiness
"name": "Clinica Crocetta — Odontoiatria Specialistica",
  "address": { "@type":"PostalAddress",
    "streetAddress":"Largo della Crocetta 1", "postalCode":"20122",
    "addressLocality":"Milano", "addressCountry":"IT" },
  "telephone": "+39 02 5990 1092",
  "geo": { "@type":"GeoCoordinates", "latitude":"45.45", "longitude":"9.19" },
  "openingHoursSpecification": [ "Mo-Fr 09:00-19:00", "Sa 09:00-13:00" ],
  "medicalSpecialty": "Dentistry",
  "aggregateRating": { "@type":"Rating", "ratingValue":"4.8", "reviewCount":"92" }
}
```


> ℹ️ **Regola d'oro del local** — Il **NAP** deve essere **identico** su sito, schema e Google Business Profile. Incoerenze (abbreviazioni, numeri diversi) confondono Google e indeboliscono il ranking local.


## 5. Verdetto


**✅ Fa bene**

- Schema LocalBusiness nel sottotipo corretto (Dentist/MedicalClinic)
- NAP completo e coerente (2 sedi) + orari
- Direttore Sanitario nominato (E-E-A-T + legale)
- Credenziali e trust badge (Google 4.9★, certificazioni)
- CTA a basso attrito (WhatsApp + telefono)
- Disclaimer pubblicità sanitaria (compliance)
- Sezione international patients

**⚠️ Migliorerei**

- H1 allineato alla query "servizio + città"
- Assicurare un'immagine hero `<img>` indicizzabile
- Mappa embed + widget recensioni renderizzato
- Marcare `openingHours` + `geo`
- Coerenza NAP identica al Google Business Profile


## 6. Checklist del template Local landing

- [ ] **ATF** · Breadcrumb + H1 con **servizio + località**
- [ ] **ATF** · **NAP** (nome, indirizzo, telefono) visibile
- [ ] **ATF** · CTA (chiama / prenota / preventivo) a basso attrito
- [ ] **ATF** · Mappa + orari + rating
- [ ] **Corpo** · Descrizione servizio + area servita
- [ ] **Corpo** · **Recensioni locali** on-page + foto reali
- [ ] **Corpo** · Team / responsabile nominato (E-E-A-T; obbligo legale su YMYL)
- [ ] **Corpo** · FAQ locali + link ad altre sedi/servizi
- [ ] **Trust** · Disclaimer/compliance di settore (es. pubblicità sanitaria)
- [ ] **Schema** · `LocalBusiness` (sottotipo) + `openingHours` + `geo` + `aggregateRating`
- [ ] **Off-page** · **NAP identico** su sito, schema e Google Business Profile


---

[← Category / Listing page (PLP)](11-plp.md) · [⬆ Indice](../README.md) · [Homepage →](13-homepage.md)
