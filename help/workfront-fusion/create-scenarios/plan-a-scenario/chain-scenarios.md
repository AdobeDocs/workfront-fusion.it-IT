---
title: Catena più scenari insieme
description: Puoi concatenare gli scenari, consentendo a uno di attivarne un altro e restituendo l’output di dati dal secondo al primo.
author: Becky
feature: Workfront Fusion
exl-id: def8d4c1-fc20-4b93-b1fd-be2f60300464
TQID: 'https://experienceleague.adobe.com/ypbKUSaT72N2r75oYX9tZsJaj6H39cUCumApjMw69j0'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '1780'
ht-degree: 8%
---
# Concatenare più scenari insieme

>[!IMPORTANT]
>
>Questa funzione è disponibile in Beta e non è consigliata per flussi di lavoro di produzione mission-critical. In quanto funzione di Beta, il comportamento può cambiare e i casi limite potrebbero non essere gestiti completamente.
>
>Per integrazioni stabili, puoi attivare un secondo scenario tramite webhook utilizzando un modulo di richiesta HTTP: questo modello utilizza primitive completamente supportate e fornisce a ogni scenario un controllo di esecuzione indipendente.
>
>Se scegli di utilizzare scenari concatenati, controlla attentamente le linee guida e i vincoli di progettazione in questo articolo, in particolare la sezione [Best practice](#best-practices).

Puoi concatenare gli scenari, consentendo a uno di attivarne un altro e restituendo l’output di dati dal secondo al primo. Questo consente di creare scenari più modulari, senza dover duplicare sezioni di scenari in più scenari.

È possibile chiamare più scenari figlio da uno scenario padre e uno scenario figlio da più scenari padre. Puoi anche nidificare scenari secondari, effettuando una chiamata da un altro.

Quando uno scenario padre è in attesa che uno scenario figlio restituisca i dati, tale tempo non viene conteggiato rispetto al timeout dello scenario padre. Ad esempio, uno scenario principale chiama 5 scenari secondari, ciascuno dei quali richiede 10 minuti per essere eseguito, per un totale di 50 minuti. L’esecuzione dei moduli nello scenario principale richiede 15 minuti. Lo scenario principale non va in timeout, anche se sono trascorsi in totale 65 minuti, ossia oltre il limite di timeout di 40 minuti.

Per ulteriori informazioni sui guardrail delle prestazioni di Fusion, inclusi i timeout, vedere [Guardrail delle prestazioni di Fusion](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md).

Per informazioni sull&#39;utilizzo di scenari concatenati per velocizzare l&#39;elaborazione, inclusi gli scenari Fire and Dimenticanza e fan-out, vedere [Catena: attesa o attivazione e dimenticanza](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#chain-wait-or-fire-and-forget) e [Fan out to child scenarios](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#fan-out-to-child-scenarios) nell&#39;articolo Scenari di accelerazione.

Per istruzioni sulla configurazione dei moduli Chain, vedere [Moduli Chain](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md).

Per istruzioni su come selezionare i moduli esistenti in uno scenario e spostarli in un nuovo scenario figlio, vedere [Spostare i moduli in una catena](/help/workfront-fusion/manage-scenarios/move-modules-to-a-chain.md).

## Scenari padre e figlio

* Lo scenario **parent** chiama un altro scenario utilizzando il modulo **Chain** > **Call a child scenario**. Riceve l’output dello scenario figlio, che può elaborare nei moduli di scenario successivi.
* Lo scenario **figlio** è chiamato dallo scenario padre. Il relativo modulo trigger riceve i dati dallo scenario padre e restituisce l&#39;output allo scenario padre.

Lo scenario padre richiede una risposta dallo scenario figlio. Gli scenari secondari che non restituiscono dati non sono attualmente supportati.

## Strutture di dati in scenari concatenati

Workfront Fusion utilizza le strutture di dati per trasferire le informazioni dallo scenario padre allo scenario figlio. La struttura dati è configurata nello scenario figlio. Quando lo scenario figlio viene selezionato dallo scenario padre, i campi per la struttura dati utilizzata come input dello scenario figlio vengono visualizzati nello scenario padre. Puoi mappare i valori su questi campi, che vengono passati allo scenario secondario quando viene attivato.

Per informazioni sui moduli da configurare negli scenari padre e figlio, vedere [Moduli catena](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md).

Per informazioni sulle strutture dati, vedere [Strutture dati](/help/workfront-fusion/references/mapping-panel/data-types/data-structures.md).

## Flusso di dati

1. I dati scorrono attraverso lo scenario principale.
1. I dati raggiungono il modulo dello scenario Call a child. I dati vengono mappati sui campi nel modulo dello scenario Call a child, che corrispondono ai campi nella struttura dati utilizzata nel modulo trigger dello scenario figlio.
1. I dati dello scenario Call a child vengono passati allo scenario child.
1. Lo scenario figlio elabora i dati ed esegue azioni.
1. Lo scenario figlio termina con la risposta Return al modulo padre.
1. L’output della risposta Return to parent module viene passato allo scenario padre.
1. L’output dello scenario Call a child è l’output dello scenario figlio. Questo output può essere elaborato successivamente nello scenario principale.

## Casi d’uso

Considera i seguenti casi d’uso di esempio per scenari di concatenamento:

* **Logica riutilizzabile**: è possibile concatenare lo scenario per azioni ripetute utilizzate in più scenari. Ad esempio, in presenza di più scenari di archiviazione del contenuto, puoi creare uno scenario secondario denominato &quot;Archivia contenuto&quot; da utilizzare come scenario secondario per tutti i flussi di lavoro di archiviazione dei contenuti.

* **Gestione degli errori**: in genere le organizzazioni dispongono delle stesse azioni di gestione degli errori in più scenari, ad esempio una route di gestione degli errori che invia un log degli errori a un archivio dati e crea una notifica Slack. È possibile creare uno scenario figlio con queste azioni e concatenarlo nella gestione degli errori dei percorsi in più scenari.

* **Tempo di estensione**: è possibile utilizzare il concatenamento per operazioni batch di grandi dimensioni in cui il tempo totale di elaborazione supererebbe il limite di esecuzione di un singolo scenario di 40 minuti. Tuttavia, considera questo modello con cautela: uno scenario principale che si concatena a più scenari secondari di lunga durata non ha un limite di timeout complessivo. Se uno scenario figlio si blocca o si verifica un problema di piattaforma, l’elemento principale attende indefinitamente senza che venga visualizzato un errore.

  Prima di utilizzare il concatenamento per estendere il tempo di esecuzione, valutare se sia possibile ridurre la dimensione del batch, aumentare la frequenza o ristrutturare il progetto per evitare lunghe catene sequenziali. Consulta [Best practice](#best-practices) di seguito.

* **La sostituzione degli iteratori** La sostituzione degli iteratori con scenari figlio può ridurre l&#39;utilizzo di memoria, ad esempio in operazioni complesse in un&#39;iterazione che causano un errore di memoria insufficiente. Puoi creare uno scenario separato per l’operazione complessa e sostituire l’iteratore con il modulo di scenario Call a child

* **Cercare e creare un record**: ad esempio, è possibile creare uno scenario in cui cercare un utente. Se esistono, vengono aggiunti come approvatori con accesso che devono rivedere e approvare. Se non esistono, viene creata una richiesta per l’amministratore per l’onboarding di un nuovo utente.

## Visualizzazione della cronologia di esecuzione per gli scenari concatenati

È possibile visualizzare la cronologia di esecuzione per gli scenari concatenati visualizzando la cronologia di ogni scenario incluso nella catena. Ad esempio, la cronologia di esecuzione dello scenario principale includerebbe informazioni sui moduli e sui dati elaborati direttamente nello scenario principale. Per visualizzare la cronologia di esecuzione per i moduli e i dati elaborati in uno scenario figlio, aprire lo scenario figlio e visualizzare la cronologia di esecuzione.

È consigliabile utilizzare il pulsante **Vai allo scenario figlio** nel modulo Chiama uno scenario figlio per passare rapidamente allo scenario figlio, in cui è possibile visualizzarne la cronologia di esecuzione. Lo scenario figlio si apre in un&#39;altra finestra del browser, consentendo di visualizzare contemporaneamente gli scenari padre e figlio.

![Pulsante Vai allo scenario figlio](assets/go-to-the-child-button.png)

## Errori ed esecuzioni incomplete

### Gestione degli errori

Se si verifica un errore nello scenario figlio, ciò potrebbe influire sul recupero dei dati dal genitore.

È consigliabile configurare la gestione degli errori nello scenario figlio in modo che, in caso di errori nello scenario figlio, lo scenario padre non rimanga bloccato in attesa della risposta dallo scenario figlio.

## Best Practice

Quando concili uno scenario, considera le seguenti best practice.

### Evitare la ricorsione durante il concatenamento degli scenari

La ricorsione si verifica quando uno scenario attiva una nuova esecuzione di se stesso, attivando una nuova esecuzione e così via in un ciclo infinito.

La ricorsione può causare problemi di prestazioni sia per l’organizzazione proprietaria dello scenario ricorsivo che per altre organizzazioni.

Quando si concatenano scenari, seguire queste procedure per evitare ricorsioni:

* Assicurati che **scenari figlio non possano attivare lo scenario padre**. Ad esempio, se uno scenario principale viene attivato al momento della creazione di una richiesta, assicurati che gli scenari secondari non creino richieste.
* Assicurati che **scenari secondari non si chiamino tra loro**. Ad esempio, se lo scenario figlio A chiama lo scenario figlio B, assicurati che lo scenario figlio B non chiami lo scenario figlio A.
* Assicurati che **uno scenario non possa chiamare se stesso**. Ad esempio, uno scenario viene attivato quando viene creata un’attività e tale scenario crea due attività. Le attività appena create attivano nuovamente lo scenario, creando quattro nuove attività. Ogni volta che viene creata un’attività, lo scenario viene attivato e ogni volta che lo scenario viene eseguito, il numero di attività raddoppia. Il numero di attività aumenta in modo esponenziale.

>[!IMPORTANT]
>
>* **Quando uno scenario sta causando la ricorsione, viene disattivato dal team di progettazione di Fusion per evitare ulteriori problemi di prestazioni.**
>* Poiché la ricorsione è il risultato della progettazione dello scenario, è necessario progettare gli scenari in modo tale che lo scenario non includa azioni che lo attivino.
>* È possibile visualizzare un diagramma delle relazioni tra gli scenari padre e figlio.
>   Per istruzioni, vedere [Visualizzare le relazioni tra scenari concatenati](/help/workfront-fusion/manage-scenarios/view-chained-scenario-relationships.md).

### Utilizza la gestione degli errori per garantire una risposta

Poiché lo scenario padre è in attesa di una risposta dallo scenario figlio prima di continuare, è necessario assicurarsi che lo scenario figlio sia generato in modo che fornisca una risposta anche se viene rilevato un errore.

### Non utilizzare l&#39;impostazione &quot;Conferma ultimo trigger (CTL)&quot;

Si sconsiglia di utilizzare l’impostazione dello scenario &quot;Commit Trigger Last (CTL)&quot; (Conferma ultimo trigger (CTL)) con scenari concatenati. Se è necessario eseguire un nuovo tentativo in uno scenario che utilizza il concatenamento, implementarlo esplicitamente utilizzando un percorso di gestione degli errori con un conteggio massimo di tentativi definito.

### Limita annidamento profondità

Limita le reti di scenari concatenati a due livelli di profondità (padre → figlio). Gli scenari nidificati a tre o più livelli (genitore → figlio → nipote) aumentano in modo significativo la complessità, riducono l&#39;osservabilità e rendono difficile la diagnosi dei guasti senza il supporto tecnico.

Se la progettazione richiede una nidificazione più approfondita, documenta l’intera mappa della catena e assicurati che sia attivo il monitoraggio prima di distribuire in produzione.

### Utilizzare Fire and Forget con attenzione

Quando **Fire e Forget** è abilitato nel modulo di scenario Call a child, lo scenario padre invia l&#39;elemento figlio e continua immediatamente senza attendere una risposta. L&#39;elemento padre non è in grado di determinare se lo scenario figlio è stato eseguito, se ha avuto esito positivo o negativo.

Utilizza Fire e Forget solo quando:

* Lo scenario figlio esegue registrazioni, notifiche o scritture di controllo che non influiscono sulla logica dello scenario padre
* È attivo un monitoraggio indipendente per rilevare gli errori silenziosi dei bambini

Non utilizzare Fire and Forget quando:

* Lo scenario figlio esegue scritture da cui dipende il padre
* È necessario sapere se lo scenario figlio è riuscito prima che il padre continui
* Il flusso di lavoro è transazionale o richiede garanzie di elaborazione esattamente una volta

### Evita di chiamare scenari secondari all’interno di iteratori a volume elevato

Se si inserisce un modulo di scenario Call a child all&#39;interno di un BasicFeeder o di un altro iteratore, viene inviato uno scenario figlio per ogni elemento elaborato. Con un numero elevato di elementi (centinaia o più per esecuzione), si crea un notevole sovraccarico di lavoro e si aumenta l&#39;esposizione ai problemi di affidabilità della piattaforma.

Prima di utilizzare questo pattern:

* Valuta se la logica dello scenario figlio può essere allineata direttamente allo scenario padre come moduli
* Pre-calcola eventuali ricerche che restituiscono lo stesso valore per ogni iterazione all&#39;esterno dell&#39;iteratore, anziché inviare una chiamata a catena per elemento
* Conferma il conteggio massimo realistico degli elementi ed esamina con l’amministratore prima di implementarli nell’ambiente di produzione.

