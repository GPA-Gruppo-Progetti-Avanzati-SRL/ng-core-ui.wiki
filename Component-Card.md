# Card (`core-card`)

Card con icona Material, titolo, sottotitolo opzionale e bottone azione. Utile per dashboard, selezione sezioni, o pagine home.

---

## Utilizzo

```typescript
import { CardComponent } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

@Component({
  imports: [CardComponent],
  ...
})
```

```html
<core-card
  title="Gestione utenti"
  subtitle="Visualizza e modifica gli utenti del sistema"
  icon="people"
  buttonLabel="Apri"
  (buttonClick)="router.navigate(['/users'])"
/>
```

---

## API

| Input / Output | Tipo | Default | Descrizione |
|----------------|------|---------|-------------|
| `title` | `string` | `''` | Titolo principale della card |
| `subtitle` | `string` | `''` | Sottotitolo descrittivo (opzionale) |
| `icon` | `string` | `'info'` | Nome icona Material |
| `buttonLabel` | `string` | `'Procedi'` | Etichetta del bottone azione |
| `(buttonClick)` | `EventEmitter<void>` | — | Emesso al click del bottone |

---

## Esempi

### Dashboard con più card

```html
<div class="grid grid-cols-1 md:grid-cols-3 gap-4 p-4">
  <core-card
    title="Ordini"
    subtitle="Gestione degli ordini attivi"
    icon="shopping_cart"
    buttonLabel="Vai agli ordini"
    (buttonClick)="navigate('/orders')"
  />
  <core-card
    title="Utenti"
    subtitle="Anagrafica utenti"
    icon="people"
    buttonLabel="Gestisci"
    (buttonClick)="navigate('/users')"
  />
  <core-card
    title="Report"
    subtitle="Statistiche e report"
    icon="bar_chart"
    buttonLabel="Visualizza"
    (buttonClick)="navigate('/reports')"
  />
</div>
```

### Con visibilità condizionale del bottone

```typescript
canCreate = inject(SystemService).canDo('create');
```

```html
<core-card
  title="Nuovo ordine"
  icon="add_shopping_cart"
  [buttonLabel]="canCreate ? 'Crea' : 'Visualizza'"
  (buttonClick)="canCreate ? openCreate() : openList()"
/>
```
