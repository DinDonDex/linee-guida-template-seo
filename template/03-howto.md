[⬅ Indice](../README.md)  ·  **Intento: Informazionale**

[← Pillar page / Guida completa](02-pillar.md) · [News / Articolo editoriale →](04-news.md)

# How-to / Tutorial

> Il template più "estraibile" della SERP: prerequisiti, passaggi numerati, tempi, schema `HowTo`. L'esemplare scelto ranka in prima pagina ma *lascia valore sul tavolo* — ottimo per vedere, per contrasto, cosa un How-to dovrebbe avere.

`query: "come togliere una macchia di vino rosso"` · `esemplare: chanteclair.it` · `lezione: estraibilità + schema HowTo`


## 1. Cosa mostra la SERP

Per una query "come + azione" la SERP è dominata da contenuto **a passaggi**: l'AI Overview genera direttamente una procedura numerata. Chi ha step chiari, in alto e marcati, viene citato.


![SERP](../screenshots/serp-macchia-vino.png)

***google.it/search?q=come+togliere+una+macchia+di+vino+rosso** — l'AI Overview costruisce una *procedura numerata* ("agisci subito… 1. Il trucco del sale o del bicarbonato…") citando 11 siti (Svinando, LG Magazine). Sotto, il box PAA con le sotto-domande.*


> ⚠️ **Osservazione — chi viene citato** — Nel pannello fonti compaiono **Svinando e LG Magazine, non Chanteclair**. Il motivo probabile: i passaggi di Chanteclair sono **sepolti in fondo alla pagina** (oltre 6.000px di scroll) e privi di markup `HowTo`, quindi meno estraibili. Lezione: nel How-to i passaggi vanno **in alto e strutturati**.

- **AI Overview a step** — La procedura è generata come lista numerata. Serve dare a Google step **già numerati ed estraibili**.
- **People Also Ask** — "…dai capi bianchi?", "…rimedi della nonna?", "…sul cotone?": varianti/casistiche che il tutorial deve coprire come sezioni.
- **Immagini / Video** — I gesti pratici si mostrano: ogni step dovrebbe avere immagine; un video con trascrizione aiuta.


## 2. Anatomia dell'ATF

Un How-to in ATF deve dichiarare il risultato e, idealmente, dare subito prerequisiti e tempo. Ecco cosa c'è — e cosa manca.


![ATF Chanteclair](../screenshots/chant-atf.jpeg)

***chanteclair.it/…/macchie-di-vino-rosso…** — l'ATF (banner cookie rimosso per la cattura).*

1. **Hero + H1 in overlay**  ✅ ok  
   Immagine tematica (macchia di vino) con H1 "Macchie di vino rosso: come eliminarle da tutti i tipi di tessuto". Chiaro e allineato alla query. Neo: `alt` dell'immagine vuoto.
2. **Intro con anticipazione metodi**  ✅ ok  
   Paragrafo che elenca approcci (sale, bicarbonato, acqua gassata, prodotti). Buono, ma non è una risposta secca estraibile né una lista di passaggi.
3. **Breadcrumb visibile**  ❌ assente  
   C'è il `BreadcrumbList` a schema ma nessun breadcrumb a schermo. Manca orientamento e coerenza con la SERP.
4. **Autore, data, tempo, materiali**  ❌ assenti  
   Nessun autore/data; nessun blocco "ti servono / tempo / difficoltà". Un How-to ideale li mostra in ATF: aumentano fiducia ed estraibilità.


## 3. Il cuore del How-to: i passaggi

Qui il template dà il meglio (o il peggio). Chanteclair ha un blocco di passaggi numerati con immagine — ma arriva molto in basso e non è marcato.


![Sezione Prendi nota dei consigli](../screenshots/chant-steps.jpeg)

***Sezione "Prendi nota dei consigli!"** — passaggi numerati (1. Agisci immediatamente, 2. Evita il calore, 3. Rimedi casalinghi…) con etichetta in grassetto e immagine di supporto. Visivamente un HowTo corretto.*

1. **Passaggi numerati con etichetta**  ✅ ok  
   Lista ordinata, ogni step con titolo in grassetto + spiegazione. Formato ideale per lettura ed estrazione.
2. **Immagine di supporto**  ⚠️ parziale  
   Una sola immagine per l'intero blocco. Meglio **un'immagine per ogni step**: aumenta chiarezza e potenziale in Google Immagini.
3. **Posizione dei passaggi**  ❌ troppo in basso  
   Il blocco è oltre i 6.000px di scroll. I passaggi chiave vanno **in alto**: è ciò che rende un How-to citabile in AI Overview e featured snippet.
4. **Markup `HowTo`**  ❌ mancante  
   La pagina ha WebPage, BreadcrumbList, Organization… ma **nessun HowTo**. Occasione persa per assistenti AI e (dove attivo) rich result.


> ✅ **Ciò che invece fa bene** — H2 formulati come **domande/casistiche** ("…senza candeggina", "…dai capi colorati") che intercettano le PAA, e una **CTA commerciale coerente** ("I prodotti Chanteclair per la rimozione") che serve l'intento anche transazionale del brand.


## 4. Dati strutturati — quello che dovrebbe esserci

Il markup distintivo del template è `HowTo`, con passaggi, strumenti e tempo. Ecco lo schema che Chanteclair non ha e che andrebbe aggiunto.


```json
// JSON-LD — HowTo (assente nell'esemplare, da implementare)
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "Come togliere una macchia di vino rosso dai tessuti",
  "totalTime": "PT20M",
  "supply": [                             // materiali
    {"@type":"HowToSupply","name":"Sale fino / bicarbonato"},
    {"@type":"HowToSupply","name":"Acqua fredda"}
  ],
  "tool": [{"@type":"HowToTool","name":"Panno assorbente"}],
  "step": [
    {
      "@type": "HowToStep",
      "name": "Agisci immediatamente",
      "text": "Tampona la macchia con un panno assorbente, senza strofinare.",
      "image": "https://…/step1.jpg" // immagine per step
    },
    {"@type":"HowToStep","name":"Evita il calore","text":"Usa acqua fredda, mai calda."}
  ]
}

// + Article/author + BreadcrumbList (già presente) + VideoObject se c'è un video
```


## 5. Verdetto


**✅ Fa bene**

- Hero tematico + H1 chiaro allineato alla query
- Intro che anticipa i metodi
- Passaggi numerati con etichette in grassetto
- H2 come domande/casistiche (aggancio PAA)
- CTA commerciale coerente col brand
- BreadcrumbList a schema presente

**⚠️ Migliorerei (in ordine di impatto)**

- Aggiungere schema `HowTo` (step, supply, tool, time)
- Portare i passaggi **in alto**, non a fondo pagina
- Un'immagine **per ogni step** (con alt)
- Blocco prerequisiti: materiali, tempo, difficoltà
- Autore + data + breadcrumb visibili
- Risposta secca estraibile subito sotto l'H1


## 6. Checklist del template How-to

- [ ] **ATF** · Breadcrumb visibile + `BreadcrumbList`
- [ ] **ATF** · H1 orientato all'azione, allineato alla query
- [ ] **ATF** · Immagine/video del risultato come `<img>` con alt
- [ ] **ATF** · Blocco prerequisiti: **materiali, tempo, difficoltà**
- [ ] **ATF** · Risposta secca estraibile subito sotto l'H1
- [ ] **ATF** · Autore + data (pubblicazione e modifica)
- [ ] **Corpo** · **Passaggi numerati in alto**, ognuno con immagine propria
- [ ] **Corpo** · Sezioni per varianti/casistiche che coprono le PAA
- [ ] **Corpo** · Errori comuni / avvertenze di sicurezza
- [ ] **Corpo** · Video con trascrizione (se pertinente)
- [ ] **Schema** · `HowTo` (step, supply, tool, totalTime) validato
- [ ] **Schema** · `VideoObject` se presente un video


---

[← Pillar page / Guida completa](02-pillar.md) · [⬆ Indice](../README.md) · [News / Articolo editoriale →](04-news.md)
