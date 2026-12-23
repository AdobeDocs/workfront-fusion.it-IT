---
title: Visualizzare la dashboard Approfondimenti per un’organizzazione
description: Gli amministratori di Fusion possono visualizzare un dashboard che mostra le metriche di esecuzione per un’organizzazione.
author: Becky
feature: Workfront Fusion
exl-id: 8f80f86a-69e5-48a1-9812-87322a4959a6
TQID: 'https://experienceleague.adobe.com/tBZCbpImQxY42gOE8e04aQwCJC8EKgrDTIAt6Sw1KaU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: b0a524e2094c407d6696011564ca1cba77f871ad
workflow-type: tm+mt
source-wordcount: '2127'
ht-degree: 2%
---
# Visualizzare la dashboard Approfondimenti per un’organizzazione

Il dashboard Fusion Insights consente di vedere rapidamente quali scenari sono più in esecuzione, dove si verificano ritardi e con quale efficacia funzionano i pool di lavoro. Questo fornisce visibilità in tempo reale sui volumi di esecuzione, sulla profondità della coda, sull’utilizzo del pool e sulle prestazioni a livello di scenario.

Insights è la pagina di destinazione predefinita per Workfront Fusion. Quando apri Workfront Fusion, accedi a Insights. Puoi comunque raggiungere ogni altra area dalla navigazione a sinistra.

<!-- BECKY CHECK ME: The request says Insights is the landing page for all Fusion users. The Access requirements table below says you must be a Workfront Fusion administrator for your organization. Confirm what access requirements should say now, and confirm that the widgets and the Performance widget access rules in this article are unchanged for users who are not administrators. -->

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Pacchetto Adobe Workfront</td> 
   <td> <p>Flusso di lavoro di Adobe Workfront Ultimate e Adobe Workfront Automazione e integrazione Ultimate</p><p>Workfront Ultimate</p></td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Licenze Adobe Workfront</td> 
   <td> <p>Standard</p></td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Configurazioni del livello di accesso</td> 
   <td> 
     <p>Devi essere un amministratore di Workfront Fusion per la tua organizzazione.</p>
   </td> 
  </tr> 
 </tbody> 
</table>

Per ulteriori dettagli sulle informazioni contenute in questa tabella, consulta [Requisiti di accesso nella documentazione](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Componenti del dashboard Approfondimenti

>[!NOTE]
>
>Le metriche vengono visualizzate per pool di lavoro. Per visualizzare un pool di lavoro diverso, fare clic sul campo Pool nell&#39;angolo superiore sinistro del dashboard, quindi selezionare il pool per il quale si desidera visualizzare le metriche.

<!--

>[!NOTE]
>
>Organizations can request provisioning for one additional worker pool (for a total of 2).

-->

Nel dashboard Fusion Insights puoi visualizzare le metriche nelle seguenti aree.

### Registri di esecuzioni non riuscite

* **Registri esecuzioni non riuscite**
In questa tabella vengono elencati tutti gli scenari di errore o di avviso eseguiti nell’organizzazione, in modo da poter individuare e risolvere i problemi senza uscire dal dashboard.

### Operazioni

* **Operazioni organizzazione**
Questo grafico consente di visualizzare il numero di operazioni utilizzate nell’organizzazione. È possibile selezionare team o scenari specifici e visualizzare le operazioni dell&#39;ultima settimana, mese o anno.
* **Operazioni per connettore**
Questo grafico ad anello mostra quali connettori eseguono la maggior parte delle operazioni dell’organizzazione nell’ultima settimana, mese o anno. I primi otto connettori sono elencati singolarmente e gli altri sono raggruppati come **Altri**.

  Per visualizzare i dettagli di un connettore, passa il cursore del mouse sulla relativa sezione del grafico. Una finestra mostra il nome del connettore, il numero di operazioni e la relativa quota rispetto al totale delle operazioni.
* **Operazioni per team**
Questa lista classifica mostra i team che hanno eseguito il maggior numero di operazioni nell&#39;ultima settimana, mese o anno, con la quota di ogni team sul totale. Per filtrare gli altri widget in base a un team, incluso il widget **Code webhook**, fare clic sul team.
* **Scenari principali per operazioni**
Questo grafico consente di visualizzare quali scenari utilizzano il maggior numero di operazioni. Puoi selezionare team specifici o visualizzare i dati dell’ultimo giorno, settimana o mese.
* **Archiviazione archivio dati**
Questo widget mostra quanto sono pieni gli archivi dati del team, in modo da individuare un archivio che sta per esaurire lo spazio.

  * Il widget elenca gli archivi dati del team selezionato, primi più grandi, con ultimi quelli vuoti. Ogni riga mostra il nome dell’archivio. Per aprire l&#39;archivio, fare clic sul nome.
  * Ogni barra mostra la capacità utilizzata dall&#39;archivio, denominata `size / max size`. Il colore della barra indica il livello di riempimento del punto vendita:

    * Blu: il negozio è a un livello normale.
    * Arancione, con un distintivo **[!UICONTROL Alto]**: lo store ha una capacità pari o superiore al 50%.
    * Rosso, con un badge **[!UICONTROL Limite vicino]**: l&#39;archivio ha una capacità pari o superiore all&#39;80%.

  * L’angolo in alto a destra del widget mostra la quantità di storage che il team ha allocato in tutti i suoi archivi dati, rispetto al limite di archiviazione del team. Ad esempio, &quot;70 MB di 500 MB assegnati&quot;. Se il team non ha alcun limite, il widget mostra solo la quantità allocata, ad esempio &quot;70 MB assegnati&quot;.
  * Il widget mostra gli archivi di dati per un team alla volta. Per scegliere il team, utilizza il selettore team nell’intestazione Risorse. Quando fai clic su un team nel widget **Operazioni per team**, anche tale team viene selezionato in questo widget.
  * L’elenco carica più archivi dati durante lo scorrimento. Se il team non ha archivi di dati, il widget mostra &quot;Ancora nessun archivio dati&quot;. Se il widget non può essere caricato, viene visualizzato il messaggio &quot;Impossibile caricare l&#39;archivio dell&#39;archivio dati&quot;. Per aggiornare il widget, fare clic su **[!UICONTROL Aggiorna]**.

  <!-- BECKY CHECK ME: The request refers to "the team picker in the Resources header", but this article does not describe a Resources section or header. Confirm the exact name and location of that header and picker in the live UI. Also confirm whether the Refresh button in the request is the widget's own Refresh button or the page-level Refresh button described under "Refresh the Insights dashboard", and whether "the top-right corner" is the top-right corner of the widget. -->

>[!NOTE]
>
>L’intervallo temporale selezionato nella parte superiore delle sezioni Operazioni si applica a tutte le metriche in tale sezione.

### Risorse

>[!NOTE]
>
>Il widget mostra i webhook per un team alla volta. Per scegliere il team, utilizza il selettore team nell’intestazione Risorse. Quando fai clic su un team nel widget **Operazioni per team**, anche tale team viene selezionato in questo widget.

* **Code webhook**
Questo widget mostra quali dei tuoi webhook hanno eventi in attesa di elaborazione, in modo da poter individuare un backlog prima che gli eventi vengano ritardati o persi.

  * Il widget elenca solo i webhook con una coda, a partire da quelli più grandi. Ogni riga mostra il nome dello scenario, con il nome del webhook sottostante. Per aprire lo scenario o il webhook, fai clic sul nome.
  * Ogni barra mostra la quota della coda del limite dell&#39;organizzazione, etichettato `queued / limit – percent`. Il colore della barra indica il livello di riempimento della coda:

    * Blu: la coda è a un livello normale.
    * Arancione, con un distintivo **[!UICONTROL Alto]**: la coda è al 50% o più del limite.
    * Rosso, con un badge **[!UICONTROL Vicino al limite]**: la coda è all&#39;80% o più del limite.

  * Un badge **[!UICONTROL Disabilitato]** indica che gli eventi sono in attesa, ma non viene elaborato nulla.
  * L’elenco carica più webhook durante lo scorrimento. Se non ci sono eventi in attesa, il widget mostra &quot;Nessun evento in coda&quot;. Se il widget non può essere caricato, viene visualizzato &quot;Impossibile caricare le code del webhook&quot;.

<!--

* **Executions waiting to be processed**
   This chart shows the number of executions waiting to be processed (also known as the execution backlog) at a given point in time. 

   A high number of executions waiting to be processed may affect performance in your Fusion instance. You will receive a notification if your execution backlog reaches 5000 executions. We recommend identifying responsible scenarios and modifying or disabling them. If the high execution backlog persists, the Fusion team will protect the performance of your Fusion instance by disabling the responsible scenarios.
* **Pool Utilization**
   This chart shows worker pool utilization over time. If this chart routinely shows worker pool utilization, you may want to assign some scenarios to another pool.

   If a pool is nearing 100% utilization, other resources that use the same pool may be delayed or disrupted. If this occurs, we recommend reassigning a high-usage scenario to another worker pool, or modifying existing scenarios to be less resource intensive.
* **Executions per scenario**
   This chart displays executions per scenario. Different colors represent different scenarios. When you hover over the chart, a window appears that shows which color is which scenario.

   You can use this chart to identify which scenarios may be causing an execution backlog or high worker pool utilization. 
* **Duration of executions**
   This chart displays executions per scenario. Different colors represent different scenarios. When you hover over the chart, a window appears that shows which color is which scenario.

   You can use this chart to identify scenarios that are taking longer than usual, including those affected by issues with a connected app or service.

-->

## Visualizzare il dashboard di Fusion Insights

Puoi aprire il dashboard di Fusion Insights dal menu di navigazione a sinistra per visualizzare le metriche di esecuzione per l&#39;intera organizzazione oppure puoi aprirlo da uno scenario per visualizzare il widget **[!UICONTROL Operazioni organizzazione]** già filtrato per quello scenario e il relativo team.

### Visualizzare il dashboard Fusion Insights per l’intera organizzazione

1. In Fusion, fai clic su **Approfondimenti** nell&#39;area di navigazione a sinistra.

   Viene visualizzata la dashboard. Insights si apre automaticamente anche quando si apre Workfront Fusion.

1. Per visualizzare i dati relativi a un determinato point in time, posizionare il cursore del mouse su un dashboard e posizionare il cursore sul point in time desiderato.

   Su tutti i grafici viene visualizzata una linea sopra quel punto nel tempo e in ciascun grafico viene visualizzata una finestra con i dati relativi a quel momento.
1. Per visualizzare i dati di uno scenario specifico nel grafico Esecuzioni per scenario o nel grafico Durata delle esecuzioni, fare clic su una barra del colore dello scenario per il quale si desidera visualizzare i dati. Per tornare alla visualizzazione che mostra tutti gli scenari, fai di nuovo clic sul grafico.
1. Per passare a uno scenario specifico visualizzato nel grafico Esecuzioni per scenario o nel grafico Durata delle esecuzioni, fare clic con il pulsante destro del mouse su una barra del colore dello scenario e selezionare **Apri scenario nella nuova scheda**.
1. Per espandere un grafico, fare clic sull&#39;icona **Espandi** ![Espandi icona](assets/expand-icon.png) nell&#39;angolo superiore destro del grafico.
1. Per modificare l&#39;intervallo di tempo del dashboard, selezionare il campo Intervallo di tempo nell&#39;angolo superiore destro del dashboard, quindi selezionare un nuovo intervallo di tempo. L’intervallo di tempo disponibile più lungo è di 24 ore e il più breve è di 15 minuti.
1. Per aggiornare i grafici, fare clic sull&#39;icona Aggiorna nell&#39;angolo superiore destro del dashboard.
1. Per visualizzare un pool di lavoro diverso, fare clic sul campo Pool nell&#39;angolo superiore sinistro del dashboard, quindi selezionare il pool da visualizzare.

### Apri la dashboard Approfondimenti da uno scenario

Puoi aprire il dashboard Approfondimenti con il widget **[!UICONTROL Operazioni organizzazione]** filtrato per uno scenario e un team specifici.

Per passare alla pagina Approfondimenti da uno scenario:

1. Apri la pagina dei dettagli dello scenario:

   1. Fai clic sulla scheda **[!UICONTROL Scenario]** nel pannello a sinistra, quindi fai clic su uno scenario su cui desideri visualizzare i dettagli.

      Oppure

      Se si sta lavorando sullo scenario nell&#39;editor scenario, fare clic sulla freccia sinistra ![Esci dalla modifica](assets/exit-editing-arrow.png) nell&#39;angolo superiore sinistro della finestra.
1. Fai clic sulla scheda **Rapporti** nella parte superiore della pagina.

   Il widget **[!UICONTROL Operazioni organizzazione]** viene aperto filtrato in base allo scenario e al team e la pagina scorre fino al widget.
   Se hai rimosso il widget dalla pagina, viene invece visualizzato un avviso con un pulsante **[!UICONTROL Aggiungi widget]**.

## Personalizzare la dashboard Approfondimenti

Puoi scegliere quali widget visualizzare nel dashboard Approfondimenti e in quale ordine.

### Aggiungere, rimuovere o riordinare widget

1. Nel menu di navigazione a sinistra, fai clic su **Informazioni** ![Icona Approfondimenti](assets/insights-icon.png).
1. Fai clic su **[!UICONTROL Personalizza]** nell&#39;intestazione Approfondimenti.

   Viene visualizzato un pannello laterale. Elenca ogni widget come una scheda che mostra un’anteprima, il nome del widget e una descrizione.

1. Per mostrare o nascondere un widget, fare clic sulla relativa scheda oppure fare clic sul pulsante **[!UICONTROL Aggiungi widget]** o **[!UICONTROL Rimuovi widget]** sulla scheda.

   I widget visualizzati hanno un segno di spunta.
1. Per riordinare i widget, trascina una scheda widget in una nuova posizione nel pannello.

   Un segnaposto tratteggiato e una barra a discesa indicano dove verrà posizionata la scheda.

I widget aggiunti nelle versioni successive vengono visualizzati automaticamente nel pannello.

Se rimuovi tutti i widget, nella pagina viene visualizzato il messaggio &quot;Nessun widget in questa pagina&quot;.

### Modificare lo sfondo

La parte superiore della dashboard Approfondimenti, che mostra &quot;Benvenuti in Adobe Workfront Fusion&quot; seguito dal tuo nome, può utilizzare uno degli otto sfondi sfumati.

1. Nel menu di navigazione a sinistra, fai clic su **Informazioni** ![Icona Approfondimenti](assets/insights-icon.png).
1. Fai clic su **[!UICONTROL Personalizza]** nell&#39;angolo superiore destro dello schermo.
1. Nella sezione **[!UICONTROL Sfondo]** selezionare il riquadro dello sfondo desiderato.

   Lo sfondo cambia immediatamente.

Lo sfondo viene salvato nel tuo profilo, in modo che ti segua tra sessioni e dispositivi. Ogni utente imposta il proprio sfondo e la scelta non modifica lo sfondo visualizzato dagli altri utenti.

## Aggiorna la dashboard Approfondimenti

Per ricaricare i dati di ogni widget, fai clic sull&#39;icona **[!UICONTROL Aggiorna]** ![Aggiorna](assets/refresh-icon.png) accanto a **[!UICONTROL Personalizza]**.

* Ogni widget mantiene i propri filtri.
* Il pulsante **[!UICONTROL Aggiorna]** mostra uno stato in sospeso fino al completamento del caricamento di tutti i widget.
* I grafici mantengono il grafico precedente sotto un’estensione di caricamento, mentre il registro esecuzioni riduce la tabella sotto un’estensione durante il ricaricamento dei dati.
* Se un aggiornamento non riesce, i widget conservano gli ultimi dati validi.

## Presentazione di Insights

La prima volta che apri la dashboard Approfondimenti, una finestra di dialogo di benvenuto ti consente di avviare una presentazione o di saltarla. Poiché Insights è ora la prima pagina che si apre in Workfront Fusion, in genere si tratta della prima pagina visualizzata.

La presentazione evidenzia ogni widget, nell&#39;ordine salvato, nonché il pulsante e il pannello **[!UICONTROL Personalizza]**, incluse le sezioni di sfondo, il pulsante **[!UICONTROL Aggiorna]** e il pulsante **[!UICONTROL Riproduci presentazione]** nella barra del titolo.

Per riavviare la presentazione in qualsiasi momento, fare clic sull&#39;icona delle informazioni sulla presentazione ![icona informazioni](assets/insights-tour-information.png) nella barra del titolo.

La presentazione non inizia quando apri la dashboard Approfondimenti da un collegamento in uno scenario. Per ulteriori informazioni, vedere [Aprire la dashboard Approfondimenti da uno scenario](#open-the-insights-dashboard-from-a-scenario) in questo articolo.

## Cerca scenari e team per ID

Nei widget **[!UICONTROL Operazioni organizzazione]** e **[!UICONTROL Scenari principali per operazioni]**, i campi **[!UICONTROL Scenario]** e **[!UICONTROL Team]** corrispondono per ID e nome. Ogni opzione mostra il proprio ID sotto il nome, ad esempio &quot;ID 123&quot;.

* Gli elenchi caricano i primi 500 scenari e i primi 200 team. Se si immette un ID non presente nell&#39;elenco caricato, Fusion lo cerca automaticamente dopo un breve ritardo.
* Se si cancella uno scenario, viene cancellato anche il team che è stato compilato automaticamente per quello scenario.

>[!NOTE]
>
>Il filtro dello scenario nel registro esecuzioni non corrisponde per l’ID.

## Usa modalità scura

La dashboard di Insights e i relativi widget seguono automaticamente l’impostazione della modalità scura. Quando modifichi l’impostazione, la pagina si aggiorna immediatamente, senza ricaricare, e mantiene lo stato corrente. La modalità Light (Luce) non viene modificata.

## Accesso widget prestazioni

Il widget **[!UICONTROL Prestazioni]** viene visualizzato solo agli utenti che dispongono di una delle seguenti autorizzazioni:

* Modifica organizzazione nell’organizzazione attiva
* Vista organizzazione nella pagina di amministrazione

Il widget è nascosto dalla pagina e dal pannello **[!UICONTROL Personalizza]** per altri utenti. Se un utente ottiene l’accesso in un secondo momento, il widget torna nella posizione in cui è stato salvato. L’apertura diretta dell’URL di Insights non ignora questo controllo.

## Filtrare e valutare le esecuzioni nel registro di esecuzione

Utilizza il registro di esecuzione per trovare le esecuzioni degli scenari che hanno avuto esito negativo o hanno restituito un avviso nell’organizzazione e riattivare tutti gli scenari che sono stati disattivati automaticamente dopo errori ripetuti.

1. Nel registro di esecuzione, filtrare le esecuzioni in base a una delle seguenti opzioni:

   * [!UICONTROL Team]
   * [!UICONTROL Scenario]
   * [!UICONTROL Esegui tipo]
   * [!UICONTROL Intervallo date]
   * [!UICONTROL Stato disattivazione]
   * [!UICONTROL Messaggio di errore]

   Per la maggior parte dei filtri, puoi scegliere di far corrispondere solo i valori selezionati o tutto tranne loro.

1. Fai clic su un’esecuzione per visualizzare ulteriori dettagli sul relativo errore.
1. Per ottenere una spiegazione in linguaggio semplice di un errore, passa il cursore sull&#39;esecuzione non riuscita e fai clic su **[!UICONTROL Spiega]**. Per ulteriori informazioni, vedere [Spiegare un errore di scenario con IA](/help/workfront-fusion/manage-scenarios/explain-errors-with-ai.md).
1. Per riattivare uno o più scenari disattivati automaticamente dopo errori ripetuti, selezionare le esecuzioni, quindi fare clic su **Attiva**.

   >[!NOTE]
   >
   >Prima di riattivare uno scenario, indaga la causa degli errori, ad esempio credenziali scadute o un problema del connettore, in modo che lo scenario non si riproduca immediatamente.
