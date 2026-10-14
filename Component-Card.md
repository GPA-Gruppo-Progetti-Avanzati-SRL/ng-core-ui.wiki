# Card (`core-card`)

> Allineata al commit [`320c506`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/320c506ef9c96c1c4e9cd7e79c868f7b4498ee03) di ng-core-ui.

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
| `subtitle` | `string` | `''` | Sottotitolo descrittivo (max 3 righe, tooltip col testo completo se troncato) |
| `icon` | `string` | `'info'` | Nome icona Material |
| `buttonLabel` | `string` | dizionario `card.action` (it: `'Procedi'`, en: `'Open'`) | Etichetta del bottone azione |
| `disabled` | `boolean` | `false` | Card non interattiva (opaca, in scala di grigi, bottone disabilitato con etichetta `card.unavailable`, it: `'Non disponibile'`) |
| `disabledReason` | `string` | `''` | Tooltip mostrato sulla card disabilitata |
| `(buttonClick)` | `OutputEmitterRef<void>` | — | Emesso al click del bottone (mai quando `disabled`) |

Se `buttonLabel` non è passato l'etichetta segue la lingua (`environment.language`). Vedi → [Testi e lingua](Testi-e-Lingua).

---

## Esempi

### Dashboard con più card

```html
<div class="ui:flex ui:flex-wrap ui:gap-6 ui:p-4">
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

### Card disabilitata

```html
<core-card
  title="Fatturazione"
  subtitle="Emissione e gestione fatture"
  icon="receipt_long"
  [disabled]="!canInvoice()"
  disabledReason="Funzione non abilitata per il tuo profilo"
  (buttonClick)="navigate('/fatture')"
/>
```

### Etichetta condizionale

```typescript
private readonly system = inject(SystemService);
readonly canCreate = computed(() => this.system.canDo(ACTION_CREATE));
```

```html
<core-card
  title="Nuovo ordine"
  icon="add_shopping_cart"
  [buttonLabel]="canCreate() ? 'Crea' : 'Visualizza'"
  (buttonClick)="canCreate() ? openCreate() : openList()"
/>
```
