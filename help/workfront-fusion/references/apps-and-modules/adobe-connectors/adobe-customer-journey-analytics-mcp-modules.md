---
title: Moduli MCP di Adobe Customer Journey Analytics
description: Con i moduli MCP di Adobe Customer Journey Analytics, puoi eseguire query sui dati di analisi utilizzando prompt in linguaggio naturale e utilizzare i risultati negli scenari Adobe Workfront Fusion.
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: fbb9fcd2a18859005b6fa6740f28da95647e2dc8
workflow-type: tm+mt
source-wordcount: '2183'
ht-degree: 11%
---
# Moduli MCP di Adobe Customer Journey Analytics

Utilizza Adobe Customer Journey Analytics MCP in Adobe Workfront Fusion per eseguire query su Customer Journey Analytics (CJA) utilizzando prompt in linguaggio naturale e utilizzare i risultati negli scenari. Puoi scoprire le visualizzazioni dati, le metriche, le dimensioni e altri componenti disponibili, eseguire rapporti e, facoltativamente, creare o aggiornare i componenti supportati tramite gli strumenti esplicitamente selezionati.

L’app si connette a CJA utilizzando le credenziali server-to-server di Adobe IMS OAuth. I dati e le operazioni disponibili dipendono dalle autorizzazioni CJA dell’account tecnico e dagli strumenti selezionati nel modulo.

Un provider di intelligenza artificiale elabora il prompt e seleziona tra gli strumenti consentiti. Le credenziali di CJA e quelle del provider di IA sono separate.

Per istruzioni sulla creazione di uno scenario, consulta gli articoli in [Creare scenari: indice degli articoli](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

Per informazioni sui moduli, consulta gli articoli in [Moduli: indice degli articoli](/help/workfront-fusion/references/modules/modules-toc.md).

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

* Accedere all’organizzazione Customer Journey Analytics e alle visualizzazioni dati che si desidera utilizzare.
* Progetto Adobe Developer Console con credenziali server-to-server OAuth e API Customer Journey Analytics.
* L’account tecnico assegnato a un profilo di prodotto API CJA appropriato.
* **Accesso in sola lettura MCP** per l&#39;individuazione dei componenti e l&#39;esecuzione dei report oppure **Accesso completo MCP** per operazioni di creazione e aggiornamento supportate. L’account tecnico necessita anche delle autorizzazioni CJA sottostanti per ogni azione richiesta.
* Un provider di intelligenza artificiale, configurato tramite la chiave LLM del modulo o tramite la configurazione di Adobe Managed AI dell’amministratore di Fusion.

Per informazioni sulla configurazione dei profili di prodotto, consulta [Autorizzazioni MCP](https://developer.adobe.com/analytics-mcp/docs/guides/permissions) nella documentazione di Adobe Analytics MCP.

## Collegare Adobe Customer Journey Analytics MCP a Workfront Fusion {#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion}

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
      <td>Immettere l'ID client dalle credenziali server-to-server di Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret] (Segreto client)</td>
      <td>Immettere il segreto client dalle credenziali server-to-server di Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL IMS Organization ID]</td>
      <td>Immetti l’ID organizzazione IMS associato alla credenziale e l’organizzazione CJA che desideri utilizzare.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Ambiti]</td>
      <td><p>Immettere l'elenco esatto degli ambiti visualizzati per le credenziali server-to-server in Adobe Developer Console. Copia gli ambiti dalle credenziali. Non utilizzare ambiti da una vecchia integrazione utente-OAuth.</p><p>L’account tecnico necessita di un profilo di prodotto API CJA con accesso in sola lettura MCP o accesso completo MCP per la creazione e l’aggiornamento, oltre alle autorizzazioni CJA sottostanti.</p></td>
     </tr>
    </tbody>
   </table>

1. Fai clic su **[!UICONTROL Continua]** per creare la connessione e tornare al modulo.

Questa connessione non utilizza un accesso del browser. Non è necessario configurare un URI di reindirizzamento o fornire un token di aggiornamento. Workfront Fusion ottiene un token di accesso da Adobe IMS utilizzando le credenziali e, se necessario, lo rinnova.

La creazione di una connessione verifica l&#39;autenticazione e inizializza la connessione al server MCP. Non esegue un rapporto di analisi né chiama un provider di intelligenza artificiale. Una connessione riuscita non prova che un particolare strumento o visualizzazione dati sia autorizzato per l’account tecnico.

Non inserire mai segreti client, token di accesso o chiavi del provider di intelligenza artificiale in prompt, testo di input dello scenario o schermate.

## Modulo MCP Adobe Customer Journey Analytics e relativi campi

Quando configuri il modulo MCP di Adobe Customer Journey Analytics, Workfront Fusion visualizza i campi elencati di seguito. Insieme a questi, potrebbero essere mostrati campi aggiuntivi, a seconda di fattori come il livello di accesso nell’app o nel servizio. Un titolo in grassetto in un modulo indica un campo obbligatorio.

Se visualizzi il pulsante Map (Mappa) sopra un campo o una funzione, puoi utilizzarlo per impostare variabili e funzioni per tale campo. Per ulteriori informazioni, consulta [Mappare le informazioni da un modulo a un altro](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Pulsante di attivazione/disattivazione Mappa](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

Attualmente, nel connettore MCP di Adobe Customer Journey Analytics è presente un solo modulo. Il reporting e le operazioni dei componenti sono strumenti utilizzati da questo modulo. Non sono moduli separati.

### Elabora un prompt utente

Questo modulo invia un prompt in linguaggio naturale a Customer Journey Analytics e restituisce la risposta. Un modello di IA utilizza gli strumenti selezionati per eseguire la richiesta.

Questo modulo non è interattivo. Non funziona come una sessione di chat in cui viene richiesto di approvare un’operazione di scrittura prima che venga eseguita. Se il processo aziendale richiede l&#39;approvazione, inserire l&#39;approvazione nello scenario prima di un passaggio che possa scrivere o modificare i dati.

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL LLM key] <i>(Facoltativo, avanzato)</i></td>
   <td>
    <p>Select la chiave per il provider di intelligenza artificiale. Lascia vuoto questo campo solo se l’amministratore di Fusion ha configurato Adobe Managed AI.</p>
    <ul>
     <li><p><b>OpenAI o Anthropic</b>: Select è una chiave che contiene il provider e la chiave API. Le impostazioni del modello e del token dipendono dalla configurazione della chiave.</p></li>
     <li><p><b>Amazon Bedrock</b>: Select è una chiave che contiene l'area geografica, l'ID della chiave di accesso e la chiave di accesso segreta.</p></li>
    </ul>
    <p>Le credenziali di CJA non si autenticano con il provider di intelligenza artificiale. Se non è configurato alcun provider, il modulo restituisce un errore. L’elaborazione di una richiesta può comportare costi aggiuntivi da parte del provider di intelligenza artificiale.</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connessione]</td>
   <td><p>Per istruzioni sulla connessione dell'account Customer Journey Analytics a Workfront Fusion, vedere <a href="#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion" class="MCXref xref">Connettere Adobe Customer Journey Analytics MCP a Workfront Fusion</a> in questo articolo.</p><p>Quando selezioni una connessione, il modulo carica i campi dello strumento.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Strumenti di sola lettura (suggerimento server)]</td>
   <td><p>Select gli strumenti di sola lettura utilizzabili dal prompt. Il numero di strumenti disponibili viene visualizzato nell'etichetta del campo. Per selezionarli tutti, selezionare **[!UICONTROL Select all]**.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Strumenti di scrittura (suggerimento server)]</td>
   <td><p>Select gli strumenti che il prompt può utilizzare per modificare qualcosa, ad esempio per creare o aggiornare un componente. Select utilizza solo gli strumenti necessari. Il numero di strumenti disponibili viene visualizzato nell'etichetta del campo. Per selezionarli tutti, selezionare **[!UICONTROL Select all]**.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Strumenti con autorizzazioni sconosciute]</td>
   <td><p>Questo campo viene visualizzato solo se per alcuni strumenti non è stata riconosciuta un'annotazione di sola lettura. Consulta questi strumenti prima di abilitarli.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Immettere il prompt]</td>
   <td><p>Immettere o mappare la domanda o l'operazione che si desidera eseguire con IA. Il prompt può contenere fino a 10.000 unità di stringa JavaScript. Alcuni caratteri, tra cui alcune emoji, contano come due.</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL ID visualizzazione dati]</td>
   <td><p>Facoltativo. Inserisci o mappa l’ID di una visualizzazione dati. Il modulo comunica al modello di intelligenza artificiale di utilizzare questo ID negli strumenti che ne hanno bisogno. Ciò non limita i dati a cui la connessione può accedere. L'accesso è controllato da CJA.</p></td>
  </tr>
 </tbody>
</table>

#### Selezione dello strumento

* Il modello di IA può utilizzare solo gli strumenti selezionati. Se non selezionate alcun utensile, il modello non dispone di utensili. Ciò non significa che tutti gli strumenti siano consentiti.
* Il riferimento a uno strumento nel prompt non lo abilita.
* L&#39;elenco degli strumenti proviene dal server connesso. Se uno strumento selezionato non è più disponibile o modifica i gruppi, riaprire il modulo e aggiornare la selezione.
* I gruppi riflettono le annotazioni provenienti dal server. Non garantiscono che uno strumento sia innocuo o autorizzato. Ad esempio, uno strumento come `setDefaultSessionDataViewId` può modificare lo stato persistente del server, anche se il server lo classifica come di sola lettura. Non selezionarlo per il reporting ordinario a meno che non si desideri tale modifica.
* Per scrivere, chiedete esplicitamente l&#39;operazione nel prompt e selezionate solo gli strumenti necessari. Le autorizzazioni di CJA sono ancora valide. Viene applicato l&#39;elenco di strumenti selezionato. Le istruzioni nel prompt non rappresentano un limite di sicurezza equivalente.

#### Visualizzazioni dati

Il campo **[!UICONTROL ID visualizzazione dati]** guida il modello di IA. Non limita gli strumenti che possono accedere a quale visualizzazione dati.

* Per lavorare con una visualizzazione dati, immetti il relativo ID nel campo e identifica la visualizzazione dati nel prompt. Controlla l’audit trail per verificare l’ID effettivamente utilizzato.
* Per lavorare con più visualizzazioni dati, identificale nel prompt e specifica se elaborarle tutte, solo le prime o una specifica. Lascia vuoto il campo **[!UICONTROL ID visualizzazione dati]**. Un elenco di ID da soli non indica in modo affidabile al modello di esaminarli tutti.
* Non aggiungere totali da diverse visualizzazioni dati a meno che non sia stato confermato che sono confrontabili e non si sovrappongono.

#### Output

Il modulo restituisce i risultati nella raccolta **[!UICONTROL Dati]**:

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader"><code>data.response</code></td>
   <td>La risposta finale del modello di intelligenza artificiale, nel linguaggio naturale. Non è uno schema di rapporto garantito.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail</code></td>
   <td>Dettagli sull’esecuzione, tra cui il prompt, l’identificatore della sessione, la tempistica e le chiamate dello strumento quando il runtime le segnala.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail.toolCalls[]</code></td>
   <td>Gli strumenti chiamati, con i relativi argomenti, l'output, l'esito positivo, la sequenza e la tempistica. I nomi degli strumenti nell’audit trail possono includere un prefisso del server. Ad esempio, <code>cja__runReport</code> corrisponde a <code>runReport</code> nel campo dello strumento.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.summary</code></td>
   <td>Conteggi sintetici, stato e tempo di elaborazione.</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.usage</code></td>
   <td>Facoltativo. Il numero di richieste e token di IA segnalati dal runtime. Questa non è una metrica aziendale di CJA o un'istruzione di fatturazione. I conteggi possono essere mancanti o parziali.</td>
  </tr>
 </tbody>
</table>

Per verificare i risultati di un rapporto, esamina le chiamate dello strumento e il relativo output nella traccia di audit, non solo la risposta finale. Una risposta può avere esito positivo senza chiamare alcuno strumento CJA.

Uno zero restituito dall’API di reporting è un risultato valido per tale visualizzazione dati, metrica, filtri e periodo. Ciò non significa che la tua organizzazione non disponga di dati di analisi. Le righe mancanti, i dati non disponibili e gli errori dello strumento non sono zeri.

Considera i risultati di analisi e audit trail come dati sensibili e applica i normali controlli di accesso, conservazione e condivisione.

## Esempi

Questi sono prompt di esempio. I risultati dipendono dalle autorizzazioni e dai dati. Sostituire i segnaposto con i valori che si è autorizzati a utilizzare. Select gli strumenti elencati per ogni esempio nei campi degli strumenti e lascia deselezionati gli strumenti di scrittura e gli strumenti con autorizzazioni sconosciute.

### Esempio: scoprire le visualizzazioni dati accessibili

Select lo strumento `findDataViews` e utilizzare il seguente prompt:

```text
List the CJA data views accessible to this connection.
Return their actual names and IDs.
Report errors or empty results honestly.
Do not create or modify anything.
```

### Esempio: scoprire metriche e dimensioni

Select gli strumenti `findMetrics` e `findDimensions` e utilizzare il seguente prompt:

```text
For data view <DATA_VIEW_ID>, retrieve up to five metrics and five
dimensions. Return the actual names and IDs, grouped by type.
Use only retrieved results. Do not create or modify anything.
```

### Esempio: eseguire un rapporto giornaliero

Select gli strumenti `describeCja`, `findMetrics`, `findDimensions` e `runReport` e utilizza il seguente prompt:

```text
For data view <DATA_VIEW_ID>, discover an available count metric
and daily time dimension. Run a daily report from <START_DATE>
through <END_DATE>, inclusive, using the tool's supported date format.

Return the actual data-view ID, metric and dimension names and IDs,
the exact date range, and the daily values.
Do not invent values or substitute missing data with zero.
Report any error or missing required component.
Do not create or modify anything.
```

Utilizza date esplicite e un periodo che sai contenere dati.

## Risoluzione dei problemi

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">La connessione non può ottenere un token Adobe IMS</td>
   <td>Controlla l’ID client, il segreto client, gli ambiti e l’organizzazione. Copia gli ambiti dalle credenziali in Adobe Developer Console. Non incollare le credenziali nei thread di supporto.</td>
  </tr>
  <tr>
   <td role="rowheader">Si è verificato un errore di autorizzazione</td>
   <td>Controlla il profilo di prodotto dell’account tecnico, il relativo accesso MCP e l’autorizzazione CJA sottostante per l’azione richiesta. Dopo aver modificato le autorizzazioni, riconnettiti come indicato nella guida alle autorizzazioni MCP di Adobe.</td>
  </tr>
  <tr>
   <td role="rowheader">I campi degli strumenti non vengono caricati oppure uno strumento selezionato non è più disponibile</td>
   <td>Controlla la connessione, riapri il modulo e aggiorna la selezione dello strumento.</td>
  </tr>
  <tr>
   <td role="rowheader">Il modulo restituisce un errore per cui Adobe Managed AI richiede un URL gateway e una chiave API</td>
   <td>Chiedi all’amministratore di Fusion di configurare Adobe Managed AI o di selezionare una chiave LLM supportata nel modulo. Non sono credenziali di CJA.</td>
  </tr>
  <tr>
   <td role="rowheader">La risposta è amichevole, ma non ha alcun risultato CJA</td>
   <td>Controlla l’audit trail. Select utilizza solo gli strumenti necessari per la richiesta. Un saluto non ha bisogno di CJA.</td>
  </tr>
  <tr>
   <td role="rowheader">Un report ha esito positivo, ma mostra degli zeri</td>
   <td>Confronta le stesse visualizzazioni dati, metriche, filtri e date in CJA Workspace. Non presumere che tutti i dati siano vuoti.</td>
  </tr>
  <tr>
   <td role="rowheader">Viene eseguita una query su una sola visualizzazione dati, anche se ne sono elencate diverse</td>
   <td>Indica al prompt di esaminare ogni visualizzazione dati e limitare l’ambito. Controlla <code>dataViewId</code> di ogni chiamata dello strumento nell'audit trail.</td>
  </tr>
  <tr>
   <td role="rowheader">Il token scade mentre il prompt è in esecuzione</td>
   <td>Controlla l’audit trail e convalida la connessione prima di riprovare. Il modulo non riproduce automaticamente il prompt dopo un errore 401 e le chiamate precedenti potrebbero avere già dei dati scritti.</td>
  </tr>
 </tbody>
</table>

## Limitazioni

* Il modulo legge una pagina dell’elenco degli strumenti dal server. Se il catalogo del server contiene più pagine, gli strumenti nelle pagine successive potrebbero non essere visualizzati.
* L’esecuzione dello strumento dipende dal provider e dal modello di intelligenza artificiale, dagli schemi di strumenti, dalle autorizzazioni e dai dati. Il numero di chiamate allo strumento, il tempo e il costo del token variano.
* I flussi di lavoro di scrittura vengono eseguiti automaticamente. Workfront Fusion non fornisce un passaggio di approvazione generale o un rollback.

