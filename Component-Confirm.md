# Confirm (`core-confirm`)

Dialog modale di conferma. Restituisce una `Promise<boolean>`: `true` se l'utente conferma, `false` se annulla o chiude il backdrop.

> `<core-confirm />` è già incluso in `MainLayoutComponent`. Non è necessario aggiungerlo nelle singole pagine.

---

## Utilizzo

```typescript
import { ConfirmService } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

@Component({ ... })
export class MyComponent {
  private confirm = inject(ConfirmService);
  private toast   = inject(ToastService);

  async elimina(id: string) {
    const ok = await this.confirm.confirm({
      title:        'Elimina record',
      message:      'Sei sicuro di voler eliminare questo elemento? L\'operazione è irreversibile.',
      confirmLabel: 'Elimina',
      cancelLabel:  'Annulla',
      type:         'danger',
    });

    if (ok) {
      await this.service.delete(id);
      this.toast.success('Elemento eliminato');
    }
  }
}
```

---

## API — `ConfirmService`

### `confirm(options): Promise<boolean>`

| Opzione | Tipo | Default | Descrizione |
|---------|------|---------|-------------|
| `message` | `string` | — | Testo del messaggio **(obbligatorio)** |
| `title` | `string` | `'Conferma'` | Titolo del dialog |
| `confirmLabel` | `string` | `'Conferma'` | Etichetta bottone di conferma |
| `cancelLabel` | `string` | `'Annulla'` | Etichetta bottone di annullamento |
| `type` | `'default' \| 'danger'` | `'default'` | `'danger'` colora il bottone di conferma in rosso |

---

## Tipi

| `type` | Colore bottone conferma | Uso tipico |
|--------|------------------------|------------|
| `'default'` | Colore primario del tema | Salvataggi, aggiornamenti |
| `'danger'` | Rosso (`#fee2e2` / `#7f1d1d`) | Eliminazioni, operazioni irreversibili |

---

## Esempi

### Conferma semplice

```typescript
const ok = await this.confirm.confirm({
  message: 'Vuoi procedere con il salvataggio?',
});
if (ok) { /* ... */ }
```

### Eliminazione (tipo danger)

```typescript
const ok = await this.confirm.confirm({
  title:        'Elimina utente',
  message:      `Stai per eliminare "${utente.nome}". Questa azione non può essere annullata.`,
  confirmLabel: 'Sì, elimina',
  cancelLabel:  'Annulla',
  type:         'danger',
});
```

### Con gestione dell'esito

```typescript
async archiviaOrdine(ordine: Ordine) {
  const confermato = await this.confirm.confirm({
    title:   'Archivia ordine',
    message: `L'ordine #${ordine.numero} verrà archiviato e non sarà più modificabile.`,
    confirmLabel: 'Archivia',
  });

  if (!confermato) return;

  try {
    await this.orderService.archive(ordine.id);
    this.toast.success('Ordine archiviato');
    this.table.refresh();
  } catch {
    this.toast.error('Errore durante l\'archiviazione');
  }
}
```

---

## Aggiunta manuale (layout custom)

```typescript
import { ConfirmComponent } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

@Component({
  imports: [ConfirmComponent],
  template: `
    <router-outlet />
    <core-confirm />
  `
})
```

---

## Vedi anche

- → [Alert](Component-Alert) — dialog informativo senza scelta (solo chiusura)
- → [Toast](Component-Toast) — notifiche non bloccanti
- → [MainLayout](Layout-Main) — include già `core-confirm`
