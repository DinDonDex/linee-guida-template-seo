[⬅ Indice](../README.md)  ·  **Intento: Navigazionale**

[← About / Chi siamo](14-about.md)

# Contatti

> Il template dell'azione: chi vuole raggiungerti. Il suo lavoro SEO è alimentare gli **elementi di contatto in SERP** (scheda telefono, AI Overview, knowledge panel) e convertire con un **form semplice**, NAP chiaro e mappa. Analisi di una pagina Contatti ben strutturata.

`query: "nur digital marketing contatti"` · `esemplare: nur.it/contatti` · `rilevato: 08.07.2026`


## 1. Cosa mostra la SERP

I dati di contatto ben strutturati diventano **azioni dirette** in SERP: numero cliccabile, indicazioni, riepilogo AI. La pagina Contatti è la fonte da cui Google li estrae.


![SERP nur contatti](../screenshots/serp-nur-contatti.png)

***google.it/search?q=nur+digital+marketing+contatti** — l'AI Overview riassume i contatti (sedi Mantova/Milano, telefoni, email); a sinistra una *scheda telefono* con **Chiama · Indicazioni · Copia**; a destra il knowledge panel con mappa e *4,8★ (28)*.*

- **Scheda telefono** — Numero cliccabile con "Chiama/Indicazioni/Copia": conversione già in SERP. Alimentata dai dati di contatto coerenti.
- **AI Overview contatti** — Google legge la pagina e riassume come contattarti: NAP e email vanno esposti in chiaro (testo, non immagini).
- **Knowledge panel** — Mappa, recensioni, azioni: la pagina Contatti + Google Business lo nutrono.


## 2. Anatomia dell'ATF

L'ATF di una pagina Contatti deve dare subito **il modo più rapido per raggiungerti** e un form semplice. Ecco gli elementi.


![ATF Contatti NUR](../screenshots/nur-contatti.jpeg)

***nur.it/contatti** — l'ATF (banner cookie rimosso per la cattura).*

1. **Breadcrumb + H1**  ✅ ok  
   "Home › Contatti", H1 "Contatti". Chiaro e navigazionale.
2. **Copy rassicurante**  ✅ ok  
   "Trovare un Partner affidabile… Contattaci per una consulenza su misura". Riduce l'attrito e motiva l'invio.
3. **Form completo ma essenziale**  ✅ ok  
   Nome, Cognome, Azienda, Città, Email, Telefono, Note. Raccoglie ciò che serve alla qualifica del lead senza eccedere.
4. **Consenso GDPR + reCAPTCHA**  ✅ ok  
   Checkbox privacy (con link) + protezione anti-spam. Conformità normativa e qualità dei lead.
5. **Alternative al form**  ⚠️ migliorabile  
   Il telefono/email diretti sono più in basso. Meglio offrire anche in ATF un contatto immediato (tel/WhatsApp) per chi non vuole compilare.


## 3. Sedi, NAP e fiducia

Sotto il form, le coordinate delle sedi e i segnali di fiducia.


![Sezione sedi NUR](../screenshots/nur-sedi.jpeg)

***Sedi + certificazioni** — due card *NAP* (HQ Mantova, Commercial Milano) con indirizzo, telefono ed email; sotto i *badge* (Google Partner Premier, HubSpot Platinum, Great Place to Work, Semrush, Confindustria…).*

1. **NAP multi-sede**  ✅ ok  
   Due sedi, ognuna con indirizzo completo, telefono ed email. Coordinate chiare e coerenti col Google Business e con lo schema.
2. **Badge di certificazione**  ✅ ok  
   Google Partner, HubSpot Platinum, Great Place to Work… Fiducia e autorevolezza proprio nel momento del contatto.
3. **Mappa embed**  ⚠️ assente  
   Non c'è una mappa interattiva per sede. Aggiungerla aiuta l'utente (indicazioni) e i segnali local.
4. **Orari di apertura**  ⚠️ da aggiungere  
   Non evidenti sulla pagina Contatti. Mostrarli (e marcarli) riduce contatti a vuoto e migliora l'esperienza.


## 4. Dati strutturati — fatto bene

La pagina ha lo schema corretto: `ContactPage`, con `Organization`/`LocalBusiness` (i dati di contatto) e `BreadcrumbList`.


> ✅ **Riscontro** — Presenti **ContactPage, LocalBusiness, Organization, WebSite, BreadcrumbList**. È il set che alimenta scheda telefono, AI Overview di contatto e knowledge panel.


```json
// JSON-LD — ContactPage + Organization con contactPoint per sede
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "NUR Digital Marketing",
  "contactPoint": [
    { "@type":"ContactPoint", "telephone":"+39 0376 369728",
      "contactType":"customer service", "email":"info@nur.it", "areaServed":"IT" }
  ],
  "address": [
    { "@type":"PostalAddress", "streetAddress":"Via del Commercio 1/N",
      "postalCode":"46051", "addressLocality":"San Giorgio Bigarello" },
    { "@type":"PostalAddress", "streetAddress":"Via V. Gianferrari 16",
      "postalCode":"20159", "addressLocality":"Milano" }
  ]
}
// + ContactPage + BreadcrumbList (già presenti). Aggiungi openingHours.
```


## 5. Verdetto


**✅ Fa bene**

- Alimenta scheda telefono + AI Overview + knowledge panel
- Schema ContactPage + LocalBusiness + Organization
- Breadcrumb + H1 + copy rassicurante
- Form completo ma essenziale
- Consenso GDPR + reCAPTCHA
- NAP multi-sede in chiaro
- Badge di certificazione (fiducia)

**⚠️ Migliorerei**

- Contatto immediato (tel/WhatsApp) anche in ATF
- Mappa embed per ogni sede
- Orari di apertura visibili + `openingHours`
- `contactPoint` per sede nello schema
- Attesa di risposta dichiarata ("ti rispondiamo entro 24h")


## 6. Checklist del template Contatti

- [ ] **ATF** · Breadcrumb + H1 "Contatti"
- [ ] **ATF** · **NAP** in chiaro (testo) + contatto immediato (tel/WhatsApp)
- [ ] **ATF** · **Form** essenziale + consenso GDPR + anti-spam
- [ ] **ATF** · Mappa per sede
- [ ] **Corpo** · Orari + canali (email, telefono, chat)
- [ ] **Corpo** · Sedi multiple con coordinate coerenti
- [ ] **Corpo** · Trust (certificazioni, recensioni) + attesa di risposta
- [ ] **Corpo** · FAQ di contatto (opzionale)
- [ ] **Schema** · `ContactPage` + `Organization`/`LocalBusiness` (contactPoint, address, openingHours)
- [ ] **Entità** · Coerenza NAP con Google Business Profile


---

[← About / Chi siamo](14-about.md) · [⬆ Indice](../README.md)
