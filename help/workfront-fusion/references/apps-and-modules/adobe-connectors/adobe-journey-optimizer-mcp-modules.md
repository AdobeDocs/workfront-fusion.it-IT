---
title: Moduli MCP di Adobe Journey Optimizer
description: Il modulo MCP di Adobe Journey Optimizer invia un prompt in linguaggio naturale a Adobe Journey Optimizer utilizzando un modello di intelligenza artificiale e gli strumenti selezionati.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 17e9a8162746f231b1751b34a50e705846812b36
workflow-type: tm+mt
source-wordcount: '3131'
ht-degree: 7%
---
# Moduli MCP di Adobe Journey Optimizer

<!-- BECKY CHECK ME: The request says customer production availability, approved beta labeling, and a successful customer-facing example still need owner confirmation. The manifest marks the app as beta (version 1.2.0). Do not publish this article, announce availability, or add a release date until the owner confirms. Also confirm whether this article must identify the connector as beta, and add a beta note like the one in the GitHub Copilot Agent modules article if so. -->

In uno scenario Adobe Workfront Fusion, puoi utilizzare il modulo MCP di Adobe Journey Optimizer per inviare un prompt in linguaggio naturale a Adobe Journey Optimizer. Un modello di IA esegue la richiesta utilizzando solo gli strumenti di Adobe Journey Optimizer esplicitamente selezionati. Puoi quindi mappare la risposta e i dettagli dell’esecuzione nei passaggi successivi dello scenario.

Il connettore fornisce un modulo, **Elabora un prompt utente**. Non fornisce un modulo separato per ogni operazione Adobe Journey Optimizer. Le operazioni disponibili dipendono dagli strumenti offerti dal servizio connesso, dagli strumenti selezionati e dalle autorizzazioni dell’account tecnico della connessione.

Per informazioni sulla connessione ai server MCP per altre applicazioni, consulta [Aggiungere un prompt di IA al tuo scenario](/help/workfront-fusion/create-scenarios/add-modules/add-an-ai-prompt-to-your-scenario.md).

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

Per utilizzare il modulo MCP di Adobe Journey Optimizer, è necessario:

* Credenziali server-to-server Adobe Journey Optimizer OAuth da Adobe Developer Console. Un amministratore che può fornire in modo sicuro l&#39;ID client, il segreto client e gli ambiti della credenziale deve approvare la credenziale.
* Un account tecnico per tale credenziale con il profilo di prodotto Adobe Journey Optimizer, il ruolo, la sandbox e l’accesso alle operazioni richiesti dagli strumenti che intendi utilizzare. <!-- BECKY CHECK ME: The handoff says the exact credential, product-profile, role, and sandbox grants need confirmation from the AJO owner. There is no universal scope list or role recipe. Add the confirmed requirements and any support links. -->
* Il nome esatto della sandbox in cui è necessario uno strumento selezionato.
* Una configurazione del provider di intelligenza artificiale separata. L’amministratore di Fusion configura Adobe Managed AI oppure selezioni una chiave LLM per un provider di IA. Per ulteriori informazioni, vedere [Provider di IA](#ai-provider).
* Approvazione da parte dell’organizzazione per inviare il prompt, le informazioni sullo strumento e i risultati al provider di intelligenza artificiale utilizzato e per eseguire tutte le operazioni eseguite dagli strumenti selezionati.

Per informazioni sulla creazione delle credenziali, vedere:

* [Prima chiamata API Adobe Journey Optimizer](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/connect-systems/apis/first-api-call)
* [Riferimento autenticazione Adobe Journey Optimizer](https://developer.adobe.com/journey-optimizer-apis/references/authentication)

## Collegare Adobe Journey Optimizer MCP a Workfront Fusion {#connect-adobe-journey-optimizer-mcp-to-workfront-fusion}

Puoi creare una connessione a Adobe Journey Optimizer direttamente dall’interno del modulo MCP di Adobe Journey Optimizer.

1. Nel modulo **[!UICONTROL Elabora un prompt utente]**, fai clic su **[!UICONTROL Aggiungi]** accanto al campo **[!UICONTROL Connessione]**.
1. Compila i seguenti campi:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name] (Nome della connessione)</td>
      <td>Inserisci un nome per la nuova connessione.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Ambiente]</td>
      <td>Seleziona se ti connetti a un ambiente di produzione o non di produzione.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Tipo]</td>
      <td>Specifica se ti connetti a un account di servizio o a un account personale.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL ID client]</td>
      <td>Immettere l'ID client delle credenziali server-to-server di Adobe Journey Optimizer OAuth in Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret] (Segreto client)</td>
      <td>Immettere il segreto client delle credenziali server-to-server Adobe Journey Optimizer OAuth in Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Ambiti]</td>
      <td>Immettere gli ambiti esatti elencati da Adobe Developer Console per le credenziali server-to-server di Adobe Journey Optimizer OAuth. Mantieni le virgole o gli spazi che li separano. Non immettere ambiti creati dall'utente, ambiti di un altro prodotto come Customer Journey Analytics o ambiti OAuth dell'utente come <code>openid</code> e <code>AdobeID</code>.</td>
     </tr>
    </tbody>
   </table>

1. Fai clic su **[!UICONTROL Continua]** per creare la connessione e tornare al modulo.

<!-- BECKY CHECK ME: The handoff lists the S2S connection fields as Connection name (platform), Client ID, Client Secret, and Scopes. It does not mention Environment and Type, which Fusion adds to other connections. I included them using the standard wording. Confirm against the connection dialog, and confirm whether the connection selector also needs a connection type step. -->

Questa connessione non utilizza un accesso del browser. Non puoi immettere un token di accesso o di aggiornamento, un URI di reindirizzamento, un ID organizzazione, un indirizzo server personalizzato o una sandbox nella connessione. Workfront Fusion utilizza le credenziali per ottenere un token di accesso da Adobe IMS e lo rinnova quando necessario.

Quando crei la connessione, Workfront Fusion verifica che possa ottenere un token e che possa avviare una sessione con il servizio Adobe Journey Optimizer MCP. Non esegue uno strumento Adobe Journey Optimizer né chiama un provider di intelligenza artificiale. Una connessione riuscita non prova che l’account tecnico sia autorizzato a utilizzare uno strumento o una sandbox particolare.

>[!IMPORTANT]
>
>Non inserire mai segreti client, token di accesso o chiavi del provider di IA nei prompt, nel campo del nome della sandbox, nel testo di input dello scenario o nelle schermate.

Nel campo **[!UICONTROL Connessione]** del modulo è disponibile solo la connessione server-to-server. OAuth utente non offerto.

<!-- BECKY CHECK ME: The handoff says saved OAuth connections are not converted or deleted, but it has not been established that every existing scenario that uses an OAuth connection still opens and saves in the deployed editor. Get approved wording from the product owner about existing OAuth scenarios before publishing. Do not promise migration. -->

## Modulo MCP Adobe Journey Optimizer e relativi campi

Quando configuri il modulo MCP di Adobe Journey Optimizer, Workfront Fusion visualizza i campi elencati di seguito. Insieme a questi, potrebbero essere mostrati campi aggiuntivi, a seconda di fattori come il livello di accesso nell’app o nel servizio. Un titolo in grassetto in un modulo indica un campo obbligatorio.

Se visualizzi il pulsante Map (Mappa) sopra un campo o una funzione, puoi utilizzarlo per impostare variabili e funzioni per tale campo. Per ulteriori informazioni, consulta [Mappare le informazioni da un modulo a un altro](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Pulsante di attivazione/disattivazione Mappa](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

Attualmente, il connettore MCP di Adobe Journey Optimizer contiene un solo modulo. Le operazioni offerte da Adobe Journey Optimizer sono strumenti utilizzati da questo modulo. Non sono moduli separati.

### Elabora un prompt utente

Questo modulo invia un prompt in linguaggio naturale a Adobe Journey Optimizer e restituisce la risposta. Un modello di IA utilizza gli strumenti selezionati per eseguire la richiesta.

Questo modulo non è interattivo. Non funziona come una chat che richiede di approvare un’azione prima che venga eseguita. Se il processo aziendale richiede l&#39;approvazione, inserire l&#39;approvazione nello scenario prima del modulo Elabora un prompt utente.

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Connessione]</td>
   <td><p>Per istruzioni sulla connessione dell'account Adobe Journey Optimizer a Workfront Fusion, vedere <a href="#connect-adobe-journey-optimizer-mcp-to-workfront-fusion" class="MCXref xref">Connettere Adobe Journey Optimizer MCP a Workfront Fusion</a> in questo articolo.</p><p>Quando selezioni una connessione, il modulo carica i campi dello strumento.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Nome sandbox]</td>
   <td><p>Facoltativo. Inserisci o mappa il nome esatto della sandbox di Adobe Journey Optimizer in cui desideri inserire il prompt. Campo di testo, non elenco. Per ulteriori informazioni, vedere <a href="#sandbox-name" class="MCXref xref">Nome sandbox</a> in questo articolo.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Strumenti di sola lettura (suggerimento server)]</td>
   <td><p>Select gli strumenti etichettati dal servizio Adobe Journey Optimizer MCP come di sola lettura e che il prompt può utilizzare. Il numero di strumenti disponibili viene visualizzato nell'etichetta del campo. Per selezionarli tutti, selezionare <b>[!UICONTROL Select all]</b>. Select solo gli strumenti necessari al prompt. L'etichetta di sola lettura del servizio è un suggerimento, non una garanzia che uno strumento non possa modificare i dati.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Strumenti di scrittura (suggerimento server)]</td>
   <td><p>Select gli strumenti che il prompt può utilizzare per modificare un elemento, ad esempio per creare o aggiornare un elemento. Il numero di strumenti disponibili viene visualizzato nell'etichetta del campo. Select è uno strumento di scrittura solo quando l'azione desiderata lo richiede e il processo aziendale lo autorizza.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Strumenti con autorizzazioni sconosciute]</td>
   <td><p>Questo campo viene visualizzato solo quando il servizio MCP di Adobe Journey Optimizer offre strumenti che non sono stati etichettati come strumenti di sola lettura o di scrittura. Esaminare ogni strumento singolarmente prima di selezionarlo. Non presumere che questi strumenti siano di sola lettura.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Immettere il prompt]</td>
   <td><p>Immetti o mappa l’attività che desideri che l’intelligenza artificiale esegua. Il prompt non può essere vuoto. Può essere un massimo di 10.000 unità di stringa JavaScript, contate prima che gli spazi all’inizio e alla fine vengano rimossi. Alcuni caratteri, tra cui alcune emoji, contano come due unità. Specificare l'attività, il contesto necessario e l'azione desiderata.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL LLM key] <i>(Facoltativo, avanzato)</i></td>
   <td>
    <p>Select la chiave per il provider di intelligenza artificiale. Se lasci vuoto questo campo, il modulo utilizza Adobe Managed AI, che deve essere stata configurata dall’amministratore di Fusion. Per ulteriori informazioni, vedere <a href="#ai-provider" class="MCXref xref">Provider di IA</a> in questo articolo.</p>
   </td>
  </tr>
 </tbody>
</table>

<!-- BECKY CHECK ME: Field order and labels come from the writer handoff, not from a screenshot. Confirm the exact labels (including Sandbox name and the (server hint) suffixes), the order of the fields, and whether LLM key appears first in the dialog as it does in the Customer Journey Analytics MCP module. Screenshots of the deployed module are still needed. -->

### Selezione dello strumento {#tool-selection}

* Il modello di IA può utilizzare solo gli strumenti selezionati. Se non selezionate alcun utensile, il modello non dispone di utensili. Ciò non significa che tutti gli strumenti siano consentiti.
* Il riferimento a uno strumento nel prompt non lo abilita.
* Il modulo legge l’elenco degli strumenti dal servizio connesso quando selezioni la connessione. Gli strumenti visualizzati possono cambiare. Se uno strumento selezionato non è più disponibile o si sposta su un altro gruppo, riaprire il modulo e selezionare nuovamente gli strumenti.
* I gruppi di sola lettura, scrittura e sconosciuto riflettono le etichette del servizio. Non sono decisioni di autorizzazione. Uno strumento nel gruppo di sola lettura non è risultato innocuo.
* Il prompt può richiedere un&#39;azione, ad esempio creare, aggiornare, pubblicare, attivare, eseguire o eliminare un elemento, solo se è stato selezionato uno strumento in grado di eseguire tale operazione. Il modulo non richiede una conferma prima dell’azione. Uno strumento consentito può essere eseguito durante lo scenario senza un altro passaggio di approvazione.
* Non selezionare tutti gli strumenti. Select il set più piccolo necessario per il prompt.
* Anche se non selezioni alcun strumento, il modulo convalida comunque la connessione e chiama il provider di intelligenza artificiale. Non è un test gratuito della connessione e un provider di intelligenza artificiale può addebitarlo.

### Nome sandbox {#sandbox-name}

Il campo **[!UICONTROL Nome sandbox]** fornisce alla richiesta un&#39;unica sandbox in cui lavorare.

| Situazione | Funzionamento del modulo |
| --- | --- |
| Immetti il nome di una sandbox | Workfront Fusion invia il nome della sandbox con ogni richiesta al servizio MCP di Adobe Journey Optimizer e comunica al modello di intelligenza artificiale di utilizzare tale nome per gli argomenti sandbox degli strumenti che ne necessitano. |
| Lascia vuoto il campo | Workfront Fusion non invia alcun nome di sandbox. Il modello di IA utilizza i nomi esatti delle sandbox forniti dal prompt quando uno strumento ne richiede uno. |
| Uno strumento richiede una sandbox, non viene fornito nessuno o il nome non è chiaro | Il modello di IA non chiama tale strumento e la risposta richiede il nome esatto della sandbox. Il modulo non attende una risposta. Aggiungi il nome della sandbox al campo o al prompt, quindi esegui nuovamente lo scenario. |
| Il campo e il nome del prompt per sandbox diverse | Al modello di IA viene detto di mantenere il nome della sandbox dal campo. Evita conflitti come questo. |

Considera quanto segue:

* Inserisci il nome esatto della sandbox, non il titolo o l’ID. Il nome può contenere fino a 256 caratteri, prima che vengano rimossi gli spazi all’inizio e alla fine. Può contenere solo caratteri ASCII stampabili. Non sono consentiti tabulazioni, interruzioni di riga e altri caratteri di controllo.
* Non inserire più di un nome sandbox nel campo. Per lavorare con più sandbox, lascia vuoto il campo e assegna un nome a ciascuna sandbox nel prompt, se lo strumento selezionato lo supporta.
* Dopo aver modificato il nome della sandbox, controlla di aver selezionato lo strumento.
* L’immissione del nome di una sandbox non concede all’account tecnico l’autorizzazione per utilizzarla e non garantisce che il modello AI utilizzi correttamente il nome in ogni chiamata dello strumento. Controlla gli argomenti utilizzati dallo strumento nei dettagli della risposta.
* I nomi delle sandbox immessi nelle versioni precedenti della connessione o del modulo vengono ignorati.

### Provider di IA {#ai-provider}

Il provider di intelligenza artificiale utilizzato dal modulo è separato dalle credenziali di Adobe Journey Optimizer. L’ID client, il segreto client e gli ambiti non si autenticano con il provider di intelligenza artificiale e una chiave LLM non concede autorizzazioni all’account tecnico. Se il provider di IA non è configurato, il modulo restituisce un errore. L’elaborazione di una richiesta può comportare costi aggiuntivi da parte del provider di intelligenza artificiale.

* **Adobe Managed AI:** Il modulo utilizza questo provider se si lascia vuoto il campo **[!UICONTROL LLM key]**. L&#39;amministratore di Fusion lo configura. Se l’amministratore non ha configurato Adobe Managed AI, non funziona una chiave LLM vuota.
* **OpenAI o Anthropic:** Select una chiave LLM contenente il provider e la relativa chiave API.
* **Amazon Bedrock:** Select una chiave LLM contenente l&#39;area geografica, l&#39;ID della chiave di accesso e la chiave di accesso segreta.

<!-- BECKY CHECK ME: Confirm the LLM key dialog and the approved models and data handling with the owner, and confirm what to tell users about the administrator's Adobe Managed AI settings. The handoff says not to publish model names, regional availability, pricing, or entitlement claims without owner confirmation. -->

### Uscita modulo

Il modulo restituisce i risultati nella raccolta **[!UICONTROL Dati]**:

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader"><code>data.response</code></td>
   <td>Testo della risposta del modello di IA. Una risposta testuale non prova che l'operazione descritta sia stata eseguita correttamente.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail</code></td>
   <td>Record dell'esecuzione: ID sessione, prompt originale, ora di inizio, ora di fine, durata totale, stato, risposta finale, chiamate dello strumento e conteggi di chiamate dello strumento totali, riuscite e non riuscite.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail.toolCalls</code></td>
   <td>Una voce per ogni chiamata allo strumento: ID, nome dello strumento, nome del client, argomenti, ora di inizio, ora di fine, durata, se riuscita, il relativo ordine nella sequenza e il relativo output. Utilizzare queste voci per verificare quale strumento è stato eseguito e quali argomenti sono stati utilizzati.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.summary</code></td>
   <td>L’esecuzione si è ridotta al totale delle chiamate dello strumento, delle chiamate riuscite, delle chiamate non riuscite, del tempo di elaborazione e dello stato.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.usage</code></td>
   <td>Facoltativo. L’utilizzo del modello di IA osservato da Workfront Fusion: stato, numero di richieste di modelli, richieste con informazioni sull’utilizzo, token di input, token di output, token totali e token di input di lettura e scrittura nella cache. Questa non è una fattura e non include l'utilizzo da parte di Adobe Journey Optimizer. I valori mancanti indicano che l’utilizzo non è stato segnalato. Un valore pari a zero è un valore riportato.</td>
  </tr>
 </tbody>
</table>

Se l’esecuzione non riesce, il modulo può restituire un errore invece dell’output precedente. Prima di basarti sulla risposta, controlla i singoli output dello strumento, i messaggi di errore e lo stato.

I prompt, i valori mappati, gli argomenti degli strumenti e i risultati possono includere informazioni riservate. Non includere record o credenziali di clienti reali in prompt o esempi.

## Esempi

I prompt riportati di seguito sono solo esempi. Sostituire ogni segnaposto con un valore reale che si è autorizzati a utilizzare. Prima di utilizzare un esempio, aprire il modulo e controllare il nome reale e gli argomenti di ogni strumento selezionato. Non fare affidamento sull&#39;esempio per scegliere uno strumento.

<!-- BECKY CHECK ME: The handoff says these examples are writing examples, not executed or certified tool recipes, and that no successful customer-facing example has been verified. Recorded business-read attempts returned HTTP 403. Replace or confirm these examples after the owner provides an approved, bounded, non-mutating run. Do not name specific tools or add argument JSON until the live schema is checked. -->

### Recupera un numero limitato di elementi

1. Select il nome della sandbox nel campo **[!UICONTROL Nome sandbox]**. Immettere ad esempio `<EXACT_SANDBOX_NAME>`.
1. Select un solo strumento, uno strumento Adobe Journey Optimizer recensito che elenca i percorsi.
1. Nel campo **[!UICONTROL Immettere la richiesta]**, immettere:

   > Utilizzare solo lo strumento di elenco selezionato per recuperare al massimo cinque record di percorso e riepilogare gli identificatori e i campi effettivamente restituiti. Non creare, aggiornare, pubblicare, attivare, eseguire o eliminare nulla. Se lo strumento non è in grado di eseguire questa operazione o se manca l’input richiesto, non chiamarlo e spiega la limitazione. Segnalare gli errori di accesso anziché inventare i record.

Il limite di cinque record e l’istruzione di non modificare nulla sono istruzioni per il modello AI. Non vengono applicate da Workfront Fusion. Ciò che lo strumento può fare dipende dallo strumento e dalle autorizzazioni dell’account tecnico.

### Fornisci la sandbox nel prompt

Lascia vuoto il campo **[!UICONTROL Nome sandbox]** e assegna il nome della sandbox nel prompt:

> Nella sandbox `<EXACT_SANDBOX_NAME>`, utilizzare solo lo strumento di elenco selezionato per recuperare al massimo cinque record di percorso e riepilogare gli identificatori e i campi effettivamente restituiti. Non cambi nulla.

Se nel campo non è presente il nome di una sandbox, Workfront Fusion non invia alcun nome di sandbox. Alcuni strumenti potrebbero richiedere più contesto di richiesta, pertanto questo approccio non funziona per tutti gli strumenti.

### Spiegare il testo senza utilizzare i dati Adobe Journey Optimizer

Select senza strumenti e immetti:

> Spiegare questa nota di pianificazione del percorso in tre punti: `<NON-SENSITIVE_TEXT>`. Utilizza solo il testo fornito qui. Non recuperare o modificare dati Adobe Journey Optimizer.

Il modulo utilizza ancora il provider di intelligenza artificiale, che può comportare costi aggiuntivi. In questo esempio non viene visualizzato l’accesso a Adobe Journey Optimizer.

## Risoluzione dei problemi

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">Il modulo o la connessione server-to-server non è disponibile</td>
   <td>Il connettore potrebbe non essere ancora disponibile nell’ambiente. Contattare l'amministratore di Fusion. Riapri il modulo e seleziona di nuovo la connessione per ricaricare i campi.</td>
  </tr>
  <tr>
   <td role="rowheader">Impossibile creare la connessione perché la richiesta del token non riesce</td>
   <td>Chiedi all’amministratore di controllare l’ID client, il segreto client e gli ambiti esatti elencati da Adobe Developer Console per le credenziali Adobe Journey Optimizer.</td>
  </tr>
  <tr>
   <td role="rowheader">La richiesta del token funziona, ma il controllo della connessione non riesce</td>
   <td>Un solo token non è sufficiente. Verificare con l'amministratore l'accesso di rete al servizio Adobe Journey Optimizer MCP e le autorizzazioni Adobe Journey Optimizer dell'account tecnico.</td>
  </tr>
  <tr>
   <td role="rowheader">I campi dello strumento non vengono caricati</td>
   <td>I campi dello strumento vengono caricati solo dopo la convalida della connessione e il modulo ha trovato gli strumenti disponibili. Controllare la connessione e il messaggio di errore visualizzato.</td>
  </tr>
  <tr>
   <td role="rowheader">Un errore indica che il nome della sandbox non è valido</td>
   <td>Inserisci il nome esatto della sandbox, non il titolo o l’ID. Utilizza solo caratteri ASCII stampabili, senza tabulazioni o interruzioni di riga e non più di 256 caratteri. Immettere un solo nome e mappare un valore costituito da testo.</td>
  </tr>
  <tr>
   <td role="rowheader">La risposta richiede una sandbox o altro input mancante</td>
   <td>Aggiungi il nome esatto della sandbox o un altro input mancante al campo o al prompt, quindi esegui nuovamente lo scenario. Il modulo non può attendere una risposta durante un’esecuzione.</td>
  </tr>
  <tr>
   <td role="rowheader">Un errore indica che uno strumento selezionato non è più disponibile</td>
   <td>Riaprire il modulo, controllare l'elenco corrente degli strumenti e selezionare di nuovo lo strumento desiderato. Il modulo non seleziona un altro strumento.</td>
  </tr>
  <tr>
   <td role="rowheader">Il servizio restituisce HTTP 401 o 403</td>
   <td>Rivolgiti al tuo amministratore Adobe Journey Optimizer per verificare l’autorizzazione dell’account tecnico e il contesto della richiesta. Questi errori di per sé non mostrano quale ruolo manca, se la sandbox esiste o se il problema può essere risolto da un ambito o da un nome di sandbox diverso.</td>
  </tr>
  <tr>
   <td role="rowheader">Un errore indica che manca la configurazione di IA</td>
   <td>Configura una chiave LLM per il provider di intelligenza artificiale o chiedi all’amministratore di Fusion di configurare Adobe Managed AI. Le credenziali Adobe Journey Optimizer non sono credenziali del provider di IA.</td>
  </tr>
  <tr>
   <td role="rowheader">L’output non contiene chiamate allo strumento</td>
   <td>Verifica di aver selezionato gli strumenti. Se non avete selezionato nessuno (None), il modello non contiene utensili. Il modello potrebbe anche aver deciso di non chiamare uno strumento, ad esempio perché manca il contesto richiesto. Una risposta senza chiamate allo strumento non contiene dati live Adobe Journey Optimizer.</td>
  </tr>
  <tr>
   <td role="rowheader">L’esecuzione segnala un errore di elaborazione</td>
   <td>Rivedi lo stato e gli output dello strumento prima di eseguire nuovamente lo scenario. Il modulo non riprova da solo e un’operazione potrebbe essere già stata eseguita prima dell’errore. Non eseguire nuovamente uno scenario senza aver verificato se gli strumenti selezionati possono modificare i dati.</td>
  </tr>
 </tbody>
</table>

## Limitazioni

* Il modulo legge solo una pagina dell&#39;elenco strumenti dal servizio connesso. Se il servizio divide l’elenco degli strumenti tra le pagine, alcuni strumenti potrebbero non essere visualizzati.
* I risultati vengono generati da un modello di intelligenza artificiale. Il modulo non garantisce che il modello utilizzi correttamente gli strumenti o gli argomenti o che rimanga entro i limiti descritti in un prompt.
* Il modulo non garantisce un comportamento di sola lettura, non applica gli argomenti sandbox di ogni chiamata allo strumento e non ignora le autorizzazioni.
