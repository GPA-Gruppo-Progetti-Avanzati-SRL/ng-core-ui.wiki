# Routing e permessi

> Allineata al commit [`320c506`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/320c506ef9c96c1c4e9cd7e79c868f7b4498ee03) di ng-core-ui.

## Struttura delle rotte

Le rotte si dichiarano come array `CoreRoute[]` in `src/app/app.routes.config.ts` e vengono passate a `toRoutes()` in `app.config.ts`.

```typescript
// app.routes.config.ts
import type { CoreRoute } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

export const APP_ROUTES: CoreRoute[] = [
  {
    id:          'cap:my-app:ui:home',
    endpoint:    '',
    name:        'Home',
    description: 'Pagina iniziale',
    icon:        'home',
    menu:        true,
    order:       0,
    loadComponent: () =>
      import('./pages/home/home.component').then(m => m.HomeComponent),
  },
  {
    id:          'cap:my-app:ui:users',
    endpoint:    'users',
    name:        'Utenti',
    description: 'Anagrafica utenti',
    icon:        'people',
    menu:        true,
    order:       10,
    loadComponent: () =>
      import('./pages/users/users.component').then(m => m.UsersComponent),
  },
  {
    id:          'cap:my-app:ui:user-detail',
    endpoint:    'users/:id',
    name:        'Dettaglio utente',
    menu:        false,       // non appare nel menu laterale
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

`CoreRoute` estende `CoreRouteBase` (la parte serializzabile usata dai generatori ACL) con `loadComponent`.

| Campo | Tipo | Obbligatorio | Descrizione |
|-------|------|:---:|-------------|
| `id` | `string` | ✓ | Identificativo capability nel formato `cap:<appId>:ui:<page>` |
| `endpoint` | `string` | — | Path Angular relativo al layout (supporta parametri `:id`). `''` o assente = root |
| `name` | `string` | — | Etichetta nel menu laterale e titolo della card nella home (fallback: `id`) |
| `description` | `string` | — | Descrizione estesa (sottotitolo delle card nella home) |
| `icon` | `string` | — | Nome icona Material (default nel menu: `chevron_right`) |
| `menu` | `boolean` | — | Se `true`, la rotta appare nel menu laterale |
| `order` | `number` | — | Ordine di visualizzazione nel menu (a parità, ordine per `id`) |
| `loadComponent` | `() => Promise<Type>` | ✓ | Lazy import del componente pagina |

> Il menu laterale e la home non leggono `APP_ROUTES` ma i `paths` restituiti dal token backend (seminati dai generatori ACL): `name`, `icon`, `order`, `menu` vanno quindi rigenerati e caricati nel backend quando cambiano.

### Convenzione ID

```
cap:<appId>:ui:<pageName>        # pagine
cap:<appId>:action:<actionName>  # azioni (APP_ACTIONS)
```

- `appId` deve coincidere con il campo `appId` in `environment.json` (i generatori ACL usano il nome progetto di `angular.json`, sovrascrivibile con `--app-id=`)
- `pageName` è il nome della pagina in kebab-case

---

## `toRoutes()`

La funzione `toRoutes(routes, options?)` avvolge tutte le rotte nel layout scelto, applica `MenuGuard` come `canActivateChild` e aggiunge le rotte di servizio `error`, `forbidden` e `**` (404).

```typescript
provideRouter(toRoutes(APP_ROUTES))                          // default: 'full'
provideRouter(toRoutes(APP_ROUTES, { layout: 'right' }))    // toolbar + app-switcher, no sidenav
provideRouter(toRoutes(APP_ROUTES, { layout: 'simple' }))   // solo toolbar
provideRouter(toRoutes(APP_ROUTES, { guard: false }))        // disabilita MenuGuard
```

### `CoreRoutesOptions`

| Opzione | Tipo | Default | Descrizione |
|---------|------|---------|-------------|
| `layout` | `'full' \| 'right' \| 'simple'` | `'full'` | Layout che contiene le rotte |
| `guard` | `boolean` | `true` | Applica `MenuGuard` come `canActivateChild` |

| Opzione `layout` | Componente | Selettore | Sidenav sinistra | App-switcher |
|-----------------|-----------|-----------|:---:|:---:|
| `'full'` (default) | `FullLayoutComponent` | `core-full-layout` | ✓ | ✓ |
| `'right'` | `RightLayoutComponent` | `core-right-layout` | — | ✓ |
| `'simple'` | `SimpleLayoutComponent` | `core-simple-layout` | — | — |

Struttura generata:

```typescript
[{
  path: '',
  component: FullLayoutComponent,          // o Right/Simple
  canActivateChild: [MenuGuard],           // se guard !== false
  children: [
    ...APP_ROUTES.map(r => ({ path: r.endpoint ?? '', loadComponent: r.loadComponent })),
    { path: 'error',     component: ErrorPage },
    { path: 'forbidden', component: ForbiddenPage },
    { path: '**',        component: NotFoundPage },
  ],
}]
```

---

## `MenuGuard`

Guard `CanActivateChild` che verifica se la rotta corrente è tra quelle concesse dal token backend. In sintesi:

1. `/forbidden`, `/not-found` e `/error` sono sempre consentiti (evita loop)
2. La rotta `**` è sempre consentita: un URL inesistente mostra `NotFoundPage` (404 vero), non `/forbidden`
3. Attende la `Promise` del bootstrap già avviata da `provideGPAUICore()`
4. Bootstrap fallito → lascia passare: il layout mostra la pagina di errore all'URL richiesto (niente redirect a `/error`)
5. Supporta rotte con parametri dinamici (es. `/users/:id`) — confronta anche il path template, non solo l'URL concreto
6. Non consentito → redirect `/forbidden`

Vedi → [MenuGuard](Service-MenuGuard) per i dettagli.

---

## Generare una nuova pagina

```bash
npm run generate-page
```

Lo schematic (`ng generate @gpa-gruppo-progetti-avanzati-srl/ng-core-ui:page`) crea il componente, il template e aggiunge automaticamente la `CoreRoute` in `app.routes.config.ts` (prima della `];` finale).

```bash
# Oppure con opzioni esplicite (l'id può essere anche il primo argomento posizionale)
npm run generate-page -- user-list --name="Lista utenti" --description="Elenco utenti" --icon=people --order=10
```

| Opzione | Obbligatorio | Descrizione |
|---------|:---:|-------------|
| `--id` (o 1° argomento) | ✓ (richiesto in modo interattivo) | Id della pagina in kebab-case (es. `user-list`). Determina `endpoint`, nomi file, selettore e classe |
| `--name` | ✓ | Nome leggibile, usato come label nel menu (`name`) |
| `--description` | ✓ | Descrizione della pagina, visibile nelle card della home |
| `--icon` | — | Icona Material (default: `chevron_right`) |
| `--menu` | — | Mostra nel menu laterale (default: `true`) |
| `--order` | ✓ | Ordine nel menu |

Rotta generata: `{ id: 'cap:<progetto>:ui:<id>', endpoint: '<id>', name, description, icon, menu, order, loadComponent }`.

---

## Generare un'azione

```bash
npm run generate-action -- save-document --description="Salva documento"
```

Lo schematic `action` aggiunge una costante `CoreAction` con id `cap:<progetto>:action:<id>` in `src/app/app.actions.config.ts` e la inserisce nell'array `APP_ACTIONS`. Il file deve esistere (lo crea `ng add`).

---

## Generatori ACL per il backend

`ng add` aggiunge tre script che leggono `APP_ROUTES` (e, se il file esiste, `APP_ACTIONS`) dall'app e scrivono il seed delle capability in `dist/caps/ui/`:

| Script | Output | Formato |
|--------|--------|---------|
| `npm run generate-acl` | `dist/caps/ui/routes.yaml` | YAML con `cap_defs` + `cap_groups` (gruppo `grp:<appId>:ALL`) |
| `npm run generate-mongo` | `dist/caps/ui/acl.mongo.js` | Script `replaceOne` upsert sulla collection `acl` |
| `npm run generate-sql` | `dist/caps/ui/acl.sql` | `INSERT … ON CONFLICT` (PostgreSQL, default) o `MERGE` (Oracle con `--dialect=oracle`) sulle tabelle `opem_acl_cap_def`, `opem_acl_cap_group`, `opem_acl_cap_group_def` |

```bash
npm run generate-acl
npm run generate-acl -- --app-id=my-app          # appId diverso dal nome progetto
npm run generate-sql -- --dialect=oracle
```

Comportamento comune:

- **`appId`**: per default è il nome del progetto in `angular.json`; con `--app-id=<id>` si allinea all'`appId` di `environment.json` quando i due differiscono.
- **Descrizione del gruppo**: da `description` del `package.json` dell'app (scritta da `ng add --description`).
- **`app.actions.config.ts`**: è opzionale (se manca le action vengono saltate), ma se esiste e contiene errori (sintassi, import rotti) o non esporta un array `APP_ACTIONS` la generazione **si ferma con un errore** invece di produrre un'ACL senza action.
- **YAML sempre valido**: gli scalari passano da `JSON.stringify`, quindi descrizioni con `"` o `:` non rompono più `routes.yaml`.
- Id duplicati tra rotte e azioni fermano la generazione con un errore che li elenca.

Le stesse funzioni sono esportate per script custom: `toRoutesList`, `toRoutesYaml`, `toRoutesMongo`, `toRoutesSql(routes, actions?, appId?, appDescription?, dialect?)`.

---

## Capability e controllo accessi

```typescript
// app.actions.config.ts (opzionale, creato da ng add)
import type { CoreAction } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

export const ACTION_CREATE: CoreAction = { id: 'cap:my-app:action:create', description: 'Crea' };
export const ACTION_DELETE: CoreAction = { id: 'cap:my-app:action:delete', description: 'Elimina' };

export const APP_ACTIONS: CoreAction[] = [ACTION_CREATE, ACTION_DELETE];
```

```typescript
// Nel componente
readonly system = inject(SystemService);

// Passando un CoreAction
readonly canCreate = computed(() => this.system.canDo(ACTION_CREATE));

// Oppure passando direttamente l'id della capability
readonly canDelete = computed(() => this.system.canDo('cap:my-app:action:delete'));
```

`canDo()` verifica che l'id (stringa o `action.id`) sia presente **così com'è** nell'array `capabilities` ricevuto dal token. Non applica prefissi né conversioni di maiuscole.
