# SimpleLayoutComponent

Shell minimale con sola toolbar. Da usare per pagine che non richiedono navigazione laterale (login, wizard, pagine pubbliche).

---

## Utilizzo

```typescript
// app.config.ts
provideRouter(toRoutes(APP_ROUTES, { layout: 'simple' }))
```

---

## Stato del bootstrap

Come `MainLayoutComponent`, legge `layoutState` da `SystemService` senza avviare il bootstrap né mantenere stato locale:

| Stato | Visualizzazione |
|-------|----------------|
| `loading` | `<core-loading-overlay />` |
| `ready` | Toolbar + content |
| `error` | `<page-error />` — pagina di errore inline |

---

## Differenze rispetto a MainLayout

| Funzionalità | MainLayout | SimpleLayout |
|-------------|:---------:|:------------:|
| Sidenav con menu | ✓ | — |
| Toolbar con titolo | ✓ | ✓ |
| App-switcher | ✓ | — |
| Nome utente / Logout | ✓ | ✓ |
| `core-toast` integrato | ✓ | — |
| `core-confirm` integrato | ✓ | — |
| `core-alert` integrato | ✓ | — |

Con `SimpleLayoutComponent` aggiungere manualmente i componenti overlay se necessari:

```html
<core-toast />
<core-confirm />
<core-alert />
```

---

## Vedi anche

- → [MainLayout](Layout-Main) — layout completo con sidenav
