[⬅ Indice](../README.md)  ·  **Intento: Navigazionale**

[← Local landing — servizio + città](12-local.md) · [About / Chi siamo →](14-about.md)

# Homepage

> Il template della porta d'ingresso. Il suo lavoro SEO è diverso: vince la **query di brand**, si guadagna **sitelink, knowledge panel e searchbox** con lo schema giusto, e converte con value proposition, CTA e prove sociali. Analisi di un SaaS forte sul lato SEO.

`query: "seozoom" (brand)` · `esemplare: seozoom.it` · `rilevato: 08.07.2026`


## 1. Cosa mostra la SERP

Sulla query di brand la homepage non deve "posizionarsi" per una keyword: deve **dominare il proprio nome**. Il segnale di forza sono i **sitelink**, il **knowledge panel** e (dove attivo) il **searchbox**.


![SERP brand seozoom](../screenshots/serp-seozoom.png)

***google.it/search?q=seozoom** — la homepage è 1º organico con *sitelink ricchi* (Login, Prezzi, Academy, Chi siamo, Cos'è); a destra il *knowledge panel* aziendale (5,0★, indirizzo, telefono, orari, recensioni Trustpilot/Google) e le PAA.*

- **Sitelink** — Google mostra i link interni chiave: dipendono da un'architettura chiara e da nomi di sezione riconoscibili.
- **Knowledge panel** — Alimentato da `Organization` + Google Business + fonti. Serve un'entità brand coerente (logo, sameAs).
- **Sitelink searchbox** — Richiede `WebSite` + `SearchAction`: fa cercare nel sito direttamente dalla SERP.
- **PAA di brand** — "A cosa serve X?", "Quanto costa X?": la homepage e le pagine chiave devono rispondere.


## 2. Anatomia dell'ATF

L'ATF di una homepage deve dire in un colpo d'occhio **cosa fai, per chi, e cosa fare ora**. Ecco gli elementi, numerati.


![ATF homepage SEOZoom](../screenshots/sz-atf.jpeg)

***seozoom.it** — l'ATF della homepage (banner cookie rimosso per la cattura).*

1. **Navigazione principale + CTA in header**  ✅ ok  
   Menu (Tool, Prezzi, Formazione, Blog, Risorse) + "Prova Gratis" e "Accedi". Orienta e mette l'azione sempre in alto.
2. **H1 = value proposition**  ✅ ok  
   "Sblocca la visibilità". Sulla homepage un H1 di posizionamento va bene: la query di brand è già soddisfatta dal dominio.
3. **Sottotitolo con beneficio**  ✅ ideale  
   "SEO, GEO e AI per farti scegliere su Google, ChatGPT, Gemini… trasformi i dati in clienti, conversioni e fatturato". Chiarisce cosa fa e il beneficio di business.
4. **CTA primaria + secondaria**  ✅ ok  
   "Prova Gratis 7 giorni" + "Prenota Demo (30 min)". Due livelli di intento: chi prova da solo e chi vuole accompagnamento.
5. **Segmentazione per audience**  ✅ ok  
   Poco sotto: "Chi lavora meglio, usa SEOZoom" → Agenzie / eCommerce / SEO Specialist. Parla a ogni persona con benefici dedicati.
6. **Visual hero**  ⚠️ migliorabile  
   Un gradiente astratto. Uno screenshot del prodotto comunicherebbe di più (e sarebbe indicizzabile).


## 3. Prove sociali e hub di contenuto

Scendendo, la homepage costruisce fiducia e distribuisce l'utente verso il resto del sito.


![Sezione Dicono di noi](../screenshots/sz-dicono.jpeg)

***Sezione "Dicono di noi"** — *badge Trustpilot 5★* + link alle recensioni verificate, e testimonianze reali con *foto, nome e ruolo* (Ciro Pellegrino, Laura Copelli); a seguire l'hub "I nostri corsi".*

1. **Testimonianze reali**  ✅ ideale  
   Foto + nome + ruolo + citazione. Riprova sociale credibile e verificabile (non anonima).
2. **Rating di terze parti**  ✅ ok  
   Badge Trustpilot 5★ con link. Fiducia esterna, non auto-referenziale.
3. **Hub verso il sito**  ✅ ok  
   Blocchi verso corsi, blog, risorse. La homepage smista link equity e utenti verso i cluster (content marketing).
4. **Footer completo**  ✅ atteso  
   Contatti, legal, mappa del sito, social. Chiude l'architettura e rafforza l'entità brand (sameAs).


## 4. Dati strutturati — fatto bene

La homepage ha lo schema giusto per il navigazionale: `Organization` (l'entità brand), `WebSite` con `SearchAction` (searchbox) e `SoftwareApplication` (il prodotto).


> ✅ **Riscontro** — Presenti **Organization, WebSite (+ SearchAction), SoftwareApplication, WebPage**. È esattamente il set che alimenta knowledge panel, entità di brand e sitelink searchbox.


```json
// JSON-LD — Organization + WebSite/SearchAction (sitelink searchbox)
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "SEOZoom",
  "url": "https://www.seozoom.it/",
  "logo": "https://…/logo.png",
  "sameAs": ["https://facebook.com/…", "https://linkedin.com/…"]   // entità brand
}
{
  "@type": "WebSite",
  "url": "https://www.seozoom.it/",
  "potentialAction": {
    "@type": "SearchAction",                          // sitelink searchbox
"target": "https://www.seozoom.it/?s={query}",
    "query-input": "required name=query"
  }
}
```


## 5. Verdetto


**✅ Fa bene**

- Domina la query di brand: sitelink + knowledge panel
- Schema Organization + WebSite/SearchAction + SoftwareApplication
- H1 value prop + sottotitolo benefit-driven
- CTA primaria (prova) + secondaria (demo)
- Segmentazione per audience
- Prove sociali reali + Trustpilot
- Hub verso blog/corsi/risorse

**⚠️ Migliorerei**

- Hero con screenshot di prodotto (indicizzabile) oltre al gradiente
- `Organization.sameAs` + logo completi per il knowledge panel
- Loghi clienti / numeri (es. "N professionisti") per prova sociale forte
- Micro-conversioni per chi non è pronto alla prova


## 6. Checklist del template Homepage

- [ ] **ATF** · Logo/brand + navigazione principale chiara
- [ ] **ATF** · H1 / value proposition + sottotitolo con beneficio
- [ ] **ATF** · CTA primaria (+ secondaria) evidente
- [ ] **ATF** · Elemento visivo forte e **indicizzabile** (meglio se screenshot prodotto)
- [ ] **ATF** · Trust signal (rating, loghi clienti, numeri)
- [ ] **BTF** · Sezioni servizi/prodotti + segmentazione per audience
- [ ] **BTF** · Prove sociali reali (testimonianze con foto/ruolo, recensioni)
- [ ] **BTF** · Blocchi verso hub di contenuto (blog, risorse, categorie)
- [ ] **BTF** · Footer completo (contatti, legal, mappa del sito, social)
- [ ] **Schema** · `Organization` (logo, sameAs) + `WebSite` con `SearchAction`
- [ ] **Brand** · Coerenza entità: Google Business, Wikidata/Wikipedia, profili social


---

[← Local landing — servizio + città](12-local.md) · [⬆ Indice](../README.md) · [About / Chi siamo →](14-about.md)
