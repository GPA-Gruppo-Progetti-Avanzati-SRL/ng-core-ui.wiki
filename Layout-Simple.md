# SimpleLayoutComponent (`core-simple-layout`)

> Allineata al commit [`298bd68`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/298bd686bd80e2137f6af17fe67c24c629edaa8a) di ng-core-ui.

Shell minimale con sola toolbar. Da usare per pagine che non richiedono navigazione laterale (wizard, pagine singole, applicazioni embedded).

> **Breaking:** il selettore è `core-simple-layout` (prima `app-simple-layout`).

---

## Utilizzo

```typescript
// app.config.ts
provideRouter(toRoutes(APP_ROUTES, { layout: 'simple' }))
```

---

## Stato del bootstrap

Come `FullLayoutComponent`, legge `layoutState` da `SystemService` senza avviare il bootstrap né mantenere stato locale:

| Stato | Visualizzazione |
|-------|----------------|
| `loading` | `<core-loading-overlay />` |
| `ready` | Toolbar + content + toast + versione build in basso a destra |
| `error` | `<core-error-page />` — pagina di errore inline con bottone **Riprova** |

---

## Toolbar

| Elemento | Descrizione |
|----------|-------------|
| Titolo | `currentPageTitle()`: override di `setCurrentPageTitle()` → `appTopBarTitle` → `appDescription` |
| Nome utente | `whoami().user` dal token |
| Icona logout | Link a `environment.logoutPath` (`aria-label` "Esci") |

La versione build (`BUILD_INFO.version` / `BUILD_INFO.sha`) è mostrata in piccolo in basso a destra, dato che non c'è l'app-switcher.

---

## Differenze rispetto a FullLayout

| Funzionalità | FullLayout | SimpleLayout |
|-------------|:---------:|:------------:|
| Sidenav con menu | ✓ | — |
| Toolbar con titolo | ✓ | ✓ |
| App-switcher | ✓ | — |
| Nome utente / Logout | ✓ | ✓ |
| `core-toast` integrato | ✓ | ✓ |
| Confirm / Alert (`MatDialog`) | ✓ | ✓ |

Toast, confirm e alert funzionano anche con `SimpleLayoutComponent`: `<core-toast />` è nel template e `ConfirmService`/`AlertService` usano `MatDialog`, quindi non serve aggiungere nulla. (In passato in `SimpleLayout` `await confirm()` restava appeso per sempre e i toast non comparivano.)

---

## Vedi anche

- → [FullLayout](Layout-Full) — layout completo con sidenav
- → [RightLayout](Layout-Right) — toolbar + app-switcher
