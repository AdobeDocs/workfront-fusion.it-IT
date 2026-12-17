---
title: Analizzatore nei moduli di Acrobat
description: In uno scenario Adobe Workfront Fusion, puoi caricare i documenti in Analyzer in Acrobat, cercare i documenti elaborati e recuperare le informazioni strutturate estratte da essi.
author: Becky
feature: Workfront Fusion, Digital Content and Documents
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
source-git-commit: 9ac4e656c05bdb453f45bf1c3610d36e2fbbdeef
workflow-type: tm+mt
source-wordcount: '1340'
ht-degree: 30%
---
# Moduli [!DNL Analyzer in Acrobat]

In uno scenario Adobe Workfront Fusion, è possibile caricare i documenti in [!DNL Analyzer in Acrobat], cercare i documenti elaborati e recuperare le informazioni strutturate estratte da essi.

[!DNL Analyzer in Acrobat] elabora i documenti (PDF, DOC e DOCX) e ne estrae informazioni strutturate e verificabili. Puoi utilizzare i valori estratti per automatizzare i flussi di lavoro. Ad esempio, è possibile compilare un modulo da un contratto allegato a una richiesta.

Per istruzioni sulla creazione di uno scenario, consulta gli articoli in [Creare scenari: indice degli articoli](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md).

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

Per utilizzare i moduli [!DNL Analyzer in Acrobat], è necessario disporre di un account tecnico in Adobe Developer Console. Un account tecnico utilizza l’autenticazione server-to-server OAuth, pertanto la connessione non dipende dall’accesso di un singolo utente.

Per creare un account tecnico, devi disporre dell’accesso per sviluppatori o essere l’amministratore di sistema per la tua organizzazione.

Per istruzioni sulla creazione di un account tecnico, consulta [Panoramica API REST di Adobe Acrobat Analyzer](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer) nella documentazione per gli sviluppatori di Adobe Acrobat Sign.

Per caricare i documenti, la connessione deve agire per conto di un utente. L’utente deve trovarsi nello stesso account dell’account tecnico e deve esserne inserito nell&#39;elenco Consentiti. Per informazioni sulla inserisce nell&#39;elenco Consentiti di un utente, consulta &quot;Abilitare l&#39;accesso X-On-Behalf-of&quot; nella [Panoramica API REST di Adobe Acrobat Analyzer](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer).

## Connettere [!DNL Analyzer in Acrobat] a Workfront Fusion {#connect-analyzer-in-acrobat-to-workfront-fusion}

Per creare una connessione a [!DNL Analyzer in Acrobat], è necessario l&#39;ID client, il segreto client e gli ambiti dalle credenziali server-to-server OAuth nel progetto Adobe Developer Console. Per informazioni, vedere [Prerequisiti](#prerequisites).

1. In qualsiasi modulo [!DNL Analyzer in Acrobat], fai clic su **[!UICONTROL Aggiungi]** accanto al campo **[!UICONTROL Connessione]**.
1. Compila i seguenti campi:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name] (Nome della connessione)</td>
      <td>Specifica un nome per la connessione.</td>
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
      <td role="rowheader">[!UICONTROL Adobe IMS environment] (Avanzato)</td>
      <td>Select l’ambiente Adobe IMS che emette il token di accesso per le tue credenziali. Il valore predefinito è <b>[!UICONTROL Production]</b>.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL per conto dell'utente]</td>
      <td>
       <p>Immettere l'utente per il quale la connessione agisce, nel formato <code>email:{email}</code> o <code>userid:{userGuid}</code>.</p>
       <p>Questo campo è necessario per caricare i documenti. È facoltativo per altre operazioni. L’utente deve trovarsi nello stesso account del tuo account tecnico e deve essere inserito nell'elenco Consentiti. Se lasci vuoto questo campo, il chiamante viene prelevato dal token di accesso.</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL ID client]</td>
      <td>Immetti l'ID client dalle credenziali Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Segreto client]</td>
      <td>Immetti il segreto client dalle credenziali Adobe Developer Console.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Ambiti]</td>
      <td>Immetti gli ambiti separati da virgole dalle credenziali Adobe Developer Console. Il valore predefinito è <code>openid,AdobeID,additional_info.projectedProductContext</code>.</td>
     </tr>
    </tbody>
   </table>

1. Fai clic su **[!UICONTROL Continua]** per creare la connessione e tornare al modulo.

## Moduli [!DNL Analyzer in Acrobat] e relativi campi

Quando configuri i moduli [!DNL Analyzer in Acrobat], in Workfront Fusion vengono visualizzati i campi elencati di seguito. Insieme a questi, potrebbero essere visualizzati altri campi di [!DNL Analyzer in Acrobat], a seconda di fattori quali il tuo livello di accesso nell’app o nel servizio. Un titolo in grassetto in un modulo indica un campo obbligatorio.

Se visualizzi il pulsante Map (Mappa) sopra un campo o una funzione, puoi utilizzarlo per impostare variabili e funzioni per tale campo. Per ulteriori informazioni, consulta [Mappare le informazioni da un modulo a un altro](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Pulsante di attivazione/disattivazione Mappa](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Documenti](#documents)
* [Attributi](#attributes)
* [Altro](#other)

### Documenti

* [Trova documenti](#find-documents)
* [Ottieni valori estratti](#get-extracted-values)
* [Caricare un documento](#upload-a-document)

#### [!UICONTROL Trova documenti]

Questo modulo cerca i documenti o ne recupera lo stato di elaborazione.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Analyzer in Acrobat] a Workfront Fusion, vedere <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connettere Analyzer in Acrobat a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Espressione filtro]</td>
   <td>Immettere o mappare un'espressione di filtro come oggetto [!DNL Analyzer in Acrobat] <code>FilterExpression</code>. L'oggetto supporta <code>andExpressions</code> o <code>filter</code> nidificati.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Limite]</td>
   <td>Immettere o mappare il numero massimo di documenti che il modulo deve restituire durante ogni ciclo di esecuzione dello scenario. Il valore predefinito è <code>10</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL ID documento]</td>
   <td>Per ogni documento che si desidera trovare, fare clic su <b>Aggiungi elemento</b> e immettere o mappare l'ID del documento.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL ID raccolta]</td>
   <td>Immettere o mappare l'ID della raccolta che contiene i documenti che si desidera trovare.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL ID connettore]</td>
   <td>Immetti o mappa l’ID del connettore da cui provengono i documenti.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Attribute IDs]</td>
   <td>Per ogni attributo in base al quale si desidera filtrare i documenti, fare clic su <b>Aggiungi elemento</b> e immettere o mappare l'ID dell'attributo.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Stati]</td>
   <td>Per ogni stato di elaborazione in base al quale si desidera filtrare i documenti, fare clic su <b>Aggiungi elemento</b> e selezionare lo stato.</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL Recupera i valori estratti]

Questo modulo recupera i dettagli del documento e i valori degli attributi estratti.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Analyzer in Acrobat] a Workfront Fusion, vedere <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connettere Analyzer in Acrobat a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL ID documento]</td>
   <td>Immettere o mappare l'ID del documento per il quale si desidera recuperare i dettagli e i valori estratti.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL ID raccolta]</td>
   <td>Immettere o mappare l'ID della raccolta che contiene il documento.</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL Carica un documento]

Questo modulo carica un documento in [!DNL Analyzer in Acrobat] per l&#39;elaborazione.

>[!NOTE]
>
>Per caricare i documenti, è necessario il campo **[!UICONTROL Utente per conto proprio]** nella connessione.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Analyzer in Acrobat] a Workfront Fusion, vedere <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connettere Analyzer in Acrobat a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL File di origine]</td>
   <td>Seleziona un file di origine da un modulo precedente oppure mappa il nome e i dati del file di origine.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL ID raccolta]</td>
   <td>Per ogni raccolta a cui si desidera aggiungere il documento, fare clic su <b>Aggiungi elemento</b> e immettere o mappare l'ID della raccolta.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: The screenshot shows the Source file options (a file from an earlier module, or Map) and the Collection IDs field, with no help text. The Source file description uses the standard wording from other connectors. Confirm the fields that appear when Map is selected, and confirm that Collection IDs are the collections that the uploaded document is added to. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### Attributi

* [Trovare attributi rilevanti](#find-relevant-attributes)

#### [!UICONTROL Trovare attributi rilevanti]

Questo modulo recupera i gruppi di attributi disponibili per la ricerca.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Analyzer in Acrobat] a Workfront Fusion, vedere <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connettere Analyzer in Acrobat a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Include]</td>
   <td>Per ogni origine attributo che si desidera includere nella risposta, fare clic su <b>Aggiungi elemento</b> e immettere o mappare l'origine. Se non si aggiunge alcun valore, il modulo verrà impostato automaticamente su <code>user</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Expand]</td>
   <td>Per ogni campo aggiuntivo da includere nella risposta, fare clic su <b>Aggiungi elemento</b> e immettere o mappare il campo. Se non ne aggiungi alcuna, la risposta non viene espansa.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Escludi]</td>
   <td>Per ogni stato dell'attributo che si desidera escludere dalla risposta, fare clic su <b>Aggiungi elemento</b> e immettere o mappare lo stato. Se non aggiungi alcun attributo, non viene escluso alcun attributo.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL ID raccolta]</td>
   <td>Immetti o mappa l’ID (UUID) di una raccolta in base al quale filtrare gli attributi.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm the values that can be added in the Includes, Expand, and Exclude fields, and add them to the descriptions above if users need them. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### Altro

* [Effettua chiamata API personalizzata](#make-a-custom-api-call)

#### [!UICONTROL Effettua chiamata API personalizzata]

Questo modulo effettua una chiamata API personalizzata all&#39;API [!DNL Analyzer in Acrobat] della tua organizzazione.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Analyzer in Acrobat] a Workfront Fusion, vedere <a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">Connettere Analyzer in Acrobat a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL URL]</p> </td> 
   <td> <p>Immettere un percorso relativo all'URL di base [!DNL Analyzer in Acrobat].</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL Metodo]</p> </td> 
   <td> <p>Seleziona il metodo di richiesta HTTP necessario per configurare la chiamata API. Per ulteriori informazioni, consulta <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">Metodi di richiesta HTTP</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Intestazioni]</td> 
   <td> <p>Aggiungi le intestazioni della richiesta sotto forma di oggetto JSON standard.</p> <p>Ad esempio: <code>{"Content-type":"application/json"}</code></p> <p> Workfront Fusion aggiunge automaticamente le intestazioni di autorizzazione.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Stringa di query]</td> 
   <td> <p>Inserisci la stringa di query della richiesta. Per ogni coppia chiave/valore, fare clic su <b>Aggiungi elemento</b> e immettere la chiave e il valore.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Corpo]</td> 
   <td> <p>Aggiungi il contenuto del corpo della chiamata API sotto forma di oggetto JSON standard.</p> <p>Nota:  <p>Quando utilizzi istruzioni condizionali come <code>if</code> nel codice JSON, racchiudi l’istruzione condizionale tra virgolette.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td> 
  </tr> 
 </tbody> 
</table>

