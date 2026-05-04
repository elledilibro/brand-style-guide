# LdiLibro — Brand Style Guide

> Destinatari: designer, sviluppatori, agenti AI.
> Formato: questo documento Markdown + `brand-tokens.json` nella stessa cartella.
> I token JSON sono la fonte di verità per i valori esatti. Il Markdown aggiunge regole, contesto e vincoli d'uso.

---

## 1. Brand Identity

### Chi è LdiLibro

Piattaforma editoriale ibrida: pubblica libri, offre corsi sul mestiere editoriale, vende servizi a autori e professionisti. Non è una libreria tradizionale né una casa editrice classica — è un punto di incontro tra autori, lettori e professionisti del libro. Il brand riflette questa ambiguità produttiva: culturale ma accessibile, esperto ma non accademico.

### Target

- Autori che vogliono pubblicare
- Lettori curiosi e appassionati di editoria
- Professionisti del settore (editor, redattori, grafici)

### Attributi di brand

`letterario` · `accessibile` · `autorevole-senza-pose` · `caldo` · `visivamente artistico`

---

## 2. Color System

Fonte valori esatti: `brand-tokens.json` → sezione `color`.

### Palette primaria

| Token | Hex | Uso |
|---|---|---|
| `color-brand-purple` | `#b2529e` | Accent principale, CTA, cookie button |
| `color-brand-purple-dark` | `#974686` | Hover, badge genere libro, CTA secondari |
| `color-brand-purple-deep` | `#aa4282` | Lettere accent nel logo wordmark |
| `color-brand-gradient-start` | `#9b4b89` | Logo mark — inizio gradiente |
| `color-brand-gradient-end` | `#792765` | Logo mark — fine gradiente |
| `color-brand-aquamarine` | `#a1e2e2` | Secondo colore brand, gradiente top banner |

### Palette base

| Token | Hex | Uso |
|---|---|---|
| `color-base-black` | `#000000` | Primary, dark, body text, bottone default |
| `color-base-near-black` | `#191616` | Testo wordmark logo |
| `color-base-white` | `#ffffff` | Background principale |
| `color-base-gray-100` | `#f7f7f7` | Background light |
| `color-base-gray-400` | `#cfcfcf` | Bordi, separatori, input border |
| `color-base-gray-600` | `#6c757d` | Testo secondario, placeholder |

### Gradienti brand

```
gradient-brand-primary:   linear-gradient(135deg, #974686, #a1e2e2)
gradient-brand-banner:    linear-gradient(to right, #a1e2e2, #b2529e)
gradient-logo-mark:       linear-gradient(diagonale, #9b4b89, #792765)
```

### Regole d'uso colore

- Viola `#b2529e` / `#974686`: solo su sfondo bianco o nero. Mai su acquamarina.
- Acquamarina `#a1e2e2`: decorativa. Mai come sfondo di testo scuro lungo.
- Gradienti: elementi promozionali (banner, CTA hero, mark logo). Non su testo body.
- Sfondo cookie alert: `#050505` (quasi nero), testo `#f5f5f5`.

---

## 3. Tipografia

Fonte valori esatti: `brand-tokens.json` → sezione `typography`.

### Font family

| Token | Font | Pesi disponibili | Uso |
|---|---|---|---|
| `font-family-base` | Roboto | 400, 400i, 500, 500i, 700, 700i | Body, UI, label, form |
| `font-family-condensed` | Roboto Condensed | 700, 700i | Titoli featured, card hero |
| `font-family-display` | Eater | 400 | Solo decorativo/stagionale |

Roboto è il font di sistema — non sostituire con altri sans-serif come fallback visivo.

### Scala tipografica

| Token | Valore rem | px | Uso |
|---|---|---|---|
| `font-size-xs` | 0.75rem | 12px | Form label, tag |
| `font-size-sm` | 0.875rem | 14px | Caption, note, small |
| `font-size-base` | 1rem | 16px | Body, paragrafi |
| `font-size-lead` | 1.25rem | 20px | Intro, sottotitoli |
| `font-size-btn` | 1.125rem | 18px | Bottoni |
| `font-size-h6` | 1rem | 16px | — |
| `font-size-h5` | 1.25rem | 20px | — |
| `font-size-h4` | 1.5rem | 24px | — |
| `font-size-h3` | 1.75rem | 28px | — |
| `font-size-h2` | 2rem | 32px | — |
| `font-size-h1` | 2.5rem | 40px | — |
| `font-size-hero` | 4.5rem | 72px | Hero product page |

### Regole tipografiche

- `line-height` base: 1.5. Titoli: 1.2.
- Roboto Condensed Bold: solo headline di impatto. Mai body o form.
- Eater: zero uso funzionale. Solo campagne stagionali specifiche (Halloween, ecc.).
- Peso 500 per etichette UI e label importanti. Peso 700 per titoli.

---

## 4. Logo System

### Varianti

| File | viewBox | Uso |
|---|---|---|
| `logo-elledilibro.svg` | 200×39 | Default — header desktop, documenti ufficiali |
| `logo-elledilibro-simple.svg` | 204×27 | Header compatto, contesti narrow |
| `logo-elledilibro-white.svg` | — | Su sfondi scuri o viola |
| `logo-elle-social.svg` | — | Avatar social, favicon, app icon |

### Anatomia del logo principale

- **Mark**: parallelogramma "L" stilizzato — gradiente `#9b4b89 → #792765`
- **Wordmark**: "elle**Di**libro" — lettere `Di` e `I` in `#aa4282`, resto in `#191616`
- Il mark occupa circa il 20% della larghezza totale

### Regole d'uso

- **Spazio libero minimo**: altezza del mark "L" su ogni lato
- **Su bianco**: versione default
- **Su nero/viola**: versione white
- **Non distorcere**: solo scala uniforme, mai stretch
- **Non ricolorare il mark**: il gradiente è parte dell'identità — non sostituire con colore piatto
- **Dimensione minima**: 120px larghezza (sotto si perde leggibilità del wordmark)

---

## 5. Spacing & Layout

Fonte valori esatti: `brand-tokens.json` → sezione `spacing`.

### Spacing scale

| Token | Valore | px | Uso tipico |
|---|---|---|---|
| `space-1` | 0.25rem | 4px | Gap micro, padding icon |
| `space-2` | 0.5rem | 8px | Padding interno small |
| `space-3` | 1rem | 16px | Gap base, padding card |
| `space-4` | 1.5rem | 24px | Padding sezione interna |
| `space-5` | 3rem | 48px | Margine tra sezioni |
| `space-hero` | 10rem | 160px | Padding verticale hero |

### Breakpoint (Bootstrap 5)

| Token | Valore | Contesto |
|---|---|---|
| `bp-xs` | < 576px | Mobile small |
| `bp-sm` | ≥ 576px | Mobile |
| `bp-md` | ≥ 768px | Tablet |
| `bp-lg` | ≥ 992px | Desktop small |
| `bp-xl` | ≥ 1200px | Desktop |
| `bp-xxl` | ≥ 1400px | Large desktop |

### Layout

- Max-width contenuto: 960px (hero) / 1140px (layout generale)
- Logo header desktop: 392×74px, centrato orizzontalmente
- Logo header mobile: 222×42px, allineato a sinistra con margine `20px`
- Border radius base: `0.375rem` (Bootstrap default)
- Box shadow header: `0 0.14rem 0.63rem rgba(0,0,0,0.2)`
- Box shadow card hover: `0 16px 35px rgba(15,23,42,0.18)`
- Box shadow card default: `0 10px 25px rgba(15,23,42,0.12)`

---

## 6. Componenti UI

### Bottoni

| Variante | BG | Text | Border | Hover BG |
|---|---|---|---|---|
| Primary | `#000000` | `#ffffff` | `#ffffff` | `#974686` |
| Brand CTA | `#b2529e` | `#ffffff` | `#b2529e` | `#974686` |
| Ghost | transparent | `#000000` | `#000000` | `#974686` + white text |

- Font-size: `1.125rem` — Roboto 400
- Transizione: `background-color 0.3s ease, color 0.3s ease`
- Border radius: `0.375rem`

### Card libro

- Badge genere: `background #974686`, text `#ffffff`
- Hover shadow: `0 16px 35px rgba(15,23,42,0.18)`
- Copertina: aspect-ratio fisso, `object-fit: cover`
- Descrizione: max 3 righe, `-webkit-line-clamp: 3`

### Form / Input

- Border: `#cfcfcf` (gray-400)
- Focus border: tint del primary (`#b2529e` al 50%)
- Label: `0.75rem`, colore `#000000`
- Placeholder: `#6c757d` (gray-600)
- Floating labels supportate

### Top banner

- Gradiente: `linear-gradient(to right, #a1e2e2, #b2529e)`
- Text: `#ffffff` con `text-shadow: 1px 1px 2px rgba(0,0,0,0.6)`

### Newsletter section

- Sfondo: `#b2529e`
- Ogni componente ha una classe wrapper univoca. Tutto lo SCSS è nestato sotto quella classe. Classi condivise tra componenti distinti sono vietate.

---

## 7. Imagery & Tono Visivo

### Stile immagini

- Illustrazioni artistiche e colorate — non fotografia stock generica
- Copertine libri: protagoniste visive, sempre a dimensione intera senza crop aggressivi
- Personaggi illustrati: tratto morbido, palette variopinta
- Immagini editoriali (blog, corsi): fotografiche ma con soggetti reali, non patinate

### Fotografia

- Soggetti umani autentici, contesti editoriali/librari
- Evitare stock photography generica (persone in ufficio, laptop su scrivania bianca)
- Toni caldi o neutri — non filtri freddi/desaturati

### Iconografia

- **UI funzionale**: Tabler Icons — outline, stroke uniforme
- **Dominio**: SVG custom — libro, autore, quiz, certificato, live...
- Stile: outline. Non mescolare outline e filled nello stesso contesto
- Colore icone funzionali: `#000000` o `#6c757d` — branded solo se sono CTA

### Illustrazioni stagionali

- Asset dedicati per campagne stagionali (Halloween, Natale, ecc.)
- Uso limitato alla campagna — non contaminano il sistema visivo base

---

## 8. Voice & Tone

### Principi

- **Tu, sempre.** Non "Lei", non "voi" generico.
- **Diretto ma caldo.** Niente fronzoli, ma niente freddezza corporate.
- **Autorevole senza pose.** LdiLibro conosce il mestiere — lo dice senza spocchia.
- **Letterario ma non elitario.** Può citare, alludere, giocare con le parole — mai per escludere.
- **Provocatorio con misura.** Un titolo audace è benvenuto. Il clickbait no.

### Regole operative

| Situazione | Fare | Non fare |
|---|---|---|
| Titoli | "Se pensi che la poesia sia noiosa..." | "5 motivi per cui dovresti leggere poesia" |
| CTA | "Scopri di più", "Inizia a leggere" | "Clicca qui", "Acquista ora" |
| Errori/404 | Tono umano, lieve autoironia | Tono tecnico o distaccato |
| Email transazionale | Caldo, breve, chiaro | Formale, burocratico |
| Blog | Prima persona editoriale, opinione esplicita | Voce neutra da enciclopedia |

### Lingua

- Italiano sempre. Nessun inglesismo evitabile.
- Eccezioni accettate: termini tecnici senza equivalente italiano naturale (es. "self-publishing", "editing")
- Dialetto/registro informale: solo se contestuale e autentico — rispettare sempre la scelta dell'autore

---

## File correlati

- `brand-tokens.json` — valori esatti di colori, tipografia, spacing
