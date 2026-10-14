# ng-core-ui

> Documentazione allineata a ng-core-ui **0.1.10 + [Unreleased]**, commit [`298bd68`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/298bd686bd80e2137f6af17fe67c24c629edaa8a) (2026-10-14).

Libreria UI condivisa per le applicazioni GPA (Gruppo Progetti Avanzati). Fornisce layout, componenti, gestione token/ambiente, routing pre-configurato, temi Angular Material 3 e utilità Tailwind CSS v4.

- **Pacchetto:** `@gpa-gruppo-progetti-avanzati-srl/ng-core-ui`
- **Versione:** 0.1.10 (+ modifiche `[Unreleased]`)
- **Angular:** 22.x · **Material:** 22.x · **Tailwind:** 4.x · **TypeScript:** 6.x
- **Peer dependencies:** `@angular/core`, `common`, `forms`, `router`, `platform-browser`, `material`, `cdk` `^22.0.0` e `rxjs ^7.8.0` (obbligatorie); `tailwindcss` e `@tailwindcss/postcss` `^4` (opzionali)

> **App su Angular 21 o precedente:** aggiornare prima Angular (`ng update @angular/core @angular/cli`) e poi eseguire `ng add`; in alternativa installare con `--legacy-peer-deps` e lasciare che `ng add` allinei le versioni.

---

## Cosa include

| Area | Cosa fornisce |
|------|--------------|
| **Layout** | `FullLayoutComponent` (sidenav + toolbar + app-switcher), `RightLayoutComponent` (toolbar + app-switcher) e `SimpleLayoutComponent` |
| **Componenti** | Button, Card, Topbar, PageHeader, Toast, Confirm, Alert, LoadingOverlay, DataTable, FormShell (+ field), KV Picker |
| **Sistema** | Bootstrap (ambiente + token) avviato da `provideGPAUICore()`, `MenuGuard`, interceptor HTTP già registrati, `GpaDateAdapter` |
| **Testi e lingua** | Dizionari `it`/`en` (`CORE_LABELS_IT`/`CORE_LABELS_EN`) scelti da `environment.language`, override per lingua |
| **Temi** | GPA, Cobalt, Forest — basati su Angular Material 3 + Tailwind CSS v4 |
| **Schematics** | `ng add`, `ng update`, `page`, `action` + generatori ACL `generate-acl` / `generate-mongo` / `generate-sql` |

---

## Navigazione rapida

### Per iniziare
- → [Installazione e setup](Getting-Started) — `ng add`, configurazione automatica, prima app
- → [Configurazione ambiente](Configuration) — `environment.json`, `provideGPAUICore()`, URL personalizzati, build info
- → [Testi e lingua](Testi-e-Lingua) — `CoreLabelsService`, dizionari, `environment.language`, override
- → [Routing e permessi](Routing) — `CoreRoute`, `toRoutes`, `MenuGuard`, `generate-page`, generatori ACL

### Layout
- → [FullLayout](Layout-Full) — shell completa con sidenav collassabile e app-switcher
- → [RightLayout](Layout-Right) — toolbar + app-switcher, senza sidenav di navigazione
- → [SimpleLayout](Layout-Simple) — shell minimale con sola toolbar

### Componenti UI
- → [Button](Component-Button) — bottone con varianti e colori semantici
- → [Card](Component-Card) — card con icona, titolo e bottone azione
- → [Topbar](Component-Topbar) — barra di sezione con azioni responsive
- → [Page Header](Component-Page-Header) — intestazione pagina con divisore
- → [Toast](Component-Toast) — notifiche non bloccanti
- → [Confirm](Component-Confirm) — dialog di conferma modale (`Promise<boolean>`)
- → [Alert](Component-Alert) — dialog informativo modale (`Promise<void>`)
- → [Loading Overlay](Component-Loading) — spinner che copre il container padre
- → [DataTable](Component-Datatable) — tabella con paginazione server-side/in-memory, colonne custom, azioni, selezione
- → [FormShell](Component-FormShell) — form dichiarativi con Angular Signal Forms
- → [KV Picker](Component-KvPicker) — picker chiave-valore per `LookupFieldComponent`

### Servizi e sistema
- → [SystemService](Service-System) — segnali globali, bootstrap, permessi
- → [LoadingService](Service-Loading) — contatore XHR, `isLoading` signal
- → [MenuGuard](Service-MenuGuard) — protezione rotte basata su token
- → [Interceptors](Interceptors) — `contextInterceptor`, `redirectInterceptor`, `loadingInterceptor`, `SKIP_LOADING`

### Temi e stili
- → [Temi e branding](Theming) — Angular Material 3, Tailwind, color bridge, logo

---

## Architettura bootstrap

```
provideGPAUICore()  ── environment initializer (non bloccante)
      │
      └─ SystemService.bootstrap()
            │
            ├─ GET {environmentUrl}            → environment (appId, appTitle, theme, language, logoutPath…)
            │   (default /environment/environment.json)
            │
            └─ GET {tokenUrl} (header AppId)   → whoami, paths, menuTree (computed), apps, contexts
                (default /api/token)
```

Il bootstrap viene avviato da `provideGPAUICore()` tramite un environment initializer che **non blocca il render**: nel frattempo i layout mostrano lo spinner. Ogni chiamata ha un timeout (`bootstrapTimeoutMs`, default 30 s). Chiamate concorrenti a `bootstrap()` riusano la stessa `Promise`; in caso di errore `layoutState() === 'error'` e il layout mostra la pagina di errore inline con il bottone **Riprova** (ricarica la pagina allo stesso URL).

Vedi → [SystemService](Service-System) e [MenuGuard](Service-MenuGuard).
