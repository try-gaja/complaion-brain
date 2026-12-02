---
status: emergent
scope: company
description: "Complaion voice evidence from 24 public sources"
last-reviewed: 2026-11-27
tags: [research, onboarding]
related: []
---

# Complaion, voice from public sources

Fetched 2026-11-27, 24 sources. Italian site read for the facts (https://www.complaion.com/it/), English and Spanish read for the conflicts. Raw HTML read with curl (Framer, server-rendered, full text and full inline stylesheet returned). Press-kit logo zip downloaded and its SVG files read. Scraper branding format run on two pages as a cross-check only. LinkedIn read through search results (Exa), no ad library page returned any Complaion ad. The company evidence file [[05-projects/complete-your-brain/01-research/2026-11-27-complaion-company.md]] was read instead of crawling again.

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

### Logo
- The press page offers three downloads: "Logo (SVG, PNG) Scarica", "Linee guida del brand (PDF) Scarica", "Foto dei Founder Scarica", under "Se vuoi scrivere di noi, questi sono i materiali ufficiali del brand." · said · https://www.complaion.com/it/azienda/press
- Logo zip (https://framerusercontent.com/assets/8OF8CoMRSSGeziVG9MLijjilV8.zip, 8,585 bytes, folder "Loghi Complaion") holds five SVG files and nothing else: `logo-full-dark.svg`, `logo-full-white.svg`, `logomark-dark.svg`, `logomark-lime.svg`, `logomark-white.svg` · observed · same zip. No PNG is in the zip although the button says "SVG, PNG". No PDF or guidelines document is in the zip.
- The mark is a round letter C with a filled dot inside it (viewBox `0 100 242 260`); the full logo is the mark followed by the lowercase wordmark "complaion" (viewBox `0 0 792 465`) · observed · logo SVG files read from the zip. The wordmark is written in lowercase in the logo and "Complaion" in running text.
- Logo file colours, read from the files: `logo-full-dark.svg` fill `#092D0B` (three paths); `logomark-dark.svg` fill `#092D0B`; `logomark-lime.svg` fill `#CBF949`; `logo-full-white.svg` and `logomark-white.svg` fill `white` · said · logo zip
- The header logo on the site is drawn in `rgb(9,45,11)`, which is `#092D0B` · observed · scraper output for https://www.complaion.com/it/ and https://www.complaion.com/it/piattaforma
- Favicon: https://framerusercontent.com/images/byAbc80Y6NU8OwMMea8jGgUmm1s.png · Social image: https://framerusercontent.com/images/ebFlq7WRmSzImKEudZrIeONqRw.png · observed · https://www.complaion.com/it/ (raw HTML meta)
- Founders' photos zip (https://framerusercontent.com/assets/G1EQuQXlazgS2n6JYnkKvldU.zip, 5,598,597 bytes): three JPG files named "Edoardo Tarricone.jpg", "Marco Cortinovis.jpg", "Alessandro Vaccarino.jpg" · observed · same zip, listed and not opened.
- Brand-guidelines PDF: the button "Linee guida del brand (PDF) Scarica" carries no link. In the raw HTML of the press page the three "Download" anchors are rendered and only the first (logos) and the third (founders' photos) have an `href`; the second has none. Firecrawl's links format on the same page, with `maxAge` 0 and a 5 second wait, returned the same two zip URLs and no PDF · observed · https://www.complaion.com/it/azienda/press

### Colours
Read from the inline stylesheet of the raw home HTML (301,885 characters of `<style>`), counted by frequency. The "token uses" column counts `var(--token-...)` references in the HTML body, grouped by the colour each token resolves to.

| Colour | Hex | Count in stylesheet | Token uses in the page | Where it is used, counted from the CSS properties that reference the token |
|---|---|---|---|---|
| Dark green | `#092D0B` | 49 | 226 | text colour (67 `color` references, the most of any colour), 30 backgrounds, logo fill, primary button background |
| Cream | `#EDEDE1` (token value `#EBEBDD`) | 43 | 156 | 66 backgrounds and 88 border colours |
| White | `#FFF` | 40 | 129 | 97 backgrounds (cards), secondary button background |
| Lime | `#CBF949` | 20 | 98 | 7 backgrounds, text on the dark-green primary button, logomark-lime |
| Mid green | `#528A2C` | 1 as a token | 97 | one `color` reference; the rest are inside text presets and links |
| Grey green | `#687060` | 1 as a token | 84 | 11 text colours (secondary text) |
| Sage | `#9DAB8C` | 1 as a token | 35 | 9 text colours (muted text) |
| Off-white | `#F9F9EF` | 16 | 25 | 25 backgrounds (light sections) |
| Sand | `#D6D6C6` | 4 | 17 | 13 border colours |
| Forest | `#173814` | 1 as a token | 12 | 12 backgrounds (dark surfaces) |
| Deep teal-black | `#001C20` | 13 | not counted | a text token in a second token family |
| Orange | `#FF9D00` | 6 | 4 | no CSS property counted |
| Light greens | `#0C450F`, `#537E34`, `#468114`, `#BDDE64`, `#EDFFEE`, `#DFFA70` | 2 to 4 each | 3 to 6 | one-off states and tints, `#EDFFEE` 6 backgrounds |

- Palette neighbours counted once or twice in the stylesheet: `#468114` 2, `#B8B89E` 2, `#F5F5E9` 2, `#061407` 2 · observed · https://www.complaion.com/it/
- `#09F` appears 27 times and `#000` 33 times in the stylesheet; neither is a design token of the brand (they sit in the Framer editor and reset rules) · observed · https://www.complaion.com/it/
- The brand pair is dark green `#092D0B` with lime `#CBF949`: the logo files ship in exactly these two colours plus white · observed · logo zip
- No Pantone, no colour name and no hex is printed by the company itself outside the logo files, because the brand-guidelines PDF is not reachable (see Logo).
- Scraper cross-check, kept as returned: home page `primary #173814, accent #CBF949, background #FFFFFF, textPrimary #092D0B, link #CBF949`; platform page `primary #CBF949, secondary #092D0B, accent #CBF949, background #FFFFFF, textPrimary #092D0B, link #CBF949`; buttons: primary background `#092D0B` with text `#CBF949`, secondary background `#FFFFFF` with text `#092D0B`, both fully rounded (`999px`); border radius reported `24px` on the home page and `20px` on the platform page; colour scheme "light" · observed · scraper branding format on https://www.complaion.com/it/ and https://www.complaion.com/it/piattaforma
- Press page cards use a 16px radius in the stylesheet · observed · https://www.complaion.com/it/azienda/press

### Typefaces
- Headings: "Apfel Grotezk Fett" (weight 700) and "Apfel Grotezk" (weights 400, 500, 700); body and interface text: "Mona Sans" (weights 400, 500, 600, 700, 800 occur) · observed · `@font-face` and the `--framer-font-family` presets of the raw home HTML. The Apfel Grotezk files are self-hosted on framerusercontent.com (for example https://framerusercontent.com/assets/CNUAy5XihSXRAehvXrJ1mX0KIVI.woff2 for Fett 700); Mona Sans is served from fonts.gstatic.com (`/s/monasans/v4/...`).
- Presets read: h1 Apfel Grotezk Fett 700 at 40, 50 and 60 px, line height 90%; h2 Apfel Grotezk 700 at 37 and 46 px, line height 100%; h3 Apfel Grotezk Fett 700 at 30 and 40 px; display lines Apfel Grotezk 700 at 60, 65 and 80 px; body paragraph Mona Sans 400 at 18 px, line height 130%; small text Mona Sans 500 and 600 at 12 to 16 px; labels Mona Sans 700 at 11 and 12 px · observed · raw home HTML
- Also loaded in the stylesheet and not seen in any text preset: "Fragment Mono", "Geist Mono" and "Inter" (the last as a placeholder fallback) · observed · raw home HTML
- Scraper cross-check, as returned: fonts "Mona Sans" (body) and "Apfel Grotezk Fett" (heading); sizes h1 60px, body 14px · observed · scraper branding format on the home page

### Do and do not
- No company document states do and do not rules; the brand-guidelines PDF is not linked. What the logo files imply, as observed: the mark ships in dark green, lime and white, three monochrome versions and no other colour · observed · logo zip

### Voice principles
The company states no voice principles. Its own copy, by pattern, with the lines that show it (all Italian unless marked):
- Second person, short declaratives, negations in threes: "Niente Excel. Niente email sparse. Niente notti insonni prima dell'audit." · said · https://www.complaion.com/it/piattaforma. The same page carries a second wording of the same line, "Nessun foglio Excel. Nessuna email sparsa. Nessuna notte in bianco prima dell'audit."
- Anaphora of promises: "Monitora tutto. Ma proprio tutto." · "Nessuna sorpresa durante l'audit, nessuna scadenza dimenticata, nessuna non conformità che emerge all'ultimo momento." · said · https://www.complaion.com/it/
- Verb-first outcomes: "Vinci gare. Chiudi contratti. Accedi ai bandi." · said · https://www.complaion.com/it/
- Plainness against the genre: "Non lavoriamo per farti ottenere un bollino. Lavoriamo per quello che può aiutarti a sbloccare." · said · https://www.complaion.com/it/ ; "Proviamo a spiegare la compliance in modo chiaro." (guides block title) · said · https://www.complaion.com/it/
- Small-business empathy: "Siamo un team di persone che sa come lavora una PMI. Ne conosciamo i vincoli, i tempi e le priorità. Per questo partiamo sempre dal tuo business per arrivare alla norma, non il contrario." · said · https://www.complaion.com/it/
- People named, with a response promise: "Marco, Lead Auditor | Risponde in 24h." · "Tutto pronto! Ci vediamo mercoledì prossimo all'audit." signed "Sara" · said · https://www.complaion.com/it/ and https://www.complaion.com/it/piattaforma
- Honest on what it is not: "La piattaforma non sostituisce il Lead Auditor, lo affianca." · "Complaion non è essa stessa un organismo di certificazione accreditato" · said · https://www.complaion.com/it/piattaforma , https://www.complaion.com/it/prezzi
- Values page: "Cinque cose ci guidano sopra ogni altra." with Affidabilità, Collaborazione, Ambizione, Trasparenza, Semplicità; Semplicità reads "Semplifichiamo concetti tecnici complessi, rendendoli accessibili a tutti." · said · https://www.complaion.com/it/azienda/chi-siamo
- About-page stance: "In un mondo di scorciatoie automatiche, noi scegliamo di essere una guida. La tecnologia ci aiuta a semplificare le cose. Noi rimaniamo dove contiamo di più: al tuo fianco." · said · https://www.complaion.com/it/azienda/chi-siamo
- Webinar and FAQ tone: "Niente slide, niente teoria, solo risposte concrete." (LinkedIn) and "Niente vendita, solo risposte concrete da chi gli audit li fa davvero." (site) · said · https://it.linkedin.com/posts/complaion_alla-scadenza-nis2-mancano-circa-4-mesi-activity-7475447364623941632-WJX4 , https://www.complaion.com/it/risorse/webinar
- Emoji use on LinkedIn: 👀 at the end of hooks and questions, 👉 before links, 👇 before "link nel primo commento", ⏰ and 🎥 as openers; none on the site · observed · LinkedIn posts listed below
- Guides: headlines carry a number and a time limit, "Chatbot e IA in ufficio: 7 regole per usarla senza rischi", "Come riconoscere un'email truffa in 30 secondi: 6 segnali", "Fine anno: 10 controlli di sicurezza da fare prima di chiudere il 2026"; each has an "In short" block of bullets and a "Written by a Lead Auditor" byline with the number of audits · said · https://www.complaion.com/it/ , https://www.complaion.com/resources/guides/microsoft-365-outage-business-continuity

### Checklist before publishing
Not a company document; ships written with the page. Not searched.

Not found: Do and do not (no company statement), stated voice principles (no company statement), brand-guidelines PDF (button without a link), PNG logo files (named on the button, not in the zip)

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

- Main tagline: "Certificazioni ISO semplici, rapide, guidate." · said · https://www.complaion.com/it/ (English "ISO certifications simple, fast, guided." https://www.complaion.com/ ; Spanish "Certificaciones ISO sencillas, rápidas y guiadas." https://www.complaion.com/es/)
- Line under it: "Certifichiamo la tua azienda in poche settimane grazie a un team di Lead Auditor esperti e a una piattaforma che automatizza tutto quello che si può automatizzare." · said · https://www.complaion.com/it/
- Public phrase, LinkedIn company page: "Complaion helps SMEs implement, maintain, and get real value from ISO certifications." followed by "We combine a software platform that automates up to 80% of the process with a certified ISO Lead Auditor who takes care of the remaining 20%." · said · https://www.linkedin.com/company/complaion/
- Public phrase, footer of every page: "ISO & compliance semplificata. Ottieni le tue certificazioni in settimane, mantienile in automatico." and, above the footer buttons, "Ti aiutiamo a certificarti velocemente." · said · https://www.complaion.com/it/azienda/press
- Founders' profile headlines: Edoardo Tarricone "Complaion | We help SMBs get ISO certified."; Marco Cortinovis "Complaion | Compliance, automated."; Alessandro Vaccarino "Co-Founder&CTO @Complaion, Lecturer @Unimib | Executive MBA @SDA Bocconi" · said · https://linkedin.com/in/edoardotarricone , https://it.linkedin.com/posts/marcocortinovis_quali-sono-le-prime-tre-parole-che-vi-vengono-activity-7510260125300035584-JKHO , https://linkedin.com/in/alessandro-vaccarino
- Founders' profile line about the company: "Achieve, maintain, and leverage ISO compliance. Faster, effortless, cheaper." · said · https://linkedin.com/in/edoardotarricone
- Three-verb frame used as a section label on site and in the profile line: "OTTIENI, MANTIENI, VALORIZZA" (English "Achieve, maintain, leverage") · said · https://www.complaion.com/it/ , https://www.complaion.com/
- Page title of the home: "Ottieni Certificazione ISO con Lead Auditor dedicati + piattaforma | Complaion"; meta description "La soluzione per le PMI che cercano la certificazione ISO senza mesi di scartoffie. Automazione + auditor dedicato. Prenota la tua demo." · said · https://www.complaion.com/it/

### Website headlines
| Page | Headline | Under the headline |
|---|---|---|
| Home | "Certificazioni ISO semplici, rapide, guidate." | "Certifichiamo la tua azienda in poche settimane grazie a un team di Lead Auditor esperti e a una piattaforma che automatizza tutto quello che si può automatizzare." |
| Home, counter | "Più di 1000 aziende già certificate con Complaion" | none |
| Home, three steps | "Dalla certificazione alla crescita. Ad ogni passo, noi ci siamo." | "Non lavoriamo per farti ottenere un bollino. Lavoriamo per quello che può aiutarti a sbloccare." |
| Home, platform | "Tutta la nostra esperienza in uno strumento." | "La piattaforma automatizza l'80% del percorso, noi gestiamo il resto. Nel frattempo tu monitori ogni passo in tempo reale." |
| Home, audience | "La soluzione ideale per le PMI italiane." | "Complaion è progettata per aziende fino a 250 dipendenti che non hanno un ufficio compliance interno." |
| Home, method | "Così ti portiamo al certificato." | three counters: "80% automatizzato", "5× più veloce", "100% successo" |
| Home, standards | "Tutte le certificazioni ISO di cui hai bisogno, in un unico posto." | "Dalla qualità alla sicurezza delle informazioni, dall'ambiente alla continuità operativa. Ti aiutiamo a ottenere ogni standard di cui hai bisogno, quando ne hai bisogno." |
| Home, sectors | "Il tuo settore. Le tue norme." | none |
| Home, team | "Il percorso di certificazione ISO che non riparte mai da zero." | "Dalla prima chiamata fino al rinnovo della certificazione: sai sempre chi hai davanti." |
| Home, partners | "Non scegliamo i nostri partner. Li selezioniamo." | "Collaboriamo con enti, associazioni e società leader per portare credibilità, competenza e accesso al mercato nei percorsi di certificazione." |
| Home, case studies | "La prossima storia potrebbe essere la tua." | "Leggi le esperienze delle aziende che hanno deciso di certificarsi con Complaion." |
| Home, reviews | "Certificati e soddisfatti." | "Ogni recensione racconta un percorso diverso. Il risultato, però, è sempre lo stesso." |
| Home, grants | "Basta perdersi tra portali e PDF. Trova il prossimo bando." | "Niente più ricerche infinite tra siti regionali e documenti datati. Rispondi a poche domande e ottieni l'elenco dei bandi aperti per la tua azienda." |
| Home, resources | "Proviamo a spiegare la compliance in modo chiaro." | "Guide scritte e aggiornate da noi, sempre allineate alle norme vigenti." |
| Servizi | "Non hai un ufficio compliance? Ora sì." | "Dalla certificazione ISO al GDPR, dai test di sicurezza alla formazione e ai bandi, tutto ciò che serve alla tua azienda per essere conforme, gestito da Lead Auditor esperti su un'unica piattaforma." |
| Servizi, second block | "Servizi di certificazione ISO e compliance, gestiti per intero." | "Certificazioni ISO 9001, ISO 27001, ISO 14001 e NIS2, DPO in outsourcing per la conformità al GDPR e penetration test, tutto gestito dallo stesso team di Lead Auditor." |
| Servizi, more | "Dalle certificazioni ISO a una completa gestione della conformità." | "La certificazione è solo una parte dell'essere conformi. ... così hai un unico referente invece di tanti consulenti." |
| Piattaforma | "Costruita da auditor ISO per chi vuole ottenerle." (rendered letter by letter in the HTML) | "Niente Excel. Niente email sparse. Niente notti insonni prima dell'audit." |
| Piattaforma, features | "La piattaforma automatizza fino all'80% del percorso." | "Ogni funzionalità è pensata per farti arrivare al certificato più in fretta." |
| Piattaforma, experience | "Il restante 20% lo facciamo noi." | "Conosciamo ogni sfumatura della norma, costruiamo il sistema di gestione, gestiamo il dialogo con il certificatore. Questo è il nostro lavoro." |
| Piattaforma, comparison | "L'esperienza dei Lead Auditor. La velocità di una piattaforma." | "Con Complaion non devi scegliere tra i due." |
| Piattaforma, security | "Facciamo quello che certifichiamo." | "La sicurezza che applichiamo a noi stessi, la applichiamo alla tua azienda: è qualcosa su cui non scendiamo a compromessi." |
| Prezzi | "Quali sono i tuoi piani per la compliance?" | plans ESSENTIAL, FULL ("IL PIÙ SCELTO"), PREMIUM, each "Su preventivo", "Risposta entro 24 ore · Senza impegno" |
| Prezzi, what you get | "Una piattaforma e un Lead Auditor, fianco a fianco." | "La piattaforma tiene tutto in ordine, il tuo Lead Auditor fa il lavoro da esperto. Insieme ti portano dal gap assessment al certificato." |
| Prezzi, how it works | "Da cosa dipende il preventivo." | "Ogni azienda è diversa, per questo non vendiamo pacchetti fissi. Il prezzo dipende da tre fattori e ricevi un preventivo chiaro entro 24 ore." |
| Prezzi, savings | "Meno ore per il tuo team, meno costi nascosti." | "Gran parte del costo di una certificazione non è il preventivo: è il tempo che ci dedicano le tue persone." |
| Casi studio | "+1000 clienti hanno scelto Complaion. Queste sono le loro storie." | "Situazioni diverse, settori diversi. Ma quasi sempre la stessa domanda: \"da dove iniziamo?\" Qui trovi le esperienze di chi ha già risposto." |
| Casi studio, quotes | "Nessuno racconta una ISO meglio di chi l'ha ottenuta." | "Queste sono le storie di alcuni imprenditori che hanno raggiunto la conformità con Complaion." |
| Casi studio, featured | "Due certificazioni ISO, insieme." | "L'esperienza di Renewall S.R.L." |
| Chi siamo | "In un mondo di scorciatoie automatiche, noi scegliamo di essere una guida." | "La tecnologia ci aiuta a semplificare le cose. Noi rimaniamo dove contiamo di più: al tuo fianco." |
| Chi siamo, mission | "Vogliamo essere i primi a cui pensi, quando pensi alla compliance." | "Il nostro obiettivo è gestire la conformità per oltre 50.000 PMI, offrendo qualcosa che oggi manca: una soluzione all-in-one, dove piattaforma e persone lavorano insieme per ogni esigenza normativa di un'azienda, non solo una parte." |
| Press | "Materiali stampa." and "Quando si parla di compliance, si parla di Complaion." | "Se vuoi scrivere di noi, questi sono i materiali ufficiali del brand." |
| Webinar | "Webinar di compliance con i nostri Lead Auditor." | "Sessioni live gratuite e registrazioni complete su certificazioni ISO, NIS2 e AI Act. Niente vendita, solo risposte concrete da chi gli audit li fa davvero." |
| Webinar, next live | "Iscriviti al prossimo live gratuito." | "Un'ora in diretta su un tema concreto, con spazio per le tue domande. Iscrizione gratuita su Luma." |
| Webinar, library | "Webinar di compliance on-demand, per tema." | "Le registrazioni complete dei nostri live su AI Act, ISO 9001 e NIS2, Q&A incluse." |
| Webinar, close | "Hai un tema in mente? Parliamone insieme." | "Prenota una call gratuita di 30 minuti: un Lead Auditor analizza il tuo caso con te e ti mostra la strada più rapida verso la certificazione." |
| ISO 27001 page (English) | "Get your company ISO 27001 certified with a Lead Auditor by your side." | "Enterprise clients, public tenders, and IT partners almost always require the ISO 27001 standard." |

Sources for the table: https://www.complaion.com/it/ , /it/servizi , /it/piattaforma , /it/prezzi , /it/risorse/casi-studio , /it/azienda/chi-siamo , /it/azienda/press , /it/risorse/webinar , https://www.complaion.com/services/certifications-and-regulations/iso-27001 · all said.

- Ads: no Complaion ad was returned by the search for the Meta or LinkedIn ad libraries; the only paid-looking surface found is a landing page `https://www.complaion.com/it/landing-iso27001` with the blocks "5x più veloce.", "Pensiamo a tutto noi.", "100% successo negli Audit." and the title "Complaion - Implementa, mantieni, e valorizza certificazioni ISO." · observed · https://www.complaion.com/it/landing-iso27001
- Sponsored-event line on LinkedIn: "Cyber-ready? Prove it." printed on the Barcelona Cybersecurity Congress stand with a crossword · said · https://www.linkedin.com/posts/complaion_siamo-al-barcelona-cybersecurity-congress-activity-7523398034576248832-S_kB

Not found: ads in Meta Ad Library or LinkedIn Ad Library (no result returned), a company-written "public phrase" in the site footer separate from the LinkedIn About

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

The three groups that hold most of what was published on the company page between 2026-01-13 and 2026-11-17 (the posts the search returned), counted by subject. This is a grouping of observed subjects, not a statement by the company.

- Group A, the regulation the buyer lives under : NIS2 deadline and ACN rules ("Mancano pochi giorni al 31 ottobre", 2026-10-20), Microsoft 365 outage and who must notify (2026-11-16), the GTA VI leak as an access lesson (2026-11-17), ISO 9001:2026 change (2026-07-21), AI Act article 50 and ISO 42001 (2026-05-19, 2026-09-14, 2026-09-29), UNI/PdR 125 and 192 (2026-02-09, 2026-11-10), "ISO 9001 o ISO 27001: da quale certificazione conviene partire nel 2026?" (2026-01-13), "Il vero firewall non è la tecnologia. Sono le persone." (2026-01-19) · observed · URLs under LinkedIn posts below
- Group B, the live format and the events : "Chiedilo all'Auditor" (2026-01-23, 2026-01-26, 2026-02-04, 2026-05-19, 2026-06-24, 2026-09-29), webinars with partners (Nethesis 2026-09-08, Vayu 2026-10-07, Factorial 2026-10-19 and 2026-10-26, Bureau Veritas 2026-11-10), conferences (HackInBo 2026-06-19, Spark! 2026-10-29 and 2026-11-02, Barcelona 2026-10-21, 2026-11-03, 2026-11-09), Assintel (2026-02-06) · observed
- Group C, customers and the people : customer certification congratulations with the customer's own post reshared (Aptus.AI 2026-01-21, Klaaryo 2026-01-27, SINTIA LAB 2026-02-11, Metodo 2026-11-06), Lead Auditor profiles and videos ("Un Lead Auditor non è un controllore", 2026-01-26; "Quali sono gli errori più comuni durante un audit di certificazione?", 2026-02-04), the funding round 2026-09-28, hiring ("Complaion is hiring (quite a lot)!", 2026-03-09, from the company evidence file) · observed
- Recurring angles inside the groups, with the claim each argues:
  - "La compliance non è burocrazia, è vantaggio competitivo" (Klaaryo reshare 2026-01-27; Assintel 2026-02-06 "sicurezza, governance e conformità non sono burocrazia, ma vantaggio competitivo"; Marco 2026-09-28 "la certificazione diventa un abilitatore") · said
  - "Non serve aspettare la legge: sono i clienti a chiedere" (2026-11-09 "sono i clienti a chiedere ai fornitori garanzie di sicurezza, spesso prima di qualsiasi scadenza normativa") · said
  - "Il dubbio più grande non è cosa fare ma da dove partire" (2026-11-02 "il dubbio più grande di molte aziende non è 'cosa dobbiamo fare', ma 'da dove partiamo'") · said
  - "Il Lead Auditor non è un controllore, traduce le norme nella realtà dell'azienda" (2026-01-26) · said
  - "La certificazione non è un esame da superare a tutti i costi" (Metodo customer quote, 2026-11-06) · said
  - "La compliance è un processo continuo" (Klaaryo reshare, 2026-01-27; site "Mantieni") · said
  - "Persone prima della tecnologia" (Edoardo 2026-09-28 "we will continue to invest in people, deeply believing that the expertise of trusted professionals will always beat technology alone"; site "Noi rimaniamo dove contiamo di più: al tuo fianco") · said
  - "Shadow AI: il rischio non è l'AI. È che nessuno la sta governando" (Alessandro's talk, 2026-06-19, title quoted by the organiser) · reported

### Founder viewpoints
Observed from the posts retrieved (the search returned one to three personal posts per founder, so cadence cannot be stated for individuals):
- Edoardo Tarricone, CEO: ISO 9001:2026 and the standards that change (webinar 2026-07-28), UNI/PdR 125 and 192 gender-equality and work-life certifications (article 2026-02-09, webinar 2026-11-26 with Bureau Veritas), the Italian certification market and NIS2 on stage (Barcelona 2026-11-03 to 05, Spark! 2026-10-29, Assintel 2026-02-06), the company's funding and investors in English (2026-09-28, "Today, we're happy to announce our €13.5m funding round to reach more European SMBs") · observed · https://www.linkedin.com/posts/edoardotarricone_today-were-happy-to-announce-our-135m-activity-7510249136177307648-HsBp and the company posts listed below. LinkedIn headline "Complaion | We help SMBs get ISO certified."
- Marco Cortinovis, COO and Lead Auditor ISO 9001, 27001, 42001: what an audit really is (video 2026-02-04, article 2026-01-26), ISO 9001 versus ISO 27001 (article 2026-01-13), NIS2 deadlines and the live ISO 27001 audit simulation (webinars 2026-09-18, 2026-10-12, 2026-10-27), customer certification journeys (SINTIA LAB, Aptus.AI, Metodo), the three first clients and the 1,000 audits (2026-09-28: "Alpian Technologies, Indigo e Uno Communications, i nostri primi tre clienti, ce l'hanno data quando avevamo ancora tutto da dimostrare") · observed · https://it.linkedin.com/posts/marcocortinovis_quali-sono-le-prime-tre-parole-che-vi-vengono-activity-7510260125300035584-JKHO and company posts. LinkedIn headline "Complaion | Compliance, automated."
- Alessandro Vaccarino, CTO and Lead Auditor ISO 27001, 42001: AI Act and ISO 42001 (live "Chiedilo all'Auditor" 2026-09-29, post 2026-09-14 "Cos'hai in programma il 29 settembre? Se la tua agenda è libera, vorrei parlare insieme a te di AI Act."), Shadow AI at HackInBo Bologna (2026-06-19), people and training as the real firewall (article 2026-01-19), hiring (2026-03-09); signed articles on his author page: AI in HR decisions and Italy's Decree 179/2026 (2026-11-12), AI training under the AI Act (2026-11-06), AI Act article 50 (2026-10-05), ISO 42001 explained (2026-07-15), AI certification (2026-07-27) · observed · https://it.linkedin.com/posts/alessandro-vaccarino_chiedilo-allauditor-2909-ai-act-guida-activity-7505242590183714816-ZgBY , https://www.complaion.com/authors/alessandro-vaccarino
- Do the founders speak for the company or as themselves: the funding day shows all three posting the same day (2026-09-28), Edoardo in English as the CEO ("I'm immensely grateful to our 45-person team"), Marco in Italian, writing "In pratica siamo l'ufficio compliance in outsourcing delle PMI", Alessandro with an Italian flag opener ("La compliance è complessa, lo sappiamo bene: è un viaggio in cui l'azienda è spesso sola") · observed. The company page speaks for the company and names the founder as speaker in the third person ("il nostro CEO e Co-Founder Edoardo Tarricone ha spiegato") · observed · https://it.linkedin.com/posts/complaion_in-italia-con-la-nis2-ci-lavoriamo-da-due-activity-7525555163374391297-zT-r
- Does the company page write or only reshare: both. Its own text is the majority of the posts read; reshares are customers' and partners' posts that it wraps with its own line ("Siamo felici di aver collaborato con voi e di avervi accompagnato fino alla certificazione ISO 27001.") and its own earlier post reshared to announce a webinar · observed
- Roles the company's own record names, from the team page of the company evidence file: Lead Auditors, Customer Success, Account Executives, Content Marketing, Growth Marketing, Partnerships, Product, Data Engineers, Backend, Front End, Product Designer, Talent, Administration and Finance · said · https://www.complaion.com/it/azienda/team

Not found: ads, newsletter, founders' personal posting cadence beyond the posts above

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md

The angles above, filed under the groups as the posts and guides show them; the claim is the company's wording where quoted.

- Group A, regulation:
  - NIS2 obligations and deadlines: "Mancano pochi giorni al 31 ottobre ⌛️ ... 87 per i soggetti importanti, 116 per gli essenziali." · "E dal giorno dopo si cambia fase: finisce l'accompagnamento, possono iniziare verifiche e ispezioni." (2026-10-20); guide "Microsoft 365 down for hours: what ACN tells NIS2 entities" (updated 2026-11-16, 13 minutes, bullet block "In short") · said
  - AI Act and ISO 42001: "Il 2 agosto 2026 l'articolo 50 (sugli obblighi di trasparenza) è entrato in vigore, e impatta molte più aziende di quante immaginiate" (Alessandro, 2026-09-14) · said
  - Standards that change or start now: "La ISO 9001 sta per cambiare (e non è un aggiornamento di routine)." (2026-07-21); "La UNI/PdR 125 non è un bollino. È un metodo." (2026-02-09); "Molte PMI fanno già conciliazione vita-lavoro senza chiamarla esattamente così." (2026-11-10) · said
  - Security basics for non-specialists (guides): the 7 AI rules, the scam email in 30 seconds, the 10 end-of-year controls, all dated 2026-11-25 · said · https://www.complaion.com/it/
- Group B, live format and events:
  - "Chiedilo all'Auditor": "Una sessione live gratuita mensile di 60 minuti dove i nostri lead auditor certificati risponderanno a qualsiasi domanda." (2026-05-19) · said
  - Co-hosted webinars with a vendor or partner: Nethesis (2026-09-18 15:30), Vayu (2026-10-12 16:00), Factorial IT (2026-10-27 17:00), Bureau Veritas (2026-11-26 15:00) · said
  - Stage and stand: "Cyber-ready? Prove it." (Barcelona), "Compliance Velocity" (Spark!, Monza 2026-10-29), "Shadow AI" (HackInBo) · said
- Group C, customers and people:
  - The customer says it in their own words, the company reshares: Aptus.AI "La burocrazia è il lato oscuro che normalmente cerchiamo di combattere." with a meme credit; Klaaryo "Torniamo dal cliente con la certificazione in mano. Risposta: 'Fantastico. Però nel frattempo abbiamo introdotto una nuova policy. Ora ci serve anche la vostra AI compliance.'" · reported · https://it.linkedin.com/posts/complaion_congratulazioni-a-tutto-il-team-aptusai-activity-7419723411108769792-0elF , https://it.linkedin.com/posts/complaion_siamo-felici-di-aver-collaborato-con-voi-activity-7421851599045771264-CMjT
  - The Lead Auditor as a person: "Un Lead Auditor non è un 'controllore'. È qualcuno che traduce le norme nella realtà dell'azienda." (2026-01-26) · said
  - The trigger that made a customer buy: Zenia left out of a regional tender without ISO 27001; Mamami's two main clients required it · said · https://www.complaion.com/it/risorse/casi-studio/zenia-iso-27001
  - The company's own milestones: "più di 900 clienti", "un tasso di successo del 100%, con oltre 1.000 audit alle spalle", funding round of EUR 13.5m (2026-09-28) · said

Not found: a company-written list of subtopics or content pillars

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

### Funnel stages
What each surface asks the reader to do at its end, and what it gives in exchange:
- Home: "Contattaci" (top), "Ottieni informazioni" under each of the three steps, "Scopri la piattaforma", "Contattaci" and "Scopri i piani" in the audience block, "Ottieni ISO 9001", "Ottieni ISO 27001" and so on per standard card, "Conosci tutto il team", "Diventa Partner", "Tutte le storie", "Trova i bandi disponibili", "Richiedi una consulenza", "Scopri altre risorse" · said · https://www.complaion.com/it/
- Platform: "Richiedi una demo" and "Esplora le funzionalità"; closing block with the same demo ask · said · https://www.complaion.com/it/piattaforma
- Pricing: "Ricevi il preventivo", "Risposta entro 24 ore · Senza impegno" on each plan; FAQ "Un consulente ti richiama entro 24 ore lavorative, analizza il tuo caso con te e ti invia un preventivo su misura. Senza impegno e senza pressioni." · said · https://www.complaion.com/it/prezzi
- Services: "Ottieni le tue certificazioni" and "Parla con un esperto"; per service "Nominaci DPO esterno", "Richiedi il tuo WAPT", "Richiedi un corso", "Richiedi una demo" · said · https://www.complaion.com/it/servizi
- Case studies: "Richiedi una demo", "Vedi tutti i casi" · said · https://www.complaion.com/it/risorse/casi-studio
- Webinars: "Iscriviti al prossimo live", "Guarda le registrazioni", "Riserva il posto", "Iscriviti" (YouTube), "Tutti gli eventi" (Luma), "Prenota una call gratuita" · said · https://www.complaion.com/it/risorse/webinar
- Press: "Scarica" three times, "Leggi l'articolo" · said · https://www.complaion.com/it/azienda/press
- LinkedIn posts: register with the link "nel primo commento" ("Il link per iscriversi è nel primo commento. 👇"), a link after 👉 in the post itself ("Richiedila qui 👉" for the NIS2 gap analysis, 2026-10-20), or a closing question to the reader ("cosa succede se il tuo cliente più importante ti chiede la NIS2 prima che lo faccia la legge? 👀", 2026-11-09; Klaaryo "Quanti di voi stanno affrontando la stessa cosa?") · said
- The same action under several verbs: the first contact is asked as "Contattaci", "Ottieni informazioni", "Richiedi una demo", "Ricevi il preventivo", "Parla con un esperto", "Richiedi una consulenza", "Prenota una call gratuita" · observed · the pages above

### Weekly schedule
Not a company statement. Observed on the company page between 2026-11-02 and 2026-11-17: posts on Monday 2026-11-02, Tuesday 2026-11-03, Friday 2026-11-06, Monday 2026-11-09, Tuesday 2026-11-10, Monday 2026-11-16 and Tuesday 2026-11-17, that is seven posts in sixteen days, mostly Monday and Tuesday; live sessions sit on Tuesday at 17:00 for "Chiedilo all'Auditor" (2026-01-27, 2026-02-24, 2026-05-26, 2026-06-30, 2026-09-29), with partner webinars on other weekdays between 15:00 and 17:00 · observed · LinkedIn company page listing https://linkedin.com/company/complaion and the posts above. The Spanish showcase page https://linkedin.com/showcase/complaion-certificacion-iso-pymes carries the translated posts (2026-01-29 example).

### Giveaways
- Free live sessions and recordings: "Sì, sempre. Non esiste un piano a pagamento, non serve la carta di credito e non c'è nulla da sbloccare." · "Nessuna registrazione, nessuna e-mail, basta premere play." · "Alla fine non c'è nessuna presentazione commerciale: la sessione finisce quando finiscono le domande." · said · https://www.complaion.com/it/risorse/webinar
- Registrants of the Factorial webinar get "la registrazione e una risorsa gratuita per arrivare pronti alla certificazione" (2026-10-26); the 2026-02-04 post offers the full recording of the previous episode on request by email · said
- Free tools at https://www.complaion.com/it/risorse/strumenti (an ISO 27001 test at `/it/iso-27001-test`, a NIS2 applicability check, a regulation map), the open-grants finder ("Rispondi a poche domande e ottieni l'elenco dei bandi aperti per la tua azienda"), guides (71) and glossary (21 entries) at `/it/risorse/guide` and `/it/risorse/glossario` · observed · https://www.complaion.com/it/ and the company evidence file
- Free 30-minute call with a Lead Auditor, free gap analysis with a dedicated consultant for NIS2, quote within 24 hours without commitment · said · https://www.complaion.com/it/risorse/webinar , https://it.linkedin.com/posts/complaion_nis-2-activity-7518241500196020224-Vt-4 , https://www.complaion.com/it/prezzi
- Webinar formats: monthly live "Chiedilo all'Auditor" (60 minutes, 17:00, Zoom, registration on Luma, Italian, "tra i 50 e i 90 minuti", questions last); partner co-hosted lives; on-demand library of three recordings (AI Act article 50 and ISO 42001, 64 min; the new ISO 9001:2026, 50 min; "Parliamo di NIS 2", 57 min); the channel is YouTube "Complaion" and the calendar is on Luma, hosted by "Complaion News"; topic proposals go to a newsletter-style address named on the page, `news@complaion.it` · said · https://www.complaion.com/it/risorse/webinar , https://luma.com/gxtpc0vs
- Newsletter: none found on the site or in search · not found

Not found: a newsletter, a written weekly schedule, ads

## Conflicts
- Hero, Italian and English against the stated audience size: "aziende fino a 250 dipendenti" (https://www.complaion.com/it/) against "up to 500 employees" (https://www.complaion.com/), already recorded in the company file
- Customer counter: "Più di 1000 aziende già certificate con Complaion" (https://www.complaion.com/it/) and "+1000 clienti hanno scelto Complaion" (https://www.complaion.com/it/risorse/casi-studio) against "più di 900 clienti" (Edoardo and Marco, LinkedIn, 2026-09-28: https://www.linkedin.com/posts/edoardotarricone_today-were-happy-to-announce-our-135m-activity-7510249136177307648-HsBp) against "350+ companies" (https://www.linkedin.com/company/complaion/)
- Mission size: "gestire la conformità per oltre 50.000 PMI" (https://www.complaion.com/it/azienda/chi-siamo) against "circa un milione di Pmi" as the market in the press (company file)
- Headcount in the founders' own posts: "45-person team" (Edoardo, 2026-09-28) against "più di 40 persone" (Marco, 2026-09-28 and the about page) against "41 employees" and "20-30 employees" on LinkedIn records
- Founders' titles: "COO e Co-fondatore" for Marco (https://www.complaion.com/it/azienda/chi-siamo) against "Co-Founder" only on the company record (https://linkedin.com/company/complaion)
- The same hero line of the Platform page appears in two wordings in the same HTML: "Niente Excel. Niente email sparse. Niente notti insonni prima dell'audit." and "Nessun foglio Excel. Nessuna email sparsa. Nessuna notte in bianco prima dell'audit." (https://www.complaion.com/it/piattaforma); the English platform page carries the English line and keeps the Italian line beside it (https://www.complaion.com/platform)
- Platform headline: the Italian page reads "Costruita da auditor ISO per chi vuole ottenerle." while the English page reads "Developed from ISO Auditors for those wishing to get certified." (https://www.complaion.com/platform)
- Feature title in English on the Italian page: "Keep the evidence always in order." beside the Italian titles (https://www.complaion.com/it/piattaforma); the home buttons mix languages ("Discover NIS2", "Discover GDPR", "Get your SOC 2" against "Ottieni ISO 27001") and the first audit status reads "Da pianificare" on the English home (https://www.complaion.com/)
- Colour, derived against read: the scraper returns primary `#173814` on the home page and `#CBF949` on the platform page, background `#FFFFFF`, body 14 px and a design system "bootstrap"; the stylesheet shows the brand colour `#092D0B` (49 counted, 226 token uses), a cream background `#EDEDE1`/`#EBEBDD` (43 counted, 156 token uses), body text 18 px and 16 px in Mona Sans, and Framer's own token system with no Bootstrap (https://www.complaion.com/it/ , scraper branding format). The files win: `#092D0B` and `#CBF949` are also the only colours in the logo files
- Scraper metadata against raw HTML: the scraper reports `robots: noindex` and `author: HubSpot, Inc.` on the home, press and platform pages; the raw HTML of the home page carries `<meta name="robots" content="max-image-preview:large">` only and no author tag (https://www.complaion.com/it/)
- Logo files against the press button: "Logo (SVG, PNG)" while the zip holds SVG files only (https://www.complaion.com/it/azienda/press)
- Webinar topic address: `news@complaion.it` on the webinar page (domain .it) against the `complaion.com` addresses everywhere else (https://www.complaion.com/it/risorse/webinar)
- Customer sentence reused: the Zenia and Games Market quotes appear word for word on the home, the pricing page and the case-study page (https://www.complaion.com/it/ , /it/prezzi , /it/risorse/casi-studio); the Spanish and English versions translate them · observed, recorded as a repetition not a conflict

## Outside the checklist
- Press page: one Repubblica article ("Complaion, l'azienda innovativa che semplifica le certificazioni ISO per le PMI", under "Quando si parla di compliance, si parla di Complaion.") and a press contact; the contact address is named on the page and not recorded here · said · https://www.complaion.com/it/azienda/press · narrative
- Every standard card on the home carries a category tag, "Qualità", "InfoSec" or "ESG"; the list counts 22 standards and regulations: ISO 9001, 27001, 14001, NIS2, UNI/PdR 125, GDPR, ISO 45001, EN 9100, ISO 13485, 37001, 56001, 50001, 20121, UNI/PdR 192, ISO 27017, 27018, 27701, 42001, 22301, DORA, SOC 2, ENS · said · https://www.complaion.com/it/ · company, audience
- Security block of the platform page: "Certificati ISO 27001", "Penetration test ricorrente", "Crittografia dei dati a riposo e in transito", "Backup continui, disaster recovery testato", "GDPR e DPIA pronti, hosting europeo dei sistemi" · said · https://www.complaion.com/it/piattaforma · company
- Platform features named: Evidenze, Procedure, Audit, Training, Rischi, Asset, Fornitori, Trust Center; the comparison table "Consulenti tradizionali / Solo software / Complaion" · said · https://www.complaion.com/it/piattaforma · competitors, company
- Services beyond ISO: DPO in outsourcing ("Il tuo Data Protection Officer: DPIA, registro dei trattamenti e rapporti con il Garante, per tuo conto."), penetration test WAPT, compliance training with attestations, grants ("Coperto dai contributi 12.000 €" in a product mock-up) · said · https://www.complaion.com/it/servizi · company
- Customer-success counters: "100% delle evidenze versionate", "0 scadenze mancate", "< 24h tempo medio di risposta" · said · https://www.complaion.com/it/servizi · narrative
- Testimonial authors on the home: Francesco Ciciriello (Renewall), Michele Sampieri (CommerceClarity), Roberto Fontana (Zenia), Alberto Trussardi (The Games Market); case-study quotes from Francesco Ventura (Tecnoter), Davide Sgro (Indigo), Davide Dossena (NettunoPA) · said · https://www.complaion.com/it/risorse/casi-studio · narrative
- Customers named in the founder post of 2026-09-28: first three clients Alpian Technologies, Indigo, Uno Communications; later Pelliconi, Kia Italia, Mastech, Lexroom, Croce Blu · said · https://it.linkedin.com/posts/marcocortinovis_quali-sono-le-prime-tre-parole-che-vi-vengono-activity-7510260125300035584-JKHO · narrative
- Customers named in the company's LinkedIn reshares: Aptus.AI, Klaaryo, SINTIA LAB, Metodo (with Lapam Confartigianato Modena e Reggio Emilia) · reported · LinkedIn URLs above · narrative
- Events and partners seen on LinkedIn: Barcelona Cybersecurity Congress (Silver Sponsor, 2026-11-03 to 05, Fira Gran Via), Spark! Innovation Summit 2026 (Monza, 2026-10-29, panel "Compliance Velocity" with Nethesis), HackInBo Bologna (2026-06-19), Assintel event (2026-02-06), co-hosted webinars with Nethesis, Vayu, Factorial IT, Bureau Veritas · said · LinkedIn URLs above · channel
- Spanish showcase page "Complaion | Certificaciones ISO para PYMES" with translated posts and the About text in Spanish ("Combinamos un software que automatiza hasta el 80 % del proceso con un Lead Auditor ISO certificado que se encarga del 20 % restante.") · said · https://linkedin.com/showcase/complaion-certificacion-iso-pymes · company, audience
- Guides carry a "Written by a Lead Auditor" byline with the author's audit count and role, an "In short" bullet block, a reading time and an "Updated on" date; the NIS2 guide ends with a Complaion block and the line "More than 1,000 clients have already chosen Complaion and ... our method has so far achieved a 100% success rate at the external audit." · said · https://www.complaion.com/resources/guides/microsoft-365-outage-business-continuity · narrative
- Alessandro's signed articles (author page): five dated 2026-07-15 to 2026-11-12 on ISO 42001 and the AI Act, in English on the English site · said · https://www.complaion.com/authors/alessandro-vaccarino · voice
- Edoardo's profile cites one past company as a raised pre-seed with money offered back to investors, and a second one exited (details in the company file) · observed · https://linkedin.com/in/edoardotarricone · company
- Page-level: the home's platform mock-up uses the names "Sara", "Marco", "Alessandro", "Lavinia" as first-name signatures on chat bubbles, and "Ciao, Edoardo!" in the dashboard greeting · observed · https://www.complaion.com/it/piattaforma · voice
- Trustpilot widget with "Valutazione 4,9 su 5" on the case-study page and a "Recensioni verificate" home block · said · https://www.complaion.com/it/risorse/casi-studio · narrative

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://www.complaion.com/it/ | curl | 20,054 (stripped), 1,064,973 raw, 301,885 inline CSS | yes |
| https://www.complaion.com/it/azienda/press | curl | 3,216 (stripped), 340,410 raw | yes |
| https://www.complaion.com/it/piattaforma | curl | 11,029 (stripped) | yes |
| https://www.complaion.com/it/prezzi | curl | 10,907 (stripped) | yes |
| https://www.complaion.com/it/risorse/casi-studio | curl | 18,397 (stripped) | yes |
| https://www.complaion.com/it/risorse/webinar | curl | 5,547 (stripped) | yes |
| https://www.complaion.com/it/azienda/chi-siamo | curl | 5,632 (stripped) | yes |
| https://www.complaion.com/it/servizi | curl | 6,908 (stripped) | yes |
| https://www.complaion.com/ , /pricing , /platform | curl | full HTML, English | yes |
| https://www.complaion.com/es/ | curl | full HTML, Spanish | yes |
| https://framerusercontent.com/assets/8OF8CoMRSSGeziVG9MLijjilV8.zip (logos) | curl download | 8,585 bytes, 5 SVG files read | yes |
| https://framerusercontent.com/assets/G1EQuQXlazgS2n6JYnkKvldU.zip (founders' photos) | curl download | 5,598,597 bytes, listed only | yes |
| https://www.complaion.com/it/ | Firecrawl branding | one result | yes |
| https://www.complaion.com/it/piattaforma | Firecrawl branding | one result | yes |
| https://www.complaion.com/it/azienda/press | Firecrawl links | 36 links | yes |
| LinkedIn company page and its posts, three founders' profiles and posts, Luma event page, author page, guides, landing page, English ISO 27001 page | Exa search (six queries) | search highlights | yes |
| Meta Ad Library, LinkedIn Ad Library | Exa search (one query) | no Complaion ad returned | not reached |
