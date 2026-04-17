# SystemService

Servizio singleton (`providedIn: 'root'`) che gestisce il bootstrap dell'applicazione e mantiene lo stato globale tramite Angular signals. È il punto centrale di accesso alle informazioni sull'utente autenticato, sui permessi e sull'ambiente.

---

## Bootstrap

Il bootstrap avviene automaticamente al primo render del `MainLayoutComponent` tramite `ngOnInit`. Può essere invocato manualmente se necessario:

```typescript
readonly system = inject(SystemService);

await this.system.bootstrap();
```

La sequenza è:
1. `GET {environmentUrl}` → popola `environmentSig`
2. `GET {tokenUrl}` (con header `AppId: {appId}`) → popola `whoamiSig`, `pathsSig`, `menuTreeSig`, `appsSig`, `contextsSig`

Chiamate concorrenti riusano la stessa `Promise` (deduplicazione automatica).

---

## Segnali esposti

| Signal | Tipo | Descrizione |
|--------|------|-------------|
| `whoamiSig` | `{ user: string, roles: string[] \| null, capabilities: string[] \| null } \| null` | Utente autenticato e sue capability |
| `pathsSig` | `PathNode[] \| null` | Tutti i path consentiti ricevuti dal token |
| `menuTreeSig` | `PathNode[] \| null` | Nodi con `ismenu: true`, ordinati per `order` |
| `appsSig` | `App[] \| null` | Applicazioni disponibili nell'app-switcher |
| `sitesSig` | `Site[] \| null` | Siti disponibili |
| `environmentSig` | `Environment \| null` | Configurazione runtime dal file di ambiente |
| `environmentProperties` | `Record<string, unknown>` | Computed da `environmentSig().properties` |

---

## Metodi

### `canDo(action)`

Verifica se l'utente autenticato ha una specifica capability:

```typescript
readonly system = inject(SystemService);

// Con stringa
const puoEliminare = this.system.canDo('delete');

// Con CoreAction
const puoCreare = this.system.canDo(APP_ACTIONS.find(a => a.id === 'create')!);
```

Il confronto avviene su `${appId}-${actionId}` in uppercase contro `whoamiSig().capabilities`.

### `getEnvironmentProperty(key)`

```typescript
const apiBase = this.system.getEnvironmentProperty('apiBaseUrl') as string;
```

### `normalizePath(path)`

Normalizza un path (rimuove trailing slash, aggiunge leading slash).

---

## Uso nei componenti

```typescript
@Component({ ... })
export class MyComponent {
  readonly system = inject(SystemService);

  // Utente corrente
  readonly utente = this.system.whoamiSig;

  // Proprietà ambiente come computed
  readonly apiBase = computed(() =>
    this.system.getEnvironmentProperty('apiBaseUrl') as string
  );

  // Controllo permessi nel template
  readonly canCreate = computed(() => this.system.canDo('create'));
}
```

```html
<span>Benvenuto, {{ system.whoamiSig()?.user }}</span>

@if (canCreate()) {
  <button mat-flat-button (click)="nuovo()">Nuovo</button>
}
```

---

## Vedi anche

- → [Configurazione ambiente](Configuration) — struttura di `environment.json`
- → [Routing e permessi](Routing) — `MenuGuard`, capability e rotte
- → [MenuGuard](Service-MenuGuard)
