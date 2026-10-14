# FullLayoutComponent (`core-full-layout`)

> Allineata al commit [`320c506`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/320c506ef9c96c1c4e9cd7e79c868f7b4498ee03) di ng-core-ui.

Shell completa dell'applicazione. Include:
- **Sidenav** laterale sinistra collassabile con le voci di menu
- **Toolbar** superiore con menu burger, titolo app, nome utente, logout
- **App-switcher** laterale destro (overlay `mat-sidenav`) con accesso alle altre applicazioni GPA
- **Router outlet** per il contenuto della pagina corrente
- `<core-toast />` già integrato

> Non è necessario usare `FullLayoutComponent` direttamente — viene applicato automaticamente da `toRoutes()` a tutte le rotte dichiarate in `APP_ROUTES` (è il layout di default).
>
> **Breaking:** il selettore è `core-full-layout` (prima `app-full-layout`).

---

## Come funziona

`toRoutes(APP_ROUTES)` genera una struttura del tipo:

```
/                          ← FullLayoutComponent + MenuGuard
├── ''                     ← HomeComponent
├── 'users'                ← UsersComponent
├── 'users/:id'            ← UserDetailComponent
├── 'error'                ← ErrorPage
├── 'forbidden'            ← ForbiddenPage   (core-forbidden-page)
└── '**'                   ← NotFoundPage    (core-not-found-page)
```

---

## Stato del bootstrap

Il layout legge `layoutState` direttamente da `SystemService` — non avvia il bootstrap né mantiene stato locale. Il bootstrap è avviato da `provideGPAUICore()` al lancio dell'app.

```
layoutState: 'loading' | 'ready' | 'error'
```

| Stato | Visualizzazione |
|-------|----------------|
| `loading` | `<core-loading-overlay />` — spinner |
| `ready` | Layout completo: sidenav + toolbar + content + toast |
| `error` | `<core-error-page />` — pagina di errore inline (icona `cloud_off`, messaggio, bottone **Riprova**, versione build) |

Lo stato `error` viene attivato quando il bootstrap fallisce (environment o token non raggiungibili, timeout). Non avviene nessun redirect — la schermata di errore è mostrata in-place all'URL richiesto; "Riprova" ricarica la pagina allo stesso URL.

---

## Sidenav (sinistra)

- Mostra le voci di `menuTree()` (path del token con `menu: true`), ordinate per `order`
- Icona (`icon`, default `chevron_right`) + etichetta (`name`, fallback `id`) per ogni voce; tooltip con l'etichetta quando è collassata
- La voce attiva è evidenziata con `routerLinkActive`: resta attiva anche sulle sotto-pagine e con query string (`/users` resta attiva su `/users/edit/1?tab=2`); la root `/` è attiva solo in modo esatto
- Si espande/collassa a icone-only tramite il bottone burger nella toolbar
- La larghezza in stato espanso viene misurata dinamicamente sul testo effettivo tramite `afterRenderEffect`
- `role="navigation"` con `aria-label` dal dizionario (it: "Menu principale")

## Toolbar

| Elemento | Descrizione |
|----------|-------------|
| Bottone burger | Espande/collassa la sidenav (`aria-pressed`, `aria-label` "Apri/Chiudi menu") |
| Titolo | `currentPageTitle()`: override di `setCurrentPageTitle()` → `appTopBarTitle` → `appDescription` |
| Nome utente | `whoami().user` dal token |
| Icona logout | Link a `environment.logoutPath` (`aria-label` "Esci") |
| Icona `more_vert` | Apre l'app-switcher laterale destro |

## App-switcher (destra)

Pannello overlay (`mat-sidenav mode="over" position="end"`) implementato dal componente condiviso `AppSwitcherComponent` (`core-app-switcher`). Mostra le applicazioni disponibili ricevute dal token (`apps`); l'app corrente è visivamente disabilitata. Include il link di logout ("Esci") e la versione build (`BUILD_INFO.version` / `BUILD_INFO.sha`, `'dev'` senza `--define`).

Se `environment.json` contiene il campo `logoUrl`, viene mostrato un logo circolare in cima al pannello (link a `/`):

```json
{ "logoUrl": "https://cdn.example.com/logo-myapp.png" }
```

Se il campo è assente, il logo non compare.

### Uso di `AppSwitcherComponent` in un layout custom

| Output | Tipo | Descrizione |
|--------|------|-------------|
| `dismiss` | `void` | Richiesta di chiudere il pannello (es. dopo il click sul logo) |

```html
<mat-sidenav position="end" mode="over" [opened]="open()" (closed)="open.set(false)">
  <core-app-switcher (dismiss)="open.set(false)" />
</mat-sidenav>
```

> **Breaking:** l'output si chiamava `close`, ora è `dismiss`.

---

## Componenti già integrati

`core-toast` è già presente nel template del layout. **Non è necessario aggiungerlo nelle pagine.**

`ConfirmService` e `AlertService` aprono i dialog con `MatDialog`: **non serve** alcun `<core-confirm />` o `<core-alert />` nel layout o nelle pagine (se presenti da versioni precedenti, vanno rimossi).

---

## Vedi anche

- → [RightLayout](Layout-Right) — layout senza sidenav sinistra, con solo app-switcher
- → [SimpleLayout](Layout-Simple) — layout senza sidenav e senza app-switcher
- → [Routing e permessi](Routing) — come configurare le rotte
- → [Toast](Component-Toast), [Confirm](Component-Confirm), [Alert](Component-Alert)
