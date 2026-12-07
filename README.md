# Polisportiva Manager

Applicazione web indipendente per la gestione associativa e dei tesseramenti della Polisportiva Sant'Albino Terme.

## Architettura
- **Frontend:** sito statico HTML/CSS/JavaScript, pubblicabile gratuitamente con GitHub Pages.
- **Backend:** progetto Supabase autonomo `aaniqhmdmhvuiwfqyiya` (PostgreSQL, Auth e future Edge Functions).
- **Separazione:** questo progetto non modifica né condivide il database di SANTALive. L'integrazione con SANTALive è prevista in una fase successiva tramite API e identità predisposte.

## Stato attuale
Questa prima pubblicazione contiene esclusivamente la schermata di accesso e una dashboard dimostrativa. I moduli gestionali non sono ancora operativi.

**Non inserire dati personali o reali, non usare questo portale per iscrizioni o pagamenti.** Prima dell'apertura serviranno audit di sicurezza/RLS, verifica delle procedure di ammissione previste dallo Statuto, implementazione dei flussi, test con dati fittizi e verifica privacy.

## Pubblicazione GitHub Pages
Aprire **Settings → Pages → Build and deployment → Deploy from a branch**, selezionare:
- Branch: `main`
- Folder: `/ (root)`

Salvare. Il sito sarà pubblicato all'indirizzo:
`https://asdsantalbinocalcio1986-lang.github.io/polisportiva-manager/`

La pubblicazione può richiedere alcuni minuti.

## Sicurezza
Il frontend usa una publishable key Supabase destinata all'uso pubblico nel client. Non inserire mai in questo repository service-role key, password, token privati o dati personali.
