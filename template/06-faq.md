[⬅ Indice](../README.md)  ·  **Intento: Informazionale**

[← Glossario / Definizione](05-glossario.md) · [Comparazione — X vs Y →](07-comparazione.md)

# FAQ / Pagina domande

> Il template che raccoglie le domande frequenti su un tema. La sua carta vincente — lo schema `FAQPage` — oggi Google la premia **solo per siti gov/salute autorevoli**. Analisi di una FAQ istituzionale che è idonea… ma non la sfrutta.

`query: "…domande frequenti"` · `esemplare: inps.it` · `rilevato: 08.07.2026`


## 1. Cosa mostra la SERP

Due dinamiche contano per le FAQ. Prima: dal 2023 il **rich result FAQ** (l'accordion di domande sotto il risultato) è riservato a **siti governativi e sanitari autorevoli** — per tutti gli altri è sparito. Seconda: l'**AI Overview costruisce già le FAQ** a partire dalle fonti.


![SERP con AI Overview che elenca le domande frequenti sull'assegno unico in formato numerat](../screenshots/serp-assegno.png)

***google.it — query a tema FAQ** — l'AI Overview genera direttamente un blocco di FAQ ("Di seguito sono riportate le domande frequenti… 1. A chi spetta e quali sono i requisiti?"), citando le fonti. Le pagine FAQ diventano il *materiale* da cui l'AI attinge.*


> ⚠️ **Contesto — il rich result FAQ oggi** — Da settembre 2023 Google mostra il rich result `FAQPage` **quasi esclusivamente per siti gov e sanitari well-known**. È proprio per questo che, per il template FAQ, ha senso studiare un sito come INPS: è tra i pochi **idonei** a ottenere l'accordion in SERP.

- **Rich result gov/salute** — L'accordion FAQ in SERP resta solo per fonti autorevoli. Un sito idoneo **deve** implementare `FAQPage`.
- **AI Overview + PAA** — Le FAQ nutrono AI Overview e People Also Ask: domande chiare + risposte concise = visibilità.
- **Query di supporto** — "[tema] domande frequenti", "come fare X": la FAQ intercetta la coda lunga di dubbi.


## 2. Anatomia dell'ATF

Una pagina FAQ deve far trovare in fretta la risposta: ricerca, categorie, domande scansionabili. Ecco gli elementi, numerati.


![ATF INPS FAQ](../screenshots/inps-atf.jpeg)

***inps.it/…/assistenza/faq---domande-frequenti.html** — l'ATF della pagina FAQ (banner cookie rimosso per la cattura).*

1. **Ricerca interna**  ✅ ok  
   Barra "Ricerca servizi, informazioni…". Su una FAQ ampia è essenziale: porta l'utente alla risposta senza scorrere tutto.
2. **Breadcrumb visibile**  ✅ ok  
   "Home / Assistenza / FAQ – Domande frequenti". Orientamento e contesto (da marcare a schema).
3. **H1 "FAQ – Domande frequenti"**  ✅ ok  
   Chiaro e coerente con la query. Dichiara subito la natura della pagina.
4. **Doppia data**  ✅ ideale  
   "Pubblicazione: 06 agosto 2020 · Ultimo aggiornamento: 15 aprile 2025". La freschezza fatta bene — a differenza di tanti esemplari visti, qui ci sono entrambe.
5. **Sidebar di categorie**  ✅ ok  
   Menu "Assistenza" (MyINPS, SPID, CIE, CNS, PIN…). Raggruppa e fa navigare i temi dell'help center.


## 3. Il corpo: domande raggruppate per tema

Il cuore della FAQ: gruppi tematici, domanda in evidenza, risposta concisa con link alle fonti ufficiali.


![FAQ INPS](../screenshots/inps-groups.jpeg)

***Corpo FAQ** — gruppo "FAQ per utenti che hanno già la CIE…", *domanda in grassetto* ("Ho richiesto la CIE… Come devo fare?") e risposta con passaggi e link a circolari/tutorial ufficiali.*

1. **Raggruppamento per tema**  ✅ ok  
   Gruppi H2 per tipo di utente/situazione. Rende scansionabile una FAQ lunga e crea anchor navigabili.
2. **Domanda in evidenza + risposta concisa**  ✅ ok  
   Domanda in grassetto, risposta con elenchi e link. Formato ideale per estrazione (snippet, PAA, AI) e per `FAQPage`.
3. **Accordion**  ⚠️ parziale  
   Qui le risposte sono espanse; altrove il sito usa accordion. Su FAQ molto lunghe l'accordion migliora la scansione (mantenendo il testo nel DOM, indicizzabile).
4. **Schema `FAQPage`**  ❌ mancante  
   Nessun dato strutturato in pagina. Il paradosso: INPS è **idoneo** al rich result FAQ ma non lo implementa. Occasione persa proprio dove conterebbe.


> ❗ **La lezione della FAQ** — Il template FAQ ha senso SEO pieno **quando lo schema `FAQPage` può produrre il rich result** — cioè su siti gov/salute. Qui abbiamo il caso perfetto (INPS, autorevole, idoneo) che però **non emette alcuno schema**. Implementare `FAQPage` sarebbe il singolo intervento a più alto ritorno.


## 4. Dati strutturati

Lo schema distintivo del template. Su un sito idoneo abilita l'accordion in SERP; ovunque, aiuta AI e assistenti.


```json
// JSON-LD — FAQPage (assente nell'esemplare, da implementare)
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Ho la CIE: come accedo ai servizi INPS?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Serve uno smartphone con NFC e i codici PIN/PUK della CIE…"
      }
    },
    {
      "@type": "Question",
      "name": "Ho smarrito PIN e PUK della CIE: cosa faccio?",
      "acceptedAnswer": { "@type":"Answer", "text":"Rivolgiti all'Anagrafe del Comune…" }
    }
  ]
}

// Requisiti: le stesse domande/risposte devono essere visibili in pagina.
// + BreadcrumbList (il breadcrumb è già a schermo).
```


## 5. Verdetto


**✅ Fa bene**

- H1 "FAQ – Domande frequenti" + ricerca interna
- Breadcrumb visibile
- Doppia data: pubblicazione e aggiornamento
- Sidebar di categorie dell'help center
- Domande raggruppate per tema, in evidenza
- Risposte concise con link a fonti ufficiali
- Autorità gov: idoneo al rich result FAQ

**⚠️ Migliorerei**

- Implementare `FAQPage` (qui il ritorno è massimo)
- Aggiungere `BreadcrumbList`
- Accordion sulle sezioni molto lunghe
- Link "torna su" / TOC delle categorie su pagine lunghe


## 6. Checklist del template FAQ

- [ ] **ATF** · H1 "FAQ / Domande frequenti" + breadcrumb + `BreadcrumbList`
- [ ] **ATF** · Ricerca interna alla FAQ
- [ ] **ATF** · Data di pubblicazione *e* aggiornamento
- [ ] **Corpo** · Domande raggruppate per tema/categoria (anchor navigabili)
- [ ] **Corpo** · Domanda in evidenza + risposta concisa con link alle fonti
- [ ] **Corpo** · Accordion su FAQ lunghe (testo sempre nel DOM, indicizzabile)
- [ ] **Corpo** · Le domande ricalcano le PAA reali del tema
- [ ] **Schema** · `FAQPage` con Question/acceptedAnswer coerenti col visibile
- [ ] **Nota** · Rich result FAQ in SERP: atteso solo per siti gov/salute autorevoli


---

[← Glossario / Definizione](05-glossario.md) · [⬆ Indice](../README.md) · [Comparazione — X vs Y →](07-comparazione.md)
