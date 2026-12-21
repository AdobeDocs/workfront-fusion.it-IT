---
title: Moduli Veeva Vault
description: In uno scenario Adobe Workfront Fusion, puoi automatizzare i flussi di lavoro che utilizzano Veeva Vault e collegarlo a più applicazioni e servizi di terze parti.
author: Becky
feature: Workfront Fusion
exl-id: 2ef967b6-0a69-4801-8574-5f17c9ce991d
TQID: 'https://experienceleague.adobe.com/pZThAMSHKt13YUQ3F3MABQiBmxH374XDZBRHElGj05s'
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
source-git-commit: 7252a103ae60c7f21453caa069fd3fdb6013f8c1
workflow-type: tm+mt
source-wordcount: '4612'
ht-degree: 13%
---
# Moduli Veeva Vault

In uno scenario Adobe Workfront Fusion, puoi automatizzare i flussi di lavoro che utilizzano Veeva Vault e collegarlo a più applicazioni e servizi di terze parti.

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
   <p>Se la tua organizzazione dispone di un pacchetto Workfront Select o Prime che non include Workfront Automation and Integration, dovrà acquistare Adobe Workfront Fusion.</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

Per ulteriori dettagli sulle informazioni contenute in questa tabella, consulta [Requisiti di accesso nella documentazione](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

Per informazioni sulle licenze di Adobe Workfront Fusion, consulta [Licenze di Adobe Workfront Fusion](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md).

+++

## Prerequisiti

Per utilizzare i moduli Veeva Vault, è necessario disporre di un account Veeva Vault.

## Creare e gestire le connessioni Veeva Vault {#connect-veeva-vault-to-workfront-fusion}

È possibile creare una connessione all&#39;account Veeva Vault direttamente dall&#39;interno di un modulo Veeva Vault. Puoi modificare la connessione dopo averla creata.

* [Connessione a Veeva Vault tramite nome utente e password](#connect-to-veeva-vault-using-a-username-and-password)
* [Connessione a Veeva Vault con autenticazione OAuth2](#connect-to-veeva-vault-using-oauth2-authentication)
* [Modificare una connessione Veeva Vault](#edit-a-veeva-vault-connection)

Quando crei una connessione, puoi scegliere se utilizzare una password o l’autenticazione OAuth2. Esistono due tipi di connessione OAuth2. Uno utilizza il tipo di concessione Credenziali client e l&#39;altro il tipo di concessione Codice di autorizzazione.

### Connessione a Veeva Vault tramite nome utente e password

1. In qualsiasi modulo Veeva Vault, fai clic su **Aggiungi** accanto al campo Connessione.
1. Nel campo **Tipo di connessione**, selezionare `Veeva Username Password`.
1. Compila i campi seguenti.

   <table style="table-layout:auto"> 
     <col> 
     <col> 
     <tbody> 
      <tr> 
       <td role="rowheader">Nome connessione</td> 
       <td> <p>Specifica un nome per la connessione.</p> </td> 
      </tr> 
      <tr>
        <td role="rowheader">Nome utente</td>
        <td>
          <p>Immettere il nome utente per l'account Veeva Vault.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">Password</td>
        <td>
          <p>Immettere la password per l'account Veeva Vault.</p>
        </td>
      </tr>
      <tr> 
       <td role="rowheader">DNS Vault</td> 
       <td>Immetti il DNS Veeva Vault (nome di dominio).</p><p>Per individuare il DNS di Veeva Vault, esaminare l'URL utilizzato per accedere a Veeva Vault.</p>Nell'URL <code>https://my-dns.veevavault.com</code>, ad esempio, il DNS è <code>my-dns</code>. Non è necessario immettere l’intero URL.</td> 
      </tr> 
     </tbody> 
    </table>

1. Fai clic su **[!UICONTROL Continua]** per creare la connessione e tornare al modulo.

### Connessione a Veeva Vault con autenticazione OAuth2

Esistono due tipi di connessione OAuth2 per Veeva Vault. Select il tipo di connessione che soddisfa i requisiti di autenticazione:

* `Veeva Oauth 2`: utilizza il tipo di concessione Credenziali client.
* `Veeva Oauth 2 (authorization code)`: utilizza il tipo di concessione Codice di autorizzazione.

I campi sono gli stessi per entrambi i tipi di connessione.

1. In qualsiasi modulo Veeva Vault, fai clic su **Aggiungi** accanto al campo Connessione.
1. Nel campo **Tipo di connessione**, selezionare `Veeva Oauth 2` o `Veeva Oauth 2 (authorization code)`.
1. Compila i campi seguenti.

   <table style="table-layout:auto"> 
     <col> 
     <col> 
     <tbody> 
      <tr> 
       <td role="rowheader">Nome connessione</td> 
       <td> <p>Specifica un nome per la connessione.</p> </td> 
      </tr> 
      <tr> 
       <td role="rowheader">Provider server autorizzazioni</td> 
       <td> <p>Select il provider che si desidera utilizzare per questa autenticazione.</p> 
       <p><b>NOTA:</b> Veeva Vault utilizza le credenziali client di Azure AD quando Azure è selezionato come provider del server di autorizzazione.</p>
       </td> 
      </tr> 
      <tr> 
       <td role="rowheader">Ping host</td> 
       <td> <p>Se si utilizza PingFederate, immettere l'host ping.</p> </td> 
      </tr> 
      <tr>
        <td role="rowheader">Limite</td>
        <td>
          <p>Immettere l'ambito della connessione. Formattare l'ambito come <code>{Application ID URI}/.default</code>. L'URI dell'ID applicazione deve appartenere alla risorsa o all'app che espone le autorizzazioni.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">ID tenant</td>
        <td>
          <p>Se si utilizza Azure AD/Microsoft Entra ID per il provider del server di autorizzazione, immettere l'ID tenant per questa connessione.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">ID client</td>
        <td>
          <p>Immettere l'ID client per l'applicazione Veeva Vault utilizzata da questa connessione.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">Segreto client</td>
        <td>
          <p>Immettere il segreto client per l'applicazione Veeva Vault che verrà utilizzata da questa connessione.</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">ID profilo</td>
        <td>
          <p>Immetti l'ID del profilo OAuth2/Open ID Connect.</p>
        </td>
      </tr>
      <tr> 
       <td role="rowheader">DNS Vault</td> 
       <td>Immetti il DNS Veeva Vault (nome di dominio).</p><p>Per individuare il DNS di Veeva Vault, esaminare l'URL utilizzato per accedere a Veeva Vault.</p>Nell'URL <code>https://my-dns.veevavault.com</code>, ad esempio, il DNS è <code>my-dns.veevavault.com</code>. </td> 
      </tr> 
      <tr>
        <td role="rowheader">Tempo di scadenza della sessione in minuti</td>
        <td>
          <p>Immetti l’ora di scadenza della sessione, in minuti.</p>
        </td>
      </tr>
     </tbody> 
    </table>

1. Fai clic su **[!UICONTROL Continua]** per creare la connessione e tornare al modulo.


### Modificare una connessione Veeva Vault

È possibile modificare le impostazioni di una connessione Veeva Vault esistente senza creare una nuova connessione. Gli scenari continuano a utilizzare la stessa connessione.

| Tipo di connessione | Campi modificabili | Modalità di controllo dei nuovi valori |
| --- | --- | --- |
| Password nome utente Veeva | Nome utente, password, Vault DNS | Accedi a Vault con i nuovi valori. Non viene visualizzata alcuna finestra di accesso. |
| Veeva Oauth 2 | ID client, Segreto client, ID profilo, DNS di Vault. Avanzate: scadenza sessione (minuti) | Richiede una nuova sessione con i nuovi valori. Non viene visualizzata alcuna finestra di accesso. |
| Veeva Oauth 2 (codice di autorizzazione) | ID client, Segreto client, ID profilo, DNS di Vault. Avanzate: scadenza sessione (minuti) | Apre una finestra di accesso, in cui è possibile accedere al provider di identità con le nuove impostazioni. |

>[!NOTE]
>
>I campi Password e Segreto client Veeva sono sempre vuoti nel modulo di modifica. È necessario immetterle di nuovo, anche se si sta modificando qualcosa di diverso.

Per i passaggi per modificare una connessione, vedere [Modificare una connessione](/help/workfront-fusion/create-scenarios/connect-to-apps/manage-connections.md#edit-a-connection) nell&#39;articolo Gestire le connessioni.

## Moduli Veeva Vault e relativi campi

Quando si configurano i moduli Veeva Vault, Workfront Fusion visualizza i campi elencati di seguito. Insieme a questi, potrebbero essere visualizzati altri campi di Veeva Vault, a seconda di fattori quali il livello di accesso nell’app o nel servizio. Un titolo in grassetto in un modulo indica un campo obbligatorio.

Se visualizzi il pulsante Map (Mappa) sopra un campo o una funzione, puoi utilizzarlo per impostare variabili e funzioni per tale campo. Per ulteriori informazioni, consulta [Mappare le informazioni da un modulo a un altro](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Pulsante di attivazione/disattivazione Mappa](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [Documento](#document)
* [Oggetto](#object)
* [Estrazione di più file](#multi-file-extract)
* [Caricamento di più file](#multi-file-load)
* [Gestione temporanea dei file](#file-staging)
* [Altro](#other)

### Documento

* [Creare un singolo documento](#create-a-single-document)
* [Creare una relazione di documento singolo](#create-a-single-document-relationship)
* [Creare più annotazioni](#create-multiple-annotations)
* [Creazione di più documenti](#create-multiple-documents)
* [Creare più relazioni tra documenti](#create-multiple-document-relationships)
* [Eliminare un singolo documento](#delete-a-single-document)
* [Eliminare una relazione di documento singolo](#delete-a-single-document-relationship)
* [Eliminare più annotazioni](#delete-multiple-annotations)
* [Eliminare più relazioni tra documenti](#delete-multiple-document-relationships)
* [Scaricare un file](#download-file)
* [Esporta documenti](#export-documents)
* [Ottieni un singolo documento](#get-a-single-document)
* [Ottieni annotazioni documento](#get-document-annotations)
* [Ottieni relazioni documento](#get-document-relationships)
* [Avvia azione utente](#initiate-user-action)
* [Elencare documenti](#list-documents)
* [Recuperare i risultati di esportazione del documento](#retrieve-document-export-results)
* [Aggiornare un singolo documento](#update-a-single-document)
* [Aggiornare più annotazioni](#update-multiple-annotations)
* [Aggiornare più documenti](#update-multiple-documents)

#### Creare un singolo documento

Questo modulo crea un singolo documento, raccoglitore o modello.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select per la creazione di un documento, un raccoglitore o un modello.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">  <p>Campi Select</p> </td> 
   <td> <p>Select i campi per i quali si desidera immettere i dati, quindi immettere i dati in tali campi.</td> 
  </tr> 
 </tbody> 
</table>

#### Creare una relazione di documento singolo

Questo modulo di azione crea una relazione tra due documenti

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID Documento</p> </td> 
   <td> <p>Immettere o mappare l'ID del documento in cui si desidera creare la relazione.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Versione</p> </td> 
   <td> <p>Select o mappare l’ID della versione per la quale desideri creare una relazione.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID documento di destinazione</p> </td> 
   <td> <p>Immettere l'ID del documento a cui punta la relazione.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Versione principale di destinazione</p> </td> 
   <td> <p>Immettere la versione principale del documento di destinazione. Questo è il numero che precede il punto.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Versione secondaria di destinazione</p> </td> 
   <td> <p>Immettere la versione principale del documento di destinazione. Questo è il numero dopo il punto.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Tipo di relazione</p> </td> 
   <td> <p>Immettere o mappare il tipo di relazione da creare.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Creare più annotazioni

Questo modulo consente di creare fino a 500 annotazioni.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Annotazioni</p> </td> 
   <td> <p>Per ogni annotazione che si desidera aggiungere, fare clic su <b>Aggiungi elemento</b> e inserire i dati descritti in <a href="#annotation-fields" class="MCXref xref">Campi annotazione</a> in questo articolo.</p> </td> 
  </tr> 
 </tbody> 
</table>

##### Campi di annotazione

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Tipo di annotazione </td> 
   <td> <p>Select il tipo di annotazione che si desidera creare.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Immettere o mappare il tipo di contrassegno che si desidera utilizzare per l'annotazione.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Numero di pagina</p> </td> 
   <td> <p>Immettere o mappare il numero di pagina in cui si desidera visualizzare l'annotazione.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Coordinata X</p> </td> 
   <td> <p>Immettete o mappate la coordinata X del segnaposto.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Coordinata Y</p> </td> 
   <td> <p>Immettete o mappate la coordinata Y del segnaposto.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>larghezza</p> </td> 
   <td> <p>Immettete o mappate la larghezza del segnaposto.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Height</p> </td> 
   <td> <p>Immettete o mappate l'altezza del segnaposto.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Stile</p> </td> 
   <td> <p>Immettete o mappate lo stile del segnaposto.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Riferimenti</p> </td> 
   <td> <p>Un riferimento consente all’annotazione di fare riferimento a un’origine esterna. Per ogni riferimento che si desidera aggiungere all'annotazione, fare clic su <b>Aggiungi elemento</b> e immettere il tipo di riferimento, l'ID versione del documento e un'annotazione.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Campi Select</p> </td> 
   <td> <p>Select i campi per i quali si desidera fornire valori, quindi immettere i valori in ciascun campo. I campi disponibili dipendono dal tipo di annotazione.</p> </td> 
  </tr> 
 </tbody> 
</table>


#### Creazione di più documenti

Questo modulo crea più documenti o modelli utilizzando un file CSV.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select per la creazione di modelli o documenti.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">  <p>Dati dei file</p> </td> 
   <td> <p>Mappa il file CSV che verrà utilizzato per creare i documenti.</td> 
  </tr> 
 </tbody> 
</table>

#### Creare più relazioni tra documenti

Questo modulo di azione configura più relazioni tra documenti.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo di input</p> </td> 
   <td> <p>Select il tipo di input fornito per creare queste relazioni.</p> <ul><li>CSV</li><li>JSON</li></ul></td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Dati dei file</p> </td> 
   <td> <p>Se utilizzi un file CSV, immetti o mappa i dati del file CSV.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Dati delle relazioni</p> </td> 
   <td> <p>Se si utilizza JSON, per ogni relazione che si desidera aggiungere fare clic su <b>Aggiungi elemento</b> e compilare i dati descritti in <a href="#relationship-fields" class="MCXref xref">Campi di relazione</a> in questo articolo.</p> </td> 
  </tr> 
 </tbody> 
</table>

##### Campi di relazione

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">ID documento Source </td> 
   <td> <p>Immettere o mappare l'ID del documento in cui si desidera creare la relazione.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Versione principale di Source</p> </td> 
   <td> <p>Immettere la versione principale del documento di origine. Questo è il numero che precede il punto.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Versione secondaria Source</p> </td> 
   <td> <p>Immettere la versione principale del documento di origine. Questo è il numero dopo il punto.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID documento di destinazione</p> </td> 
   <td> <p>Immettere l'ID del documento a cui punta la relazione.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Versione principale di destinazione</p> </td> 
   <td> <p>Immettere la versione principale del documento di destinazione. Questo è il numero che precede il punto.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Versione secondaria di destinazione</p> </td> 
   <td> <p>Immettere la versione principale del documento di destinazione. Questo è il numero dopo il punto.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader"> <p>Tipo di relazione</p> </td> 
   <td> <p>Immettere o mappare il tipo di relazione da creare.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Eliminare un singolo documento

Questo modulo elimina un singolo documento, raccoglitore o modello.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select indica se si desidera eliminare un documento, un raccoglitore o un modello.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>ID documento / ID raccoglitore / Nome modello</p> </td> 
   <td> <p>Select l'elemento da eliminare.</td> 
  </tr> 
 </tbody> 
</table>

#### Eliminare una relazione di documento singolo

Questo modulo di azione elimina una relazione da un documento

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID Documento</p> </td> 
   <td> <p>Immettere o mappare l'ID del documento di origine per la relazione che si desidera eliminare.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Versione</p> </td> 
   <td> <p>Select o mappare l’ID della versione per la quale desideri eliminare una relazione.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>ID relazione</p> </td> 
   <td> <p>Immetti o mappa l’ID della relazione da eliminare.</td> 
  </tr> 
 </tbody> 
</table>

#### Eliminare più annotazioni

Questo modulo di azione elimina le annotazioni. L’utente deve disporre delle autorizzazioni necessarie per eliminare le annotazioni in Veeva Vault. Puoi eliminare fino a 500 annotazioni.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Annotazioni</p> </td> 
   <td> <p>Per ogni annotazione che si desidera eliminare, fare clic su <b>Aggiungi elemento</b> e immettere i campi seguenti.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID</p> </td> 
   <td> <p>Inserisci o mappa l’ID dell’annotazione da eliminare.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>ID versione documento</p> </td> 
   <td> <p>Immettere o mappare il numero di versione del documento contenente l'annotazione che si desidera eliminare.</td> 
  </tr> 
 </tbody> 
</table>

#### Eliminare più relazioni tra documenti

Questo modulo di azione elimina relazioni da più documenti

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo di input</p> </td> 
   <td> <p>Select il tipo di input fornito per eliminare queste relazioni.</p> <ul><li>CSV</li><li>JSON</li></ul></td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Dati dei file</p> </td> 
   <td> <p>Se utilizzi un file CSV, immetti o mappa i dati del file CSV.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Dati delle relazioni</p> </td> 
   <td> <p>Se si utilizza JSON, per ogni relazione che si desidera aggiungere fare clic su <b>Aggiungi elemento</b> e immettere l'ID relazione.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### Scarica file

Questo modulo scarica un documento, una versione del documento o un modello da Veeva Vault.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select indica se si desidera scaricare un documento o un modello.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo di download</p> </td> 
   <td> <p>Select indica se si desidera scaricare un documento o una versione del documento.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>ID documento / Nome modello</p> </td> 
   <td> <p>Immettere o mappare l'ID del documento o il nome del modello da scaricare.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Estrai documento</p> </td> 
   <td> <p>Se si scarica un documento, attivare questa opzione per estrarre il documento prima di scaricarlo.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Versione</p> </td> 
   <td> <p>Se si sta scaricando una versione del documento, selezionare la versione da scaricare.</td> 
  </tr> 
 </tbody> 
</table>

#### Esporta documenti

Questo modulo esporta i documenti specificati, incluse le origini, le rappresentazioni e il testo.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select indica se si desidera eliminare un documento, un raccoglitore o un modello.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Origine</p> </td> 
   <td> <p>Abilita questa opzione per includere i file di origine nell’esportazione.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Rappresentazioni</p> </td> 
   <td> <p>Abilita questa opzione per includere i file delle rappresentazioni nell’esportazione.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Tutte le versioni</p> </td> 
   <td> <p>Abilitare questa opzione per includere nell'esportazione tutte le versioni dei file di documento.</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Testo</p> </td> 
   <td> <p>Abilitare questa opzione per includere il testo del documento di origine nell'esportazione.</p></td> 
  </tr> 
 </tbody> 
</table>

#### Ottieni un singolo documento

Questo modulo recupera i metadati per un singolo documento, raccoglitore o modello.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select indica se si desidera recuperare i dati per un documento, un raccoglitore o un modello.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>ID documento / ID raccoglitore / Nome modello</p> </td> 
   <td> <p>Select i campi per i quali desideri recuperare i dati.</td> 
  </tr> 
 </tbody> 
</table>

#### Ottieni annotazioni documento

Questo modulo recupera le annotazioni da una versione specifica del documento. Puoi recuperare tutte le annotazioni o scegliere di recuperare solo alcuni tipi di annotazione.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID Documento</p> </td> 
   <td> <p>Select o mappare il documento per il quale si desidera recuperare le annotazioni. </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Versione</p> </td> 
   <td> <p>Select o mappare l’ID della versione per cui desideri recuperare le annotazioni.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Numero massimo di annotazioni restituite</td> 
   <td>Immetti o mappa il numero massimo di annotazioni che il modulo deve restituire durante ciascun ciclo di esecuzione dello scenario.</td> 
  </tr> 
 </tbody> 
</table>

#### Ottieni relazioni documento

Questo modulo recupera tutte le relazioni per un documento.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID Documento</p> </td> 
   <td> <p>Select o mappare il documento per il quale si desidera recuperare le relazioni. </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Versione</p> </td> 
   <td> <p>Select o mappare l’ID della versione per cui desideri recuperare le relazioni.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Numero massimo di relazioni restituite</td> 
   <td>Immettere o mappare il numero massimo di relazioni che il modulo deve restituire durante ogni ciclo di esecuzione dello scenario.</td> 
  </tr> 
 </tbody> 
</table>

#### Avvia azione utente

Questo modulo avvia azioni su documenti e raccoglitori, ad esempio l&#39;invio di un documento per la revisione o la modifica del relativo stato.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select indica se si desidera eseguire un'azione su un documento o un raccoglitore.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Documento/Raccoglitore</p> </td> 
   <td> <p>Select il documento o il raccoglitore su cui si desidera eseguire l'azione.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Versione documento/versione del Raccoglitore</p> </td> 
   <td> <p>Select il documento o il raccoglitore su cui si desidera eseguire l'azione.</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Azione</p> </td> 
   <td> <p>Select l'azione da eseguire sul documento o sul raccoglitore.</td> 
  </tr> 
 </tbody> 
</table>

#### Elencare documenti

Questo modulo elenca tutti i documenti del tipo selezionato.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select indica se si desidera elencare documenti, raccoglitori o modelli.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Numero massimo di risultati restituiti</td> 
   <td>Inserisci oppure mappa il numero massimo di record che il modulo potrà restituire durante ciascun ciclo di esecuzione dello scenario.</td> 
  </tr> 
 </tbody> 
</table>

#### Recuperare i risultati di esportazione del documento

Questo modulo restituisce i risultati di un’esportazione di documenti richiesta in precedenza.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID processo</p> </td> 
   <td> <p>Immetti o mappa l’ID del processo per il quale desideri restituire i risultati. </p> </td> 
  </tr> 
  </tbody> 
</table>

#### Aggiornare più annotazioni

Questo modulo aggiorna fino a 500 annotazioni.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Annotazioni</p> </td> 
   <td> <p>Per ogni annotazione che si desidera aggiornare, fare clic su <b>Aggiungi elemento</b> e inserire i dati descritti in <a href="#annotation-fields" class="MCXref xref">Campi annotazione</a> in questo articolo.</p> </td> 
  </tr> 
  </tbody> 
</table>

#### Aggiornare più documenti

Questo modulo aggiorna più documenti o modelli utilizzando un file CSV.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select per la creazione di modelli o documenti</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">  <p>Dati dei file</p> </td> 
   <td> <p>Mappa il file CSV che verrà utilizzato per creare i documenti.</td> 
  </tr> 
 </tbody> 
</table>

#### Aggiornare un singolo documento

Questo modulo aggiorna un singolo documento, raccoglitore o modello.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select indica se si desidera creare un documento, una versione del documento, un raccoglitore o un modello.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID/Nome</p> </td> 
   <td> <p>Se si sta aggiornando un modello, immettere un nuovo nome per il modello.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Nome nuovo modello</p> </td> 
   <td> <p>Immettere o mappare l'ID o il nome dell'oggetto da aggiornare.</p> </td> 
  </tr> 
   <tr> 
   <td role="rowheader">  <p>Campi Select</p> </td> 
   <td> <p>Select i campi per i quali si desidera immettere i dati, quindi immettere i dati in tali campi.</td> 
  </tr> 
 </tbody> 
</table>

### Oggetto

* [Creare un singolo record di oggetto](#create-a-single-object-record)
* [Eliminare un singolo record di oggetto](#delete-a-single-object-record)
* [Ottieni un singolo oggetto](#get-a-single-object)
* [Elencare i record di oggetti](#list-objects-records)
* [Aggiornare un singolo record di oggetto](#update-a-single-object-record)

#### Creare un singolo record di oggetto

Questo modulo crea, copia o copia in profondità un singolo record oggetto.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select indica se creare o copiare un record o se copiare in modo approfondito un record.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Modalità di migrazione</td> 
   <td>Se si crea o si copia un record, abilitare questa opzione per creare o aggiornare record oggetto in uno stato non iniziale e con una convalida minima, creare record inattivi e impostare campi standard e gestiti dal sistema come <code>createdby_v</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nessun trigger</td> 
   <td>Se è impostato su true e la modalità di migrazione è abilitata, il modulo ignora tutti i trigger di sistema, standard e personalizzati di SDK e i trigger di azione.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nome oggetto</td> 
   <td>Immettere o mappare il valore del campo nome__v dell'oggetto, ad esempio <code>product__v</code>, <code>country__v</code> o <code>custom_object__c</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID record</td> 
   <td>Se si sta copiando un record, selezionare il record da copiare.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Campi record</td> 
   <td>Se si sta copiando un record in modo approfondito, selezionare i campi per i quali si desidera fornire i valori, quindi fornire tali valori.</td> 
  </tr> 
 </tbody> 
</table>

#### Eliminare un singolo record di oggetto

Questo modulo elimina o sovrappone un singolo record oggetto. L&#39;eliminazione a cascata di un record comporta l&#39;eliminazione del record e di tutti i relativi oggetti figlio.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select indica se eliminare un record o se eliminare un record in serie.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nome oggetto</td> 
   <td>Select l'oggetto da eliminare.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID record</td> 
   <td>Select l’ID del record da eliminare.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID esterno</td> 
   <td>Anziché ID record, è possibile utilizzare questo ID esterno documento definito dall'utente.</td> 
  </tr> 
 </tbody> 
</table>

#### Ottieni un singolo oggetto

Questo modulo recupera i metadati configurati su un record oggetto specifico nell’insieme di credenziali.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nome oggetto</td> 
   <td>Select l’oggetto per il quale desideri recuperare i metadati.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID record</td> 
   <td>Select l’ID del record per il quale desideri recuperare i metadati.</td> 
  </tr> 
 </tbody> 
</table>

#### Elencare i record di oggetti

Questo modulo recupera tutti gli oggetti Vault nel Vault autenticato.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Recupera etichette localizzate</p> </td> 
   <td> <p>Select Sì per recuperare stringhe localizzate (tradotte) per i campi dell'oggetto label e label_plural.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Numero massimo di risultati restituiti</td> 
   <td>Inserisci oppure mappa il numero massimo di record che il modulo potrà restituire durante ciascun ciclo di esecuzione dello scenario.</td> 
  </tr> 
 </tbody> 
</table>

<!--#### Update a single object record-->

Questo modulo aggiorna i campi in un record oggetto esistente.

Questo modulo crea, copia o copia in profondità un singolo record oggetto.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select indica se creare o copiare un record o se copiare in modo approfondito un record.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Modalità di migrazione</td> 
   <td>Abilitare questa opzione per creare o aggiornare record oggetto in uno stato non iniziale e con una convalida minima, creare record inattivi e impostare campi standard e gestiti dal sistema come <code>createdby_v</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nessun trigger</td> 
   <td>Se la modalità di migrazione è abilitata, puoi abilitare questa opzione per ignorare tutti i trigger di sistema, standard, personalizzati di SDK e i trigger di azione.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nome oggetto</td> 
   <td>Immettere o mappare il valore del campo nome__v dell'oggetto, ad esempio <code>product__v</code>, <code>country__v</code> o <code>custom_object__c</code>.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID record</td> 
   <td>Select l’ID del record da aggiornare.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Stato</td> 
   <td>Specificare lo stato del ciclo di vita del record quando <code>X-VaultAPI-MigrationMode</code> è impostato su true.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Etichetta stato</td> 
   <td>Specificare il tipo di stato del ciclo di vita del record quando <code>X-VaultAPI-MigrationMode</code> è impostato su true. Utilizzare il formato <code>base:object_lifecycle:</code> seguito dal tipo di stato dell'oggetto.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Campi record</td> 
   <td>Se si sta copiando un record in modo approfondito, selezionare i campi per i quali si desidera fornire i valori, quindi fornire tali valori.</td> 
  </tr> 
 </tbody> 
</table>

### Estrazione di più file

* [Estrai più file](#extract-multiple-files)
* [Recupera risultati di estrazione](#retrieve-extract-results)

#### Estrai più file

Questo modulo di azione crea un processo loader per estrarre uno o più file di dati.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">File di dati</td> 
   <td>Per ogni file che si desidera estrarre, fare clic su <b>Aggiungi elemento</b> e immettere quanto segue:
   <ul>
   <li>Tipo di oggetto</li>
   <li>Criteri VQL (facoltativo): per filtrare il set di dati in modo da includere solo i file che soddisfano criteri specifici, immettere i criteri in VQL (Vault Query Language).</li>
   </ul>
    </td> 
  </tr> 
 </tbody> 
</table>

#### Recupera risultati di estrazione

Questo modulo di azione recupera i risultati di una richiesta di estrazione specificata.



<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID processo</p> </td> 
   <td> <p>Immettere o mappare il job per il quale si desidera recuperare i risultati. Puoi mappare questo dal modulo Estrai file di dati.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID attività</td> 
   <td> <p>Immettere o mappare l'attività per la quale si desidera recuperare i risultati. Puoi mappare questo dal modulo Estrai file di dati.</p> </td> 
  </tr> 
 </tbody> 
</table>

### Caricamento di più file

* [Carica più file](#load-multiple-files)
* [Recuperare i risultati del registro](#retrieve-log-results)

#### Carica più file

Questo modulo crea un processo di caricamento e carica un set di file di dati.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">File</td> 
   <td>Immetti o mappa il percorso file sul file CSV che verrà utilizzato da questo processo.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Ordine</td> 
   <td>Immettere o mappare l'ordine per l'elenco dei file.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nessun trigger</td> 
   <td>Select Sì per ignorare i trigger di record o documenti.</td> 
  </tr> 
 </tbody> 
</table>

#### Recuperare i risultati del registro

Questo modulo di azione recupera un registro dei risultati del processo di caricamento.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>ID processo</p> </td> 
   <td> <p>Immettere o mappare il job per il quale si desidera recuperare i risultati. Puoi eseguire il mapping dal modulo Carica file di dati.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID attività</td> 
   <td> <p>Immettere o mappare l'attività per la quale si desidera recuperare i risultati. Puoi eseguire il mapping dal modulo Carica file di dati.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo</td> 
   <td> <p>Select indica se desideri recuperare i processi riusciti o non riusciti.</p> </td> 
  </tr> 
 </tbody> 
</table>

### Gestione temporanea dei file

#### Elementi elenco nel percorso

Questo modulo restituisce un elenco di file e cartelle per il percorso specificato.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Scegli la home directory</td> 
   <td>Select la home directory da cui si desidera elencare gli elementi.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Ordine</td> 
   <td>Immettere o mappare l'ordine per l'elenco dei file.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nessun trigger</td> 
   <td>Select Sì per ignorare i trigger di record o documenti.</td> 
  </tr> 
 </tbody> 
</table>

### Altro

* [Effettuare una chiamata API personalizzata](#make-a-custom-api-call)
* [Effettuare una chiamata API personalizzata (legacy)](#make-a-custom-api-call-legacy)
* [Creare una query VQL](#make-a-vql-query)
* [Leggi registri](#read-logs)

#### Effettuare una chiamata API personalizzata

Questo modulo di azione effettua una chiamata personalizzata all’API Veeva Vault. Supporta più tipi di corpo della richiesta.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione</td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">URL</td> 
   <td>Inserisci un percorso relativo a <code>baseurl/api/v</code>.  Ad esempio: <code>/objects/documents</code>. Non includere <code>baseurl/api/v/</code>, poiché è già incluso.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Metodo</td> 
   <td> <p>Seleziona il metodo di richiesta HTTP necessario per configurare la chiamata API. Per ulteriori informazioni, consulta <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">Metodi di richiesta HTTP</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Intestazioni</td> 
   <td> <p>Aggiungi le intestazioni della richiesta sotto forma di oggetto JSON standard.</p> <p>Ad esempio: <code>{"Content-type":"application/json"}</code></p> <p>Workfront Fusion aggiunge automaticamente le intestazioni di autorizzazione.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Stringa query</td> 
   <td> <p>Aggiungi la query per la chiamata API come oggetto JSON standard.</p> <p>Ad esempio: <code>{"name":"something-urgent"}</code></p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Tipo di corpo</td> 
   <td> <p>Select il tipo di corpo che desideri inviare con la richiesta:</p>
     <ul>
       <li><code>urlencoded</code></li>
       <li><code>multipart_form_data</code></li>
       <li><code>raw</code></li>
       <li><code>binary</code></li>
     </ul>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Richiedi contenuto</td> 
   <td> <p>Se utilizzi un tipo di corpo non elaborato o binario, inserisci o mappa il contenuto del corpo per la chiamata API.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Campi</td> 
   <td> <p>Se si utilizza un tipo di corpo dati o un tipo di corpo binario per un modulo codificato o multipart, fare clic su <b>Aggiungi elemento</b> per ogni campo per il quale si desidera aggiungere dati e immettere la chiave e il valore del campo.</p> </td> 
  </tr> 
 </tbody> 
</table>


#### Effettuare una chiamata API personalizzata (legacy)

Questo modulo di azione effettua una chiamata personalizzata all’API Veeva Vault. Questo modulo supporta solo il tipo di corpo `raw`. Per utilizzare altri tipi di corpo, utilizzare il modulo [Effettua una chiamata API personalizzata](#make-a-custom-api-call).

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione</td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">URL</td> 
   <td>Inserisci un percorso relativo a <code>baseurl/api/v</code>.  Ad esempio: <code>/objects/documents</code>. Non includere <code>baseurl/api/v/</code>, poiché è già incluso.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Metodo</td> 
   <td> <p>Seleziona il metodo di richiesta HTTP necessario per configurare la chiamata API. Per ulteriori informazioni, consulta <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">Metodi di richiesta HTTP</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Intestazioni</td> 
   <td> <p>Aggiungi le intestazioni della richiesta sotto forma di oggetto JSON standard.</p> <p>Ad esempio: <code>{"Content-type":"application/json"}</code></p> <p>Workfront Fusion aggiunge automaticamente le intestazioni di autorizzazione.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Stringa query</td> 
   <td> <p>Aggiungi la query per la chiamata API come oggetto JSON standard.</p> <p>Ad esempio: <code>{"name":"something-urgent"}</code></p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Corpo</td> 
   <td> <p>Aggiungi il contenuto del corpo della chiamata API sotto forma di oggetto JSON standard.</p> <p>Nota:  <p>Quando utilizzi istruzioni condizionali come <code>if</code> nel codice JSON, racchiudi l’istruzione condizionale tra virgolette.</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td> 
  </tr> 
 </tbody> 
</table>

#### Creare una query VQL

Questo modulo effettua una query utilizzando Vault Query Language (VQL).

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo</p> </td> 
   <td> <p>Select per la creazione di modelli o documenti</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">  <p>Dati dei file</p> </td> 
   <td> <p>Mappa il file CSV che verrà utilizzato per creare i documenti.</td> 
  </tr> 
 </tbody> 
</table>

#### Leggi registri

Questo modulo restituisce i dati dagli audit trail.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Connessione </td> 
   <td> <p>Per istruzioni sulla connessione dell'account Veeva Vault a Workfront Fusion, vedere <a href="#connect-veeva-vault-to-workfront-fusion" class="MCXref xref">Connessione di Veeva Vault a Workfront Fusion</a> in questo articolo.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Tipo di controllo</p> </td> 
   <td> <p>Select il tipo di controllo per il quale desideri recuperare i dati.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Data di inizio</p> </td> 
   <td> <p>Immetti o mappa la data di inizio per i controlli di audit che desideri recuperare.</p><p>Per un elenco dei formati di data e ora supportati, consulta <a href="/help/workfront-fusion/references/mapping-panel/data-types/type-coercion.md" class="MCXref xref">Coercizione del tipo</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>Data di fine</p> </td> 
   <td> <p>Immetti o mappa la data di fine per i controlli di audit che desideri recuperare.</p><p>Per un elenco dei formati di data e ora supportati, consulta <a href="/help/workfront-fusion/references/mapping-panel/data-types/type-coercion.md" class="MCXref xref">Coercizione del tipo</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>URL risultato </p> </td> 
   <td> <p>File CSV di Select se desideri ottenere l’URL per scaricare un file CSV del risultato.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Numero massimo di risultati restituiti</td> 
   <td>Inserisci oppure mappa il numero massimo di record che il modulo potrà restituire durante ciascun ciclo di esecuzione dello scenario.</td> 
  </tr> 
 </tbody> 
</table>
