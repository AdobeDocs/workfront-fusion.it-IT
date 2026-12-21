---
product-previous: workfront-fusion
product-area: workfront-integrations
navigation-topic: connections-annd-webhooks
title: Gestire le connessioni
description: Per la maggior parte delle app, è necessario creare una connessione tramite la quale Adobe Workfront Fusion può comunicare con il servizio di terze parti specificato in base alle impostazioni dello scenario specifico.
author: Becky
feature: Workfront Fusion
exl-id: 26d7caad-8e12-4f04-ac7c-f71686c90ee6
TQID: 'https://experienceleague.adobe.com/P-zEd2tJCk9-uzE1xW6COpTCdFJiIq4NwGRLDdpCSVU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: 7252a103ae60c7f21453caa069fd3fdb6013f8c1
workflow-type: tm+mt
source-wordcount: '1351'
ht-degree: 12%
---
# Gestire le connessioni

Una connessione rappresenta l’autorizzazione e le autorizzazioni utilizzate da Fusion per accedere all’applicazione. È possibile creare una o più connessioni per ogni applicazione e utilizzare la stessa connessione in più moduli o scenari.

È possibile gestire queste connessioni nell&#39;area Connessioni.

Per ulteriori informazioni sulle connessioni, vedere [Panoramica connessione](/help/workfront-fusion/get-started-with-fusion/understand-fusion/connection-overview.md).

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
   <p>Basato su connettore (legacy): per connettersi ad applicazioni esterne alla famiglia di prodotti Workfront, è necessario disporre di Workfront Fusion per l'automazione e l'integrazione del lavoro </p>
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

## Visualizzare e gestire le connessioni

È possibile gestire tutte le connessioni dall&#39;area Connessioni.

>[!NOTE]
>
>Le connessioni sono di proprietà dei team. Se non riesci a trovare la connessione che stai cercando, controlla che tu stia visualizzando il team corretto.
>
>Per selezionare un nuovo team, fai clic sul nome del team nell’area di navigazione a sinistra e seleziona un nuovo team.

1. Per aprire l&#39;area Connessioni, fare clic su **Connessioni** ![Icona Connessioni](assets/connections-icon.png) nell&#39;area di navigazione a sinistra.
1. Individuare la connessione che si desidera gestire, quindi eseguire uno o più dei seguenti passaggi nella riga della connessione.
1. (Facoltativo) Assegna un ambiente e un tipo di connessione facendo clic sui menu a discesa **Ambiente** e **Tipo** e selezionando un&#39;opzione.
1. (Facoltativo) Per visualizzare le autorizzazioni assegnate a Workfront Fusion per la connessione, fare clic sull&#39;icona Visualizza ![Visualizza autorizzazioni di connessione](assets/view-connection-permissions.png) per la connessione.
1. (Facoltativo) Per rinominare una connessione, evidenziarne il nome e digitare il nuovo nome.
1. (Facoltativo) Per modificare le impostazioni di una connessione, ad esempio una password, il segreto client o il DNS di Vault, selezionare la casella di controllo accanto alla connessione, quindi fare clic su **Modifica** nella parte inferiore della schermata. Per ulteriori informazioni, vedere [Modificare una connessione](#edit-a-connection).
1. (Facoltativo) Per autorizzare nuovamente una connessione, seleziona la casella di controllo accanto alla connessione, quindi fai clic su **Riautorizza** nella parte inferiore della schermata.
1. (Facoltativo) Per eliminare una connessione, seleziona la casella di controllo accanto alla connessione, fai clic su **Elimina** nella parte inferiore dello schermo, quindi fai clic su **Davvero?**.
1. (Facoltativo) Per verificare che la connessione al servizio sia stata stabilita correttamente, seleziona la casella di controllo accanto alla connessione, quindi fai clic su **Verifica** nella parte inferiore della schermata.
1. (Facoltativo) Per visualizzare gli scenari attivi che utilizzano questa connessione, selezionare la casella di controllo accanto alla connessione, quindi fare clic su **Recupera scenari attivi**. È quindi possibile fare clic su uno scenario nell&#39;elenco Scenari attivi per passare a tale scenario.

## Modificare una connessione

* [Modificare una connessione](#edit-a-connection-1)
* [Modifica, Riautorizza o Verifica](#edit-reauthorize-or-verify)
* [Risoluzione dei problemi](#troubleshooting)

L&#39;azione **Modifica** consente di modificare le impostazioni di una connessione Veeva Vault, Adobe Workfront o Workfront Planning esistente, ad esempio una password, un segreto client, un DNS Vault o un&#39;istanza Workfront, senza creare una nuova connessione. Gli scenari continuano a utilizzare la stessa connessione, pertanto non è necessario ripetere nulla.

Le modifiche vengono salvate solo dopo la conferma del funzionamento di Workfront Fusion. Se i nuovi valori vengono rifiutati, non viene salvato nulla e la connessione continua a funzionare con le impostazioni precedenti.

Modifica è attualmente disponibile solo per le connessioni alle seguenti app. Le connessioni per altre app non dispongono di un&#39;azione Modifica. Per i campi che è possibile modificare per ogni tipo di connessione, vedere:

* [Modificare una connessione Veeva Vault](/help/workfront-fusion/references/apps-and-modules/third-party-connectors/veeva-vault-modules.md#edit-a-veeva-vault-connection)
* [Modificare una connessione Workfront](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-modules.md#edit-a-workfront-connection)
* [Modificare una connessione Workfront Planning](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-planning-modules.md#edit-a-workfront-planning-connection)

### Modificare una connessione

>[!IMPORTANT]
>
>* È necessaria l&#39;autorizzazione per visualizzare e modificare le connessioni nel team. Se non disponi di questa autorizzazione, l’opzione Modifica non è visibile.
>* È consigliabile preparare i nuovi valori dei campi prima di iniziare questo processo. I campi del tipo di password non vengono mai visualizzati. Sono sempre vuoti nel modulo e devono essere immessi di nuovo, anche se si sta modificando qualcosa di diverso.
>* Per i tipi di connessione che aprono una finestra di accesso, consenti popup per Fusion nel browser.

1. Apri la pagina **Connessioni** del team.
1. Select la casella di controllo della connessione che si desidera modificare.

   Nella parte inferiore della schermata viene visualizzata una barra delle azioni con le opzioni **Modifica**, **Verifica**, **Riautorizza**, **Recupera scenari attivi** e **Elimina**.
1. Fai clic su **Modifica**.

   Viene aperto un modulo con il nome della connessione come titolo e i campi che è possibile modificare, riempiti con i valori correnti. I campi Password e Segreto sono vuoti.
1. (Facoltativo) Per modificare i campi avanzati, selezionare **Mostra impostazioni avanzate**.
1. Modifica i valori e immetti nuovamente qualsiasi segreto obbligatorio vuoto.
1. Fai clic su **Salva**.

   Fusion verifica la connessione con i nuovi valori. Questa operazione richiede alcuni secondi.
1. (Condizionale) Se viene visualizzata una finestra di accesso, accedi e approva l’accesso. La finestra viene chiusa e Fusion esegue il test della connessione.

   Se il controllo ha esito positivo, il modulo viene chiuso, accanto a **Modifica** viene visualizzato un segno di spunta verde e l&#39;elenco viene aggiornato. Le nuove impostazioni vengono salvate e utilizzate da tutti gli scenari a partire dalla successiva esecuzione.

   Se il controllo non riesce, il modulo rimane aperto e mostra il motivo, ad esempio &quot;Verifica account non riuscita&quot; o un errore di Veeva o Adobe. Non è stato salvato nulla. Correggere i valori e fare di nuovo clic su **Salva** oppure su **Chiudi** per mantenere le impostazioni precedenti.

>[!TIP]
>
>Prima di modificare una connessione, fare clic su **Recupera scenari attivi** per vedere quali scenari utilizzarla. La modifica non modifica tali scenari, ma utilizza le nuove impostazioni della loro esecuzione successiva.

### Modifica, Riautorizza o Verifica

| Azione | Utilizzala quando | Funzionamento |
| --- | --- | --- |
| Modifica | Impostazione modificata: nuova password o segreto client, diverso profilo o DNS Vault, altra istanza o corsia di Workfront o ambiti diversi. | Consente di modificare le impostazioni, controllare i nuovi valori e salvarli solo se il controllo ha esito positivo. |
| Autorizza di nuovo | Le impostazioni sono ancora corrette, ma l’autorizzazione è scaduta o è stata revocata. | Effettua di nuovo l&#39;accesso con le impostazioni correnti. Non si può cambiare nulla. |
| Verifica | Desideri solo sapere se la connessione funziona. | Verifica la connessione con le impostazioni correnti. Nulla è cambiato. |

### Risoluzione dei problemi relativi alla modifica delle connessioni

| Sintomo | Causa e soluzione |
| --- | --- |
| L’opzione Modifica non è visibile | La connessione non è per Veeva Vault, Adobe Workfront o Workfront Planning oppure non si dispone dell&#39;autorizzazione per modificare le connessioni in questo team. |
| Il modulo mostra &quot;Non c&#39;è nulla da configurare in questa connessione&quot;. | Il tipo di connessione non dispone di campi modificabili. |
| Il modulo mostra &quot;Accounts verify failed&quot; (Verifica account non riuscita) o un errore di Veeva o Adobe | I nuovi valori sono stati rifiutati, ad esempio una password o un segreto errati, Vault DNS, profilo, nome istanza o percorso. Non è stato salvato nulla. Correggi i valori e salva di nuovo. |
| Non succede nulla dopo aver fatto clic su Salva per una connessione di accesso | Il browser ha bloccato la finestra di accesso. Consenti popup per Fusion e salva di nuovo. |
| La finestra di accesso è stata chiusa senza terminare | Non è stato salvato nulla e la connessione mantiene le impostazioni precedenti. La maschera potrebbe comunque segnalare che la connessione è stata verificata, poiché Fusion verifica la connessione non modificata. Apri nuovamente Modifica per applicare la modifica. |
| Il salvataggio richiede diversi secondi | Questo è previsto. Fusion esegue il test della connessione con i nuovi valori prima di salvare. |

## Rinnovare una connessione

Workfront Fusion in genere ottiene i diritti di accesso a un determinato servizio per un periodo di tempo illimitato. Alcune applicazioni richiedono il rinnovo dell’autorizzazione di accesso dopo un determinato periodo di tempo. In questi casi, Workfront Fusion invia una notifica via e-mail poco prima della scadenza dei diritti di accesso.

Per rinnovare una connessione:

1. Per aprire l&#39;area Connessioni, fare clic su **Connessioni** ![Icona Connessioni](assets/connections-icon.png) nell&#39;area di navigazione a sinistra.
1. Individuare la connessione da rinnovare.
1. Nella riga della connessione, seleziona la casella di controllo accanto alla connessione, quindi fai clic su **Riautorizza** nella parte inferiore dello schermo.

## Risorse

* Per ulteriori informazioni sui metadati di connessione, ad esempio ambiente e tipo, vedere [Metadati di connessione](/help/workfront-fusion/references/connections/connection-metadata.md).
