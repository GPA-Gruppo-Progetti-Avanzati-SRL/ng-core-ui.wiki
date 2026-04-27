# Installazione e setup

## Prerequisiti

- Node.js 20+
- Angular CLI 21+
- Un progetto Angular 21 esistente

---

## 1. Crea il progetto Angular

```bash
ng new my-app --routing --style=scss
cd my-app
```

---

## 2. Aggiungi la libreria

```bash
ng add @gpa-gruppo-progetti-avanzati-srl/ng-core-ui
```

Lo schematic configura automaticamente tutto il necessario:

| File / azione | Cosa viene fatto |
|---------------|-----------------|
| `package.json` | Allinea `@angular/material`, `tailwindcss`, `@tailwindcss/postcss` alle versioni target; aggiunge `generate-routes` e `generate-page` |
| `.postcssrc.json` | Creato con plugin `@tailwindcss/postcss` |
| `angular.json` | Aggiunge stili (`fonts.scss`, `tailwind-app.css`, `components.css`, `themes.scss`), mapping assets, budget raddoppiati, `preserveSymlinks` |
| `src/tailwind-app.css` | Entry point Tailwind per l'app (utilities + `mat-theme-bridge.css` + `@custom-variant ui`) |
| `src/fonts.scss` | `@font-face` per Roboto e Material Icons |
| `src/styles.scss` | Aggiunge `@use "tailwindcss"` e `@source` per ng-core-ui |
| `src/declarations.d.ts` | Dichiara `AppSha` e `AppVersion` come costanti globali build-time |
| `src/app/app.config.ts` | `provideRouter(toRoutes(APP_ROUTES))`, `provideGPAUICore()`, `provideHttpClient()` |
| `src/app/app.routes.config.ts` | Array `CoreRoute[]` con una home route iniziale |
| `src/app/pages/home/` | Componente home di esempio |
| `src/app/app.html` | Sostituito con `<router-outlet />` |

### Opzioni dello schematic

| Opzione | Default | Descrizione |
|---------|---------|-------------|
| `--project` | — | Nome progetto Angular target |
| `--frontdoor` | `false` | Abilita integrazione Opem Front Door |
| `--baseHref` | `__BASE_HREF__` | Base href per build di produzione |
| `--tokenUrl` | `/api/token` | Endpoint token (o `/api/core/acl` con FD) |
| `--environmentUrl` | `/environment/environment.json` | Endpoint ambiente (o `/api/core/environment` con FD) |

---

## 3. Configura `environment.json`

Il file viene servito staticamente dall'applicazione e letto a runtime:

```json
{
  "appId": "my-app",
  "appTitle": "My App",
  "appDescription": "La mia applicazione",
  "theme": "gpa",
  "logoutPath": "/logout",
  "properties": {
    "homeTitle": "Benvenuto",
    "homeSubTitle": "Seleziona una funzione dal menu laterale"
  }
}
```

> `homeTitle` e `homeSubTitle` sono usati dalla home page generata (vedi sotto). Gli altri campi `properties` sono liberi.

Vedi → [Configurazione ambiente](Configuration) per tutti i campi disponibili.

---

## La home page generata

Lo schematic crea una home page funzionale in `src/app/pages/home/`. La pagina mostra automaticamente una griglia di card per ogni voce di menu dell'utente autenticato:

```html
<core-page-header [title]="homeTitle()" [subtitle]="homeSubTitle()" />
<div class="ui:flex ui:flex-wrap ui:gap-6 ui:justify-start ui:pl-8 ui:pt-4">
  @for (path of menu(); track path.id) {
    <core-card
      [title]="path.description || path.id"
      [icon]="path.icon || 'language'"
      [subtitle]="path.description || path.id"
      buttonLabel="Procedi"
      (buttonClick)="navigate(path.path!)"
    />
  }
</div>
```

Il componente inietta `SystemService` e usa tre computed signals:

| Signal | Sorgente | Descrizione |
|--------|----------|-------------|
| `menu` | `menuTreeSig()` | Voci di menu filtrate (esclusa la root `/`) |
| `homeTitle` | `environment.properties.homeTitle` | Titolo della pagina |
| `homeSubTitle` | `environment.properties.homeSubTitle` | Sottotitolo della pagina |

---

## 4. Dichiara le rotte

Modifica `src/app/app.routes.config.ts`:

```typescript
import type { CoreRoute } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

export const APP_ROUTES: CoreRoute[] = [
  {
    id: 'cap:my-app:ui:home',
    path: '',
    description: 'Home',
    icon: 'home',
    menu: true,
    order: 0,
    loadComponent: () =>
      import('./pages/home/home.component').then(m => m.HomeComponent),
  },
];
```

Vedi → [Routing e permessi](Routing) per la struttura completa.

---

## 5. Build con costanti build-time

```bash
ng build --configuration production \
  --define "AppVersion='1.2.3'" \
  --define "AppSha='$(git rev-parse --short HEAD)'"
```

`AppVersion` e `AppSha` vengono mostrati nel pannello laterale del layout.

---

## 6. Integrazione Opem Front Door

```bash
ng add @gpa-gruppo-progetti-avanzati-srl/ng-core-ui --frontdoor
```

Configura automaticamente `deployUrl`, `tokenUrl` (`/api/corectx/acl`) e `environmentUrl` (`/api/corectx/environment`).

---

## Claude Code Skills (opzionale)

Se usi [Claude Code](https://claude.ai/code), è disponibile una skill dedicata che fornisce contesto su tutti i componenti e pattern di `ng-core-ui` (FormShell, DataTable, bootstrap, theming, schematics).

**Prerequisiti** (se non già installati):

```bash
npx skills add angular/skills
npx skills add smithery.ai
```

**Skill ng-core-ui:**

```bash
npx skills add GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-skills
```

Una volta installata, la skill viene caricata automaticamente in ogni sessione Claude Code all'interno del tuo progetto. Claude avrà contesto completo su FormShell (`FormModel`, `FormShellAction`), DataTable (`createPagedLoader`, `createInMemoryLoader`), sistema di bootstrap (`SystemService`, `provideGPAUICore`), temi e schematics.

---

## Aggiornamento della libreria

Quando viene rilasciata una nuova versione di `ng-core-ui`, usare il comando standard Angular:

```bash
ng update @gpa-gruppo-progetti-avanzati-srl/ng-core-ui
```

Lo schematic `ng-update` esegue automaticamente:

| Azione | Dettaglio |
|--------|-----------|
| Aggiorna `@angular/*` | Tutti i pacchetti Angular presenti in `dependencies` e `devDependencies` vengono portati alla versione target della libreria |
| Aggiorna `@angular/material` | Allineato alla stessa major Angular |
| Aggiorna `tailwindcss` / `@tailwindcss/postcss` | Versione esatta richiesta dalla lib |
| Aggiorna `typescript` | Range `~x.y.0` richiesto |
| Lancia `npm install` | Installazione automatica delle nuove versioni |

Le versioni target sono definite nel campo `ng-add.targetVersions` del `package.json` della libreria e aggiornate ad ogni release.

> Se si aggiorna manualmente tramite `npm install`, le dipendenze Angular nell'app potrebbero rimanere disallineate. Preferire sempre `ng update` per garantire la coerenza delle versioni.
