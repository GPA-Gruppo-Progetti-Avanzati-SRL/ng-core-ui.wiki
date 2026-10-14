# Confirm (`ConfirmService`)

> Allineata al commit [`298bd68`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/298bd686bd80e2137f6af17fe67c24c629edaa8a) di ng-core-ui.

Dialog modale di conferma basato su **`MatDialog`**. `confirm(options)` restituisce una `Promise<boolean>`: `true` se l'utente conferma, `false` se annulla, preme **Esc** o clicca sul backdrop.

> **Nessun tag da aggiungere.** Il dialog è aperto da `MatDialog`, quindi funziona in ogni layout (Full, Right, Simple o anche senza layout). `<core-confirm />` **non va messo** nei template: `ConfirmComponent` è solo il contenuto del dialog. Se presente da versioni precedenti, rimuoverlo.

---

## Utilizzo

```typescript
import { ConfirmService, ToastService } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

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

### `confirm(options: ConfirmOptions): Promise<boolean>`

| Opzione | Tipo | Default | Descrizione |
|---------|------|---------|-------------|
| `message` | `string` | — | Testo del messaggio **(obbligatorio)** |
| `isHtml` | `boolean` | `false` | Se `true`, `message` è reso come HTML sanitizzato (vedi sotto) |
| `title` | `string` | dizionario `confirm.title` (it: `'Conferma'`) | Titolo del dialog |
| `confirmLabel` | `string` | dizionario `confirm.confirm` (it: `'Conferma'`) | Etichetta bottone di conferma |
| `cancelLabel` | `string` | dizionario `confirm.cancel` (it: `'Annulla'`) | Etichetta bottone di annullamento |
| `type` | `'default' \| 'danger'` | `'default'` | `'danger'` colora il bottone di conferma in rosso |

I default delle etichette seguono la lingua (`environment.language`). Vedi → [Testi e lingua](Testi-e-Lingua).

> **Breaking:** `ConfirmService.state` e `respond()` non esistono più.

---

## Tipi

| `type` | Colore bottone conferma | Focus iniziale | Uso tipico |
|--------|------------------------|----------------|------------|
| `'default'` | Colore filled del tema | **Conferma** | Salvataggi, aggiornamenti |
| `'danger'` | Rosso (`--mat-sys-error` / `--mat-sys-on-error`) | **Annulla** (azione sicura) | Eliminazioni, operazioni irreversibili |

---

## Accessibilità e comportamento

- `role="dialog"` con `aria-labelledby` sul titolo, focus trap, ripristino del focus alla chiusura (nativi di `MatDialog`)
- **Esc** e click sul backdrop risolvono `false`
- Più richieste si **impilano**: ogni `confirm()` apre il proprio dialog e risolve la propria `Promise` (prima la seconda sovrascriveva la prima, che non si risolveva mai)
- Larghezza `24rem`, `maxWidth: 95vw`, pannello con classi `ui core-dialog`

---

## Messaggio HTML — `isHtml`

```typescript
const ok = await this.confirm.confirm({
  title:   'Elimina pratica',
  message: 'Stai per eliminare la pratica <b>2026/0042</b>.<br>L\'operazione è <i>irreversibile</i>.',
  isHtml:  true,
  type:    'danger',
});
```

Con `isHtml: true` il messaggio passa dalla **sanitizzazione standard di Angular** (`[innerHTML]`, nessun bypass): la formattazione resta (`<b>`, `<i>`, `<br>`, liste, `<a>`), mentre `<script>`, handler `on*` e attributi `style` vengono rimossi. Senza `isHtml` il markup è mostrato come testo.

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

## Vedi anche

- → [Alert](Component-Alert) — dialog informativo senza scelta (solo chiusura)
- → [Toast](Component-Toast) — notifiche non bloccanti
- → [FullLayout](Layout-Full) — nessun tag da aggiungere nel layout
