# RightLayoutComponent (`core-right-layout`)

> Allineata al commit [`320c506`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/320c506ef9c96c1c4e9cd7e79c868f7b4498ee03) di ng-core-ui.

Layout intermedio tra `FullLayoutComponent` e `SimpleLayoutComponent`. Include:
- **Toolbar** superiore con titolo app, nome utente, logout
- **App-switcher** laterale destro (overlay `mat-sidenav`) con accesso alle altre applicazioni GPA
- **Router outlet** per il contenuto della pagina corrente
- `<core-toast />` già integrato

**Non include** la sidenav sinistra con le voci di menu. Adatto ad applicazioni che non richiedono navigazione tra pagine ma vogliono mantenere l'app-switcher GPA.

> **Breaking:** il selettore è `core-right-layout` (prima `app-right-layout`).

---

## Utilizzo

```typescript
// app.config.ts
provideRouter(toRoutes(APP_ROUTES, { layout: 'right' })),
provideGPAUICore(),
```

---

## Struttura rotte generata

```
/                          ← RightLayoutComponent + MenuGuard
├── ''                     ← HomeComponent
├── 'error'                ← ErrorPage
├── 'forbidden'            ← ForbiddenPage   (core-forbidden-page)
└── '**'                   ← NotFoundPage    (core-not-found-page)
```

---

## Stato del bootstrap

Il layout legge `layoutState` direttamente da `SystemService`.

| Stato | Visualizzazione |
|-------|----------------|
| `loading` | `<core-loading-overlay />` — spinner |
| `ready` | Toolbar + content + toast |
| `error` | `<core-error-page />` — pagina di errore inline con bottone **Riprova** |

---

## Toolbar

| Elemento | Descrizione |
|----------|-------------|
| Titolo | `currentPageTitle()`: override di `setCurrentPageTitle()` → `appTopBarTitle` → `appDescription` |
| Nome utente | `whoami().user` dal token |
| Icona logout | Link a `environment.logoutPath` (`aria-label` "Esci") |
| Icona `more_vert` | Apre l'app-switcher laterale destro |

> La toolbar non contiene il bottone burger (nessuna sidenav da aprire).

## App-switcher (destra)

Identico a quello di `FullLayoutComponent` — implementato dal componente condiviso `AppSwitcherComponent` (`core-app-switcher`, output `dismiss`). Mostra le applicazioni disponibili ricevute dal token, logo (se `logoUrl` presente), link logout e versione build.

---

## Componenti già integrati

`core-toast` è già presente nel template. **Non è necessario aggiungerlo nelle pagine.** Confirm e Alert usano `MatDialog` e non richiedono tag nel layout.

---

## Vedi anche

- → [FullLayout](Layout-Full) — layout completo con sidenav sinistra
- → [SimpleLayout](Layout-Simple) — layout senza sidenav e senza app-switcher
- → [Routing e permessi](Routing)
