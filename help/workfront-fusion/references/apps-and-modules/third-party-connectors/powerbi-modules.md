---
title: Moduli Power BI
description: Adobe Workfront Fusion richiede una licenza Adobe Workfront Fusion oltre a una licenza Adobe Workfront.
author: Becky
feature: Workfront Fusion
exl-id: 73eb70e1-3f3d-419d-9cde-3ec3cda224f8
TQID: 'https://experienceleague.adobe.com/JYHqJHWDLrc6DDe6L8UwgKUCU0nxXib0ESCGYdMz4nQ'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e1f947788b59c7bc668bb5f751b8726ed2fd3177
workflow-type: tm+mt
source-wordcount: '3277'
ht-degree: 16%
---
# [!DNL Power BI] moduli

[!DNL Power BI] è un&#39;applicazione che consente di visualizzare e presentare dati alle parti interessate. Può acquisire dati da diverse fonti.

>[!NOTE]
>
>Workfront Fusion non è un&#39;origine dati. Anche se Workfront Fusion è in grado di creare e utilizzare origini dati, i dati non vengono memorizzati.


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
   <p>Se la tua organizzazione dispone di un pacchetto Workfront Select o Prime che non include Workfront Automation and Integration, dovrà acquistare Adobe Workfront Fusion.</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

Per ulteriori dettagli sulle informazioni contenute in questa tabella, consulta [Requisiti di accesso nella documentazione](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

Per informazioni sulle licenze di Adobe Workfront Fusion, consulta [Licenze di Adobe Workfront Fusion](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md).

+++

## Informazioni API di Microsoft Power BI

Il connettore Power BI di Microsoft utilizza quanto segue:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">URL di base</td> 
   <td> https://api.powerbi.com/v1.0</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Versione API</td> 
   <td> v1.0 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tag API</td> 
   <td>v1.0.2</td> 
  </tr>
 </tbody> 
 </table>

## Connettere [!DNL Power BI] a Workfront Fusion {#connect-power-bi-to-workfront-fusion}

* [Connettere Power BI a Workfront Fusion utilizzando un account personale](#connect-power-bi-to-workfront-fusion-using-a-personal-account)
* [Connettere Power BI a Workfront Fusion utilizzando un’entità servizio](#connect-power-bi-to-workfront-fusion-using-a-service-principal)

### Connettere Power BI a Workfront Fusion utilizzando un account personale

Per istruzioni sulla connessione dell&#39;account [!DNL Power BI] a Workfront Fusion con un account personale, vedere [Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base](/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md).

### Connettere Power BI a Workfront Fusion utilizzando un’entità servizio

È possibile creare una connessione che utilizza un&#39;entità servizio (una connessione API dell&#39;applicazione) invece di un account personale. Questa opzione è utile quando si desidera che la connessione venga eseguita come identità di un&#39;applicazione o di un servizio anziché come persona specifica. Questo può essere utile in modo che l’integrazione non si interrompa se, ad esempio, quella persona lascia l’azienda o modifica la propria password.

+++ Espandi per visualizzare le istruzioni per la connessione di Power BI ad Adobe Workfront Fusion utilizzando un’entità servizio.

>[!IMPORTANT]
>
>Questo tipo di connessione è disponibile per tutti i moduli [!DNL Power BI] ad eccezione dei moduli della categoria [App](#apps). I moduli App non supportano l&#39;autenticazione dell&#39;entità servizio. Per utilizzarli, crea una connessione con un account personale.

* [Prerequisiti per la connessione di Power BI a Workfront Fusion tramite un’entità servizio](#prerequisites-to-connecting-power-bi-to-workfront-fusion-using-a-service-principal)
* [Creare la registrazione dell’app in Microsoft Entra ID](#create-the-app-registration-in-microsoft-entra-id-service-principal)
* [Creare un segreto client](#create-a-client-secret-service-principal)
* [Raccogliere i dettagli di connessione](#collect-your-connection-details-service-principal)
* [Concedi all&#39;entità servizio l&#39;accesso a Power BI](#give-the-service-principal-access-to-power-bi)
* [Creare la connessione](#create-the-connection-service-principal)

#### Prerequisiti per la connessione di Power BI a Workfront Fusion tramite un’entità servizio

Per creare questa connessione, è necessario disporre dei seguenti elementi:

* Accesso **Amministratore globale** o **Amministratore applicazioni** in Microsoft Entra ID, per registrare l&#39;app. Se non disponi di questo accesso, chiedi a qualcuno del tuo team IT o di identità di completare quel passaggio al posto tuo.
* Accesso amministratore a Power BI, per consentire all’entità principale del servizio di accedere al contenuto Power BI. Spesso si tratta di una persona diversa da quella che gestisce l’Entra ID di Microsoft.

#### Creare la registrazione dell’app in Microsoft Entra ID (entità servizio) {#create-the-app-registration-in-microsoft-entra-id-service-principal}

1. Accedere al centro di amministrazione [!DNL Microsoft Entra].
1. Vai a **[!UICONTROL Registrazioni app]** > **[!UICONTROL Nuova registrazione]**.
1. Assegna all’app un nome chiaro e riconoscibile. Ad esempio, `Workfront Fusion Power BI Integration`.
1. Lascia vuoto **[!UICONTROL URI reindirizzamento]**. Questa connessione non richiede l&#39;accesso tramite un browser.
1. Select **[!UICONTROL Registra]**.
1. Continua con [Crea un segreto client](#create-a-client-secret-service-principal).

#### Creare un segreto client {#create-a-client-secret-service-principal}

1. Nella tua nuova registrazione all&#39;app, vai a **[!UICONTROL Certificati e segreti]**.
1. Select **[!UICONTROL Nuovo segreto client]**, aggiungi una descrizione e scegli un periodo di scadenza.
1. Select **[!UICONTROL Aggiungi]**.
1. Copia immediatamente il **[!UICONTROL Valore]** del segreto. Viene visualizzato una sola volta. Se esci prima di copiarlo, devi crearne uno nuovo.
1. Continua con [Raccogliere i dettagli della connessione](#collect-your-connection-details-service-principal).

#### Raccogliere i dettagli di connessione (entità servizio) {#collect-your-connection-details-service-principal}

1. Nella pagina **[!UICONTROL Panoramica]** della registrazione dell&#39;app, prendi nota dei seguenti valori. Immetti questi valori durante la creazione della connessione nel modulo.

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL ID tenant]</td>
      <td>Nella pagina Panoramica, con etichetta <b>ID directory (tenant)</b>.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL ID client]</td>
      <td>Nella pagina Panoramica, etichettato <b>ID applicazione (client)</b>.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret] (Segreto client)</td>
      <td>Il valore copiato in <a href="#create-a-client-secret-service-principal" class="MCXref xref">Crea un segreto client</a>.</td>
     </tr>
    </tbody>
   </table>

1. Continua con [Assegna all&#39;entità servizio l&#39;accesso a Power BI](#give-the-service-principal-access-to-power-bi).

#### Concedi all&#39;entità servizio l&#39;accesso a Power BI

La registrazione dell’app in Microsoft Entra ID ne crea solo l’identità. L&#39;app non ha ancora accesso ai dati di [!DNL Power BI]. Concedi l&#39;accesso in [!DNL Power BI].

Per istruzioni, consulta la documentazione di Power BI.

#### Creare la connessione {#create-the-connection-service-principal}

1. In un modulo [!DNL Power BI], fai clic su **[!UICONTROL Aggiungi]** accanto al campo [!UICONTROL Connessione] per aprire la casella **[!UICONTROL Crea connessione]**.
1. Nel campo [!UICONTROL Tipo di connessione], selezionare **[!UICONTROL Microsoft Power BI (Application API)]**.
1. Compila i campi seguenti:

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name] (Nome della connessione)</td>
      <td>Immettere un nome per la connessione che si sta creando.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL ID tenant]</td>
      <td>Immettere l'ID <b>Directory (tenant)</b> dalla pagina Panoramica della registrazione dell'app.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL ID client]</td>
      <td>Immettere l'<b>ID applicazione (client)</b> dalla pagina Panoramica della registrazione dell'app.</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret] (Segreto client)</td>
      <td>Immettere il valore segreto client copiato in <a href="#create-a-client-secret-service-principal" class="MCXref xref">Creare un segreto client</a>.</td>
     </tr>
    </tbody>
   </table>

1. Fai clic su **[!UICONTROL Continua]** per salvare la connessione e tornare al modulo.

   Se tutto è configurato correttamente, la connessione viene convalidata correttamente.

+++

## Moduli [!DNL Power BI] e relativi campi

Quando esegui la configurazione di [!DNL Power BI], Workfront Fusion mostra i campi elencati di seguito. Insieme a questi, potrebbero essere mostrati campi aggiuntivi, a seconda di fattori come il livello di accesso nell’app o nel servizio. Un titolo in grassetto in un modulo indica un campo obbligatorio.

Se visualizzi il pulsante Map (Mappa) sopra un campo o una funzione, puoi utilizzarlo per impostare variabili e funzioni per tale campo. Per ulteriori informazioni, vedere [Mappare le informazioni da un modulo all&#39;altro in Adobe Workfront Fusion](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Pulsante di attivazione/disattivazione Mappa](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Dashboard](#dashboards)
* [Rapporti](#reports)
* [Set di dati](#dataset)
* [App](#apps)
* [Altro](#other)

### Dashboard

* [Creare un dashboard](#create-a-dashboard)
* [Ottieni un dashboard](#get-a-dashboard)
* [Ottieni sezione dashboard](#get-a-dashboard-tile)
* [Elencare riquadri del dashboard](#list-dashboard-tiles)
* [Elenca dashboard](#list-dashboards)

#### [!UICONTROL Crea un dashboard]

Questo modulo di azione crea un nuovo dashboard.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Nome]</td>
      <td>Immettete o mappate un nome per il dashboard.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID gruppo]  </td>
      <td>Select o mappare l’ID del gruppo proprietario del nuovo dashboard.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Ottieni un dashboard]

Questo modulo di azione recupera i metadati di un dashboard specificato.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Inserisci un ID dashboard]</td>
      <td>
        <p>Select o mappa l’opzione per scegliere il dashboard per il quale recuperare i metadati.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Dashboard ID]</td>
      <td>
        <p>Inserisci o mappa l’ID del dashboard per cui desideri recuperare i metadati.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID gruppo]  </td>
      <td>Select o mappa l’ID del gruppo a cui appartengono le dashboard per le quali desideri recuperare i metadati.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Ottieni riquadro dashboard]

Questo modulo di azione recupera i metadati di una sezione del dashboard specificata.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Inserisci un ID dashboard]</td>
      <td>
        <p>Select o mappa l’opzione per scegliere i dettagli del dashboard da recuperare.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Dashboard ID]</td>
      <td>
        <p>Immetti o mappa l’ID del dashboard per il quale desideri recuperare i dettagli.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Tile ID]</td>
      <td>Immettere o mappare l'ID del riquadro [!DNL Power BI] per il quale si desidera recuperare i dettagli.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID gruppo]  </td>
      <td>Select o mappa l’ID del gruppo a cui appartiene la sezione da recuperare.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Elenca riquadri dashboard]

Questo modulo di ricerca recupera un elenco di riquadri del dashboard.

<table>
<col/>
<col/>
<tbody>
  <tr>
    <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Inserisci un ID dashboard]</td>
    <td>
      <p>Select o mappare l’opzione per scegliere il dashboard di cui desideri elencare le tessere.</p>
    </td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Dashboard ID]</td>
    <td>
      <p>Inserisci o mappa l’ID del dashboard contenente le tessere che desideri elencare.</p>
    </td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL ID gruppo]  </td>
    <td>Select o mappa l’ID del gruppo a cui appartengono le dashboard contenenti le tessere che desideri elencare.</td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Limite]  </td>
    <td>
      <p>Inserisci oppure mappa il numero massimo di record che il modulo potrà restituire durante ciascun ciclo di esecuzione dello scenario.</p>
    </td>
  </tr>
</tbody>
</table>

#### [!UICONTROL Elenca dashboard]

Questo modulo di ricerca recupera un elenco di dashboard.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID gruppo]  </td>
      <td>
        <p>Select o mappa l’ID del gruppo a cui appartengono le dashboard che desideri elencare.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limite]  </td>
      <td>
        <p>Inserisci oppure mappa il numero massimo di record che il modulo potrà restituire durante ciascun ciclo di esecuzione dello scenario.</p>
      </td>
    </tr>
  </tbody>
</table>

### Rapporti

* [Copiare un rapporto](#copy-a-report)
* [Eliminare un rapporto](#delete-a-report)
* [Ottieni un rapporto](#get-a-report)
* [Elencare rapporti](#list-reports)

#### [!UICONTROL Copia un report]

Questo modulo di azione copia un rapporto esistente.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Inserisci un ID report]</td>
      <td>
        <p>Select o mappare l’opzione per scegliere il rapporto da copiare.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID report]</td>
      <td>
        <p>Inserisci o mappa l’ID del rapporto da copiare.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID gruppo]  </td>
      <td>Select o mappare l’ID del gruppo a cui appartiene il rapporto da copiare.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Nome nuovo report copiato]</td>
      <td>Immettere o mappare un nome per il nuovo rapporto.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Eliminare un report]

Questo modulo di azione elimina un rapporto.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Inserisci un ID report]</td>
      <td>
        <p>Select o mappare l’opzione per scegliere il rapporto da eliminare.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID report]</td>
      <td>
        <p>Inserisci o mappa l’ID del rapporto da eliminare.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID gruppo]  </td>
      <td>Select o mappare l’ID del gruppo proprietario del rapporto che desideri eliminare.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Ottieni un report]

Questo modulo di azione recupera i metadati di un rapporto specificato.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Inserisci un ID report]</td>
      <td>
        <p>Select o mappa l’opzione per scegliere il rapporto per il quale desideri recuperare i metadati.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID report]</td>
      <td>
        <p>Inserisci o mappa l’ID del rapporto per il quale desideri recuperare i metadati.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID gruppo]  </td>
      <td>Select o mappare l’ID del gruppo a cui appartiene il rapporto per il quale desideri recuperare i metadati.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Elenca report]

Questo modulo di ricerca recupera un elenco di rapporti.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID gruppo]  </td>
      <td>
        <p>Select o mappare l’ID del gruppo a cui appartengono i rapporti che desideri elencare.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limite]  </td>
      <td>
        <p>Inserisci oppure mappa il numero massimo di record che il modulo potrà restituire durante ciascun ciclo di esecuzione dello scenario.</p>
      </td>
    </tr>
  </tbody>
</table>


### Set di dati

* [Aggiungere/eliminare righe in una tabella di set di dati](#add-or-delete-rows-in-a-dataset-table)
* [Creare un set di dati](#create-a-dataset)
* [Eliminare un set di dati](#delete-a-dataset)
* [Ottenere un set di dati](#get-a-dataset)
* [Elencare set di dati](#list-datasets)
* [Aggiornare un set di dati](#refresh-a-dataset)

#### [!UICONTROL Aggiungere o eliminare righe in una tabella di set di dati]

Questo modulo di azione aggiunge o elimina righe di una tabella di set di dati push specificata.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Immettere una tabella]</td>
      <td>Select o mappa l’opzione per selezionare il set di dati contenente la tabella da regolare.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID set di dati]</td>
      <td>Inserisci o mappa l’ID del set di dati contenente le righe da aggiungere o eliminare.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Nome Tabella]  </td>
      <td>
        <p>Immettere o mappare il nome della tabella contenente le righe che si desidera aggiungere o eliminare.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID gruppo]  </td>
      <td>Inserisci o mappa l’ID del gruppo proprietario del set di dati.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Select l'azione]</td>
      <td>
        <p>Select o mappare l’azione da eseguire.</p>
        <ul>
          <li>
            <p>[!UICONTROL Aggiungi righe]</p>
          </li>
          <li>
            <p>[!UICONTROL Elimina tutte le righe]</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Rows]</td>
      <td>
        <p>Aggiungi i campi riga.</p>
        <ul>
          <li>
            <p><b>[!UICONTROL Key]</b>
            </p>
            <p>Immetti o mappa il nome della chiave.</p>
          </li>
          <li>
            <p><b>[!UICONTROL Tipo di campo]</b>
            </p>
            <p>Select o mappa il tipo di campo:</p>
            <ul>
              <li>
                <p>Booleano</p>
              </li>
              <li>
                <p>Data</p>
              </li>
              <li>
                <p>Testo</p>
              </li>
              <li>
                <p>Numero</p>
              </li>
            </ul>
          </li>
          <li>
            <p>[!UICONTROL Valore]</p>
            <p>Immetti o mappa il valore chiave.</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Crea un set di dati]

Questo modulo di azione crea un nuovo set di dati.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Nome]</td>
      <td>Inserisci o mappa un nome per il set di dati.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID gruppo]  </td>
      <td>Select o mappa l’ID del gruppo proprietario del nuovo set di dati.</td>
    </tr>
    <tr>
      <td role="rowheader">Modalità predefinita [!UICONTROL]</td>
      <td>
        <p>Select o mappa la modalità predefinita per il set di dati:</p>
        <ul>
          <li>
            <p><b>[!UICONTROL As Azure]</b>: un set di dati con una connessione live a [!DNL Azure Analysis Service]</p>
          </li>
          <li>
            <p><b>[!UICONTROL As on Prem]</b>: un set di dati con una connessione live al servizio [!DNL On-premise Analysis]</p>
          </li>
          <li>
            <p><b>[!DNL Push]</b>: set di dati che consente l’accesso programmatico per la trasmissione di dati in [!DNL Power BI]</p>
          </li>
          <li>
            <p><b>[!DNL Push Streaming]</b>: set di dati che supporta lo streaming di dati e consente l’accesso programmatico per la trasmissione di dati in [!DNL Power BI]</p>
          </li>
          <li>
            <p><b>[!DNL Streaming]</b>: set di dati che supporta lo streaming di dati</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Tabelle]</td>
      <td>Aggiungi tabelle al set di dati. Per i campi, vedere <a href="#Table" class="MCXref_0">Campi tabella</a></td>
    </tr>
    <tr>
      <td role="rowheader">[!DNL Data sources]</td>
      <td>Aggiungi le origini dati. Per i campi, vedere <a href="#Data" class="MCXref_0">Campi origini dati</a>.</td>
    </tr>
    <tr>
      <td role="rowheader">[!DNL Default Retention Policy]  </td>
      <td>
        <p>Select o mappa il criterio intenzionale per il set di dati:</p>
        <ul>
          <li>
            <p>[!UICONTROL Nessuno]</p>
          </li>
          <li>
            <p>[!UICONTROL FIFO di base]</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

##### Campi tabella

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Nome]</td>
      <td>
        <p>  Immettere o mappare un nome per la tabella.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Colonne]</td>
      <td>
        <p>Aggiungi le colonne:</p>
        <ul>
          <li>
            <p><b>[!UICONTROL Nome]</b>
            </p>
            <p>Immetti (mappare) un nome di colonna.</p>
          </li>
          <li>
            <p><b>[!UICONTROL Tipo di dati]</b>
            </p>
            <p>Select o mappa il tipo di dati:</p>
            <ul>
              <li>
                <p>[!UICONTROL Stringa]</p>
              </li>
              <li>
                <p>[!UICONTROL Integer]</p>
              </li>
              <li>
                <p>[!UICONTROL Boolean]</p>
              </li>
              <li>
                <p>[!UICONTROL Date Time]</p>
              </li>
            </ul>
          </li>
          <li>
            <p><b>[!UICONTROL Formato Stringa]</b>
            </p>
            <p>Immetti (mappa) la stringa di formato.</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Rows]</td>
      <td>Immetti o mappa i dettagli della riga.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Misure]</td>
      <td>Aggiungere la misura per le tabelle.</td>
    </tr>
  </tbody>
</table>

##### Campi origini dati

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">Database [!UICONTROL]  </td>
      <td>
        <p>Immettere o mappare il database che si desidera utilizzare.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Server]  </td>
      <td>
        <p>Immettere o mappare il nome del server che si desidera utilizzare.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL URL]  </td>
      <td>
        <p>Inserisci o mappa l’URL da utilizzare.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID origine dati]</td>
      <td>
        <p>  Immetti o mappa l’ID dell’origine dati.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">Tipo di origine dati [!UICONTROL]  </td>
      <td>
        <p>Select o mappare il tipo di origine dati. Esempio: SQL.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID gateway]  </td>
      <td>Immettere o mappare l'ID del gateway che si desidera utilizzare.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Eliminare un set di dati]

Questo modulo di azione elimina un set di dati.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Inserisci un ID report]</td>
      <td>
        <p>Select o mappa l’opzione per scegliere il set di dati da eliminare.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID report]</td>
      <td>
        <p>Inserisci o mappa l’ID del set di dati da eliminare.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID gruppo]  </td>
      <td>Select o mappare l’ID del gruppo proprietario del set di dati da eliminare.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Ottieni un set di dati]

Questo modulo di azione recupera i metadati di un set di dati specificato.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Inserisci un ID report]</td>
      <td>
        <p>Select o mappa l’opzione per scegliere il rapporto per il quale desideri recuperare i metadati.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID report]</td>
      <td>
        <p>Inserisci o mappa l’ID del set di dati per il quale desideri recuperare i metadati.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID gruppo]  </td>
      <td>Select o mappa l’ID del gruppo a cui appartiene il set di dati per il quale desideri recuperare i metadati.</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Elenca set di dati]

Questo modulo di ricerca recupera un elenco di set di dati.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID gruppo]  </td>
      <td>Select o mappare l’ID del gruppo a cui appartiene il rapporto per il quale desideri recuperare i metadati.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limite]</td>
      <td>
        <p>Inserisci oppure mappa il numero massimo di record che il modulo potrà restituire durante ciascun ciclo di esecuzione dello scenario.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Aggiorna un set di dati]

Questo modulo di azione aggiorna un set di dati specificato.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Immettere un set di dati]</td>
      <td>Select o mappa l’opzione per selezionare il set di dati da aggiornare.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID set di dati]</td>
      <td>Immetti o mappa l’ID del set di dati da aggiornare.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Nome Tabella]  </td>
      <td>
        <p>Immettere o mappare il nome della tabella contenente le righe che si desidera aggiungere o eliminare.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID gruppo]  </td>
      <td>Inserisci o mappa l’ID del gruppo proprietario del set di dati.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Opzione Notify]  </td>
      <td>
        <p>Select o mappa l’opzione per notificare:</p>
        <ul>
          <li>
            <p>[!UICONTROL Mail al completamento]</p>
          </li>
          <li>
            <p>[!UICONTROL Mail on Failure]</p>
          </li>
          <li>
            <p>[!UICONTROL Nessuna notifica]</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### App

>[!NOTE]
>
>I moduli App non supportano il tipo di connessione dell&#39;entità servizio. Per ulteriori informazioni, vedere [Connettere Power BI a Workfront Fusion utilizzando un&#39;entità servizio](#connect-power-bi-to-workfront-fusion-using-a-service-principal).

* [Ottieni un’app](#get-an-app)
* [Ottieni dashboard di un’app](#get-an-apps-dashboard)
* [Ottenere un rapporto dell’app](#get-an-apps-report)
* [Elencare dashboard dell’app](#list-apps-dashboards)
* [Elencare i rapporti dell’app](#list-apps-reports)
* [Elenca app](#list-apps)
* [Guarda le app](#watch-apps)

#### [!UICONTROL Ottieni un&#39;app]

Questo modulo di azione recupera i metadati di un’app specificata.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID app]  </td>
      <td>
        <p>Select o mappa l’ID dell’app che desideri recuperare.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Ottieni dashboard app]

Questo modulo di azione recupera i metadati del dashboard di un’app specificata.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID app]  </td>
      <td>
        <p>Select o mappa l’ID dell’app che contiene il dashboard da recuperare.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID report]</td>
      <td>
        <p>  Select o mappa l’ID del dashboard che desideri recuperare.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Ottieni rapporto app]

Questo modulo di azione recupera i metadati del rapporto di un’app specificata.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID app]  </td>
      <td>
        <p>Select o mappa l’ID dell’app che contiene il rapporto da recuperare.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID report]</td>
      <td>
        <p>  Select o mappa l’ID del rapporto che desideri recuperare.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Elenca app]

Questo modulo di ricerca recupera un elenco di tutte le app installate.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limite]  </td>
      <td>
        <p>Inserisci oppure mappa il numero massimo di record che il modulo potrà restituire durante ciascun ciclo di esecuzione dello scenario.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Elenca dashboard dell&#39;app]

Questo modulo di ricerca recupera un elenco di dashboard da un’app specificata.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID app]</td>
      <td>Select o mappa l’ID dell’app da cui desideri elencare le dashboard.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limite]  </td>
      <td>
        <p>Inserisci oppure mappa il numero massimo di record che il modulo potrà restituire durante ciascun ciclo di esecuzione dello scenario.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL Elenca i report dell&#39;app]

Questo modulo di ricerca recupera un elenco di tutti i rapporti dall’app specificata.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL ID app]</td>
      <td>Select o mappa l’ID dell’app da cui desideri elencare i rapporti.</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limite]  </td>
      <td>
        <p>Inserisci oppure mappa il numero massimo di record che il modulo potrà restituire durante ciascun ciclo di esecuzione dello scenario.</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL App Watch]

Questo modulo di attivazione avvia uno scenario quando un’app viene aggiornata.

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limite]  </td>
      <td>
        <p>Inserisci oppure mappa il numero massimo di record che il modulo potrà restituire durante ciascun ciclo di esecuzione dello scenario.</p>
      </td>
    </tr>
  </tbody>
</table>

### Altro

#### [!UICONTROL Effettuare una chiamata API]

Questo modulo di azione esegue una chiamata API all&#39;API [!DNL Power BI].

<table style="table-layout:auto"> 
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connessione]</td>
   <td> <p>Per istruzioni sulla connessione dell'account [!DNL Power BI] a Workfront Fusion, vedere <a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Creare una connessione ad Adobe Workfront Fusion - Istruzioni di base</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">
        <p>[!UICONTROL Percorso]</p>
      </td>
      <td>
        <p>Inserisci un percorso relativo a <code>https://api.powerbi.com</code>. Esempio: <code>/v1.0/myorg/datasets</code>.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">
        <p>[!UICONTROL Metodo]</p>
      </td>
      <td>
        <p>Select il metodo di richiesta [!UICONTROL HTTP] necessario per configurare la chiamata API. Per ulteriori informazioni, vedere Metodi di richiesta [!UICONTROL HTTP].</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Intestazioni]</td>
      <td>
        <p>Aggiungi le intestazioni della richiesta sotto forma di oggetto JSON standard.</p>
        <p>Ad esempio: <code>{"Content-type":"application/json"}</code></p>
        <p>Workfront Fusion aggiunge automaticamente le intestazioni di autorizzazione e le intestazioni di x-api-key.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Stringa di query]  </td>
      <td>
        <p>Inserisci la stringa di query della richiesta.</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Corpo]</td>
   <td> <p>Aggiungi il contenuto del corpo della chiamata API sotto forma di oggetto JSON standard.</p> <p>Nota:  <p>Quando utilizzi istruzioni condizionali come <code>if</code> nel codice JSON, racchiudi l’istruzione condizionale tra virgolette.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td>     </tr>
  </tbody>
</table>
