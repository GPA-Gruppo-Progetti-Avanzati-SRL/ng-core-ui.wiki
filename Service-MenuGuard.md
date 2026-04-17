# MenuGuard

Guard `CanActivateChild` che protegge le rotte verificando che il percorso corrente sia tra quelli concessi dal token backend. In caso negativo reindirizza a `/forbidden`.

> Applicato automaticamente da `toRoutes()` — non è necessario configurarlo manualmente.

---

## Comportamento

1. Se il bootstrap non è ancora avvenuto (nessun token caricato), lo esegue prima di procedere con la verifica
2. `/forbidden` e `/not-found` sono sempre consentiti per evitare loop di redirect
3. Confronta sia l'URL concreto che il path template (con placeholder `:param`), permettendo rotte come `/users/:id`
4. La root `/` è considerata consentita se `''` o `'/'` è tra gli endpoint del token

---

## Funzionamento della verifica

```
URL richiesto: /users/42
                    ↓
Path template: /users/:id
                    ↓
Confronto contro allowedEndpoints da pathsSig
                    ↓
Consentito → true   /   Non consentito → redirect /forbidden
```

---

## Configurazione automatica

`toRoutes(APP_ROUTES)` genera automaticamente:

```typescript
{
  path: '',
  component: MainLayoutComponent,
  canActivateChild: [MenuGuard],
  children: [
    // tutte le rotte di APP_ROUTES
    { path: 'forbidden', component: ForbiddenComponent },
    { path: '**',        component: NotFoundComponent },
  ]
}
```

---

## Vedi anche

- → [Routing e permessi](Routing) — struttura delle rotte e capability
- → [SystemService](Service-System) — `pathsSig` e `allowedEndpoints`
