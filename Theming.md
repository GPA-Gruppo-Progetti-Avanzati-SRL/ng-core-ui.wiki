# Temi e branding

La libreria usa Angular Material 3 come sistema di design e Tailwind CSS v4 per le utility. I due sistemi sono collegati tramite un bridge di variabili CSS.

---

## Temi disponibili

| Valore `theme` | Colore primario | Colore terziario | Uso |
|----------------|----------------|-----------------|-----|
| `gpa` | `#274c77` (blu) | `#cae9ff` (celeste) | Default GPA |
| `poste` | `#1B44B5` (blu Poste) | `#EBDD49` (giallo) | Applicazioni Poste |
| `bnl` | `#06975e` (verde BNL) | `#aff452` (lime) | Applicazioni BNL |

Il tema si seleziona nel file `environment.json`:

```json
{ "theme": "gpa" }
```

`StyleManagerService` aggiunge la classe corrispondente su `<body>` (es. `<body class="gpa">`). Il cambio è reattivo: se `environmentSig().theme` cambia a runtime, il tema si aggiorna automaticamente tramite un `effect()`.

---

## Architettura dei temi

```
environment.json { theme: "gpa" }
        ↓
StyleManagerService.setTheme("gpa")
        ↓
<body class="gpa">
        ↓
styles/_gpa-theme.scss    → --mat-sys-* tokens (Angular Material 3)
        ↓
styles/_color-bridge.scss → --color-*: var(--mat-sys-*) (Tailwind bridge)
        ↓
styles/components.css     → utility Tailwind (bg-surface, text-primary, …)
```

---

## Variabili Tailwind semantiche

Grazie al color bridge, nelle classi Tailwind sono disponibili variabili semantiche che seguono il tema corrente:

| Classe Tailwind | Corrisponde a |
|----------------|---------------|
| `bg-surface` | Sfondo neutro della card/pagina |
| `bg-primary` | Colore primario del tema |
| `text-on-primary` | Testo su sfondo primario |
| `bg-surface-variant` | Variante sfondo (usata da `core-topbar`) |
| `text-on-surface-variant` | Testo su sfondo variante |
| `border-outline-variant` | Bordo neutro |

Queste classi cambiano valore automaticamente al variare del tema, senza modificare il markup.

---

## Nota WebKit/Safari

I mapping `--color-*: var(--mat-sys-*)` sono dichiarati **dentro i selettori `.gpa`/`.poste`/`.bnl`** e non su `:root`. Questo è necessario perché WebKit risolve i `var()` nelle custom properties in modo eagerly durante l'ereditarietà: se le variabili fossero su `:root`, i `--mat-sys-*` non sarebbero ancora in scope al momento della risoluzione.

---

## Logo applicazione (app-switcher)

Il logo viene mostrato nel pannello app-switcher se il campo `logoUrl` è presente in `environment.json`:

```json
{
  "logoUrl": "https://cdn.example.com/logo-myapp.png"
}
```

Il valore può essere qualsiasi URL pubblicamente raggiungibile (HTTPS, CDN, path relativo all'origine). Se il campo è assente o `undefined`, il logo non viene mostrato.

Il componente renderizza:
```html
<img class="app-logo-img" [src]="environment()!.logoUrl" alt="Logo" />
```

con stile circolare (`border-radius: 50%`, `object-fit: cover`, 96×96 px).

---

## Aggiungere un tema personalizzato

1. Creare `styles/_mytema-colors.scss` con le variabili colore MD3
2. Creare `styles/_mytema-theme.scss` che include il color bridge:
   ```scss
   .mytema {
     @include color-bridge.apply();
     // variabili tema
   }
   ```
3. Importare in `themes.scss`
4. Eseguire `npm run build:components-css`
5. Configurare `logoUrl` in `environment.json` se si vuole mostrare un logo

---

## Tailwind in libreria vs app

| File | Scopo | Chi lo genera |
|------|-------|---------------|
| `styles/components.css` | Pre-built Tailwind della libreria | `npm run build:components-css` (maintainer) |
| `src/tailwind-app.css` | Tailwind specifico dell'app (solo utilities) | `ng add` schematic (una volta per app) |
| `styles/mat-theme-bridge.css` | Token `@theme {}` per Tailwind | Libreria (pubblicato come asset) |

Le classi Tailwind usate nei template della libreria finiscono in `components.css`. Le classi usate nei template dell'app consumante finiscono in `tailwind-app.css` (compilato a build time dell'app, scansiona `src/**`).

> **Attenzione:** classi Tailwind restituite dinamicamente da funzioni (es. `rowBackground`) non vengono rilevate dallo scanner. Usare valori CSS diretti in questi casi.

---

## Vedi anche

- → [Installazione e setup](Getting-Started) — configurazione iniziale
- → [Configurazione ambiente](Configuration) — campo `theme` in `environment.json`
