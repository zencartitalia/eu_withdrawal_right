# EU Withdrawal Right / Diritto di Recesso per Zen Cart 1.5.8

Versione: 1.0.3

Plugin MVP per aggiungere a Zen Cart 1.5.8 una funzione online di richiesta recesso, pensata per adeguare il negozio al flusso richiesto dalla Direttiva (UE) 2023/2673 e alla disciplina italiana del diritto di recesso.

Non sostituisce la revisione legale dei testi e delle eccezioni applicabili al singolo negozio.

## Credits

Realizzato da Roberto Rubellini | Proteina CReativa srl (r.rubellini@proteinacreativa.com) in collaborazione con Sandro Carnel | Opzione.com (sandro@opzione.com).

## Licenza

Distribuito con licenza GPL-2.0-or-later. Vedere `LICENSE.md`.

## Cosa include

- Pagina cliente `index.php?main_page=eu_withdrawal_request`
- Pagina informativa `index.php?main_page=eu_withdrawal_info` collegabile dal footer
- Form di richiesta recesso collegabile dal dettaglio ordine
- Snippet per aggiungere il link al diritto di recesso nella mail di conferma ordine
- Registrazione richiesta in tabella dedicata
- Email automatica al cliente
- Email automatica al merchant
- Pagina admin `eu_withdrawal_requests.php`
- Stati richiesta configurabili lato admin
- SQL install/uninstall
- Cartella `override` con la modifica template da applicare al dettaglio ordine

## Installazione

1. Copiare il contenuto di `catalog_files` nella root del negozio Zen Cart.
2. Rinominare la cartella `YOUR_ADMIN` con il nome reale della cartella admin del negozio.
3. Eseguire `sql/install.sql` da Admin > Tools > Install SQL Patches.
4. Applicare le modifiche presenti in `override/`:
   - dettaglio ordine cliente;
   - footer;
   - email conferma ordine.
5. Verificare da Admin > Tools > Admin Page Registration che la voce `EU Withdrawal Requests` sia presente.
6. Se il negozio usa un prefisso tabelle personalizzato, verificare che lo strumento SQL Patch di Zen Cart abbia applicato il prefisso anche alla tabella `eu_withdrawal_requests`.

## Configurazione

Dopo l'installazione, in Admin > Configuration > EU Withdrawal Right:

- abilitare/disabilitare il modulo;
- impostare i giorni utili per il recesso;
- scegliere gli stati ordine ammessi;
- impostare l'email merchant;
- configurare lo stato ordine opzionale da applicare quando arriva una richiesta.

## Note sugli override

La cartella `override` non va copiata automaticamente cosi com'e. Contiene la modifica da integrare nel template del tema attivo. Se il negozio usa un template custom, applicare lo snippet al file custom.

## Limiti MVP

- Non esegue rimborsi automatici.
- Non modifica automaticamente magazzino o resi.
- Non gestisce allegati PDF.
- Non include token per ordini guest; il flusso base richiede login cliente.

## Changelog

### 1.0.3 - 2026-06-16

- Aggiornati termini di Licenza

### 1.0.2 - 2026-06-16

- Aggiunta integrazione footer e snippet email ordine.

### 1.0.1 - 2026-06-16

- Corretto inserimento database per compatibilita Zen Cart 1.5.8: rimosso uso non compatibile di zen_db_perform() con array strutturati.
