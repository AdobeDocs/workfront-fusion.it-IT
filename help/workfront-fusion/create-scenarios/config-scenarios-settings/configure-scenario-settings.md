---
content-type: reference
title: Configurare le impostazioni di uno scenario
description: Puoi configurare impostazioni specifiche per gli scenari nel pannello delle impostazioni dello scenario.
author: Becky
feature: Workfront Fusion
exl-id: 105e3d39-b0ef-4c22-901d-fb4f29e685a9
TQID: 'https://experienceleague.adobe.com/3EtKXHUMeJ7FL9pEJpYVpT59fvnlyeC1BMpMK2KGD6M'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '2005'
ht-degree: 4%
---
# Configurare le impostazioni di uno scenario

Puoi configurare impostazioni specifiche per gli scenari nel pannello delle impostazioni dello scenario.

>[!NOTE]
>
>Workfront Fusion sta passando dall’editor dello scenario a una nuova esperienza. Durante questa transizione, sono disponibili sia le esperienze classiche che quelle nuove, e puoi passare da una all’altra in qualsiasi momento. È consigliabile utilizzare la nuova esperienza. Per ulteriori informazioni, consulta [Esperienze nuove e classiche](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-editor.md#new-and-classic-experiences) nell&#39;articolo Editor scenari.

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

## Apri le impostazioni dello scenario

* [Apri le impostazioni dello scenario nella nuova esperienza (scelta consigliata)](#open-the-scenario-settings-in-the-new-experience-recommended)
* [Apri le impostazioni dello scenario nell’esperienza classica](#open-the-scenario-settings-in-the-classic-experience)

### Apri le impostazioni dello scenario nella nuova esperienza (scelta consigliata)

1. Fai clic su **Scenari** nel pannello a sinistra.
1. Individua lo scenario desiderato, quindi fai clic sul nome.
1. Fai clic in un punto qualsiasi dello scenario per accedere all’editor dello scenario.
1. Fare clic sull&#39;icona **Impostazioni scenario** ![Icona Impostazioni scenario](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/assets/scenario-settings-icon-new.png) nell&#39;area Controlli.

   Per visualizzarla, potrebbe essere necessario fare clic sull&#39;icona a tre punti nell&#39;area Controlli.

   Nel pannello [!UICONTROL Impostazioni scenario] visualizzato, puoi configurare varie impostazioni avanzate per lo scenario.
1. Attiva o disattiva le impostazioni dello scenario in base alle esigenze. Consulta [Opzioni impostazioni scenario](#scenario-settings-options) di seguito.

### Apri le impostazioni dello scenario nell’esperienza classica

1. Fai clic su **Scenari** nel pannello a sinistra.
1. Individua lo scenario desiderato, quindi fai clic sul nome.
1. Fai clic in un punto qualsiasi dello scenario per accedere all’editor dello scenario.
1. Fai clic sull’icona a forma di ingranaggio nell’angolo inferiore sinistro della pagina.

   ![Impostazioni scenario](assets/scenario-settings-350x221.png)

   Nel pannello [!UICONTROL Impostazioni scenario] visualizzato, puoi configurare varie impostazioni avanzate per lo scenario.
1. Attiva o disattiva le impostazioni dello scenario in base alle esigenze. Consulta [Opzioni impostazioni scenario](#scenario-settings-options) di seguito.

## Opzioni impostazioni scenario

### Descrizione

È possibile immettere una descrizione dello scenario, che verrà visualizzata nell&#39;elenco Scenari. Le descrizioni sono limitate a 240 caratteri.

Fare clic su **[!UICONTROL Descrivi con IA]** per fare in modo che AI generi automaticamente una descrizione dello scenario, in base ai moduli e alla configurazione dello scenario.

### [!UICONTROL Elaborazione sequenziale]

Questa opzione forza l’ordine delle esecuzioni ed è principalmente rilevante per i webhook e per le esecuzioni incomplete.

Quando l’elaborazione sequenziale è abilitata, le esecuzioni parallele dello scenario vengono disabilitate.

**Webhook istantanei**: se un trigger del webhook è configurato come `instant` e &quot;Elaborazione sequenziale&quot; è abilitata, tutti i payload del webhook istantaneo verranno messi in coda ed elaborati nell&#39;ordine in cui arrivano. Questo può essere utile quando si elaborano eventi da sistemi esterni in un ordine esatto.

>[!NOTE]
>
>Si verificheranno ritardi di elaborazione automatici quando ogni payload viene elaborato prima dell’avvio del successivo.

L’elaborazione sequenziale limita uno scenario a un lavoratore alla volta, il che può rallentarlo. Per ulteriori informazioni, vedere [Elaborazione sequenziale](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#sequential-processing) nell&#39;articolo Scenari di accelerazione.

**Esecuzioni incomplete**: se è abilitata anche l&#39;opzione &quot;Esecuzioni incomplete&quot;, se si verifica un errore durante l&#39;esecuzione di uno scenario, lo scenario viene sospeso. Si verifica quindi una delle seguenti situazioni:

* Se l&#39;opzione di elaborazione sequenziale è **enabled**, Workfront Fusion interrompe l&#39;elaborazione della sequenza preesistente fino alla risoluzione di tutte le esecuzioni incomplete.
* Se l&#39;opzione di elaborazione sequenziale è **disabilitata**, lo scenario continua a essere eseguito in base alla pianificazione, accompagnata da ripetuti tentativi di eseguire nuovamente le esecuzioni incomplete.

  Per ulteriori informazioni sulle esecuzioni incomplete, vedere [Visualizzare e risolvere le esecuzioni incomplete](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md).

  >[!NOTE]
  >
  >L’elaborazione sequenziale può causare un ritardo nell’esecuzione di uno scenario. Se vi sono ancora esecuzioni incomplete nella coda quando si attiva uno scenario immediato o quando uno scenario pianificato è impostato per l’esecuzione, tale scenario verrà eseguito dopo che tutte le esecuzioni prima di essere nella coda sono state completate.
  >
  >Se il caso di utilizzo per gli scenari non richiede l’elaborazione sequenziale, si consiglia di disabilitare l’opzione di elaborazione sequenziale.

  Per ulteriori informazioni sulla pianificazione, vedere [Pianificare uno scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### I dati sono riservati

Una volta eseguito uno scenario, per impostazione predefinita puoi visualizzare informazioni sui dati elaborati dai moduli nello scenario. Se non si desidera archiviare queste informazioni, abilitare l&#39;opzione [!UICONTROL Dati riservati].

>[!IMPORTANT]
>
>Se abiliti questa opzione, potrebbe essere difficile risolvere gli errori che possono verificarsi durante l’esecuzione di uno scenario.

### [!UICONTROL Consenti l&#39;archiviazione di esecuzioni incomplete]

Questa opzione determina il modo in cui Adobe Workfront Fusion procede se si verifica un errore durante l’esecuzione di uno scenario. Se questa opzione è abilitata, lo scenario viene messo in pausa e spostato nella cartella di esecuzione incompleta. Questo consente di risolvere il problema e continuare l’esecuzione dal punto in cui lo scenario è stato interrotto. Se questa opzione è disabilitata, l’esecuzione dello scenario si interrompe e viene avviata una fase di rollback.

Per ulteriori informazioni sulle esecuzioni incomplete, vedere [Visualizzare e risolvere le esecuzioni incomplete](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md).

### Abilita perdita di dati

Questa opzione ha a che fare con l’abilitazione della perdita di dati se Workfront Fusion non riesce a salvare un bundle nella coda di esecuzioni incomplete (ad esempio, a causa di una mancanza di spazio libero). Se questa opzione è abilitata, i dati vengono persi per evitare interruzioni nell’esecuzione complessiva dello scenario. Questo è utile per gli scenari in cui la priorità più alta è l’esecuzione continua e i dati errati in arrivo non sono così importanti.

Inoltre, durante l’esecuzione di uno scenario, a volte un modulo può incontrare un file di dimensioni superiori alla dimensione massima consentita. In questo caso, Workfront Fusion procede in conformità con l&#39;impostazione dell&#39;opzione [!UICONTROL Abilita perdita di dati] e viene visualizzato un messaggio di avviso.

Per ulteriori informazioni sulle esecuzioni incomplete, vedere [Visualizzare e risolvere le esecuzioni incomplete](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md).

Per ulteriori informazioni sulle dimensioni massime dei file, vedere [Guardrail delle prestazioni di Fusion](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#files).

Per ulteriori informazioni sugli avvisi, vedere [Tipi di errore](/help/workfront-fusion/references/errors/error-processing.md).

### [!UICONTROL Commit automatico]

L&#39;impostazione [!UICONTROL Auto commit] si applica alle transazioni e definisce la modalità di elaborazione di uno scenario. Questa impostazione è attivata per impostazione predefinita per i nuovi scenari.

* **Attivato:** La fase di commit per ciascun modulo inizia immediatamente dopo il completamento della fase operativa del modulo. I dati vengono salvati immediatamente e non possono essere ripristinati in caso di errore.
* **Disattivato:** non viene eseguito alcun commit finché la fase dell&#39;operazione non viene completata per tutti i moduli dello scenario.

Non tutti i moduli supportano la transazionale. Le transazioni sono supportate solo dai moduli contrassegnati con il tag &quot;ACID&quot;.

Disattivare [!UICONTROL Commit automatico] quando è necessario eseguire tutti i moduli prima di eseguire il commit delle modifiche. Ad esempio, disattivarla quando un errore in un modulo successivo dovrebbe riportare indietro le modifiche apportate dai moduli precedenti.

Per informazioni su come le impostazioni di commit influiscono sulle esecuzioni non riuscite, vedere [[!UICONTROL Commit trigger last]](#commit-trigger-last) e [[!UICONTROL Allow storage of complete execution]](#allow-storing-of-incomplete-executions).

### [!UICONTROL Ultimo trigger commit]

L&#39;impostazione [!UICONTROL Commit trigger last] controlla quando viene eseguito il commit del modulo trigger. Questa impostazione è attivata per impostazione predefinita per i nuovi scenari.

* **Il:** il trigger esegue il commit solo dopo che il resto dell&#39;esecuzione dello scenario ha avuto esito positivo. Se un modulo non riesce, il trigger non esegue il commit, quindi l’elemento non riuscito viene raccolto nuovamente alla successiva esecuzione.
* **Disattivato:** il trigger esegue il commit prima nell&#39;esecuzione. Un elemento che non riesce in un secondo momento nell’esecuzione potrebbe essere ignorato senza preavviso.

Lascia attivato [!UICONTROL Commit trigger last] a meno che non si disponga di un motivo specifico per disattivarlo. Ad esempio, disattivarla quando si rielabora un elemento non riuscito causerebbe effetti collaterali duplicati.

### Numero massimo di cicli

>[!NOTE]
>
>Per visualizzare questa opzione è necessario abilitare la casella di controllo **Mostra impostazioni avanzate**.


L&#39;impostazione di più cicli può essere utile quando si desidera evitare l&#39;interruzione della connessione a un servizio di terze parti e assicurarsi che tutti i record vengano elaborati nell&#39;ambito dell&#39;esecuzione dello scenario.

* Se lo scenario inizia con un trigger di polling, l’impostazione definisce il numero massimo di cicli consentiti durante l’esecuzione dello scenario.

  Per ulteriori informazioni sui trigger di polling, vedere [Trigger di polling](/help/workfront-fusion/get-started-with-fusion/understand-fusion/module-overview.md#polling-triggers) nell&#39;articolo Panoramica sui moduli.

* Se lo scenario inizia con un trigger immediato, l’impostazione viene ignorata e tutti gli eventi in sospeso vengono elaborati durante l’esecuzione di un singolo scenario, un evento per ogni ciclo.

  Per ulteriori informazioni sui trigger istantanei, vedere [Trigger istantanei](/help/workfront-fusion/get-started-with-fusion/understand-fusion/module-overview.md#instant-triggers) nell&#39;articolo Panoramica sui moduli.

* Se lo scenario non inizia con un trigger (istantaneo/polling), viene sempre eseguito il numero massimo specificato di cicli.

>[!BEGINSHADEBOX]

**Esempi:** Workfront > [!UICONTROL Osserva il record] verifica la presenza di nuovi problemi e Workfront >[!UICONTROL Converti oggetto] converte la nuova richiesta in un progetto e le assegna il modello appropriato.

![Impostazioni scenario](assets/new-scenario-settings-ex-1.png)

L&#39;impostazione [!UICONTROL altri cicli] viene applicata solo quando si pianifica l&#39;esecuzione dello scenario. Quando si utilizza il pulsante [!UICONTROL Esegui una volta], vengono prese in considerazione le impostazioni del ciclo.

#### Il numero massimo di cicli è impostato su 1 (impostazione predefinita)

![Numero massimo di cicli](assets/new-max-number-cycles.png)

Il numero massimo di cicli nel modulo Workfront > Osserva record è impostato su `10`.
Se vengono inviate 100 richieste a Workfront e il campo Numero massimo di cicli è impostato su 10, 90 file vengono lasciati non elaborati dopo l’esecuzione di uno scenario. I successivi 10 file vengono elaborati nella successiva esecuzione pianificata dello scenario.

#### Numero massimo di cicli impostato su 10

Il numero massimo di cicli nel modulo Workfront > Osserva record è impostato su `10`.

Se vengono aggiunti 100 file alla cartella Dropbox e l&#39;opzione Numero massimo di cicli è impostata su 10, vengono elaborati 10 file durante il primo ciclo, i successivi 10 file nel secondo ciclo, i successivi 10 file nel terzo ciclo e così via, fino a quando tutti i file non vengono elaborati.

Tutti i file vengono elaborati entro 1 esecuzione dello scenario.

È possibile visualizzare i cicli già eseguiti nell&#39;area Cronologia della pagina Dettagli scenario.

Per ulteriori informazioni su questa pagina, vedere [Dettagli scenario](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-details.md).

>[!ENDSHADEBOX]

Per informazioni sull&#39;utilizzo del numero massimo di cicli con elaborazione sequenziale per controllare la velocità di esecuzione di uno scenario, vedere [Creazione in batch sequenziale](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#sequential-batching) nell&#39;articolo Scenari di accelerazione.

### Numero di errori consecutivi

Definisce il numero massimo di tentativi di esecuzione consecutivi prima che l&#39;esecuzione di uno scenario venga disattivata (esclusi `DataError`, `DuplicateDataError`, `ModuleTimeoutError` e `ConnectionError`).

Per ulteriori informazioni sugli errori, vedere [Tipi di errore](/help/workfront-fusion/references/errors/error-processing.md).

>[!NOTE]
>
>Se uno scenario inizia con un trigger immediato, l’impostazione viene ignorata e lo scenario viene disattivato immediatamente dopo il primo errore.

### Notify on warning / Notify on error / Notify when scenario is disabled (Notifica in caso di errore / Notifica quando lo scenario è disabilitato)

Per impostare una sostituzione a livello di scenario per un tipo di notifica, selezionare o deselezionare la casella accanto al tipo di notifica.

Per informazioni sulle impostazioni di notifica, incluse le sostituzioni a livello di scenario, vedere [Impostare le opzioni di notifica](/help/workfront-fusion/set-up-and-manage-workfront-fusion/set-up-and-manage-orgs-and-teams/set-up-orgs-teams-and-users/set-team-notification-options.md).

### Registri di debug temporanei

>[!NOTE]
>
>* I registri di debug temporanei sono disponibili solo nel nuovo Designer di scenari e solo se la funzione è abilitata per la tua organizzazione.
>* La modifica dell’impostazione richiede l’autorizzazione per modificare lo scenario.

I dettagli di richieste e risposte non vengono conservati per ogni esecuzione pianificata o attivata, perché richiedono molto spazio di archiviazione. Esegui una volta li tiene sempre.

Per raccogliere i dettagli della richiesta e della risposta per le esecuzioni regolari dello scenario, scegli la durata della raccolta:

* Per la prossima ora
* Per il giorno successivo
* Per l&#39;esecuzione successiva
* Per le prossime 10 esecuzioni

La modifica viene applicata immediatamente. Non è necessario salvare lo scenario.

Quando i registri di debug temporanei sono attivi, l’impostazione mostra quando rimangono attivi fino a, o quante esecuzioni rimangono. Per interrompere la raccolta dei dettagli della richiesta e della risposta prima di tale data, fare clic su **Disattiva**.

I registri di debug si disattivano automaticamente al termine del tempo o del numero di esecuzioni. Ogni esecuzione conta, incluse quelle pianificate che non trovano nuovi dati.

>[!NOTE]
>
>I registri di debug temporanei sono disponibili solo nella nuova esperienza e solo se la funzione è abilitata per la tua organizzazione. Per modificare questa impostazione, è necessario disporre dell&#39;autorizzazione per modificare lo scenario.

<!-- BECKY CHECK ME: section added from the 10/23/26 release notes. Confirm the exact option labels, where the setting sits in the panel (I placed it before Worker pool), and the access requirement wording. Add a screenshot. -->

### Pool di lavoro

>[!NOTE]
>
>Questa impostazione è visibile solo se sono soddisfatte le due condizioni seguenti:
>
>* Sei un amministratore o un proprietario dell’organizzazione
>* All&#39;organizzazione sono associati più gruppi di lavoro

Questa impostazione assegna lo scenario a un pool di lavoratori specifico associato all&#39;organizzazione, consentendo di dedicare risorse a scenari ad alta priorità.

<!--

>[!NOTE]
>
>Organizations can request provisioning of one additional worker pool (for a total of 2).

-->
