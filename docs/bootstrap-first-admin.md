# Primo amministratore

Questo passaggio si esegue una sola volta, dopo aver creato/invitato l'account del responsabile in Supabase Auth.

1. In Supabase Dashboard aprire **Authentication → Users** e creare o invitare l'indirizzo email che sarà il primo amministratore principale.
2. Aprire **SQL Editor** e incollare lo script qui sotto, sostituendo `INSERISCI_EMAIL_AMMINISTRATORE` con lo stesso indirizzo.
3. Eseguire lo script. L'account riceverà il ruolo `super_admin` e potrà poi invitare gli altri operatori dalla sezione **Impostazioni → Operatori e autorizzazioni**.

```sql
do $bootstrap$
declare
  v_user_id uuid;
  v_email text := lower(btrim('INSERISCI_EMAIL_AMMINISTRATORE'));
begin
  if v_email = '' or v_email = 'inserisci_email_amministratore' then
    raise exception 'Sostituire il segnaposto con l''email dell''amministratore.';
  end if;

  select id into v_user_id
  from auth.users
  where lower(email) = v_email and deleted_at is null
  limit 1;

  if v_user_id is null then
    raise exception 'Account non trovato: creare prima l''utente in Supabase Auth.';
  end if;

  if exists (
    select 1 from public.staff_roles
    where role_code = 'super_admin' and revoked_at is null
  ) then
    raise exception 'Un amministratore principale è già stato configurato.';
  end if;

  insert into public.staff_roles(user_id, role_code, granted_by)
  values (v_user_id, 'super_admin', v_user_id);
end;
$bootstrap$;
```

Non pubblicare questo script con un indirizzo email reale già inserito. Il file contiene soltanto un segnaposto.
