# Temi e branding

> Allineata al commit [`298bd68`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/298bd686bd80e2137f6af17fe67c24c629edaa8a) di ng-core-ui.

La libreria usa Angular Material 3 come sistema di design e Tailwind CSS v4 per le utility. I due sistemi sono collegati tramite un bridge di variabili CSS.

---

## Temi disponibili

| Valore `theme` | Colore primario | Colore terziario |
|----------------|----------------|-----------------|
| `gpa` | `#274c77` (blu) | `#cae9ff` (celeste) |
| `cobalt` | `#1B44B5` (blu cobalto) | `#EBDD49` (giallo dorato) |
| `forest` | `#06975e` (verde foresta) | `#aff452` (lime) |

Il tema si seleziona nel file `environment.json`:

```json
{ "theme": "gpa" }
```

`StyleManagerService` aggiunge la classe corrispondente su `<body>` (es. `<body class="ui gpa">`), rimuovendo quella degli altri temi noti (`gpa`, `cobalt`, `forest`); un valore sconosciuto non applica alcun tema. Il cambio è reattivo: se `environment().theme` cambia a runtime, il tema si aggiorna automaticamente tramite un `effect()` di `SystemService`.

---

## Architettura dei temi

```
environment.json { theme: "cobalt" }
        ↓
StyleManagerService.setTheme("cobalt")
        ↓
<body class="cobalt">
        ↓
styles/_cobalt-theme.scss → --mat-sys-* tokens (Angular Material 3)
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

I mapping `--color-*: var(--mat-sys-*)` sono dichiarati **dentro i selettori `.gpa`/`.cobalt`/`.forest`** e non su `:root`. Questo è necessario perché WebKit risolve i `var()` nelle custom properties in modo eagerly durante l'ereditarietà: se le variabili fossero su `:root`, i `--mat-sys-*` non sarebbero ancora in scope al momento della risoluzione.

---

## Logo applicazione (app-switcher)

Il logo viene mostrato nel pannello app-switcher se il campo `logoUrl` è presente in `environment.json`:

```json
{
  "logoUrl": "https://cdn.example.com/logo-myapp.png"
}
```

Il valore può essere qualsiasi URL pubblicamente raggiungibile (HTTPS, CDN, path relativo all'origine). Se il campo è assente o `undefined`, il logo non viene mostrato.

Il componente renderizza (con `NgOptimizedImage`, dentro un link a `/` che chiude il pannello):
```html
<img class="app-logo-img bg-surface" [ngSrc]="environment()!.logoUrl!" width="96" height="96" alt="Logo" />
```

con stile circolare (`border-radius: 50%`, `object-fit: cover`, 96×96 px, bordo bianco e ombra).

---

## Aggiungere un tema personalizzato

1. Creare `styles/_mytema-colors.scss` con le variabili colore MD3
2. Creare `styles/_mytema-theme.scss` sul modello di `_gpa-theme.scss`, includendo il color bridge **dentro** il selettore del tema:
   ```scss
   @use '@angular/material' as mat;
   @use 'mytema-colors' as mytema-colors;
   @use 'color-bridge';

   $mytema-theme: mat.define-theme((
     color: (
       theme-type: light,
       primary:  mytema-colors.$primary-palette,
       tertiary: mytema-colors.$tertiary-palette,
     ),
     typography: (brand-family: 'Roboto, sans-serif', plain-family: 'Roboto, sans-serif'),
     density: (scale: -2),
   ));

   .mytema {
     @include mat.all-component-themes($mytema-theme);
     @include mat.system-level-colors($mytema-theme);
     @include mat.system-level-typography($mytema-theme);
     @include color-bridge.apply();
   }
   ```
3. Aggiungere `mytema` all'array `knownThemes` in `style-manager.service.ts`
4. Aggiungere `@forward 'mytema-theme'` in `themes.scss`
5. Eseguire `npm run build:components-css`
6. Configurare `logoUrl` in `environment.json` se si vuole mostrare un logo

---

## La classe `.ui` e il preflight

Le utility Tailwind della libreria sono **scopate alla classe `.ui`** (`important: '.ui'` nel `tailwind.config.js`): in `components.css` compaiono come `.ui .flex`, e nell'app il variant `ui:` (`@custom-variant ui (.ui &)` in `src/tailwind-app.css`) genera `ui:flex` & co. Per questo `ng add` aggiunge `class="ui"` al `<body>` di `src/index.html`, **conservando le classi già presenti** (es. `mat-typography` messo da `ng add @angular/material`; prima la sostituzione falliva in silenzio e nessuna utility della libreria si applicava). Layout, componenti e dialog della libreria aggiungono comunque `ui` al proprio host o pannello.

Se `<body>` non viene trovato, lo schematic avvisa: aggiungere a mano `class="ui"`.

> **Preflight globale (voluto).** `styles/components.css` include il preflight di Tailwind (reset di margin, padding, bordi, ecc.) **globale**, non limitato a `.ui`. È un comportamento voluto: layout e componenti della libreria contano su quel reset. Gli stili dell'app che si basano sui default del browser (es. margini di `h1`/`p`, bordi dei `button`) vanno espressi esplicitamente.

---

## Tailwind in libreria vs app

| File | Scopo | Chi lo genera |
|------|-------|---------------|
| `styles/components.css` | Pre-built Tailwind della libreria | `npm run build:components-css` (maintainer) |
| `src/tailwind-app.css` | Tailwind specifico dell'app (`tailwindcss/theme` + `tailwindcss/utilities`, senza preflight) | `ng add` schematic (una volta per app) |
| `styles/mat-theme-bridge.css` | Token `@theme {}` per Tailwind | Libreria (pubblicato come asset) |

Le classi Tailwind usate nei template della libreria finiscono in `components.css`. Le classi usate nei template dell'app consumante finiscono in `tailwind-app.css` (compilato a build time dell'app, scansiona `src/` tramite `@source "."`).

> **Attenzione:** classi Tailwind costruite dinamicamente da funzioni non vengono rilevate dallo scanner. `rowBackground` della DataTable restituisce infatti un colore CSS (applicato come `background-color`), non una classe: usare valori CSS diretti (hex, `rgba`, `var(--mat-sys-…)`).

---

## Vedi anche

- → [Installazione e setup](Getting-Started) — configurazione iniziale
- → [Configurazione ambiente](Configuration) — campo `theme` in `environment.json`
