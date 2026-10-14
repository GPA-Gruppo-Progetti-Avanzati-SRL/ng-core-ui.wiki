# Installazione e setup

> Allineata al commit [`320c506`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/320c506ef9c96c1c4e9cd7e79c868f7b4498ee03) di ng-core-ui.

## Prerequisiti

- Node.js 20+
- Angular CLI 22+
- Un progetto Angular 22 esistente

### Peer dependencies

| Pacchetto | Versione | Obbligatoria |
|-----------|----------|:---:|
| `@angular/core`, `@angular/common`, `@angular/forms`, `@angular/router`, `@angular/platform-browser` | `^22.0.0` | ✓ |
| `@angular/material`, `@angular/cdk` | `^22.0.0` | ✓ |
| `rxjs` | `^7.8.0` | ✓ |
| `tailwindcss`, `@tailwindcss/postcss` | `^4.0.0` | — (opzionali) |

> **App su Angular 21 o precedente.** Le peer dependencies `^22` non sono opzionali: `npm install` fallisce su un'app a un major precedente. Aggiornare prima Angular:
>
> ```bash
> ng update @angular/core @angular/cli
> ```
>
> e solo dopo eseguire `ng add`. In alternativa installare con `--legacy-peer-deps` e lasciare che `ng add` allinei le versioni.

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
| `package.json` | Scrive `description` (opzione `--description`); pinna la libreria alla versione esatta; allinea `@angular/*` (senza downgrade), aggiunge `@angular/animations` e `@angular/material` se mancano, imposta `tailwindcss`, `@tailwindcss/postcss` e `typescript` alle versioni target; aggiunge gli script `generate-acl`, `generate-mongo`, `generate-sql`, `generate-page`, `generate-action` |
| `.postcssrc.json` | Creato con plugin `@tailwindcss/postcss` |
| `angular.json` | Aggiunge gli stili (`src/fonts.scss`, `src/tailwind-app.css`, `components.css`, `themes.scss`), `preserveSymlinks`, budget raddoppiati (1MB/2MB initial, 8kB/16kB component), `baseHref` nella configurazione production |
| `src/tailwind-app.css` | Entry point Tailwind per l'app (`tailwindcss/theme` + `tailwindcss/utilities` + `mat-theme-bridge.css` + `@custom-variant ui` + `@source "."`) |
| `src/index.html` | Aggiunge la classe `ui` al `<body>` **conservando le classi già presenti** (es. `mat-typography` messo da `ng add @angular/material`) |
| `src/fonts.scss` | `@font-face` per Roboto e Material Icons |
| `src/styles.scss` | Creato se manca; rimuove eventuali direttive Tailwind legacy (ora gestito da `tailwind-app.css`) |
| `src/declarations.d.ts` | Dichiara `AppSha` e `AppVersion` come costanti globali build-time |
| `src/app/app.config.ts` | `provideRouter(toRoutes(APP_ROUTES))`, `provideHttpClient()`, `provideGPAUICore()` (con `tokenUrl`/`environmentUrl` se diversi dai default); rimuove `app.routes.ts` |
| `src/app/app.routes.config.ts` | Array `CoreRoute[]` con una home route iniziale (`cap:<progetto>:ui:home`) |
| `src/app/app.actions.config.ts` | Array `CoreAction[]` (`APP_ACTIONS`) vuoto, con esempio commentato |
| `src/app/pages/home/` | Componente home di esempio |
| `src/app/app.html` | Sostituito con `<router-outlet />` (o `app.component.html` nei progetti meno recenti) |
| `Dockerfile` | Template di build (copia il lockfile, `.git` in `./.git`, `ASSETS_FOLDER`), solo se assente |

### Opzioni dello schematic

| Opzione | Default | Descrizione |
|---------|---------|-------------|
| `--project` | progetto di default di `angular.json` | Nome progetto Angular target |
| `--description` | — (richiesto in modo interattivo) | Descrizione dell'app, scritta in `package.json` e usata nei generatori ACL |
| `--frontdoor` | `false` | Abilita integrazione Opem Front Door |
| `--baseHref` | `__BASE_HREF__` (con FD: `/__appType__/__domainId__/__siteId__/__siteScope__/__language__/__appId__/`) | Base href per build di produzione |
| `--tokenUrl` | `/api/token` (con FD: `/api/corectx/acl`) | Endpoint token |
| `--environmentUrl` | `/environment/environment.json` (con FD: `/api/corectx/environment`) | Endpoint ambiente |
| `--deployUrl` | con FD: `__static_path_to_webapps__/__appName__/__appVersion__/` | `deployUrl` per gli asset statici (solo con Front Door) |

---

## Cosa registra `provideGPAUICore()`

Non serve registrare a mano interceptor, paginator o date adapter: `provideGPAUICore(options?)` fornisce già

- `provideHttpClient(withInterceptors([contextInterceptor, redirectInterceptor, loadingInterceptor]))`
- `MatPaginatorIntl` della libreria (testi dal dizionario)
- `GpaDateAdapter` + `MAT_DATE_LOCALE` (`'it'`) + `MAT_DATE_FORMATS`
- un environment initializer **non bloccante** che avvia `SystemService.bootstrap()`

Il `provideHttpClient()` dell'app (anche con `withFetch()` o con interceptor propri) convive con quello di `provideGPAUICore()` in qualsiasi ordine.

Vedi → [Configurazione ambiente](Configuration) per tutte le opzioni (`tokenUrl`, `environmentUrl`, `trustedOrigins`, `bootstrapTimeoutMs`, `labels`).

---

## 3. Configura `environment.json`

Il file viene servito staticamente dall'applicazione e letto a runtime:

```json
{
  "appId": "my-app",
  "appTitle": "My App",
  "appDescription": "La mia applicazione",
  "theme": "gpa",
  "language": "it",
  "logoutPath": "/logout",
  "properties": {
    "homeTitle": "Benvenuto",
    "homeSubTitle": "Seleziona una funzione dal menu laterale"
  }
}
```

> `homeTitle` e `homeSubTitle` sono usati dalla home page generata (vedi sotto). Gli altri campi `properties` sono liberi, salvo `coreContext` usato dai [KV Picker](Component-KvPicker).

Vedi → [Configurazione ambiente](Configuration) per tutti i campi disponibili.

---

## La home page generata

Lo schematic crea una home page funzionale in `src/app/pages/home/`. La pagina mostra automaticamente una griglia di card per ogni voce di menu dell'utente autenticato:

```html
<core-page-header [title]="homeTitle()" [subtitle]="homeSubTitle()" />
<div class="ui:flex ui:flex-wrap ui:gap-6 ui:justify-start ui:pl-8 ui:pt-4">
  @for (path of menu(); track path.id) {
    <core-card
      [title]="path.name || path.id"
      [icon]="path.icon || 'language'"
      [subtitle]="path.description || path.id"
      buttonLabel="Procedi"
      (buttonClick)="navigate(path.endpoint!)"
    />
  }
  @empty {
    <p class="ui:text-on-surface-variant ui:text-center ui:p-8">Nessuna funzione disponibile.</p>
  }
</div>
```

Il componente inietta `SystemService` e usa tre computed signals:

| Signal | Sorgente | Descrizione |
|--------|----------|-------------|
| `menu` | `menuTree()` | Voci di menu filtrate (esclusa la root, `endpoint === '/'`) |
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
    endpoint: '',
    name: 'Home',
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

`AppVersion` e `AppSha` vengono letti tramite `BUILD_INFO` (`{ version, sha }`) e mostrati nell'app-switcher, nel `SimpleLayout` e nella pagina di errore. Senza `--define` (es. `ng serve`, test) valgono `'dev'`, senza `ReferenceError`.

---

## 6. Integrazione Opem Front Door

```bash
ng add @gpa-gruppo-progetti-avanzati-srl/ng-core-ui --frontdoor
```

Configura automaticamente `deployUrl`, `baseHref`, `tokenUrl` (`/api/corectx/acl`) e `environmentUrl` (`/api/corectx/environment`).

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
| Pinna la libreria | `@gpa-gruppo-progetti-avanzati-srl/ng-core-ui` alla versione esatta |
| Aggiorna `@angular/*` | I pacchetti Angular presenti in `dependencies` e `devDependencies` vengono portati alla versione target (mai downgrade); i build tool (`@angular/build`, `@angular/cli`, `@angular/compiler-cli`) a `^<major>.0.0` |
| Aggiorna `@angular/material` | Allineato alla versione target |
| Aggiorna `tailwindcss` / `@tailwindcss/postcss` / `typescript` | Versione esatta richiesta dalla lib |
| Lancia `npm install` | Installazione automatica delle nuove versioni |

Le versioni target sono definite nel campo `ng-add.targetVersions` del `package.json` della libreria e aggiornate ad ogni release (alla 0.2.0: Angular/Material `22.2.2`, Tailwind `4.3.3`, TypeScript `6.0.3`; Angular 22.2 non supporta ancora TypeScript 7).

> Se si aggiorna manualmente tramite `npm install`, le dipendenze Angular nell'app potrebbero rimanere disallineate. Preferire sempre `ng update` per garantire la coerenza delle versioni.
>
> Passando dalla 0.1.x alla 0.2.0, verificare i breaking: `<core-confirm />`/`<core-alert />` da rimuovere dai template, `FormModel.submit()` che ritorna `Promise<boolean>`, `rowKey` per la selezione con loader server-side, output `dismiss` dell'app-switcher, selettori `core-*` dei layout, `File[]` per `FileInputField` multiplo, azioni Topbar basate su signal.
