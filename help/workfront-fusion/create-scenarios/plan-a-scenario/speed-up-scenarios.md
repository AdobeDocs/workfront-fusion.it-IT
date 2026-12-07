---
title: Velocizzare gli scenari
description: Scopri in che modo i pool di lavoro, le impostazioni e la progettazione degli scenari influiscono sulla rapidità di esecuzione degli scenari e come velocizzarli, rallentarli o controllarli.
author: Becky
feature: Workfront Fusion
exl-id: d0639d59-091d-42c1-8c9b-3bbc2ce9b7a1
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '2235'
ht-degree: 4%
---
# Velocizzare gli scenari

Gli scenari condividono un pool di lavoratori. Ogni impostazione o pattern in questo articolo sposta uno scenario lungo una linea, dal più veloce al più controllato. La velocità deriva dal numero di lavoratori che uno scenario può utilizzare contemporaneamente e dalla durata di ogni ciclo.

![Cinque modi per elaborare 20 messaggi, dai lavoratori paralleli ai batch pianificati](assets/speed-options-overview.gif)

## Requisiti di accesso

+++ Espandi per visualizzare i requisiti di accesso per la funzionalità descritta in questo articolo.

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">Pacchetto Adobe Workfront</td>
   <td>
   <p>Qualsiasi pacchetto Workflow di Adobe Workfront, e qualsiasi pacchetto Automation and Integration di Adobe Workfront.</p>
   <p>Workfront Ultimate</p>
   <p>Pacchetti Workfront Prime e Select, con un ulteriore acquisto di Workfront Fusion.</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">Licenze Adobe Workfront</td>
   <td>
   <p>Standard</p>
   <p>Work o successiva</p>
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

+++

## Come gli scenari condividono i lavoratori

Gli scenari vengono assegnati a un pool di lavoro e i relativi webhook inseriscono i messaggi nella coda uno del pool. La piscina ha decine di lavoratori, e ogni lavoratore libero prende subito il prossimo messaggio. I messaggi vengono eseguiti in parallelo, il modo più veloce per svuotare una coda.

![In tre scenari i messaggi sono stati inseriti in una coda condivisa, mentre i processi di lavoro gratuiti accettano il messaggio successivo](assets/speed-shared-queue-and-workers.gif)

Per ulteriori informazioni sui pool di lavoro, vedere [Pool di lavoro](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/worker-pools.md).

## Modi per andare più veloci

Per velocizzare uno scenario, segui questi passaggi:

* **Utilizzare i processi di lavoro paralleli:** Si tratta del flusso normale, descritto in [Modalità di condivisione dei processi di lavoro negli scenari](#how-scenarios-share-workers). Ogni lavoratore libero riceve il messaggio successivo.
* **Disattiva elaborazione sequenziale:** Uno scenario può quindi utilizzare un numero illimitato di processi di lavoro. Per ulteriori informazioni, vedere [Elaborazione sequenziale](#sequential-processing).
* **Accetta batch più grandi:** Elabora più messaggi per chiamata o per esecuzione. Per ulteriori informazioni, vedere [Batch secondo una pianificazione](#batch-on-a-schedule).
* **Rimuovi o riduci i periodi di sospensione:** ogni sospensione blocca un lavoratore senza eseguire alcuna operazione. Per ulteriori informazioni, vedere [Sospendi](#sleeps).

Per ulteriori informazioni su come modificare le impostazioni dello scenario, vedere [Configurare le impostazioni dello scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md).

### Batch in uno Schedule

Quando un’API accetta file in blocchi di 5, uno scenario pianificato ogni minuto importa 5 file per esecuzione. Il throughput è la dimensione batch per intervallo, indipendentemente dalla dimensione della pila.

![Uno scenario viene eseguito ogni minuto e importa cinque file per esecuzione](assets/speed-scheduled-batching.gif)

Per ulteriori informazioni sulla pianificazione, vedere [Pianificare uno scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

## Modi per rallentare o controllare uno scenario

### Elaborazione sequenziale

Normalmente, i lavoratori liberi ricevono messaggi in parallelo. Uno scenario basato su webhook può invece essere eseguito in sequenza. Con [!UICONTROL Elaborazione sequenziale] attivata, lo scenario riserva al massimo un lavoratore, quindi funziona su un messaggio alla volta, in ordine, anche quando molti lavoratori sono liberi. Con 1.000 messaggi in coda, l&#39;ultimo attende il 999.

![Una griglia di 1.000 punti viene riempita una alla volta per mostrare l&#39;elaborazione sequenziale](assets/speed-sequential-processing.gif)

Per informazioni sull&#39;impostazione, vedere [Elaborazione sequenziale](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#sequential-processing) nell&#39;articolo Configurare le impostazioni dello scenario.

### Batch sequenziale

Uno scenario webhook parallelo può essere troppo veloce per il sistema di destinazione e uno sequenziale troppo lento. Mantieni attivata l&#39;elaborazione [!UICONTROL sequenziale], ma lascia che ogni esecuzione prelevi un batch dalla coda impostando [!UICONTROL Numero massimo di cicli]. Lo scenario riserva ancora un lavoratore e effettua una chiamata alla volta e la dimensione del batch imposta la velocità. Il sistema di destinazione non vede mai più di una chiamata alla volta.

Nell’esempio seguente, i messaggi 20 impiegano 10 secondi se vengono elaborati in parallelo con 4 chiamate alla volta, 16 secondi con batch sequenziale di 5 e 40 secondi se vengono elaborati in sequenza.

![20 messaggi elaborati in parallelo, uno alla volta e in batch sequenziali di cinque](assets/speed-sequential-batching.gif)

Per informazioni sull&#39;impostazione, vedere [Numero massimo di cicli](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#maximum-number-of-cycles) nell&#39;articolo Configurare le impostazioni dello scenario.

### Esecuzioni pianificate

Le esecuzioni pianificate non si sovrappongono mai. Se un’esecuzione è ancora in corso quando arriva il prossimo segno di spunta, questo viene saltato. Non viene avviata alcuna nuova esecuzione fino al completamento di quella corrente e l’esecuzione successiva inizia al seguente segno di spunta. Un lungo periodo costa interi intervalli.

![Un tick di pianificazione viene trattenuto mentre un lungo periodo è ancora in esecuzione](assets/speed-scheduled-runs.gif)

Per ulteriori informazioni sulla pianificazione, vedere [Pianificare uno scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### Coda corretta in un archivio dati

Quando il sistema di destinazione, ad esempio un DAM, accetta una scrittura alla volta, l’ordine di scrittura è l’unico modo per controllare la velocità. In primo luogo in, in primo luogo fa aspettare un piccolo progetto dietro tutte le risorse di un grande progetto che è arrivato primo. Con un ordine giusto, i due progetti si alternano.

Nell’esempio seguente, il progetto A ha 1.000 risorse e il progetto B ne ha 10, con 10 secondi per scrittura. Con il primo in, il primo out, il progetto B attende circa 2,8 ore. Con un ordine corretto, il progetto B attende 3 minuti e 20 secondi, e il progetto A viene ritardato di 100 secondi.

![Due barre mostrano l&#39;ordine di scritture DAM, prima in ordine rispetto all&#39;ordine corretto](assets/speed-fair-order.gif)

Per creare un ordine corretto, inserire il lavoro in un archivio dati e lasciare che uno scenario sequenziale scriva ogni volta l&#39;articolo con la classificazione più bassa.

![Uno scenario di acquisizione riempie un archivio dati ordinato e un dispatcher scrive il livello più basso in DAM](assets/speed-fair-queue-pattern.gif)

Il modello utilizza due scenari:

* **Scenario di acquisizione:** Scenario veloce e sequenziale che inizia con un webhook. Scrive un record per risorsa nell’archivio dati. Non effettua chiamate DAM e non ha sonni.
* **Scenario Dispatcher:** Scenario sequenziale pianificato e unico scenario che scrive in DAM. In ogni ciclo, esegue la ricerca dei record in sospeso ordinati per classificazione e quindi arrivo, con un limite di 1. Contrassegna il record in corso, lo scrive e lo contrassegna come completato.

Il turno è il livello del record che il dispatcher ha preso per ultimo. Un nuovo progetto inizia dall&#39;arrotondamento corrente, quindi unisce la rotazione anziché saltare l&#39;intera linea o terminare dietro di essa. Utilizzare la formula seguente per calcolare la classificazione di ciascun record:

`rank = max(round, project's last rank) + 1`

Per ulteriori informazioni su come creare un archivio dati, vedere [Creare e gestire archivi dati](/help/workfront-fusion/create-scenarios/map-data/data-stores.md). Per ulteriori informazioni su come aggiungere, cercare e aggiornare record in un archivio dati, vedere [Moduli archivio dati](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/data-store-modules.md). Per ulteriori informazioni su come pianificare lo scenario dispatcher, vedi [Pianificare uno scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md).

### Sospendi

Utilizza il sonno solo come ultima risorsa. Su ogni messaggio viene pagato un sonno e un lavoratore non fa nulla.

In uno scenario sequenziale, esiste un solo lavoratore, quindi ogni sospensione ritarda l’intera coda. Nell’esempio seguente, ogni messaggio richiede 2 secondi di lavoro e una sospensione aggiunge 3 secondi. Con 1 lavoratore, 1.000 messaggi richiedono 33 minuti senza il sonno e 83 minuti con esso.

![Scenario sequenziale con e senza modulo di sospensione](assets/speed-sleeps-sequential.gif)

Senza elaborazione sequenziale, gli altri lavoratori continuano ad andare avanti. Con gli stessi 4 lavoratori, la coda si risolve ancora più lentamente di 2,5 volte, impiegando 20 minuti e 50 secondi invece di 8 minuti e 20 secondi. Ogni lavoratore che dorme è anche non disponibile per ogni altro scenario nella piscina.

![Uno scenario che utilizza più processi di lavoro con e senza un modulo di sospensione](assets/speed-sleeps-not-sequential.gif)

Per informazioni sul modulo Sospendi, vedi [Sospendi](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md#sleep) nell&#39;articolo Moduli degli strumenti.

## Modi per dividere il lavoro o richiamare altri scenari

### Chiamare uno scenario figlio con HTTP

Uno scenario padre può chiamare uno scenario figlio con un modulo [!UICONTROL HTTP]. Lo scenario figlio inizia con un webhook personalizzato. Il fatto che l&#39;elemento padre attenda o meno dipende dal fatto che l&#39;elemento figlio termini con un modulo [!UICONTROL Risposta webhook]:

* **L&#39;elemento secondario non dispone di un modulo di risposta Webhook:** Il webhook risponde `200 Accepted` contemporaneamente. Lo scenario padre continua senza un risultato mentre quello figlio viene eseguito da solo.
* **L&#39;elemento figlio termina con un modulo di risposta Webhook:** Il modulo [!UICONTROL HTTP] dell&#39;elemento padre attende e ottiene il risultato dell&#39;elemento figlio. Il genitore attende fino a 5 minuti. Dopo di che, in genere perché nessun lavoratore è stato libero, ottiene `200 Accepted` e nessun risultato.

L’attesa è l’attesa in coda del bambino più il tempo di esecuzione del bambino, fino a 5 minuti.

![Uno scenario padre chiama uno scenario figlio con e senza un modulo di risposta Webhook](assets/speed-http-to-child-webhook.gif)

Per ulteriori informazioni su come creare un webhook personalizzato e aggiungere un modulo di risposta Webhook, vedere [Webhook](/help/workfront-fusion/references/apps-and-modules/universal-connectors/webhooks-updated.md). Per ulteriori informazioni su come configurare il modulo HTTP, vedere [Moduli HTTP](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md). Per ulteriori informazioni sul timeout di risposta del webhook di 5 minuti, consulta [Guardrail delle prestazioni di Fusion](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#webhooks).

### Catena: aspettare o sparare e dimenticare

Il connettore [!UICONTROL Chain] chiama uno scenario figlio. Per impostazione predefinita, lo scenario principale attende e ottiene l’output del figlio e l’attesa non viene conteggiata per il timeout di 40 minuti del padre. Con [!UICONTROL Fire e Forget], l&#39;elemento padre continua contemporaneamente, ma non viene mai a sapere se l&#39;elemento figlio è stato eseguito, ha avuto esito positivo o non è riuscito. [!UICONTROL Attivato e dimenticato] è disattivato per impostazione predefinita.

Lo scenario figlio deve raggiungere la risposta [!UICONTROL Restituire al modulo padre] su ogni route. In caso contrario, il genitore attende per sempre.

Nell&#39;esempio seguente, l&#39;esecuzione padre impiega 30 secondi quando attende l&#39;elemento figlio e restituisce l&#39;output e 10 secondi con [!UICONTROL Attiva e Dimentica] e nessun output.

![Uno scenario padre in attesa di uno scenario figlio confrontato con Fire e dimentica](assets/speed-chain-connector.gif)

Per ulteriori informazioni sul funzionamento degli scenari concatenati, vedere [Creare concatenamenti di più scenari](/help/workfront-fusion/create-scenarios/plan-a-scenario/chain-scenarios.md). Per ulteriori informazioni su come configurare i moduli Chain, vedere [Moduli Chain](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md). Per ulteriori informazioni sui timeout dello scenario, vedere [Guardrail delle prestazioni di Fusion](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#scenarios).

### Iteratore e aggregatore

Un iteratore trasforma un array in bundle separati. I moduli dopo l’esecuzione una volta per bundle, uno dopo l’altro, nella stessa esecuzione sullo stesso processo di lavoro. Un aggregatore raccoglie i bundle in un unico pacchetto, pertanto 8 chiamate diventano 1 chiamata in blocco o 1 file.

Nell’esempio seguente, 8 elementi impiegano 16 secondi con una chiamata per elemento e 5 secondi con una chiamata in blocco.

![Otto elementi gestiti con una chiamata per elemento e con un aggregatore e una chiamata in blocco](assets/speed-iterator-and-aggregator.gif)

Per ulteriori informazioni, vedere [Modulo iteratore](/help/workfront-fusion/references/modules/iterator-module.md) e [Modulo aggregatore](/help/workfront-fusion/references/modules/aggregator-module.md).

### Fan out in scenari figlio

Un iteratore gestisce gli elementi singolarmente. Invia invece ogni elemento a uno scenario figlio, con [!UICONTROL Chain] impostato su [!UICONTROL Fire and Forget] o con una chiamata HTTP a un webhook. Lavoratori liberi gestiscono poi i bambini in parallelo. L&#39;attesa di ogni figlio rende il processo nuovamente sequenziale.

Nell’esempio seguente, 20 elementi richiedono 10 secondi l’uno. Un iteratore in una esecuzione richiede 3 minuti e 20 secondi. Fuoco e dimenticanza con 4 lavoratori liberi impiega 51 secondi. L&#39;attesa di ogni bambino richiede 3 minuti e 25 secondi.

![20 elementi gestiti da un iteratore in un&#39;unica esecuzione, estesi a scenari figlio e in attesa di ogni elemento figlio](assets/speed-fan-out.gif)

Per ulteriori informazioni su come configurare i moduli Chain e HTTP, vedere [Moduli Chain](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md) e [Moduli HTTP](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md).

### Priorità webhook

Tutti gli scenari di un pool condividono una coda. Quando molte automazioni competono per i lavoratori, un messaggio importante può attendere dietro agli altri. Date al suo webhook una priorità più alta, e i lavoratori liberi prendono i suoi messaggi per primi. Esecuzione in corso non interrotta. È stata impostata la priorità nella colonna [!UICONTROL Priorità] della pagina [!UICONTROL Webhook]. Gli amministratori del team, gli amministratori dell’organizzazione e i proprietari dell’organizzazione possono modificarlo.

Nell’esempio seguente, un lavoratore è libero e 6 messaggi dal webhook A vengono messi in coda quando arriva un messaggio importante dal webhook B. Ogni messaggio richiede 4 secondi. Con la stessa priorità, B attende 23 secondi. Con priorità alta, B attende 3 secondi.

![Un lavoratore riceve messaggi da due webhook con la stessa priorità e con il webhook B ad alta priorità](assets/speed-webhook-priority.gif)

Per ulteriori informazioni su come impostare la priorità di un webhook, vedere [Impostare la priorità di un webhook](/help/workfront-fusion/manage-scenarios/edit-webhooks.md#set-a-webhooks-priority) nell&#39;articolo Modificare i webhook.

## Riepilogo di ciò che imposta la velocità

| Approccio | Funzionamento | Velocità |
| --- | --- | --- |
| Lavoratori paralleli | Gli scenari condividono un pool di processi di lavoro e una coda e ogni processo di lavoro libero riceve il messaggio successivo. Una sospensione mantiene un lavoratore occupato, quindi conta come tempo per messaggio. | Messaggi al secondo ≈ lavoratori liberi ÷ tempo per messaggio |
| Elaborazione sequenziale | Riserva al massimo un lavoratore, quindi i messaggi vengono eseguiti uno alla volta, in ordine. | Messaggi al secondo = 1 ÷ (lavoro + sospensione) |
| Batch sequenziale | Mantiene un lavoratore e una chiamata alla volta, ma esegue un batch per ogni esecuzione. | Messaggi al secondo = dimensione batch ÷ tempo per esecuzione |
| Pianificazione in batch | La pila può essere di qualsiasi dimensione. La velocità è impostata dal numero di elementi necessari per l&#39;esecuzione e dalla frequenza con cui questa viene avviata. | Articoli al minuto = dimensione batch ÷ intervallo |
| Esecuzioni pianificate | Le esecuzioni non si sovrappongono mai. Un segno di spunta che arriva durante un’esecuzione viene saltato. | Una sola esecuzione alla volta |
| Destinazione a thread singolo | L&#39;ordine è l&#39;unica leva. Un archivio dati e un dispatcher sequenziale occupano prima il livello più basso. | rango = max(arrotondato, ultimo rango del progetto) + 1 |
| HTTP a un webhook secondario | Il genitore attende la risposta del figlio, fino a 5 minuti, solo se il figlio dispone di un modulo di risposta Webhook. | Attesa padre = attesa coda figlio + runtime figlio, fino a 5 minuti |
| Collega | In attesa viene restituito l&#39;output del figlio. Fire and Forget libera immediatamente il genitore ma nasconde il risultato del bambino. | Esecuzione padre = lavoro proprio + esecuzione figlio (attesa) o lavoro proprio (attivazione e dimenticanza) |
| Iteratore e aggregatore | Un iteratore esegue i moduli successivi una volta per elemento. Un aggregatore trasforma molti bundle in una chiamata o in un file. | Chiamate = elementi (iteratore) o 1 (con aggregatore) |
| Fan-out | Trasmette ogni elemento a uno scenario figlio senza attendere. | Tempo ≈ articoli × tempo per articolo ÷ processi di lavoro gratuiti |
| Priorità webhook | I webhook con priorità più alta vengono gestiti per primi. | Priorità più alta, considerata per prima |
| Sospendi | Pagato su ogni messaggio, e il lavoratore non fa nulla. | Tempo per messaggio = lavoro + sospensione |
