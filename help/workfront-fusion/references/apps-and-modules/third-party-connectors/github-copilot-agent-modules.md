---
title: Moduli dell’agente Copilot GitHub
description: In uno scenario Adobe Workfront Fusion, puoi inviare un prompt di testo a GitHub Copilot e utilizzarne la risposta nello scenario, nonché collegarlo a più applicazioni e servizi di terze parti.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: f028260039043815e90f42a0ace4a3ba2b5a844f
workflow-type: tm+mt
source-wordcount: '2444'
ht-degree: 10%
---
# Moduli [!DNL GitHub Copilot Agent]

Utilizzare [!DNL GitHub Copilot Agent] in Adobe Workfront Fusion per inviare un prompt di testo a [!DNL GitHub Copilot] e utilizzarne la risposta nello scenario. L&#39;app si connette tramite l&#39;account [!DNL GitHub] e i modelli e l&#39;accesso disponibili dipendono dall&#39;idoneità [!DNL Copilot] dell&#39;account e dai criteri [!DNL GitHub].

Per istruzioni sulla creazione di uno scenario, consulta gli articoli in [Creare scenari: indice degli articoli](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

Per informazioni sui moduli, consulta gli articoli in [Moduli: indice degli articoli](/help/workfront-fusion/references/modules/modules-toc.md).

>[!NOTE]
>
>Il connettore [!DNL GitHub Copilot Agent] è attualmente in versione beta.

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacchetto Adobe Workfront</td> 
   <td> <p>Qualsiasi pacchetto Workflow di Adobe Workfront, e qualsiasi pacchetto Automation and Integration di Adobe Workfront.</p><p>Workfront Ultimate</p><p>Pacchetti Workfront Prime e Select, con un ulteriore acquisto di Workfront Fusion.</p> </td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Licenze Adobe Workfront</td> 
   <td> <p>Standard</p><p>Work o successiva</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Licenza di Adobe Workfront Fusion</td> 
   <td>
   <p>Basato su operazioni: disponibile per le organizzazioni con licenze basate su operazioni</p>
   <p>Basata su connettore (precedente): Workfront Fusion for Work Automation and Integration </p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Prodotto</td> 
   <td>
   <p>Se la tua organizzazione dispone di un pacchetto Workfront Select o Prime che non include Workfront Automation and Integration, dovrà acquistare Adobe Workfront Fusion.</p>
   </td> 
  </tr>
 </tbody> 
</table>

Per ulteriori dettagli sulle informazioni contenute in questa tabella, consulta [Requisiti di accesso nella documentazione](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

Per informazioni sulle licenze di Adobe Workfront Fusion, consulta [Licenze di Adobe Workfront Fusion](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md).

+++

## Prerequisiti

* È necessario disporre dell&#39;accesso a Workfront Fusion e dell&#39;autorizzazione per configurare lo scenario e la connessione che si desidera utilizzare.
* L&#39;account [!DNL GitHub] utilizzato dalla connessione deve disporre dell&#39;accesso [!DNL GitHub Copilot] idoneo.
* Per utilizzare la modalità di esecuzione **Avvia su GitHub**, è necessario che anche l&#39;account [!DNL GitHub] disponga dell&#39;accesso all&#39;archivio selezionato e dell&#39;autorizzazione per l&#39;utilizzo dell&#39;esecuzione dell&#39;agente ospitato su GitHub.
* [!DNL GitHub] regole aziendali o di organizzazione, approvazione dell&#39;applicazione, SSO (Single Sign-On), autorizzazioni per i token e limiti di utilizzo possono influire sull&#39;accesso.
* L&#39;utilizzo di [!DNL Copilot] potrebbe comportare costi in base alle regole di utilizzo e al piano [!DNL GitHub].

>[!NOTE]
>
>Un test di connessione riuscito verifica l&#39;identità [!DNL GitHub]. Non verifica se disponi di [!DNL Copilot] diritto o autorizzazione per creare un&#39;attività cloud. L’elenco dei modelli disponibili per la connessione non prova che ogni modalità di esecuzione sia autorizzata per il tuo account.

## Connettere [!DNL GitHub Copilot Agent] a Workfront Fusion {#connect-github-copilot-agent-to-workfront-fusion}

È possibile connettere [!DNL GitHub Copilot Agent] a Workfront Fusion con una connessione OAuth [!DNL GitHub] o con un token a grana fine [!DNL GitHub].

* [Connettere l’agente Copilot GitHub a Workfront Fusion utilizzando GitHub OAuth](#connect-github-copilot-agent-to-workfront-fusion-using-github-oauth)
* [Connettere l’agente Copilot GitHub a Workfront Fusion utilizzando un token a grana fine](#connect-github-copilot-agent-to-workfront-fusion-using-a-fine-grained-token)

### Connettere l’agente Copilot GitHub a Workfront Fusion utilizzando GitHub OAuth

1. Aggiungi un modulo [!DNL GitHub Copilot Agent] allo scenario.
1. Nel campo **[!UICONTROL Autenticazione]**, seleziona **[!UICONTROL GitHub OAuth]**.
1. Fai clic su **[!UICONTROL Aggiungi]** accanto al campo **[!UICONTROL Connessione]**.
1. Compila i campi seguenti secondo necessità:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name] (Nome della connessione)</td>
      <td>Specifica un nome per la connessione.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Consenti accesso a repository privato]</td>
      <td>
       <p>Facoltativo. Questa opzione è disattivata per impostazione predefinita. Lascialo spento se utilizzi solo la modalità di esecuzione <b>Attendi in Fusion</b>.</p>
       <p>Per un'app OAuth [!DNL GitHub], l'abilitazione di questa opzione richiede l'ambito <code>repo</code> ampio. Non concede l’accesso solo all’archivio denominato nel modulo.</p>
       <p>Se si modifica questa opzione, riconnettersi e approvare la modifica in [!DNL GitHub] affinché diventi effettiva. La disattivazione dell’opzione non comporta la revoca di una sovvenzione esistente. Per rimuovere la concessione, revocare l'autorizzazione dell'applicazione in [!DNL GitHub].</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL ID client]</td>
      <td>Campo avanzato facoltativo. Per utilizzare un client OAuth [!DNL GitHub] personalizzato, immetti qui il relativo ID client e il segreto client. Per utilizzare il client OAuth di Workfront Fusion, lascia vuoto questo campo e il segreto del client.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Segreto client]</td>
      <td>Campo avanzato facoltativo. Se hai immesso un ID client, immetti il segreto client per il client OAuth [!DNL GitHub] personalizzato. Non includere mai un segreto client in prompt, esempi, schermate o messaggi di supporto.</td>
     </tr>
    </tbody>
   </table>

1. Fai clic su **[!UICONTROL Continua]**, accedi a [!DNL GitHub] e autorizza l&#39;applicazione.
1. Select la connessione creata. Il modulo carica i campi rimanenti.

Per impostazione predefinita, la connessione richiede <code>read:user</code> ambito di applicazione, che di per sé non concede l’accesso agli archivi privati. Se si utilizza un token utente dell&#39;app [!DNL GitHub], configurare le autorizzazioni dell&#39;archivio e l&#39;accesso all&#39;installazione in [!DNL GitHub]. La selezione di un ambito OAuth non concede tali autorizzazioni.

Workfront Fusion tenta di aggiornare una credenziale OAuth in scadenza quando [!DNL GitHub] ha emesso un token di aggiornamento utilizzabile. Se le credenziali di aggiornamento sono mancanti, scadute o revocate, è necessario riconnettersi.

### Connettere l’agente Copilot GitHub a Workfront Fusion utilizzando un token a grana fine

1. In [!DNL GitHub] creare un token di accesso personale dettagliato con l&#39;accesso all&#39;archivio e le autorizzazioni appropriate per l&#39;operazione che si desidera eseguire e consentite dall&#39;organizzazione.
1. Aggiungi un modulo [!DNL GitHub Copilot Agent] allo scenario.
1. Nel campo **[!UICONTROL Autenticazione]**, seleziona **[!UICONTROL Token granulare GitHub]**.
1. Fai clic su **[!UICONTROL Aggiungi]** accanto al campo **[!UICONTROL Connessione]**.
1. Immetti un nome di connessione e il token nel campo **[!UICONTROL GitHub minuscole]**.
1. Fai clic su **[!UICONTROL Continua]**, quindi seleziona la connessione creata.

La connessione accetta token dettagliati (che iniziano con <code>github_pat_</code>). Rifiuta i token di accesso personali classici (che iniziano con <code>ghp_</code>).

Sei responsabile della sostituzione di un token a grana fine quando scade. Workfront Fusion non aggiorna i token forniti.

Un token a granularità fine accettato dalla connessione potrebbe non disporre dell&#39;autorizzazione per eseguire ogni operazione [!DNL Copilot]. Non concedere autorizzazioni più ampie solo per eliminare un errore di autorizzazione.

## Moduli [!DNL GitHub Copilot Agent] e relativi campi

Quando configuri i moduli [!DNL GitHub Copilot Agent], in Workfront Fusion vengono visualizzati i campi elencati di seguito. Insieme a questi, potrebbero essere mostrati campi aggiuntivi, a seconda di fattori come il livello di accesso nell’app o nel servizio. Un titolo in grassetto in un modulo indica un campo obbligatorio.

Se visualizzi il pulsante Map (Mappa) sopra un campo o una funzione, puoi utilizzarlo per impostare variabili e funzioni per tale campo. Per ulteriori informazioni, consulta [Mappare le informazioni da un modulo a un altro](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Pulsante di attivazione/disattivazione Mappa](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Elabora un prompt](#process-a-prompt)
* [Ottenere lo stato di esecuzione](#get-execution-status)

### Elabora un prompt

Questo modulo invia una richiesta a [!DNL GitHub Copilot]. A seconda della modalità di esecuzione selezionata, il modulo attende una risposta di testo o invia un&#39;attività a [!DNL GitHub].

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">Autenticazione [!UICONTROL]</td>
   <td>Select il tipo di connessione che si desidera utilizzare: <b>[!UICONTROL GitHub OAuth]</b> (impostazione predefinita) o <b>[!UICONTROL GitHub token a grana fine]</b>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connessione]</td>
   <td>Select: connessione [!DNL GitHub] del tipo selezionato. Per istruzioni sulla connessione di [!DNL GitHub Copilot Agent] a Workfront Fusion, vedere <a href="#connect-github-copilot-agent-to-workfront-fusion" class="MCXref xref">Connettere l'agente Copilot GitHub a Workfront Fusion</a> in questo articolo.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Prompt]</td>
   <td>
    <p>Immettere o mappare il testo da inviare. Il prompt non può essere vuoto e non può essere maggiore di 32 KiB di dati UTF-8. Il limite si basa sui byte, non sui caratteri.</p>
    <p>Il prompt viene inviato a [!DNL GitHub] e [!DNL Copilot].</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Model]</td>
   <td>Select un modello. L'elenco dei modelli dipende dall'account [!DNL GitHub]. Il valore predefinito è <b>[!UICONTROL Automatic]</b>. Se si seleziona <b>[!UICONTROL Automatico]</b>, il modulo non segnala quale modello è stato utilizzato.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Modalità di esecuzione]</td>
   <td>
    <p>Select come desideri eseguire il modulo:</p>
    <ul>
     <li><p><b>[!UICONTROL Wait in Fusion]</b> (impostazione predefinita): il modulo attende una risposta di testo e lo rende disponibile ai moduli successivi.</p>
      <p>Per ulteriori informazioni, vedere <a href="#wait-in-fusion" class="MCXref xref">Attendi in Fusion</a>.</p></li>
     <li><p><b>[!UICONTROL Avvia su GitHub]</b>: il modulo invia un'attività per un archivio [!DNL GitHub] e restituisce dopo che [!DNL GitHub] ha confermato il prompt. Il modulo non attende il completamento dell’attività.</p>
      <p>Per ulteriori informazioni, vedere <a href="#start-on-github" class="MCXref xref">Avvia su GitHub</a>.</p></li>
    </ul>
   </td>
  </tr>
  <tr>
   <td role="rowheader">Archivio [!UICONTROL GitHub]</td>
   <td>Se hai selezionato <b>[!UICONTROL Start su GitHub]</b>, immetti l'archivio nel formato <code>owner/repository</code>. Non immettere un URL o un archivio GitLab.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Ramo]</td>
   <td>Se hai selezionato <b>[!UICONTROL Start on GitHub]</b>, immetti il nome di un ramo [!DNL GitHub] da associare all'attività. Se si lascia vuoto questo campo, viene utilizzato il ramo predefinito. Questo campo non crea un ramo.</td>
  </tr>
 </tbody>
</table>

#### Wait in Fusion

Il modulo attende una risposta di testo e lo rende disponibile ai moduli successivi nel tuo scenario.

* La risposta è solo testuale. Il modulo non può accedere ai file del repository, eseguire strumenti, creare rami o eseguire commit.
* Ogni chiamata è indipendente. Impossibile riprendere una sessione di attesa o cercarla in un secondo momento con il modulo **[!UICONTROL Ottieni stato esecuzione]**.
* Un ID di esecuzione restituito dal modulo per questa modalità non significa che esiste un&#39;attività cloud [!DNL GitHub].

Per un esempio di utilizzo di questa modalità, vedere [Esempio: utilizzare una risposta testuale in uno scenario](#example-use-a-text-response-in-a-scenario).

#### Inizia su GitHub

Il modulo invia una richiesta per l&#39;archivio selezionato e restituisce quando [!DNL GitHub] conferma l&#39;invio.

* Risultato con stato <code> inviato</code> non significa che l&#39;attività è stata completata. Inoltre, non significa che è stato creato un ramo, un commit o una richiesta di pull.
* L&#39;agente remoto di [!DNL GitHub] può utilizzare strumenti e modificare l&#39;archivio in base alle autorizzazioni e ai criteri di [!DNL GitHub]. I limiti di solo testo di **[!UICONTROL Attendi in Fusion]** non sono applicabili a questa modalità.
* [!DNL GitHub] gestisce il runtime e la conservazione dell&#39;attività dopo l&#39;invio. L’arresto dello scenario Workfront Fusion non annulla l’attività remota.
* Nessun modulo per annullare un&#39;operazione remota. Workfront Fusion non ritenta automaticamente l’invio di un messaggio Start.

>[!IMPORTANT]
>
>Se un invio non riesce in modo ambiguo, è possibile che esista già un&#39;attività [!DNL GitHub]. Prima di riprovare, controllare la cronologia delle attività [!DNL GitHub] e qualsiasi ID esecuzione o URL attività restituito dal modulo. Non configurare nuovi tentativi automatici per questa modalità. Non configurare la gestione degli errori dello scenario per inviare nuovamente un&#39;operazione di avvio senza prima effettuare il controllo.

Per visualizzare la conversazione e i risultati dell&#39;attività, utilizzare [!DNL GitHub].

#### Output

Il modulo restituisce i risultati nella raccolta **[!UICONTROL Dati]**. I campi restituiti dipendono dalla modalità di esecuzione.

<table style="table-layout:auto">
 <col>
 <col>
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader"><b>Campo</b></td>
   <td><b>Wait in Fusion</b></td>
   <td><b>Inizia su GitHub</b></td>
   <td><b>Descrizione</b></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL ID esecuzione]</td>
   <td>Sì</td>
   <td>Sì</td>
   <td>Per Wait in Fusion, ID della sessione locale. Per Start su GitHub, l'ID dell'attività [!DNL GitHub] inviata.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Stato connettore]</td>
   <td><code>completed</code></td>
   <td><code>submitted</code></td>
   <td>Il risultato del modulo. Questo non è lo stato finale di un'attività [!DNL GitHub].</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Testo di risposta (Attesa)]</td>
   <td>Sì</td>
   <td>No</td>
   <td>Testo generato da [!DNL Copilot].</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Modello richiesto (Attesa)]</td>
   <td>Sì</td>
   <td>No</td>
   <td>ID del modello richiesto. Può essere <code>auto</code>. Non è necessariamente il modello utilizzato da [!DNL GitHub].</td>
  </tr>
  <tr>
   <td role="rowheader">Archivio [!UICONTROL GitHub]</td>
   <td>No</td>
   <td>Sì</td>
   <td>Archivio immesso.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL URL attività GitHub (se fornito)]</td>
   <td>No</td>
   <td>A volte</td>
   <td>URL dell'attività, quando [!DNL GitHub] ne fornisce uno. Non generare un URL di attività dall’ID esecuzione.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Avviato alle]</td>
   <td>Sì</td>
   <td>No</td>
   <td>Quando è iniziata l’operazione.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL completato alle (attesa)]</td>
   <td>Sì</td>
   <td>No</td>
   <td>Quando la risposta è stata completata.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL inviato a (inizio)]</td>
   <td>No</td>
   <td>Sì</td>
   <td>Quando l’attività è stata inviata. Non è il momento in cui l'attività è stata completata.</td>
  </tr>
 </tbody>
</table>

Il risultato serializzato, inclusi i metadati, non può superare 1 MB. Se si ottiene un risultato maggiore, il modulo non riesce. Non viene troncato.

### Ottenere lo stato di esecuzione

Questo modulo legge lo stato di un&#39;attività avviata il [!DNL GitHub]. È di sola lettura. Utilizzala per un&#39;attività **[!UICONTROL Avvia su GitHub]** inviata, non per una sessione **[!UICONTROL Attendi in Fusion]**.

Il modulo legge il catalogo delle sessioni remote di [!DNL GitHub]. Non riprende l’attività, non invia una richiesta, non annulla l’attività e non restituisce il testo di risposta dell’attività cloud. Le attività che il modulo può visualizzare dipendono dall&#39;identità [!DNL GitHub] della connessione. Non sono limitati alle attività create da questa connessione.

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">Autenticazione [!UICONTROL]</td>
   <td>Select il tipo di connessione che si desidera utilizzare: <b>[!UICONTROL GitHub OAuth]</b> o <b>[!UICONTROL GitHub token a grana fine]</b>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connessione]</td>
   <td>Select: connessione [!DNL GitHub]. L'identità [!DNL GitHub] deve poter visualizzare l'attività e l'archivio.</td>
  </tr>
  <tr>
   <td role="rowheader">Archivio [!UICONTROL GitHub]</td>
   <td>Immettere l'archivio in cui si trova l'attività, nel formato <code>owner/repository</code>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL ID esecuzione]</td>
   <td>Immettere o mappare l'ID di esecuzione restituito dal modulo <b>[!UICONTROL Process a prompt]</b> all'avvio dell'attività.</td>
  </tr>
 </tbody>
</table>

Il modulo restituisce quanto segue nella raccolta **[!UICONTROL Dati]**:

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL ID esecuzione]</td>
   <td>ID di esecuzione richiesto.</td>
  </tr>
  <tr>
   <td role="rowheader">Archivio [!UICONTROL GitHub]</td>
   <td>Archivio selezionato.</td>
  </tr>
  <tr>
   <td role="rowheader">Stato del provider [!UICONTROL disponibile]</td>
   <td><code>true</code> se [!DNL GitHub] ha fornito uno stato attività. Altrimenti <code>false</code>.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Stato attività GitHub]</td>
   <td>Lo stato dell'attività, esattamente come [!DNL GitHub] lo segnala. Questo campo non viene restituito se non è disponibile alcuno stato. Uno stato mancante o inattivo non indica il completamento dell'attività.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Avviato alle]</td>
   <td>L'ora in cui [!DNL GitHub] segnala l'avvio dell'attività.</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL aggiornato alle]</td>
   <td>L'ora in cui [!DNL GitHub] ha segnalato l'ultima modifica dell'attività.</td>
  </tr>
 </tbody>
</table>

Se l&#39;attività non è visibile, il modulo restituisce un <code>NOT_FOUND</code> errore. L’attività potrebbe non essere ancora indicizzata, potrebbe non essere accessibile alla connessione o potrebbe non essere più mantenuta. L’errore non prova che l’attività non sia mai esistita. Per visualizzare la conversazione e i risultati, utilizzare l&#39;URL dell&#39;attività restituito da **[!UICONTROL Elabora un prompt]** oppure la cronologia dell&#39;attività [!DNL GitHub].

## Esempio: utilizzare una risposta testuale in uno scenario

1. Aggiungi l&#39;**[!UICONTROL Agente Copilot GitHub]** > **[!UICONTROL Elabora un modulo prompt]** allo scenario.
1. Select tipo di autenticazione e connessione.
1. Lascia **[!UICONTROL Model]** impostato su **[!UICONTROL Automatic]** e seleziona **[!UICONTROL Wait in Fusion]** nel campo **[!UICONTROL Execution mode]**.
1. Nel campo **[!UICONTROL Prompt]** immettere un prompt che non contenga informazioni riservate. Ad esempio: `Rewrite this update as two concise sentences: The connector setup is complete. Documentation review is next.`
1. Esegui il modulo.
1. Nel modulo successivo, mappa **[!UICONTROL Dati]** > **[!UICONTROL Testo di risposta (attesa)]**.

La formulazione della risposta varia. Non utilizzare **[!UICONTROL Attendi in Fusion]** per le richieste che devono esaminare un repository o creare un commit.

## Timeout

<!-- BECKY CHECK ME: The handoff says the 15-minute statement below is accurate only for a deployment whose administrator has set the module Common timeout to 900000 milliseconds. The QA value was confirmed, but the production value has not been verified. If the production timeout is absent, the code falls back to 20 seconds for Wait and Status, and 90 seconds for Start submission. Confirm the production value before publishing the statement. -->

Il timeout di un modulo è di 15 minuti. Il timeout include la convalida della connessione e l&#39;avvio. Non limita la durata dell&#39;esecuzione di un&#39;attività [!DNL GitHub].

L&#39;aumento del timeout non corregge un errore di autorizzazioni e non concede a **[!UICONTROL Wait in Fusion]** l&#39;accesso agli strumenti dell&#39;archivio.

## Risoluzione dei problemi

Gli errori di questi moduli sono denominati <code>CopilotAgentError</code>. Alcuni errori includono la fase in cui si sono verificati, ad esempio la creazione di una sessione o l’invio di un messaggio di richiesta. Utilizza la fase per distinguere un errore di accesso da un timeout.

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">La connessione è scaduta o si è verificato un errore di autenticazione</td>
   <td>Riconnetti la connessione OAuth [!DNL GitHub] o sostituisci un token a granularità fine scaduto. L'aggiornamento non può ripristinare l'accesso revocato.</td>
  </tr>
  <tr>
   <td role="rowheader">Si verifica un errore di criteri, criteri o adesione non consentiti</td>
   <td>Rivedi l'idoneità di [!DNL Copilot] del tuo account, l'approvazione dell'applicazione, le autorizzazioni per token e archivio e i criteri [!DNL GitHub]. Un errore 403 da solo non identifica la causa.</td>
  </tr>
  <tr>
   <td role="rowheader">Si verifica un timeout</td>
   <td>Chiedi all’amministratore di verificare il timeout del modulo. Il timeout include l’avvio e la convalida. Se un invio Start on GitHub va in timeout, controlla la cronologia delle attività [!DNL GitHub] prima di inviare di nuovo.</td>
  </tr>
  <tr>
   <td role="rowheader">L’elenco dei modelli non viene caricato</td>
   <td>Verifica la connessione e l’accesso al servizio.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>NOT_FOUND</code> da Ottieni stato esecuzione</td>
   <td>Verificare l'archivio, l'ID di esecuzione e la visibilità di [!DNL GitHub]. L'attività potrebbe non essere ancora indicizzata o non essere più mantenuta.</td>
  </tr>
  <tr>
   <td role="rowheader">Si verifica un errore di limite di frequenza</td>
   <td>Controlla l'utilizzo e la quota di [!DNL GitHub]. Non inviare nuovamente automaticamente un avvio ambiguo per un’attività GitHub.</td>
  </tr>
  <tr>
   <td role="rowheader">Si è verificato un errore di rete o TLS</td>
   <td>Chiedere all'amministratore di verificare i certificati, il DNS, la connettività e i requisiti proxy. Non disabilitare la verifica TLS.</td>
  </tr>
  <tr>
   <td role="rowheader">Il prompt o il risultato è troppo grande</td>
   <td>Riduci il contenuto della richiesta o la dimensione della risposta richiesta. I limiti si basano sui byte, non sui caratteri.</td>
  </tr>
 </tbody>
</table>

## Gestione dei dati

* Le richieste vengono inviate a [!DNL GitHub] e [!DNL Copilot] e i risultati possono confluire in moduli successivi nel tuo scenario.
* Le attività remote possono conservare il contesto dell&#39;archivio e la cronologia delle attività, in base ai criteri di [!DNL GitHub]. L&#39;eliminazione di una sessione locale non comporta l&#39;eliminazione della cronologia remota.
* Memorizzare le credenziali nelle connessioni Workfront Fusion. Non inserirli mai in prompt, codice sorgente, esempi di output o schermate.
