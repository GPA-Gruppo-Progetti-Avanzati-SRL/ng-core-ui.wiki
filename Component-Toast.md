# Toast (`core-toast`)

> Allineata al commit [`320c506`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/320c506ef9c96c1c4e9cd7e79c868f7b4498ee03) di ng-core-ui.

Notifiche non bloccanti mostrate in alto, centrate orizzontalmente. Scompaiono automaticamente dopo un timeout. Colori semantici fissi indipendenti dal tema attivo. Il contenitore usa la Popover API (top layer), quindi resta visibile anche sopra i dialog Material.

> `<core-toast />` è già incluso in `FullLayoutComponent`, `RightLayoutComponent` e `SimpleLayoutComponent`. Non è necessario aggiungerlo nelle singole pagine.

---

## Utilizzo

Iniettare `ToastService` nel componente e chiamare i metodi:

```typescript
import { ToastService } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

@Component({ ... })
export class MyComponent {
  private toast = inject(ToastService);

  salva() {
    this.service.save().subscribe({
      next: () => this.toast.success('Salvataggio completato'),
      error: () => this.toast.error('Errore durante il salvataggio'),
    });
  }
}
```

---

## API — `ToastService`

| Metodo | Durata default | Colore | Descrizione |
|--------|:-------------:|--------|-------------|
| `success(message, duration?, isHtml?)` | 3000 ms | Verde | Operazione completata con successo |
| `error(message, duration?, isHtml?)` | 5000 ms | Rosso | Errore o fallimento |
| `info(message, duration?, isHtml?)` | 3000 ms | Blu | Informazione neutrale |
| `warning(message, duration?, isHtml?)` | 4000 ms | Giallo | Avviso non bloccante |
| `dismiss(id)` | — | — | Chiude un toast |
| `messages` | — | — | `Signal<ToastMessage[]>` con i toast correnti |

Il parametro `duration` è in millisecondi; con `-1` il toast resta finché l'utente non lo chiude. Ogni toast ha un bottone di chiusura.

---

## Messaggi HTML — `isHtml`

```typescript
this.toast.error('<b>Errore</b> nel salvataggio.<br>Controlla i campi evidenziati.', 6000, true);
```

Con `isHtml = true` il messaggio passa dalla **sanitizzazione standard di Angular** (nessun `bypassSecurityTrustHtml`): la formattazione (`<b>`, `<br>`, `<a>`, …) resta, mentre script, handler `on*` e attributi `style` vengono rimossi.

> **Breaking a runtime:** i toast HTML perdono gli attributi `style` e qualsiasi script.

---

## Accessibilità

- Il contenitore ha `role="status"` e `aria-live="polite"`: gli screen reader annunciano i nuovi toast senza interrompere
- Il bottone di chiusura ha `aria-label` dal dizionario (it: "Chiudi notifica")
- Le icone sono `aria-hidden`

---

## Esempi

```typescript
// Durata standard
this.toast.success('Utente creato con successo');
this.toast.error('Connessione al server non riuscita');
this.toast.info('Nessuna modifica da salvare');
this.toast.warning('Sessione in scadenza tra 5 minuti');

// Durata personalizzata
this.toast.error('Errore critico — contatta il supporto', 10000);
this.toast.success('Importazione completata', 1500);

// Persistente (chiusura manuale)
this.toast.warning('Modalità sola lettura attiva', -1);
```

---

## Aggiunta manuale (layout custom)

Se non si usa uno dei layout della libreria (es. `toRoutes` non usato), aggiungere il componente nel template root:

```typescript
import { ToastComponent } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

@Component({
  imports: [ToastComponent],
  template: `
    <router-outlet />
    <core-toast />
  `
})
```

---

## Vedi anche

- → [Confirm](Component-Confirm) — dialog modale con risposta booleana
- → [Alert](Component-Alert) — dialog informativo modale
- → [FullLayout](Layout-Full) — include già `core-toast`
