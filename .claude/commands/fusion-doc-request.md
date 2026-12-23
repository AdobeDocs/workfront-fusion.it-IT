---
name: fusion-doc-request
description: Gestire una richiesta di documentazione di Fusion da #fusion-documentation Slack template - update the relevant Fusion docs article(s) in this repo, then create a matching task in the Product Documentation Workfront project with the feature description and a formatted release note filled in on the custom form. Use when the user shares a Slack documentation-request thread/message for a Fusion feature, or says something like "please update and create a task" for one.
source-git-commit: fbb9fcd2a18859005b6fa6740f28da95647e2dc8
workflow-type: tm+mt
source-wordcount: '1992'
ht-degree: 0%
---

# Richiesta documentazione Fusion

Comando (`.claude/commands/fusion-doc-request.md`), non abilità. Quando l’utente vi fa riferimento, leggi questo file e seguilo direttamente.

Gestisce il modello ricorrente &quot;Nuova richiesta documentazione da {person}&quot; pubblicato nel canale Slack `#fusion-documentation`: leggi la richiesta, aggiorna i documenti, quindi crea un&#39;attività di tracciamento sullo stesso modulo personalizzato Workfront utilizzato per ogni richiesta precedente di questo tipo.

Flusso di lavoro diverso dall&#39;abilità `fusion-release-notes`. Questa abilità aggiorna un articolo di riferimento e crea un’attività Workfront; non crea o aggiorna una pagina di note sulla versione di Fusion settimanale in questo archivio, anche se la richiesta dice &quot;Annuncio necessario: sì&quot;. Utilizzare `fusion-release-notes` solo se l&#39;utente richiede separatamente una nota di rilascio settimanale.

## Passaggio 1: ottenere i dettagli della richiesta

Se viene fornito un collegamento Slack, analizzare `channel_id` e `message_ts` dall&#39;URL e recuperare il thread (`slack_get_thread_replies` o `slack_read_thread`, a seconda dello strumento Slack MCP connesso. In caso di errore, provare entrambi). Mantieni il collegamento/URL permanente del thread, necessario nel passaggio 4.

Le connessioni Slack in questo ambiente sono incomplete (token scaduti, disconnette una sessione intermedia). Se un recupero non riesce:
- Riprova una volta.
- Se il recupero non riesce, informa chiaramente l’utente che non è riuscito e chiedi di incollare direttamente il contenuto della richiesta. Non indovinare il contenuto, e non arrenderti silenziosamente senza dirlo.

Il modello di richiesta include i campi seguenti: estrarre ciascuno:

* **Titolo funzionalità**
* **Descrizione**
* **Punti da aggiungere alla documentazione** *(talvolta presenti - sezioni/dettagli specifici richiesti dal richiedente; trattarli come obbligatori, non facoltativi, se forniti)*
* **Data di rilascio prevista**
* **Annuncio necessario** *(Sì/No - solo informativo; vedere la nota precedente. Non intervenire su questo campo.)*

Se la richiesta è collegata a una pagina wiki di Confluence con le specifiche complete, recuperarla (`get_wiki_content`) prima di scrivere la documentazione. Non fare affidamento solo sul riepilogo di Slack per i dettagli tecnici (nomi di campo esatti, passaggi, etichette dell’interfaccia utente) - richiamare quelli dalla specifica wiki quando ne viene collegata una.

Se la richiesta dice che la funzione funziona allo stesso modo, o dovrebbe essere documentata come, per altre funzioni esistenti (ad esempio, &quot;come la connessione API dell’applicazione per Azure DevOps e SharePoint&quot;), leggi gli articoli di pari livello sul ramo e modella la nuova documentazione su di essi. Non passare al wiki per questo; il connettore wiki potrebbe non essere disponibile (401).

Se invece la richiesta è collegata a un’origine secondaria non di Confluence (ad esempio un post della community Experience League, un articolo di supporto, un riepilogo generato da AI) anziché a una specifica autorevole, puoi utilizzarla per compilare i dettagli tecnici mancanti nel testo di Slack, ma trattarla come un elemento di affidabilità inferiore rispetto alla richiesta Slack stessa. Se è in conflitto o si aggiunge al testo di Slack (un nome diverso per lo stesso pulsante/campo, un dettaglio non menzionato in Slack), non sceglierne immediatamente uno; scrivi il documento utilizzando il testo della richiesta Slack come origine principale e contrassegna la discrepanza in linea con un commento di HTML (ad esempio `<!-- BECKY CHECK ME: Slack calls this "Activate," but the linked community post calls it "Reactivate" - confirm against the live UI. -->`) in base alle indicazioni del passaggio 3.

## Passaggio 2: creare un ramo per la richiesta

Prima di toccare qualsiasi file, crea un nuovo ramo Git per questa richiesta ed estrailo. Ramo del ramo predefinito corrente (`main`), non disattivato qualsiasi ramo venga estratto.

Se l&#39;utente ha già creato e denominato il ramo, utilizzarlo invece di crearne uno nuovo e registrare tale nome nel campo `Documentation Branch` dell&#39;attività nel passaggio 4.

Denomina il ramo `becky-{short-kebab-case-description}`, derivato dal **Titolo funzionalità**. La prima parola deve essere `becky`, corrispondente alla convenzione di ramo esistente dell&#39;archivio (ad esempio `becky-webhook-update`, `becky-storage-beta-sos`). Breve: poche parole, non il titolo completo.

Se la struttura di lavoro non è pulita (modifiche non salvate da lavoro non correlato), interrompi l’operazione e informa l’utente anziché suddividerla. In Windows, le differenze di fine riga possono far apparire quasi ogni file modificato in `git status`. Verificare la presenza di modifiche effettive con `git diff --ignore-cr-at-eol --stat` prima di decidere che l&#39;albero non è pulito e non trattare il rumore all&#39;estremità della linea come lavoro non correlato.

Questa abilità non esegue mai commit, push o apre una richiesta di pull. L’utente rivede le modifiche e fa tutto da solo.

## Passaggio 3: aggiornare la documentazione

Trova gli articoli esistenti rilevanti in questo archivio (grep per i nomi dei moduli, le etichette dell’interfaccia utente o i nomi delle impostazioni correlati, non indovinare il file). Aggiornali per riflettere la modifica, seguendo la struttura esistente dell’articolo, il livello di intestazione e lo stile della casa.

* Non inventare dettagli tecnici (nomi di campo esatti, ambiti di autorizzazione, passaggi di configurazione) che non sono presenti nella richiesta Slack o nelle specifiche wiki collegate. Se qualcosa non è confermato, contrassegnalo in linea come commento HTML (ad esempio `<!-- BECKY CHECK ME: confirm the exact permission scope before publishing -->`) invece di indovinare - mai come callout visibile. Non deve essere riprodotto sulla pagina pubblicata.
* Se questo richiede un file di articolo nuovo di zecca (non solo una modifica a uno esistente), segui le convenzioni di posizione di questo repository: nessun `exl-id`/`TQID` creato in frontmatter, e converti il file in CRLF/no-BOM dopo averlo creato (lo strumento `Write` predefinito è LF).
* Inserire una nuova pagina nel &quot;sommario&quot; significa ENTRAMBE queste, non una sola: una pagina può essere collegata da un sottoindice pur rimanendo invisibile ai lettori:
  - Il file di navigazione principale per l&#39;area di prodotto (ad esempio `help/workfront-fusion/TOC.md`): è questo che determina la struttura di navigazione pubblicata.
  - Qualsiasi sottoindice/pagina di destinazione nel contenuto che collega anche articoli di questo tipo (ad esempio `apps-and-modules-toc.md` per una nuova pagina di moduli connettore).
    Seleziona esplicitamente e conferma che la nuova voce si trovi nello stesso elenco, allo stesso livello di nidificazione, in quanto gli articoli di pari livello più vicini in ciascun file - non presumere di aggiungerla a una copre l’altra.
* Lascia non confermate le modifiche della documentazione nel ramo. Non eseguire mai `git commit` o `git add`, anche se viene richiesto all&#39;attività intermedia di &quot;completare&quot; l&#39;operazione. L&#39;utente esegue il commit dopo aver esaminato le modifiche.
* Gli articoli esistenti in questo archivio utilizzano le terminazioni di riga CRLF. Durante la modifica di un elemento, conservate CRLF. Lo strumento `Edit` non può corrispondere al testo su più righe nei file CRLF, quindi apporta la modifica con uno script (ad esempio Python, lettura e scrittura di byte e conversione di `\n` in `\r\n`) e successivamente conferma con `git diff --ignore-cr-at-eol --stat` che cambiano solo le righe previste.
* Scrivere ogni riga di tabella e descrizione di campo in modo che sia indipendente. I lettori potrebbero non leggere il resto dell&#39;articolo, quindi non utilizzare riferimenti come &quot;quella credenziale&quot;, &quot;la precedente&quot; o &quot;come descritto in precedenza&quot;. Ripetere l&#39;operazione, ad esempio &quot;le credenziali server-to-server di Adobe Developer Console&quot;, oppure puntarla con un collegamento, ad esempio &quot;Come descritto in [Nome sezione] (link)&quot;.
* Se l&#39;utente condivide una schermata dell&#39;interfaccia utente, ad esempio una finestra di dialogo di connessione, utilizzarla per confermare etichette e campi esatti e per risolvere i flag `BECKY CHECK ME` aperti. È solo materiale di riferimento e non va nell&#39;articolo.

## Passaggio 4: creare l&#39;attività Workfront

Progetto: **Attività di documentazione del prodotto - per problemi di sviluppo che richiedono la messaggistica**. Risolvi il suo ID con `insights_find_id_by_name` (entità `project`) invece di codificarlo, nel caso in cui dovesse cambiare. Vedi Valori noti di seguito per l&#39;ultimo ID risolto.

Campi attività:

| Campo | Valore |
|---|---|
| `name` | `Becky - {Feature Title}` |
| `projectID` | dalla ricerca del progetto precedente |
| `parentID` | l&#39;ID dell&#39;attività padre (`parentID`, un campo di sistema - nessun prefisso `DE:`). Vedere i valori noti di seguito. In questo modo la nuova attività diventa una sottoattività e non un&#39;attività di livello superiore nel progetto. |
| `assignedToID` | utente corrente, da `insights_get_current_user` |
| `categoryID` | ID del modulo personalizzato della documentazione del prodotto: consulta Valori noti di seguito. Se non è chiaro, eseguire una query `task.task_categoryID` su qualsiasi attività di pari livello recente in questo progetto per confermare. |
| `description` | il **testo completo del messaggio di Slack** (tutti i campi del modello di richiesta, non una parafrasi), seguito da un collegamento alla conversazione Slack |
| `DE:Release notes` | una nota sulla versione formattata, consulta la sezione seguente formato |
| `DE:Preview Date Known` | `Yes`, per impostazione predefinita |
| `DE:Preview Date` | la data indicata nel messaggio originale di Slack (la **data di rilascio prevista** della richiesta), per impostazione predefinita |
| `taskConstraint` + `constraintDate` | Imposta `taskConstraint` su `MFO` (Deve finire il) con `constraintDate` = la data citata nel messaggio originale di Slack (la **data di rilascio prevista** della richiesta), quindi la data di completamento pianificata dell&#39;attività corrisponde anche a essa. |
| `DE:Articles to update` | l’elenco degli articoli creati o aggiornati per questa richiesta (vedi di seguito) |
| `DE:Documentation Branch` | il nome del ramo git in cui sono attive le modifiche alla documentazione (vedi di seguito) |
| Prodotto/Area | selezionare `Fusion` (un campo enum nel modulo Documentazione prodotto; confermare il nome esatto del campo con `insights_search_fields` se non è mai chiaro) |

`DE:Articles to update` (un campo di testo nel modulo di documentazione del prodotto) elenca ogni file di articolo creato o modificato nel passaggio 3, un percorso relativo all&#39;archivio per riga (ad esempio `help/workfront-fusion/manage-scenarios/explain-errors-with-ai.md`). Includi nuovi articoli (aggiungi `(new)` dopo il percorso) ed eventuali file di sommario o di indice modificati. Poiché le modifiche alla documentazione avvengono nel passaggio 3, l’elenco è noto al momento della creazione dell’attività, pertanto è necessario impostarlo nella stessa chiamata di creazione. Se l’utente ti chiede di creare l’attività senza apportare modifiche alla documentazione, lascia vuoto il campo e, in caso di modifiche alla documentazione, aggiornalo in un secondo momento.

`DE:Documentation Branch` (un campo di testo nel modulo di documentazione del prodotto) contiene il nome esatto del ramo Git su cui si trovano le modifiche del documento, ad esempio `becky-explain-errors-with-ai`. Utilizza il ramo denominato dall’utente o quello attualmente estratto nell’archivio modificato; non inventare un nome. Impostalo nella stessa chiamata di creazione degli altri campi. Se l’utente ti chiede di creare l’attività senza apportare modifiche alla documentazione e non esiste ancora alcun ramo, lascia vuoto il campo e aggiornalo in un secondo momento.

Imposta i campi della data di anteprima e della data di completamento pianificata come parte della stessa chiamata di creazione: non lasciarli per un momento successivo o in attesa di una richiesta. Se l’utente assegna una data diversa in un secondo momento o dice che la data non è ancora nota, effettua l’aggiornamento di conseguenza, ma per impostazione predefinita questa viene compilata ogni volta.

Per impostazione predefinita, le nuove attività sono impostate su un vincolo Il più presto possibile con durata 0, in base al quale `plannedStartDate`/`plannedCompletionDate` sono derivate dall&#39;utilità di pianificazione e una scrittura diretta in una delle due viene eliminata automaticamente (nessun errore, la data non cambia). L&#39;impostazione di `taskConstraint: "MFO"` con `constraintDate` è il modo affidabile per fissare la data di completamento pianificata alla data indicata nel messaggio di Slack. Leggi `workfront://knowledge/task/update` prima di questa scrittura: è un campo di pianificazione/data in base alle regole del server MCP.

Il campo `description` ha un limite rigido di 4000 caratteri. Se il testo completo del messaggio di Slack non rientra:

1. Crea prima l&#39;attività con un breve `description`: Titolo funzione, Data di rilascio prevista, Annuncio dei bisogni, Riepilogo di una riga della richiesta, una nota che il testo completo della richiesta è pubblicato come primo commento sull&#39;attività e il collegamento del thread di Slack.
1. Pubblica quindi il testo completo del messaggio Slack (tutti i campi del modello, non una parafrasi) come commento sulla nuova attività creata, tramite `comment-stream_create_comment` (`objectCode` `task`, `objectID` l&#39;ID della nuova attività) - questo strumento non ha un limite di lunghezza paragonabile. Includi sia `content` (testo normale) che `contentHTML` (strutturati con intestazioni/elenchi, non solo `<p>` tag nudi).

Testo della nota sulla versione per il campo `DE:Release notes`: iniziare la descrizione con il vantaggio utente, nel formato &quot;A {benefit}, abbiamo {change}&quot;. Ad esempio, &quot;Per evitare che le integrazioni si interrompano quando una persona lascia l’azienda, abbiamo aggiunto ...&quot;.

Formato nota sulla versione per il campo `DE:Release notes`. Inizia sempre con `***FUSION***` sulla propria riga, poi una riga vuota, quindi il titolo. In questo modo la nota viene contrassegnata come appartenente a Fusion (anziché al core Workfront) a colpo d&#39;occhio:

```markdown
***FUSION***

## {Feature Title}

{Description of what changed and why it matters, in second person. A sentence or two is enough for a simple change - use multiple paragraphs and/or a bulleted list for anything with several parts or steps, the same way a full weekly release note would.}

For more information, see [{Article title}](/help/workfront-fusion/{path-to-article}.md).
```

Prima della chiamata di creazione, chiama `read_workflow_docs` con `workfront://tools/create-any-object`. Questa chiamata imposta campi personalizzati e un valore enum (`DE:Preview Date Known`) che lo richiede in base alle regole del server MCP.

## Passaggio 5: conferma all’utente

Report semplice:

* Il ramo su cui hai lavorato (nessun elemento impegnato, inviato o aperto come richiesta di pull, secondo il passaggio 2).
* Quali file di documenti hai modificato e cosa hai aggiunto.
* Gli articoli modificati sono elencati nel campo `Articles to update` dell&#39;attività.
* Il nome del ramo immesso nel campo `Documentation Branch` dell&#39;attività.
* Le modifiche non vengono applicate al ramo, in attesa della revisione dell’utente.
* Il nome dell’attività e l’URL.
* I valori esatti dei campi impostati, inclusi i campi della data di anteprima.
* Tutto ciò per cui non eri completamente sicuro: ad esempio, Slack non era raggiungibile e lavoravi solo con testo incollato, l&#39;articolo del documento di destinazione era ambiguo, o un dettaglio tecnico non era nel materiale sorgente e veniva segnalato invece di essere indovinato.

## Valori noti (da esecuzioni precedenti)

Conferma che questi siano ancora risolti, anziché presupporre che siano permanenti:

* Il progetto &quot;Attività di documentazione del prodotto - per problemi di sviluppo che richiedono la messaggistica&quot; è mappato sull&#39;ID `5e69583f00236b9f767c3e3944100ee4`
* L&#39;attività padre &quot;Becky - Tasks from Fusion-Documentation channel&quot; è mappata sull&#39;ID `6a9b065100003a7554832780c2015e93` (nello stesso progetto) - resolve con `insights_find_id_by_name` (entità `task`) anziché mediante codifica fissa, nel caso in cui cambi mai
* Il modulo personalizzato per la documentazione del prodotto (`categoryID`) è `5d7275b9000514604bd969d418725843`
* Campi personalizzati utilizzati: `DE:Release notes`, `DE:Preview Date Known`, `DE:Preview Date`, `DE:Articles to update`, `DE:Documentation Branch`
