# Routing e permessi

## Struttura delle rotte

Le rotte si dichiarano come array `CoreRoute[]` in `src/app/app.routes.config.ts` e vengono passate a `toRoutes()` in `app.config.ts`.

```typescript
// app.routes.config.ts
import type { CoreRoute } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

export const APP_ROUTES: CoreRoute[] = [
  {
    id:          'cap:my-app:ui:home',
    path:        '',
    description: 'Home',
    icon:        'home',
    menu:      true,
    order:       0,
    loadComponent: () =>
      import('./pages/home/home.component').then(m => m.HomeComponent),
  },
  {
    id:          'cap:my-app:ui:users',
    path:        'users',
    description: 'Utenti',
    icon:        'people',
    menu:      true,
    order:       10,
    loadComponent: () =>
      import('./pages/users/users.component').then(m => m.UsersComponent),
  },
  {
    id:          'cap:my-app:ui:user-detail',
    path:        'users/:id',
    description: 'Dettaglio utente',
    menu:      false,       // non appare nel menu laterale
    order:       11,
    loadComponent: () =>
      import('./pages/user-detail/user-detail.component').then(m => m.UserDetailComponent),
  },
];
```

```typescript
// app.config.ts
provideRouter(toRoutes(APP_ROUTES)),
```

### Campi `CoreRoute`

| Campo | Tipo | Obbligatorio | Descrizione |
|-------|------|:---:|-------------|
| `id` | `string` | ✓ | Identificativo capability nel formato `cap:<appId>:ui:<page>` |
| `path` | `string` | ✓ | Path Angular (supporta parametri `:id`) |
| `description` | `string` | ✓ | Etichetta nel menu e nei breadcrumb |
| `icon` | `string` | — | Nome icona Material (default: `chevron_right`) |
| `menu` | `boolean` | — | Se `true`, la rotta appare nel menu laterale |
| `order` | `number` | ✓ | Ordine di visualizzazione nel menu |
| `loadComponent` | `() => Promise<Type>` | ✓ | Lazy import del componente pagina |

### Convenzione ID

```
cap:<appId>:ui:<pageName>
```

- `appId` deve coincidere con il campo `appId` in `environment.json`
- `pageName` è il nome della pagina in kebab-case

---

## `toRoutes()`

La funzione `toRoutes()` avvolge automaticamente tutte le rotte nel layout scelto con `MenuGuard` e aggiunge le rotte di servizio `/forbidden` e `/**` (not-found).

```typescript
provideRouter(toRoutes(APP_ROUTES))                          // default: 'full'
provideRouter(toRoutes(APP_ROUTES, { layout: 'right' }))    // toolbar + app-switcher, no sidenav
provideRouter(toRoutes(APP_ROUTES, { layout: 'simple' }))   // solo toolbar
provideRouter(toRoutes(APP_ROUTES, { guard: false }))        // disabilita MenuGuard
```

| Opzione `layout` | Componente | Sidenav sinistra | App-switcher |
|-----------------|-----------|:---:|:---:|
| `'full'` (default) | `FullLayoutComponent` | ✓ | ✓ |
| `'right'` | `RightLayoutComponent` | — | ✓ |
| `'simple'` | `SimpleLayoutComponent` | — | — |

---

## `MenuGuard`

Guard `CanActivateChild` che verifica se la rotta corrente è tra quelle concesse dal token backend. In caso negativo reindirizza a `/forbidden`.

Comportamento:
1. Se il bootstrap non è ancora avvenuto, lo esegue prima di verificare
2. `/forbidden` e `/not-found` sono sempre consentiti (evita loop)
3. Supporta rotte con parametri dinamici (es. `/users/:id`) — confronta il path template, non l'URL concreto

---

## Generare una nuova pagina

```bash
npm run generate-page
```

Lo schematic crea il componente, il template e aggiunge automaticamente la `CoreRoute` in `app.routes.config.ts`.

```bash
# Oppure con opzioni esplicite
npm run generate-page -- --name=user-list --description="Elenco utenti" --icon=people --order=10
```

| Opzione | Obbligatorio | Descrizione |
|---------|:---:|-------------|
| `--name` | ✓ | Nome in kebab-case (es. `user-list`). Guida file, selettore e classe |
| `--description` | ✓ | Etichetta nel menu |
| `--icon` | — | Icona Material (default: `chevron_right`) |
| `--menu` | — | Mostra nel menu laterale (default: `true`) |
| `--order` | ✓ | Ordine nel menu |

---

## Generare `routes.yaml` per il backend

```bash
npm run generate-routes
# → dist/caps/ui/routes.yaml
```

Il file YAML contiene tutte le capability UI registrate, usato dal backend per il seeding iniziale dei permessi.

---

## Capability e controllo accessi

```typescript
// app.actions.config.ts (opzionale)
import type { CoreAction } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

export const APP_ACTIONS: CoreAction[] = [
  { id: 'create', description: 'Crea' },
  { id: 'edit',   description: 'Modifica' },
  { id: 'delete', description: 'Elimina' },
];
```

```typescript
// Nel componente
readonly system = inject(SystemService);

// Controlla se l'utente ha la capability "MY-APP-CREATE"
canCreate = this.system.canDo('create');

// Oppure passando un CoreAction
canCreate = this.system.canDo(APP_ACTIONS[0]);
```

Il metodo confronta `${appId}-${actionId}` in uppercase contro l'array `capabilities` ricevuto dal token.
