[⬅ Indice](../README.md)  ·  **Intento: Informazionale**

[Pillar page / Guida completa →](02-pillar.md)

# Blog post / Articolo

> Analisi sul campo di un articolo *best-in-class*: il 1º risultato organico per la query, pubblicato da un IRCCS e citato in AI Overview. Ogni elemento del template è documentato con screenshot reali, motivazione SEO e stato riscontrato.

`query: "come dormire meglio"` · `esemplare: auxologico.it (IRCCS)` · `rilevato: 08.07.2026`


## 1. Cosa mostra la SERP

Prima di progettare il template si legge la SERP: le feature attivate dicono quali elementi la pagina deve avere. Per una query informativa "come + verbo" domina il contenuto strutturato ed estraibile — e l'esemplare scelto è forte proprio qui: **è sia citato nell'AI Overview sia il 1º risultato organico**.


![SERP per 'come dormire meglio'](../screenshots/serp-come-dormire-meglio.png)

***google.it/search?q=come+dormire+meglio** — in cima l'AI Overview cita e linka le fonti (Auxologico è tra queste); subito sotto, *Auxologico è il 1º organico* con "7 consigli per dormire bene", e più giù il box "Le persone hanno chiesto anche".*

- **AI Overview** — Risposta generata che **cita e linka le fonti**. Auxologico è citato: struttura chiara + autorevolezza medica = citabilità. È la ragione del blocco "riassunto/answer" nel template.
- **People Also Ask** — Domande correlate. Premia gli H2/H3 formulati come domande con risposta concisa nei primi paragrafi.
- **Video & Immagini** — Google mostra thumbnail: l'immagine in evidenza deve essere un **<img> indicizzabile** per poter diventare thumbnail.
- **Snippet: data + percorso** — Nel risultato compaiono data e percorso del sito: elementi che il template deve esporre e marcare a schema.


## 2. Anatomia dell'ATF (above the fold)

Il primo schermo è dove si giocano scansione, E-E-A-T e citazione in AI Overview. Ecco gli elementi trovati, numerati sullo screenshot.


![Above the fold Auxologico](../screenshots/aux-atf2.jpeg)

***auxologico.it/7-consigli-dormire-bene** — l'ATF (popup newsletter e banner cookie rimossi per la cattura).*

1. **Immagine in evidenza in WebP**  ✅ ok ⚠️ alt vuoto  
   Hero renderizzato come **<img>** in formato **WebP** (1110px), non in `background-image`. Indicizzabile e leggero. Unico neo: l'attributo `alt` è vuoto — va compilato per accessibilità e Google Immagini.
2. **H1 reale in overlay**  ✅ ok  
   "7 CONSIGLI PER DORMIRE BENE" è testo HTML sovrapposto all'immagine, non parte della grafica. Un solo H1, coerente con title e query, quindi indicizzabile nonostante sia sopra la foto.
3. **Doppia data: pubblicazione + aggiornamento**  ✅ ideale  
   "Pubblicato il 11/07/2019 - Aggiornato il 06/05/2026". Esattamente la best practice: entrambe visibili, da marcare come `datePublished` + `dateModified`. La revisione recente segnala freshness su un evergreen.
4. **Autore = medico specialista, cliccabile, con foto**  ✅ ideale  
   "Prof.ssa Carolina Lombardi — Direttore Centro Medicina del Sonno", foto e link alla scheda équipe. Il massimo dell'E-E-A-T su YMYL: autore reale, competente e verificabile per il topic specifico.
5. **CTA contestuale + Correlati in sidebar**  ✅ ok  
   Box "Prenota / Visita Medicina del Sonno" e blocco "CORRELATI". Conversione allineata all'intento e internal linking al cluster, già visibili in ATF.


> ⚠️ **Da migliorare — anche in un best-in-class** — **Breadcrumb assente** in ATF (manca l'orientamento Home › Categoria › Articolo + `BreadcrumbList`). **Nessun TOC**: accettabile su una listicle breve a 7 punti, ma andrebbe aggiunto sugli articoli lunghi. **Nessun blocco "in breve"** di 40–60 parole per l'AI Overview: qui l'intro è a domande di aggancio — funziona (l'articolo è comunque citato), ma una risposta estraibile aumenterebbe la probabilità di citazione.


## 3. Below the fold

Sotto la piega il template sostiene lettura, autorevolezza e navigazione verso il cluster.


### Corpo, link contestuali e articoli correlati


![Corpo articolo con H2 numerati, link di approfondimento LEGGI ANCHE e sidebar CORRELATI co](../screenshots/aux-body-correlati.jpeg)

***Corpo** — intro con menzione dell'esperto, sezioni *H2 numerate* ("1. Spegni il PC", "2. Assumi liquidi…"), link contestuale "LEGGI ANCHE: la corretta idratazione" e, in sidebar, un ricco blocco *CORRELATI*.*

1. **H2 semantici e scansionabili**  ✅ ok  
   Sezioni numerate coerenti con la promessa del title ("7 consigli"). Contenuto estraibile per snippet e AI Overview.
2. **Link contestuali di approfondimento**  ✅ ok  
   "LEGGI ANCHE" dentro il flusso. Internal linking mirato che distribuisce autorità e trattiene l'utente.
3. **Cluster "CORRELATI" ampio**  ✅ ok  
   Molti articoli tematici (disturbi del sonno, apnee, russamento…). Segnala copertura topica profonda dell'argomento.


### Blocco di autorevolezza + conversione


![Sezione finale](../screenshots/aux-btf.jpeg)

***Fine articolo** — blocco "IL CENTRO DI MEDICINA DEL SONNO" (accreditato *AIMS*), CTA "Prenota / Visita", condivisione social e loghi di convenzioni/assicurazioni.*

1. **Autorevolezza dell'editore**  ✅ ideale  
   Il contenuto è firmato da un centro accreditato dalla Società Italiana di Medicina del Sonno. E-E-A-T a livello di `Organization`/publisher, non solo di autore.
2. **CTA di conversione contestuale**  ✅ ok  
   "Prenota una visita di Medicina del Sonno". Anche su intento informativo, offre il passo successivo pertinente senza forzare la vendita.
3. **Condivisione + trust logos**  ✅ ok  
   Share social e loghi convenzioni. Amplificazione e segnali di fiducia istituzionale.


> ⚠️ **Assente nel BTF** — Non c'è un **box autore di fine articolo** con biografia estesa (l'autore è però esposto e cliccabile in alto). Su un template "ideale" lo aggiungerei: foto, bio, competenze, link alla pagina autore e ai social/`sameAs`.


## 4. Dati strutturati

Il markup che il template deve emettere. Su temi medici (YMYL) l'autore è una `Person` competente e il publisher un'organizzazione sanitaria; valuta `MedicalWebPage` con `lastReviewed`/`reviewedBy`.


```json
// JSON-LD — Article/BlogPosting per contenuto medico
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "7 consigli per dormire bene",
  "image": "https://…/dormire_bene.webp",        // stessa <img> in evidenza (con alt!)
"datePublished": "2019-07-11",
  "dateModified": "2026-05-06",               // entrambe visibili in pagina
"author": {
    "@type": "Person",
    "name": "Carolina Lombardi",
    "url": "https://…/equipe/profssa-carolina-lombardi",
    "jobTitle": "Direttore Centro Medicina del Sonno",
    "knowsAbout": "Medicina del sonno"
  },
  "publisher": {
    "@type": "MedicalOrganization",           // IRCCS / ospedale
"name": "Istituto Auxologico Italiano",
    "logo": { "@type":"ImageObject", "url":"https://…/logo.png" }
  },
  "mainEntityOfPage": "https://www.auxologico.it/7-consigli-dormire-bene"
}

// + BreadcrumbList (qui mancante in pagina, da aggiungere)
```


> ℹ️ **Regola** — I valori a schema devono **coincidere con ciò che è visibile in pagina**: stessa immagine, stesso autore, stesse date. Il breadcrumb va reso *sia* a schema *sia* visivamente.


## 5. Verdetto: cosa lo rende best-in-class, cosa manca


**✅ Best-in-class**

- Autore = medico specialista, cliccabile, con foto (E-E-A-T ideale su YMYL)
- Publisher = IRCCS / centro accreditato AIMS (autorità d'organizzazione)
- Doppia data: pubblicazione **e** aggiornamento recente
- Immagine in evidenza WebP come <img> indicizzabile
- H1 reale allineato a title e query
- H2 numerati, link contestuali, cluster CORRELATI ampio
- CTA di conversione pertinente all'intento

**⚠️ Manca / migliorerei**

- Compilare l'**alt** dell'immagine in evidenza (ora vuoto)
- Aggiungere **breadcrumb** visibile + `BreadcrumbList`
- Blocco "in breve" 40–60 parole in ATF (AI Overview)
- TOC sugli articoli lunghi (qui listicle breve)
- Box autore di fine articolo con bio e social/`sameAs`
- Formulare più H2 come domande (aggancio PAA)


## 6. Checklist del template Blog post

- [ ] **ATF** · Breadcrumb visibile + `BreadcrumbList`
- [ ] **ATF** · H1 unico allineato a title e query
- [ ] **ATF** · Immagine in evidenza come `<img>` WebP/AVIF con **alt compilato** — mai in background
- [ ] **ATF** · Riassunto "in breve" di 40–60 parole per AI Overview
- [ ] **ATF** · Autore cliccabile con foto → pagina autore (esperto sul topic per YMYL)
- [ ] **ATF** · Data di pubblicazione *e* di modifica, coerenti con lo schema
- [ ] **BTF** · TOC con anchor su articoli lunghi + H2/H3 semantici
- [ ] **BTF** · H2/H3 come domande con risposta concisa (aggancio PAA)
- [ ] **BTF** · Link contestuali di approfondimento verso il cluster
- [ ] **BTF** · Blocco di autorevolezza (organizzazione/publisher) su YMYL
- [ ] **BTF** · Box autore con foto, bio, link a pagina autore e social/`sameAs`
- [ ] **BTF** · Articoli correlati dello stesso cluster tematico
- [ ] **BTF** · CTA di conversione pertinente all'intento
- [ ] **Schema** · `BlogPosting` (author, datePublished, dateModified, image, publisher) validato


---

[⬆ Indice](../README.md) · [Pillar page / Guida completa →](02-pillar.md)
