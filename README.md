# Polisportiva Manager

Applicazione web indipendente per la gestione associativa e dei tesseramenti della Polisportiva Sant'Albino Terme.

## Architettura
- **Frontend:** HTML, CSS e JavaScript statici, pubblicati gratuitamente con GitHub Pages.
- **Backend:** progetto Supabase autonomo `aaniqhmdmhvuiwfqyiya` (PostgreSQL, Auth e funzioni RPC).
- **Separazione:** questo progetto non modifica né condivide il database di SANTALive. L'integrazione futura è prevista tramite API e identità predisposte, senza accoppiamento diretto dei database.

## Stato attuale
- Portale di accesso con Supabase Auth.
- Portale pubblico per richieste di ammissione, con controlli server-side su stagione, attività, codice fiscale, informative privacy, quota e modalità di pagamento.
- Richieste collegate alle attività scelte e preventivo quota con importo e metodo di pagamento storicizzati al momento dell’invio.
- Procedura di ammissione e rigetto subordinata alla decisione del Consiglio Direttivo, con riferimenti di verbale, registro soci, numero socio, iscrizione alle attività e generazione della posizione di pagamento.
- Dashboard amministrativa responsive con panoramica, anagrafica soci, domande, pagamenti, documenti e impostazioni.
- Elenchi e indicatori collegati al database e filtrati dalle policy RLS.
- Consultazione delle configurazioni pubbliche: stagioni aperte, attività, tipologie di quota e modalità di pagamento.
- Verifica del ruolo dell'account autenticato tramite RPC dedicata.
- Nessuna anagrafica reale o dato personale inserito.
- Le funzioni di modifica, ammissione, incasso e invito socio non sono ancora abilitate nell'interfaccia; l'unica procedura di ammissione già predisposta richiede il ruolo specifico di verbalizzazione della decisione del Consiglio Direttivo.

**Non utilizzare ancora il portale per iscrizioni o pagamenti reali.** Prima dell'apertura occorrono i flussi pubblici di domanda, le procedure amministrative complete, i documenti privacy aggiornati, i test end-to-end con dati fittizi e la configurazione dei ruoli autorizzati.

## Sicurezza
- RLS attiva su tutte le 35 tabelle applicative.
- Ruoli `anon` e `authenticated` senza privilegi diretti di inserimento, modifica, eliminazione o TRUNCATE sulle tabelle applicative.
- `anon` può leggere soltanto le 10 tabelle con contenuti pubblici; `authenticated` può leggere le tabelle applicative, sempre filtrate da RLS.
- Le scritture passano da RPC server-side con controlli espliciti del ruolo e audit.
- Il modulo pubblico non può inserire direttamente record: invia la domanda tramite RPC dedicata, con controllo honeypot, chiave idempotente, limite di invii per email e validazione del codice fiscale (struttura e carattere di controllo).
- Le ammissioni e i rigetti sono registrati soltanto dal ruolo `board_decision_recorder`; la segreteria può gestire la pratica ma non sostituire la delibera del Consiglio Direttivo.
- Lo schema `private` non è esposto ai client.
- Le funzioni RPC sensibili sono `SECURITY DEFINER` intenzionali: derivano l'identità da `auth.uid()`, verificano i ruoli richiesti e non si fidano dell'identificativo attore inviato dal client.
- `account_invitation_jobs` resta senza policy RLS e accessibile solo al backend tramite `service_role`.
- Le chiavi publishable possono essere incluse nel frontend; non inserire mai service-role key, password, token privati o dati personali nel repository.

Il controllo automatico segnala alcune RPC amministrative `SECURITY DEFINER`: sono intenzionali, hanno `search_path` vuoto e verificano l’identità derivata da `auth.uid()` e il ruolo richiesto prima di modificare dati. La tabella `account_invitation_jobs` resta senza policy RLS per essere accessibile esclusivamente dal backend. Questi avvisi richiedono comunque revisione periodica e test applicativi.

## Pubblicazione GitHub Pages
Configurazione: **Settings → Pages → Build and deployment → Deploy from a branch**, branch `main`, cartella `/ (root)`.

URL:
https://asdsantalbinocalcio1986-lang.github.io/polisportiva-manager/

Ogni aggiornamento su `main` avvia automaticamente la pubblicazione.


## Moduli realizzati
- Portale pubblico per domande di ammissione, collegato a RPC server-side con validazione, chiave idempotente e limite di invii.
- Richiesta di attività sportive, quota associativa e modalità di pagamento; prezzo e descrizione vengono fotografati sulla domanda.
- Decisione di ammissione/rigetto riservata al ruolo `board_decision_recorder`, con riferimento al verbale del Consiglio Direttivo.
- In caso di ammissione: numero socio, registro, iscrizione stagionale, attività richieste e posizione di pagamento.
- Registrazione degli incassi, ricevute numerate e tessera digitale attivata solo a saldo verificato.
- Area personale socio con dati, tessera, pagamenti, ricevute, documenti e attività.
- Coda inviti e Edge Function protetta da JWT per inviare gli inviti ai soci ammessi.
- Pannello segreteria per configurare stagioni, attività, categorie, aree, quote/prezzi, modalità di pagamento e informative privacy.
- Storage separato per documenti pubblici, documenti privati e ricevute, con policy distinte.

## Apertura del portale pubblico
Il modulo di iscrizione resta automaticamente disabilitato finché non sono configurati una stagione aperta, attività, tariffe, modalità di pagamento e informative ufficiali per adulti e minorenni, entrambe caricate in PDF nel bucket pubblico dedicato.

**Non utilizzare ancora il portale per iscrizioni o pagamenti reali.** Prima dell'apertura occorrono test end-to-end con dati fittizi, configurazione dei ruoli autorizzati e verifica del provider email e degli URL di reindirizzamento Supabase per gli inviti.


## Calcolo del codice fiscale
Il portale usa un dataset pubblico dei comuni italiani per suggerire il codice catastale e calcolare il codice fiscale nel browser. Dataset `RP92/comuni-italiani`, versione fissata al commit `e0df3f548dc8ef94e0d30fba69bb5344858ab26f`; dati rilasciati con licenza CC BY 4.0 e attribuiti a ISTAT e alle fonti indicate dal progetto. Il calcolo è un ausilio: il server verifica struttura, carattere di controllo e coerenza di anno, mese, giorno e sesso; la segreteria deve comunque verificare la corrispondenza con il documento ufficiale.


## Rinnovi e documenti
- Il socio adulto autenticato può presentare una richiesta di rinnovo con dati anagrafici già associati al proprio profilo, attività, quota, modalità di pagamento e nuova presa visione dell'informativa.
- La segreteria approva i rinnovi; le nuove ammissioni restano invece riservate alla deliberazione del Consiglio Direttivo.
- I soci possono caricare documenti personali in uno spazio privato; la segreteria li verifica e registra l'esito.
- I rinnovi dei minorenni richiedono il flusso del genitore/tutore, da completare con la gestione dei profili familiari.


Per tutela dei minori, l'invito automatico dell'area personale è attualmente limitato ai soci maggiorenni. Le richieste dei minori registrano il genitore/tutore e i relativi consensi, ma l'accesso familiare multi-socio deve essere completato prima di inviare inviti a un indirizzo condiviso.
