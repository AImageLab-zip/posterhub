# PosterHub 2.0 — Refactoring di organizzazioni, gruppi e coda

> Documento di design, non ancora implementato. Raccoglie le decisioni prese finora; in fondo ci sono
> i punti ancora aperti, quelli rimandati e quelli emersi alla ripresa (§17).
> Riferimenti al codice: percorsi relativi a questo repo, stato del branch `production` a ottobre 2026
> (`e3f0830`; i numeri di riga possono spostarsi).
>
> Storia: scritto il 2026-10-19 da note e discussioni del 5–19 ottobre, aggiornato l'ultima volta il
> 2026-10-20 (00:51) come file fuori dal repo (`services-host:/srv/services/services/posterhub/dev-gcasari/`).
> Dal 2026-11-28 vive qui, nel branch `v2`: aggiornarlo qui man mano che il piano cambia.

## 1. Perché

Problemi del modello attuale:

- I gruppi non si vedono tra loro: un paper utile a più gruppi resta confinato, o va classificato a mano in ciascuno.
- La classificazione manuale per gruppo all'upload è vincolante e lenta.
- "Gestore gruppi" è un ruolo **globale** unico (`GestoreGruppi`, [access.py](../bot_engine/access.py)) che gestisce tutti i gruppi: è un collo di bottiglia.
- Le categorie sono di fatto inutili: vengono ricalcolate dai subfield a ogni salvataggio ([models.py:327](../bot_engine/models.py#L327)), quindi quella scelta a mano viene sovrascritta.
- I tag "AI" non vengono mai generati (il merge in [views.py:893](../bot_engine/views.py#L893) riceve sempre una lista vuota).
- Le note sono un unico campo condiviso per poster: né personali né collaborative.

Obiettivo: visibilità di tutta l'organizzazione in sola lettura, modifica limitata ai gruppi, classificazione
automatica con conferma umana, gruppi gestiti in autonomia dagli utenti, note sostituite da commenti.

## 2. Concetti

| Concetto | Definizione |
|---|---|
| **Organizzazione** | Insieme di utenti, idealmente un laboratorio. È *self-contained*: ogni poster appartiene a **una sola** organizzazione ed è visibile solo al suo interno. Un utente può far parte di più organizzazioni. Solo i superuser creano organizzazioni. |
| **Gruppo** | Topic di ricerca comune su cui collaborano più persone. Appartiene a **una sola** organizzazione. Chiunque può crearne uno e ne diventa il **gestore**. Ha un nome e dei research interest, usati per la classificazione e il why useful. L'elenco dei gruppi è pubblico nell'organizzazione. |
| **Utente** | Membro di una o più organizzazioni e di zero o più gruppi in esse. |
| **Bucket comune** | I poster salvati senza nessun gruppo. Appartiene all'organizzazione ed è modificabile da chiunque in essa. Non è una pagina a sé: i suoi poster compaiono nella vista organizzazione della dashboard. |
| **Dashboard** | Una sola pagina, con la struttura attuale e due viste selezionabili con uno switch: **"I miei gruppi"** (default), con solo i poster dei propri gruppi, e **"Organizzazione"**, con un unico elenco di tutti i poster dell'organizzazione (miei, dei gruppi altrui e del bucket). Filtri e resto restano simili a oggi. |
| **Coda** | Inbox personale: poster caricati da me o inviati a me, da revisionare. Lo stato vive sulla coppia (poster, destinatario), non sul poster. |
| **Commento** | Una nota per utente per poster, visibile a tutta l'organizzazione. Sostituisce le note attuali. |

## 3. Ruoli e permessi

Un utente membro di un gruppo a cui appartiene un poster ottiene i permessi di modifica sul **contenuto** del poster
(i campi condivisi, §8) e sul **why useful di quel gruppo**.

| | Poster di gruppi altrui | Poster nel bucket | Poster dei miei gruppi | Research interest / membri del gruppo |
|---|---|---|---|---|
| Membro dell'organizzazione | lettura, commento, aggiungi ai miei gruppi, inoltro | modifica del contenuto, commento, aggiungi ai miei gruppi, inoltro | — | — |
| Membro del gruppo | (come sopra) | (come sopra) | modifica del contenuto e del why useful del proprio gruppo, commento, rimozione/eliminazione (§10), inoltro | — |
| Gestore del gruppo | (come sopra) | (come sopra) | (come sopra) | modifica interest, aggiungi/rimuovi membri, trasferisci la gestione |
| Admin di organizzazione | tutto | tutto | tutto | tutto, su tutti i gruppi dell'org; invita utenti nell'org |
| Superuser | tutto | tutto | tutto | crea organizzazioni |

Regole:

- Il gestore non può lasciare il gruppo senza prima trasferire la gestione. L'admin di organizzazione fa da riserva (es. account del gestore rimosso).
- Utenti esterni: devono essere già registrati sulla piattaforma (primo login SSO); vengono invitati prima nell'organizzazione (da un admin di org), poi nel gruppo.
- Utente senza organizzazione: vede solo il messaggio *"Contatta il tuo supervisor per essere inserito nella sua organizzazione; per problemi tecnici contatta gli admin."*
- Le modifiche ai campi condivisi vanno nel log attività (chi ha cambiato cosa).
- Modifiche concorrenti allo stesso poster (caso raro, es. lo stesso poster in più code): vince l'ultima modifica.

## 4. Ciclo di vita di un poster

```
upload (scelta organizzazione) ──► analisi metadati ──► classificazione sui gruppi dell'utente
        ──► CODA dell'utente ──┬─► assegna a gruppi ──────────┐
                               ├─► lascia nel bucket comune ───┼─► SALVATO (entra nell'organizzazione)
                               ├─► inoltra a 1+ persone ──► code dei destinatari (riclassificato sui loro gruppi)
                               └─► elimina definitivamente
```

- **Un poster entra nell'organizzazione solo quando qualcuno lo salva** (in un gruppo o nel bucket). Prima è visibile solo a chi lo ha in coda.
- In coda l'utente verifica e corregge i metadati estratti, scrive il proprio commento, conferma, rimuove o aggiunge gruppi. **L'approvazione vale per gruppi e metadati**, quindi l'attuale `validation_status` (approved/pending/rejected) sparisce.
- **Inoltro**: a una o più persone dell'organizzazione, con un messaggio opzionale. Possibile sia dalla coda sia dalla pagina del singolo poster (anche dopo il salvataggio). In ogni coda di destinazione si rifà la classificazione sui gruppi del destinatario, che può aggiungere i propri gruppi, lasciarlo nel bucket o scartarlo.
- **Regola di eliminazione**: un poster viene eliminato **solo se nessuno l'ha mai salvato e tutte le code in cui si trova lo hanno scartato**.
  - Se il mittente l'aveva già salvato, lo scarto del destinatario è solo un rifiuto dell'invio e il poster resta dov'è.
  - Con più destinatari il poster resta in sospeso finché c'è almeno una coda aperta; basta che uno lo salvi perché sia salvo.
  - Il mittente riceve una notifica nel web quando un destinatario scarta un poster che lui non aveva salvato ("Mario ha scartato il poster X"), così può ricaricarlo se era un errore.
- Nessuna scadenza: un poster su cui nessuno agisce resta in coda.

## 5. Classificazione LLM

- Solo sui **gruppi dell'utente** che ha il poster in coda (chi carica o chi riceve), mai su tutti i gruppi dell'organizzazione: con tanti gruppi piccoli e sovrapposti la classificazione peggiora.
- **Punteggio indipendente per gruppo** (1–10) sui research interest del gruppo, oppure sul solo nome se non ne ha. Non "scegli dalla lista". "Nessun gruppo" equivale a nessun gruppo sopra soglia.
- Soglia iniziale **> 7**: i gruppi sopra soglia diventano gruppi "provvisori" proposti in coda.
- **Salvare il punteggio** per ogni coppia (poster, gruppo): serve a calibrare la soglia e a scegliere quale why useful mostrare.
- **Una sola chiamata** per poster per coda, che restituisce `{gruppo: punteggio}` e, nella stessa risposta, il why useful dei gruppi sopra soglia. Stima: circa 1.000–1.500 token in input e 150–250 in output, quindi meno della chiamata vision di estrazione (da verificare sul listino attuale).
- Il messaggio dell'inoltro può essere passato all'LLM come contesto aggiuntivo.
- Base da riusare: `WHY_USEFUL_PROMPT` ([prompts.py:48](../bot_engine/prompts.py#L48)) dà già un punteggio 0–10 per interest.

## 6. Why useful

- Uno per coppia (poster, gruppo): è l'attuale `PosterGroupWhyUseful` ([models.py:505](../bot_engine/models.py#L505)) più un campo punteggio.
- Si genera nella classificazione per i gruppi provvisori. Se l'utente aggiunge a mano un gruppo, si genera per quel gruppo; se ne rimuove uno, la riga viene cancellata.
- **Quale si mostra**: quello del gruppo dell'utente con il punteggio più alto, con un menu a tendina per gli altri gruppi del poster.
- Poster nel bucket (senza gruppi): il why useful resta vuoto.
- Modificabile dai membri del gruppo (condiviso nel gruppo).
- Quando cambiano i research interest di un gruppo, i suoi why useful vengono segnati come obsoleti e rigenerati alla visualizzazione successiva, **senza toccare quelli modificati a mano** (serve un flag "modificato manualmente"). Oggi la cache non viene mai invalidata.
- Non usa i commenti come input: si basa solo su metadati, summary e research interest.

## 7. Commenti (al posto delle note)

- **Un solo commento per utente per poster**, che l'autore può modificare o eliminare. Niente discussioni o risposte.
- Sempre pubblici: visibili a tutta l'organizzazione. Si possono scrivere su **qualunque** poster dell'organizzazione, compresi quelli del bucket e dei gruppi di cui non si fa parte.
- Lunghezza massima: 500 caratteri, come le note attuali.
- Moderazione: l'autore e l'admin di organizzazione. Non il gestore del gruppo né chi ha caricato il poster.
- Campo separato, "parallelo" al why useful. **Non** alimenta l'LLM.
- In coda, la nota scritta in fase di approvazione diventa il primo commento di chi ha caricato il poster.
- Dashboard: si vede il proprio commento (se c'è) più un contatore dei commenti (💬 3); i commenti degli altri si vedono nella pagina del poster. Il testo dei commenti è incluso nella ricerca.
- Un utente esce da un'organizzazione: si rimuovono i suoi commenti sui poster di **quell'**organizzazione. Utente eliminato: si rimuovono tutti i suoi commenti.

## 8. Campi del poster

| Tipo | Campi | Chi li modifica |
|---|---|---|
| Condivisi ("contenuto") | Titolo, autori, link (paper/github), summary, conferenza, anno, istituzione, immagine | Membri di uno qualsiasi dei gruppi del poster; chiunque nell'org se è nel bucket; admin di org |
| Per gruppo | Why useful (+ punteggio), appartenenza al gruppo | Membri di quel gruppo |
| Personali | Stella (preferito, anche su poster in sola lettura), commento | Il singolo utente |

**Rimossi**: `category`, `subfields` (e la loro parte nel `POSTER_PROMPT`), `tags` (con autocomplete e `tag-autocomplete.js`),
`notes`, `validation_status`, `UserGroupMembership.is_primary` (gruppo primario), il ruolo globale `GestoreGruppi`
(sostituito da admin di organizzazione e gestore di gruppo), il flusso "utenti in attesa di gruppo" (sostituito dal messaggio "nessuna organizzazione").

## 9. Duplicati (nuovi upload)

- Il controllo si fa su **tutta l'organizzazione**, non solo sui gruppi dell'utente come oggi ([views.py:779](../bot_engine/views.py#L779), [views.py:825](../bot_engine/views.py#L825)).
- Non basta l'hash della foto: si confrontano **i metadati estratti**, in particolare il titolo. Due foto diverse dello stesso poster vanno riconosciute come lo stesso paper.
- Se il paper è già presente, i due record si **uniscono**: resta un solo poster e si tiene come immagine **quella a risoluzione maggiore**. L'upload arriva nella coda di chi l'ha caricato come "già presente", e lui aggiunge i suoi gruppi (stesso flusso di "aggiungi ai miei gruppi").
- Il controllo si fa all'upload solo contro i poster **salvati**, e si **ripete al salvataggio**: se nel frattempo qualcun altro ha salvato lo stesso paper, si uniscono allo stesso modo, gruppi e commento compresi.
- Un inoltro non può generare duplicati: si condivide lo stesso oggetto.
- I duplicati **già esistenti** nei dati attuali non vengono uniti (§12).

## 10. Rimozione ed eliminazione

Dalla pagina o dalla dashboard, un membro di uno dei gruppi del poster:

- **se appartiene a tutti i gruppi associati al poster**, sceglie tra **"Rimuovi dai miei gruppi"** ed **"Elimina definitivamente"**;
- **se il poster appartiene anche a gruppi di cui non fa parte**, viene avvisato e l'unica opzione è **"Rimuovi dai miei gruppi"**.

È la logica attuale di `_poster_removal_scope` ([views.py:2075](../bot_engine/views.py#L2075)), più l'esito "bucket":

- Se dopo la rimozione non resta nessun gruppo, il poster va nel bucket comune.
- L'admin di organizzazione può sempre eliminare definitivamente.
- In coda vale la regola di eliminazione di §4.
- **Gruppo eliminato**: i suoi why useful vengono cancellati; i poster che restano senza gruppi finiscono nel bucket, non vengono eliminati.
- **Utente che lascia l'organizzazione**: i suoi poster restano all'organizzazione; gli invii in sospeso verso di lui contano come scartati (si applica la regola di §4).

## 11. UI

- Dashboard con uno switch "I miei gruppi" (default) / "Organizzazione". Filtri e struttura simili a oggi.
- Pulsante "Coda" nella top bar, accanto a "Gruppi" e agli altri pulsanti, con un badge che mostra il numero di poster in coda.
- Nella pagina di upload, un selettore per scegliere l'organizzazione di destinazione, preimpostato sull'ultima usata.
- Nella dashboard, al posto delle categorie, i gruppi a cui il poster appartiene nell'organizzazione, con prima quelli dell'utente.
- Approvazione multipla nella coda.
- Notifiche solo nel web (badge e avviso), niente email: invio ricevuto e scarto di un poster inviato.
- Azione "Aggiungi ai miei gruppi" sui poster che vedo nella vista organizzazione.
- Pagina del poster: sezione commenti, menu dei why useful, pulsante di inoltro.

## 12. Migrazione dei dati attuali

1. Creare l'organizzazione *AImageLab-zip* e metterci dentro tutti gli utenti che oggi sono in almeno un gruppo.
2. I gruppi attuali entrano in quell'organizzazione con i loro research interest. Il collegamento poster–gruppi esistente si mantiene.
3. Gli utenti `GestoreGruppi` diventano admin di organizzazione.
4. Gestore di ciascun gruppo: il membro più anziano (`UserGroupMembership.joined_at` più vecchio). Poi si sistema a mano: i gruppi sono pochi.
5. `PosterGroupWhyUseful` resta, con punteggio vuoto per i dati storici.
6. `notes` di ogni poster diventa il commento di chi l'ha caricato (autore di ripiego se l'utente non esiste più).
7. `validation_status`: `approved` → salvato; `pending` → coda di chi l'ha caricato; `rejected` → eliminato.
8. I poster senza gruppo finiscono nel bucket dell'organizzazione di chi li ha caricati.
9. I duplicati già esistenti restano due poster separati: nessun merge in migrazione.
10. Eliminare categorie, subfield, tag (il contenuto si perde), `is_primary`, `validation_status` e `notes`.

## 13. Impatto sul codice attuale (punti principali)

- [models.py](../bot_engine/models.py): `ResearchGroup` (L404), `UserGroupMembership` (L451), `PosterGroupWhyUseful` (L505), `ResearchPoster` (campi rimossi), nuovi modelli `Organization`, `OrganizationMembership` (con ruolo), elemento di coda (poster, destinatario, mittente, messaggio, stato), `Comment`.
- [access.py](../bot_engine/access.py): `accessible_posters()` va diviso in "leggibili" (tutta l'org) e "modificabili" (miei gruppi più bucket); `is_group_manager` diventa per gruppo e per organizzazione.
- [views.py](../bot_engine/views.py):
  - `process_uploaded_poster` (L752): classificazione, coda e controllo duplicati sui metadati;
  - `dashboard` (L1782): switch tra le due viste. Oggi non usa `accessible_posters()`;
  - `_poster_removal_scope` (L2075): eliminazione con esito bucket;
  - viste di gestione gruppi (L2612–2907): diventano self-service.
- [prompts.py](../bot_engine/prompts.py): `POSTER_PROMPT` senza subfield; nuovo prompt di classificazione e why useful con punteggio per gruppo.
- Test: `PosterGroupScopeTests`, `PosterDeleteScopeTests`, `WhyUsefulPerGroupTests`, `GroupManagementAccessTests` in [tests.py](../bot_engine/tests.py) vanno riscritti sul nuovo modello.

## 14. Fuori scope per ora

- Integrazione con i bot Telegram e WhatsApp (vedi punti aperti).
- Classificazione dei poster su tutti i gruppi dell'organizzazione.
- Scoperta tra gruppi (es. "potrebbe interessarvi"): si assume che dentro un'organizzazione ciascuno conosca già gli altri gruppi.

## 15. Punti aperti

1. **Soglia di classificazione**: 7 per ora. Come configurarla (globale, per organizzazione, per gruppo) e come calibrarla con i punteggi salvati.
2. **Costi LLM**: verificare sul listino attuale e con dati reali (una chiamata per coda, why useful nella stessa chiamata).
3. **Merge all'upload, quali metadati vincono**: oltre all'immagine a risoluzione maggiore, si tengono i metadati già salvati e si riempiono solo i campi vuoti? Va aggiornata anche la thumbnail.
4. **Somiglianza del titolo**: criteri e soglia per dire che due titoli sono lo stesso paper senza falsi positivi su titoli generici.
5. **Eliminazione dei poster nel bucket**: senza gruppi, la regola "appartiene a tutti i gruppi del poster" è vera per chiunque. Va bene che chiunque nell'organizzazione possa eliminarli (coerente con "modificabile da chiunque"), o solo chi l'ha caricato e l'admin di org?
6. **Rientro dei bot Telegram e WhatsApp**: organizzazione predefinita per utente; risposta "aggiunto alla tua coda" invece di "pubblicato"; approvazione direttamente da Telegram con pulsanti inline (titolo, gruppi proposti, ✓/✗); promemoria per la coda.

## 16. Rimandati (da riprendere in un secondo momento)

- **Proliferazione dei gruppi**: suggerire gruppi simili alla creazione, strumento per unire due gruppi. Per ora ci si affida al buon senso dei membri.
- **Merge dei duplicati già esistenti** e strumento di merge manuale per l'admin.
- **Scadenza o promemoria per i poster in coda** da troppo tempo.
- **Notifiche email.**
- **Commenti privati** (flag "solo io").

## 17. Punti emersi alla ripresa (2026-11-28)

Rilettura del piano contro il codice attuale, prima di iniziare l'implementazione. Da decidere:

1. **Bot nella prima release.** §14 mette l'integrazione dei bot fuori scope, ma Telegram e WhatsApp
   sono usati in produzione e oggi creano poster "pubblicati" senza organizzazione. Serve almeno un
   comportamento minimo nella prima release (organizzazione predefinita dell'utente, poster in coda,
   risposta "aggiunto alla tua coda"); il resto di §15.6 può venire dopo.
2. **Auto-approve dai proceedings.** Oggi un match con titolo identico imposta
   `validation_status = approved`. Senza `validation_status`: il match salta la coda e salva
   direttamente, oppure arriva in coda già precompilato e marcato come "verificato"?
3. **Export.** `/export/approved/{csv,json}/` si basa su `validation_status`: va ridefinito (es. poster
   salvati nella vista corrente, "I miei gruppi" o "Organizzazione").
4. **`/media/` senza autenticazione** ([06-findings §3]). Con più organizzazioni self-contained diventa
   una fuga di immagini tra organizzazioni: conviene una vista media protetta (accesso al poster
   proprietario) dentro la 2.0.
5. **Coordinamento con ldagostino.** `origin/dev-ldagostino` ha un commit non in `production`
   (`bb0ad90`, dev auto-login e permessi media, su `middleware.py` e `settings.py`); decidere se va
   integrato in `v2` e chi lavora sul branch.

[06-findings §3]: maintainer docs on services-host, `production/docs/06-findings.md`

