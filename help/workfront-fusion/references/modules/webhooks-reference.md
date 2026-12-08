---
title: Trigger istantanei (webhook)
description: Molti servizi forniscono webhook per inviare notifiche istantanee ogni volta che si verifica una certa modifica nel servizio. Per elaborare queste notifiche, ti consigliamo di utilizzare trigger istantanei. Questo articolo descrive l’utilizzo e la funzionalità dei trigger istantanei in Adobe Workfront Fusion.
author: Becky
feature: Workfront Fusion
exl-id: 5bfda2b2-dc1c-4ff6-9236-b480bfda2e58
TQID: 'https://experienceleague.adobe.com/-z2vSjTR1JJTQl--BHM23CbnlaN9TSS6puFTzqLRAEk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '1355'
ht-degree: 9%
---
# Trigger istantanei (webhook)

Molti servizi forniscono webhook per inviare notifiche istantanee ogni volta che si verifica un determinato cambiamento (evento) nel servizio. Per elaborare questi eventi, si consiglia di utilizzare trigger istantanei. I trigger istantanei visualizzano il tag `Instant` nell&#39;elenco dei moduli per un determinato connettore.

![Istantanea](assets/instant.png)

>[!TIP]
>
>È possibile controllare l&#39;elenco dei moduli in un connettore per verificare se dispone di un trigger immediato oppure controllare la documentazione del connettore in [Applicazioni Fusion e relativi riferimenti ai moduli](/help/workfront-fusion/references/apps-and-modules/apps-and-modules-toc.md).
>
>Per la documentazione sui trigger istantanei di Adobe Workfront, consulta [Triggers](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-modules.md#triggers) nell&#39;articolo Moduli Workfront.

Se un connettore non include un webhook, puoi effettuare una delle seguenti operazioni:

* Crea un webhook personalizzato utilizzando il modulo Webhook.
Per ulteriori informazioni, vedere [Webhook](/help/workfront-fusion/references/apps-and-modules/universal-connectors/webhooks-updated.md).
* Utilizza i trigger di polling per eseguire periodicamente il polling del servizio.
Per ulteriori informazioni, vedere [Pianificare uno scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)

Per un video introduttivo ai webhook in Workfront Fusion, vedi:

* [Introduzione ai webhook](https://video.tv.adobe.com/v/3427025/){target=_blank}
* [Webhook intermedi](https://video.tv.adobe.com/v/3427030/){target=_blank}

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
   <td role="rowheader">Prodotto</td> 
   <td>
   <p>Se la tua organizzazione dispone di un pacchetto Workfront Select o Prime che non include Workfront Automation and Integration, dovrà acquistare Adobe Workfront Fusion.</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

Per ulteriori dettagli sulle informazioni contenute in questa tabella, consulta [Requisiti di accesso nella documentazione](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Visualizza dettagli webhook

È possibile visualizzare un elenco di webhook nell&#39;area Webhook.

1. Per aprire l&#39;area dei webhook, fare clic sull&#39;icona dei webhook ![webhook](assets/webhooks-icon.png) nell&#39;area di navigazione a sinistra.

   Qui puoi vedere un elenco di webhook.

   ![Elenco webhook](assets/list-of-webhooks.png)

1. Per cercare un webhook specifico, immettere il termine di ricerca nella casella Cerca.
1. Per copiare un webhook, fare clic sull&#39;icona Copia ![icona Copia webhook](assets/copy-webhook-icon.png) accanto all&#39;URL nella riga del webhook.
1. Per impostare la priorità per un webhook, fai clic sul menu a discesa nella colonna Priorità e seleziona la nuova priorità.

   I webhook con priorità più elevata verranno gestiti per primi, il che può essere utile se un pool di lavoratori dispone di molte automazioni in concorrenza per le risorse.

   >[!NOTE]
   >
   >Solo gli utenti con ruolo [!UICONTROL Amministratore team] o con ruolo [!UICONTROL Amministratore] o [!UICONTROL Proprietario] dell&#39;organizzazione possono modificare la priorità di un webhook. Per gli altri utenti, il menu a discesa Priorità è disabilitato.
1. Per disabilitare o abilitare un webhook, disabilitare o abilitare l&#39;interruttore nella colonna Stato nella riga di tale webhook.
1. Per verificare se una coda dei webhook è piena, selezionare la colonna Coda completa. Il numero in questa colonna è il numero di elementi attualmente in coda.
1. Per visualizzare le operazioni gestite da un webhook, fare clic su **Operazioni** nella colonna Coda completa del webhook.
1. Per verificare se un webhook è scaduto, seleziona la colonna Scaduto. I webhook scaduti non sono allegati ad alcuno scenario o non hanno ricevuto eventi per 120 ore.
1. Per visualizzare lo scenario in cui viene utilizzato un webhook, fare clic sul pulsante **Scenario** nella colonna Scenario per tale webhook.
1. Per visualizzare la connessione utilizzata per questo webhook, fare clic sul pulsante **Connessione** nella colonna Connessione relativa a tale webhook.
1. Per nascondere le colonne o mostrare le colonne precedentemente nascoste, fare clic sull&#39;icona **Colonne** ![Icona Colonne](assets/glist-column.png) e selezionare o deselezionare i nomi delle colonne.
1. Per visualizzare gli abbonamenti agli eventi associati a un webhook di Workfront, seleziona la casella accanto al webhook e seleziona **Mostra dettagli** nella parte inferiore della pagina.

   >[!NOTE]
   >
   > I dettagli dell’abbonamento agli eventi sono disponibili solo per i webhook Workfront creati nel nuovo connettore Workfront. I dettagli del webhook non sono attualmente disponibili per altri connettori.


## Pianificazione dei trigger istantanei

Quando configuri un trigger istantaneo, ti viene richiesto di selezionare quando viene eseguito.

![Impostazione pianificazione](assets/schedule-setting.png)

Select `Immediately` per eseguire immediatamente lo scenario quando Workfront Fusion riceve nuovi eventi dal servizio. Questi eventi vengono immediatamente inviati in una coda e quindi elaborati nello scenario uno alla volta, nello stesso ordine in cui vengono ricevuti i dati.

Quando lo scenario viene eseguito, viene conteggiata la quantità totale di eventi in sospeso in attesa nella coda e lo scenario esegue il numero di cicli corrispondente agli eventi in sospeso, elaborando un evento per ciclo.

Per ulteriori informazioni sui cicli, vedere [Esecuzione dello scenario, cicli e fasi](/help/workfront-fusion/references/scenarios/scenario-execution-cycles-phases.md).

>[!NOTE]
>
>* Un ciclo non è lo stesso di un&#39;esecuzione di uno scenario. In un’unica esecuzione dello scenario possono essere presenti più cicli.
>* Quando si esegue uno scenario con un trigger istantaneo pianificato per l&#39;esecuzione di `Immediately`, si applicano le seguenti eccezioni:
>
>     * L&#39;intervallo tra due esecuzioni non è soggetto all&#39;intervallo minimo in base al piano tariffario.
>
>       Ad esempio, una volta che lo scenario termina la sua esecuzione, la coda del webhook viene nuovamente controllata. Se sono presenti webhook in sospeso, lo scenario viene eseguito immediatamente di nuovo, elaborando nuovamente tutti i webhook in sospeso.
>   
>     * L’impostazione dello scenario Numero massimo di cicli viene ignorata e impostata su 100, il che significa che non più di 100 webhook in sospeso verranno elaborati durante un’unica esecuzione dello scenario (alla velocità di 1 evento per ciclo).
>


Se utilizzi un&#39;impostazione di pianificazione diversa da [!UICONTROL Immediatamente], lo scenario viene eseguito agli intervalli specificati. Poiché è possibile raccogliere più webhook nella coda durante l&#39;intervallo, si consiglia di impostare l&#39;opzione [!UICONTROL Numero massimo di cicli] su un valore maggiore del valore predefinito 1 per elaborare più webhook in un&#39;esecuzione dello scenario:

1. Fai clic sull&#39;icona [!UICONTROL Impostazioni scenario] ![Icona Impostazioni scenario](assets/scenario-settings-icon.png) nella parte inferiore dello scenario.
1. Nel pannello **[!UICONTROL Impostazioni scenario]** visualizzato, immettere un numero nel campo **[!UICONTROL Numero massimo di cicli]** per indicare il numero di eventi dalla coda che si desidera eseguire ogni volta che si esegue lo scenario.

Gli eventi rimanenti nella coda verranno elaborati alla successiva esecuzione dello scenario, fino al numero impostato nel campo Numero massimo di cicli.

## Guardrail per webhook

Per garantire buone prestazioni, Workfront Fusion dispone dei seguenti guardrail per i webhook.

### Limiti di tariffa

L&#39;attuale limite di velocità è di 5 webhook al secondo. Se il limite viene superato, viene restituito un codice di stato `429`.

### Scadenza dei webhook inattivi

Un webhook che non è stato assegnato ad alcuno scenario per più di 120 ore viene rimosso.

### Payload del webhook

Workfront Fusion archivia i payload dei webhook per 30 giorni. Se si accede a un payload del webhook più di 30 giorni dopo la sua creazione, si verifica l&#39;errore [!UICONTROL `Failed to read file from storage.`]

### Gestione degli errori

Quando si verifica un errore nello scenario con un trigger istantaneo, lo scenario:

* Si arresta immediatamente quando lo scenario è impostato per l&#39;esecuzione [!UICONTROL Immediata].
* Si interrompe dopo 3 tentativi non riusciti (3 errori) quando lo scenario viene impostato per l’esecuzione come pianificato.

Se si verifica un errore durante l’esecuzione dello scenario, l’evento viene rimesso in coda durante la fase di rollback dell’attivatore istantaneo. In tale situazione, puoi correggere lo scenario ed eseguirlo nuovamente.

Per ulteriori informazioni, vedere [Rollback](/help/workfront-fusion/references/scenarios/scenario-execution-cycles-phases.md#rollback) nell&#39;articolo Esecuzione scenario, cicli e fasi.

Se nello scenario è presente un modulo di risposta Webhook, l’errore viene inviato alla risposta Webhook. Il modulo di risposta Webhook viene sempre eseguito per ultimo (quando l&#39;opzione [!UICONTROL Conferma automatica] nelle impostazioni dello scenario non è abilitata).

Per ulteriori informazioni, vedere [Risposta ai webhook](/help/workfront-fusion/references/apps-and-modules/universal-connectors/webhooks-updated.md#responding-to-webhooks) nell&#39;articolo Webhook.

### Disattivazione webhook

I webhook vengono disattivati automaticamente se è una delle seguenti condizioni è vera:

* Il webhook non è stato connesso ad alcuno scenario per più di 5 giorni.
* Il webhook viene utilizzato solo in scenari che rimangono inattivi per più di 30 giorni.

I webhook disattivati vengono eliminati e annullati automaticamente se non sono connessi ad alcun scenario e se sono in stato disattivato da oltre 30 giorni.

## Webhook personalizzati

Puoi creare webhook personalizzati. Per ulteriori informazioni, vedere [Webhook](/help/workfront-fusion/references/apps-and-modules/universal-connectors/webhooks-updated.md).

Per informazioni sulla chiamata di un webhook personalizzato in uno scenario figlio e sull&#39;attesa di una risposta da parte dello scenario padre, vedere [Chiamare uno scenario figlio con HTTP](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#call-a-child-scenario-with-http) nell&#39;articolo Scenari di accelerazione.

## Risorse

Per ulteriori informazioni sui cicli, vedere [Esecuzione dello scenario, cicli e fasi](/help/workfront-fusion/references/scenarios/scenario-execution-cycles-phases.md).
