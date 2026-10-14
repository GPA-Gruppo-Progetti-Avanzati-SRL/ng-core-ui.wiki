# MenuGuard

> Allineata al commit [`320c506`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/320c506ef9c96c1c4e9cd7e79c868f7b4498ee03) di ng-core-ui.

Guard `CanActivateChild` che protegge le rotte verificando che il percorso corrente sia tra quelli concessi dal token backend. In caso negativo reindirizza a `/forbidden`.

> Applicato automaticamente da `toRoutes()` — non è necessario configurarlo manualmente (si disattiva con `toRoutes(APP_ROUTES, { guard: false })`).

---

## Comportamento

1. `/forbidden`, `/not-found` e `/error` sono sempre consentiti (loop prevention)
2. La rotta wildcard `**` è sempre consentita: un URL che non corrisponde a nessuna rotta mostra `NotFoundPage` (404 vero) invece di `/forbidden`
3. Attende il completamento del bootstrap con `await system.bootstrap()` — la promise è già avviata da `provideGPAUICore()`, il guard si aggancia alla stessa promise senza avviarne una nuova
4. Se `layoutState() === 'error'` (bootstrap fallito) → **lascia passare**: il layout mostra la pagina di errore al posto del contenuto, l'URL richiesto resta nella barra e "Riprova" lo ricarica
5. Confronta sia l'URL concreto che il path template (con placeholder `:param`), permettendo rotte come `/users/:id`
6. La root `/` è considerata consentita se `''` o `'/'` è tra gli endpoint del token
7. Non consentito → redirect `/forbidden` (pagina 403 interna al layout)

> **Breaking:** con bootstrap fallito il guard non reindirizza più a `/error`.

---

## Funzionamento della verifica

```
URL richiesto: /users/42
                    ↓
Path template: /users/:id
                    ↓
Confronto contro allowedEndpoints da paths
                    ↓
Consentito → true   /   Non consentito → redirect /forbidden

URL inesistente: /pagina-che-non-esiste  → rotta '**' → NotFoundPage (404)
```

---

## Configurazione automatica

`toRoutes(APP_ROUTES)` genera automaticamente:

```typescript
{
  path: '',
  component: FullLayoutComponent,   // o RightLayoutComponent / SimpleLayoutComponent
  canActivateChild: [MenuGuard],
  children: [
    // tutte le rotte di APP_ROUTES (path = endpoint)
    { path: 'error',     component: ErrorPage },
    { path: 'forbidden', component: ForbiddenPage },
    { path: '**',        component: NotFoundPage },
  ]
}
```

Le pagine di servizio hanno selettori `core-error-page`, `core-forbidden-page` e `core-not-found-page`; i testi vengono dal dizionario (it: "Pagina non trovata", "Accesso negato"). Vedi → [Testi e lingua](Testi-e-Lingua).

---

## Vedi anche

- → [Routing e permessi](Routing) — struttura delle rotte e capability
- → [SystemService](Service-System) — `paths`, `allowedEndpoints`, `layoutState`
