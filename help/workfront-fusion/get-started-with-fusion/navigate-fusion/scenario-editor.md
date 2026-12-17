---
title: Editor scenario
description: L’editor degli scenari consente di creare e modificare scenari in un’interfaccia visiva.
author: Becky
feature: Workfront Fusion
exl-id: 47ccecf0-751c-4026-96a9-329c33cb6801
TQID: 'https://experienceleague.adobe.com/0NhWgeBcqYtVJ7XKqZ30O1lg3fKSs7YijEhhYBQ-jfg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 4b14a6cb125a94f7ba571202caf3004cd28b32f0
workflow-type: tm+mt
source-wordcount: '3658'
ht-degree: 3%
---
# Editor scenario

L’editor degli scenari consente di creare e modificare scenari in un’interfaccia visiva.

La nuova esperienza dell’editor di scenari:

![Nuovo editor scenario](assets/scenario-editor-new.png)

Esperienza dell’editor di scenario classico

![Editor scenario](assets/scenario-editor.jpg)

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

## Esperienze nuove e classiche

Workfront Fusion sta passando dall’editor dello scenario a una nuova esperienza. Durante questa transizione, sono disponibili sia le esperienze classiche che quelle nuove, e puoi passare da una all’altra in qualsiasi momento. È consigliabile utilizzare la nuova esperienza.

La nuova esperienza include:

* Area di lavoro riprogettata, con moduli in stile scheda, controlli di riduzione a icona e zoom.
* Nuovi controlli dell&#39;editor scenario, tra cui Trova e sostituisci, Snippet e Annulla/Ripristina.
* Un pulsante Chiedi AI.
* Selettore di connettori aggiornato con navigazione per categorie e la possibilità di contrassegnare i preferiti in linea.
* Una modalità scura che segue l&#39;impostazione dell&#39;aspetto.
* Impostazioni di Designer, che consentono di personalizzare lo sfondo dell’area di lavoro, lo stile del collegamento, la dimensione del testo e altro ancora.
* Il layout personalizzato di uno scenario, che puoi disporre senza modificarlo per altri utenti.
* Preferiti che è possibile avviare nel browser dei moduli.
* Note che è possibile aggiungere in qualsiasi punto dell’area di lavoro.
* Possibilità di piegare un router per nasconderne le route.
* [Live Trail](/help/workfront-fusion/manage-scenarios/live-trail.md), un pannello che mostra uno scenario eseguito mentre si verifica.
* Diversi Strumenti per sviluppatori ora incorporati nell’editor di scenari.
* Registri di debug temporanei, che puoi attivare nelle impostazioni dello scenario.
* Ricerca che consente di trovare i nomi dei moduli, i valori mappati, le impostazioni dei moduli, le condizioni dei filtri e le scelte rapide da tastiera per le azioni più comuni dei pannelli.

Per passare dall’esperienza classica a quella nuova:

1. Nell&#39;editor dello scenario, individua **[!UICONTROL Prova la nuova struttura]** nell&#39;angolo superiore destro.
1. Fai clic sull’interruttore per passare alla nuova esperienza.
1. Per tornare all’esperienza classica, fai di nuovo clic sull’interruttore.

Lo scenario si ricarica quando si passa da un momento all’altro. La scelta viene salvata per l’utente, quindi non modifica l’esperienza visualizzata dai tuoi colleghi. Il passaggio non modifica lo scenario stesso.

Se l’interruttore non è visibile, la nuova esperienza potrebbe non essere ancora disponibile per la tua organizzazione. Contattare l&#39;amministratore di Workfront Fusion.

## Utilizza l’editor di scenari nella nuova esperienza (consigliato)

* [Apri l’editor scenario e aggiungi un modulo:](#open-the-scenario-editor-and-add-a-module)
* [Azioni editor di scenari disponibili](#available-scenario-editor-actions)

### Apri l’editor scenario e aggiungi un modulo:

1. Fai clic su **[!UICONTROL Scenari]** ![Icona Scenari](assets/scenarios-icon.png) nel pannello a sinistra.
1. Fai clic sul modulo segnaposto per aprire l’elenco delle app e dei servizi.
1. Select l’app o il servizio che desideri iniziare con:

   * Sfoglia per categoria utilizzando il pannello a sinistra ([!UICONTROL Preferiti], [!UICONTROL Tutte le app], [!UICONTROL Adobe Workfront], [!UICONTROL Adobe Firefly Services], [!UICONTROL Adobe Creative &amp; Content], [!UICONTROL Adobe Cloud Services], [!UICONTROL Generative AI] o [!UICONTROL Incorporato]).
   * Immettere un termine nella casella di ricerca per filtrare l&#39;elenco.
   * Per aggiungere un connettore ai preferiti, passa il puntatore sul connettore, quindi fai clic sull’icona a forma di stella accanto al connettore.

   Per informazioni dettagliate sulla configurazione di un modulo, vedere [Configurare un modulo](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md).

### Azioni editor di scenari disponibili

* [Modifica delle azioni](#editing-actions)
* [Pianificazione](#scheduling)
* [Controlli](#controls)
* [Strumenti](#tools)
* [Preferiti](#favorites)
* [Chiedi AI](#ask-ai)
* [Navigazione area di lavoro](#canvas-navigation)
* [Visualizzazione area di lavoro](#canvas-display)
* [Impostazioni Designer](#designer-settings)
* [Layout personalizzato di uno scenario](#your-own-layout-of-a-scenario)
* [Scelte rapide da tastiera](#keyboard-shortcuts)

#### Modifica delle azioni

Queste azioni sono disponibili nella parte superiore dello schermo, anziché nella barra degli strumenti inferiore.

![Parte superiore dello schermo](assets/top-bar-new.png)

| Azione | Dettagli |
| ---------- | ---------- |
| Nome scenario | Il nome dello scenario viene visualizzato in alto a sinistra sullo schermo. Per rinominare lo scenario, fai clic sul nome e immettine uno nuovo. |
| Vista compatta | Consente di attivare o disattivare una visualizzazione in cui i moduli nell&#39;area di lavoro si riducono a sezioni di piccole dimensioni, la griglia si stringe e i nomi di moduli lunghi vengono racchiusi anziché tagliati. Il passaggio tra le viste non ricarica lo scenario. La scelta della vista Compatta viene salvata solo per voi. Per ulteriori informazioni, consulta [Il tuo layout di uno scenario](#your-own-layout-of-a-scenario). |
| Impostazioni Designer | Apri il pannello delle impostazioni di Designer per personalizzare l’aspetto dell’area di lavoro e il layout degli scenari. Per ulteriori informazioni, vedere [Impostazioni di Designer](#designer-settings). L&#39;icona ingranaggio è accanto all&#39;interruttore **[!UICONTROL Vista compatta]**. |
| Feedback | Invia un feedback sulla nuova esperienza. Questo pulsante si trova nell’angolo superiore destro dell’editor di scenari, accanto all’interruttore di visualizzazione Compatta. |
| Annulla </br>![Icona Annulla](assets/undo-icon.png) | Annulla le azioni più recenti, prima quelle più recenti. È possibile annullare le azioni solo dalla sessione corrente. |
| Ripeti </br>![icona Ripristina](assets/redo-icon.png) | Ripristina le azioni recenti. È possibile ripristinare le azioni solo dalla sessione corrente. |
| Cronologia </br>![Icona Modifica cronologia](assets/edit-history-icon.png) | Visualizzare una cronologia delle modifiche apportate in questa sessione. È inoltre possibile annullare tutte le modifiche apportate alla sessione. |

#### Pianificazione

![pannello di pianificazione](assets/new-scheduling-area.png)

| Azione | Dettagli |
| ---------- | ---------- |
| Esegui una volta | Esegui una volta è disponibile solo come icona nella nuova progettazione. Passa il puntatore sull&#39;icona per visualizzare la descrizione comando **[!UICONTROL Esegui una volta]**. In questo caso, puoi verificare di eseguire lo scenario e verificare che venga eseguito come previsto prima di attivarlo |
| Attivazione/disattivazione | Attiva o disattiva lo scenario. Dopo l’attivazione, lo scenario viene eseguito in base alla sua pianificazione. |
| Pianificare lo scenario | Per impostazione predefinita, uno scenario con un trigger di polling viene eseguito ogni 15 minuti. Puoi modificare questa impostazione definendo quando e con quale frequenza viene eseguito uno scenario attivato. Gli scenari di fusione sottoposti a polling possono essere pianificati per l’esecuzione ogni 5 minuti. Per ulteriori informazioni, vedere [Pianificare uno scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md). |

#### Controlli

Per visualizzare alcuni di questi controlli, potrebbe essere necessario fare clic sull&#39;icona dei tre punti nell&#39;area Controlli.

![pannello controlli](assets/controls-new.png)

| Azione | Dettagli |
| ---------- | ---------- |
| Salva <p>![Icona Salva](assets/save-icon-new.png)</p> | <p>Dopo aver salvato lo scenario, sarà disponibile una nuova versione nel menu con tre punti, qualora tu debba accedervi in futuro. Le versioni dello scenario salvate in precedenza sono disponibili per 60 giorni dopo la creazione della versione dello scenario successiva. </p><p>Per mantenere la cronologia delle versioni dello scenario oltre i 60 giorni a scopo di audit, si consiglia di salvare e archiviare una blueprint dello scenario in un’altra posizione.</p> |
| Impostazioni scenario <p>![Icona impostazioni scenario](assets/scenario-settings-icon-new.png)</p> | Il pannello delle impostazioni dello scenario contiene le impostazioni avanzate per lo scenario. Per ulteriori informazioni sulle impostazioni disponibili, vedere [Configurare le impostazioni dello scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md). I dettagli di richiesta e risposta non vengono conservati per ogni esecuzione. Per raccoglierli per le esecuzioni regolari dello scenario, attiva i registri di debug temporanei. Per ulteriori informazioni, vedere [Log di debug temporanei](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#temporary-debug-logs). |
| Note <p>![Icona note](assets/notes-icon-new.png)</p> | Prendi nota dello scenario. Altri utenti possono visualizzare queste note quando si trovano nello scenario. Nella nuova esperienza, puoi inserire una nota in qualsiasi punto dell’area di lavoro e utilizzare questo pulsante per mostrare o nascondere tutte le note. Per ulteriori informazioni, vedere [Aggiungere note a uno scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/add-notes-to-scenario.md). |
| Allineamento automatico <p>![Icona Allineamento automatico](assets/auto-align-icon-new.png)</p> | Allinea automaticamente i moduli nello scenario. La spaziatura è impostata dall&#39;impostazione **[!UICONTROL Spaziatura per l&#39;allineamento automatico]** in [Impostazioni Designer](#designer-settings). L’allineamento automatico modifica solo il layout personale, non quello visualizzato dagli altri utenti. Per ulteriori informazioni, consulta [Il tuo layout di uno scenario](#your-own-layout-of-a-scenario). |
| Cerca <p>![Icona ricerca](assets/search-modules-icon-new.png)</p> | Aprire la ricerca (premere **Ctrl + K** su Windows o **⌘K** su Mac). La ricerca trova i moduli per nome o ID. Inoltre, trova ogni valore mappato, ogni impostazione del modulo e ogni condizione del filtro nello scenario. Ogni risultato mostra dove è stata trovata la corrispondenza, ad esempio _Mapper · ID approvazione_, con il testo corrispondente evidenziato. I filtri sono elencati nella rispettiva sezione. Per trovare tutti i luoghi che utilizzano un valore, incollare un riferimento come `{{1.name}}`. La ricerca trova esattamente tale riferimento, ma non `{{21.name}}` o `{{1.names}}`. Fai clic su un risultato per aprire il modulo o il filtro. Il campo corrispondente viene brevemente evidenziato e scorruto nella visualizzazione. Quando ci si sposta tra i risultati del filtro con i tasti freccia, l’area di lavoro mostra il filtro e i due moduli che connette. <!-- BECKY CHECK ME: Search row rewritten from the 11/2/26 release note (fusion-2026-11-2.md) (renamed from 'Search modules' to 'Search'). The old text also said you can search by module type or application; the release note does not mention that, so I removed it. Confirm, and confirm the icon and the tool tip label. --> |
| Trova e sostituisci <p>![Icona Trova e sostituisci](assets/find-and-replace-icon-new.png)</p> | <p>Cerca e sostituisci variabili, origini di valori mappate o connessioni tra i moduli dello scenario. Utilizza le schede per:</p><ul><li>Sostituisci una variabile mappata in tutto lo scenario o in un modulo.</li><li>Rimappatura dei riferimenti da un modulo di origine a un altro.</li><li>Copia una connessione a uno o a tutti i moduli compatibili dalla stessa app.</li></ul><p>Il pannello visualizza in anteprima i moduli che saranno interessati prima di apportare la modifica. Select una riga nell’anteprima per passare a quel modulo nell’area di lavoro.</p> <p>Per ulteriori informazioni, vedere [Trovare e sostituire variabili, origini e connessioni in uno scenario](/help/workfront-fusion/manage-scenarios/find-and-replace.md).</p> |
| Frammenti <p>![Icona snippet](assets/snippets-icon-new.png)</p> | <p>I frammenti sono sezioni di scenario salvate come un&#39;unità. Per crearne uno, seleziona i moduli e salvali come snippet. Nel pannello Snippet potete cercare, assegnare tag, visualizzare in anteprima, fissare, ordinare e trascinare e rilasciare snippet, nonché importarli ed esportarli. È possibile condividere snippet con team o organizzazioni o inviarne una copia direttamente a un altro utente. Gli snippet condivisi vengono visualizzati nella relativa scheda.</p> <p>Per ulteriori informazioni, vedere [Salvare e riutilizzare le sezioni dello scenario con snippet](/help/workfront-fusion/create-scenarios/add-modules/use-snippets.md).</p> |
| Spiega flusso <p>![Icona Spiega flusso](assets/explain-flow-icon-new.png)</p> | Visualizza un’animazione in cui i punti in movimento mostrano il modo in cui i dati scorrono nello scenario. |
| Esporta blueprint <p>![Icona Esporta blueprint](assets/export-blueprint-icon-new.png)</p> | Esporta una blueprint dello scenario corrente. Per ulteriori informazioni, vedere [Copiare moduli o scenari](/help/workfront-fusion/create-scenarios/add-modules/copy-modules-or-scenarios.md). |
| Esporta come modello headless <p>![Icona Esporta come modello headless](assets/export-as-headless-template-icon-new.png)</p> | Esporta lo scenario come modello headless. |
| Importa blueprint <p>![Icona Importa blueprint](assets/import-blueprint-icon-new.png)</p> | Importa una blueprint dello scenario esportato in precedenza. Per ulteriori informazioni, vedere [Copiare moduli o scenari](/help/workfront-fusion/create-scenarios/add-modules/copy-modules-or-scenarios.md). |
| DevTool <p>![Icona DevTool](assets/devtool-icon-new.png)</p> | Utilizzando DevTool, puoi controllare tutte le esecuzioni manuali dello scenario, esaminare tutte le operazioni eseguite e visualizzare i dettagli di ogni chiamata API eseguita. Puoi vedere quale modulo, operazione o singola risposta ha causato l’errore e sfruttare queste informazioni per perfezionare lo scenario. Per ulteriori informazioni, vedere [Eseguire il debug di uno scenario](/help/workfront-fusion/manage-scenarios/debug-a-scenario.md). |
| Versioni precedenti <p>![Icona versione precedente](assets/previous-version-icon-new.png)</p> | Visualizza le versioni precedenti di questo scenario. Per ulteriori informazioni, vedere [Visualizzare e gestire le versioni dello scenario](/help/workfront-fusion/manage-scenarios/restore-a-scenario-version.md). |

#### Strumenti

![pannello strumenti](assets/tools-new.png)

| Azione | Dettagli |
| ---------- | ---------- |
| Controllo del flusso | Configura le impostazioni per controllare il modo in cui i dati scorrono nello scenario. Per ulteriori informazioni, vedere [Controllo del flusso](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/flow-control.md). |
| Strumenti | La sezione Strumenti contiene diversi moduli utili che possono migliorare gli scenari. Per ulteriori informazioni, vedere [Strumenti](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md). |
| Parser testo | Utilizzare lo strumento parser di testo per analizzare il testo da utilizzare in altri moduli scenario. Per ulteriori informazioni, vedere [Parser di testo](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/text-parser.md). |

#### Preferiti

![Pannello Preferiti](assets/favorites-new.png)

I Preferiti consentono di accedere rapidamente alle app utilizzate più di frequente.

Per avviare un’app:

1. Fare clic con il pulsante destro del mouse su un punto vuoto nell&#39;area di lavoro e selezionare **[!UICONTROL Aggiungi modulo]** per aprire il browser moduli.
1. Select la stella accanto al nome dell’app.

   Le app contrassegnate da un asterisco vengono visualizzate nell&#39;elenco **[!UICONTROL Preferiti]** nella parte superiore del browser dei moduli e nella sezione **[!UICONTROL Preferiti]** della barra degli strumenti inferiore.

Per rimuovere un’app dai preferiti, selezionane di nuovo la stella.

| Azione | Dettagli |
| ---------- | ---------- |
| App preferite | Le app che hai visto sono mostrate qui. |
| Icona Aggiungi preferiti | Fai clic su questa icona per selezionare un&#39;altra app da aggiungere alla sezione dei preferiti. |
| Icona Overflow | Se il numero di preferiti è superiore a quello consentito nella barra degli strumenti, viene visualizzata un&#39;icona di overflow (tre punti) che consente di accedere al resto. |

Considera quanto segue:

* Disponi di un elenco di preferiti per tutte le organizzazioni. Ti segue su browser e dispositivi diversi.
* Puoi avviare gli strumenti incorporati, ad esempio Controllo flusso e Strumenti. Vengono visualizzati nell&#39;elenco **[!UICONTROL Preferiti]** del browser dei moduli. La barra degli strumenti contiene già dei pulsanti.
* Un’app personalizzata presente in una sola organizzazione viene visualizzata nei Preferiti solo in tale organizzazione.
* I tuoi preferiti iniziano con vuoto. I preferiti contrassegnati prima di questa modifica non sono stati riportati.

#### Chiedi AI

![Pulsante Chiedi AI](assets/ask-ai-new.png)

Fai clic su **Chiedi AI** per aprire l&#39;Assistente di intelligenza artificiale di Adobe. Questa opzione potrebbe non essere disponibile in base alle impostazioni di intelligenza artificiale dell’organizzazione.

#### Navigazione area di lavoro

![Controlli di navigazione area di lavoro](assets/canvas-navigation-new.png)

| Azione | Dettagli |
| ---------- | ---------- |
| Zoom avanti/indietro | Ingrandire o ridurre la visualizzazione dell&#39;area di lavoro. |
| Focus | Torna a una visualizzazione che si adatta a tutto lo scenario sullo schermo. |
| Minimap | Visualizza una panoramica in miniatura dell’intero scenario. La mappa minima mostra il riquadro di visualizzazione corrente. Fai clic al suo interno, oppure fai clic e trascina per spostarti nell’area di lavoro. |

#### Visualizzazione area di lavoro

La nuova area di lavoro cambia anche l’aspetto degli scenari mentre si lavora.

| Funzione | Dettagli |
| ---------- | ---------- |
| Schede modulo | Ogni modulo è una scheda orizzontale che mostra l’icona dell’app, il nome, la descrizione e l’ID del modulo. I router vengono visualizzati come una tessera di ramo compatta, mentre le direttive vengono visualizzate come piccole schede di accenti. |
| Collegamenti | I collegamenti tra i moduli sono curvi e terminano con punte di freccia che indicano la direzione. I collegamenti del gestore degli errori sono tratteggiati. |
| Stato del modulo | Gli indicatori verdi, gialli e rossi mostrano lo stato di ciascun modulo. |
| Dettagli zoom | I dettagli della scheda vengono visualizzati durante lo zoom avanti. Quando si esegue lo zoom indietro, i moduli si semplificano con le icone in modo da poter ancora visualizzare l’intero scenario. |
| Piegare un router | In modalità di modifica è possibile piegare un router per nasconderne le route. Per ulteriori informazioni, vedere [Piegare un router](/help/workfront-fusion/create-scenarios/add-modules/router-module.md#fold-a-router). |
| Modalità scura | L’area di lavoro segue l’impostazione dell’aspetto scuro nelle preferenze di Adobe, tra cui schede di moduli, collegamenti, pannelli, controlli e informazioni sullo stato. |
| Apri modulo o filtro | Quando apri un modulo, l’area di lavoro non si sposta più. Al modulo viene invece applicato un profilo tratteggiato in movimento. Quando apri un filtro, la relativa etichetta sulla connessione ottiene la stessa struttura. Il colore del contorno corrisponde al colore del modulo e viene regolato automaticamente in modo da rimanere visibile in modalità chiara e scura. |
| Pannello a destra | La configurazione del modulo, l&#39;ispezione del modulo, il browser del modulo, Trova e sostituisci, Snippet, [Live Trail](/help/workfront-fusion/manage-scenarios/live-trail.md) e i dettagli di richiesta e risposta si aprono nello stesso pannello sul lato destro dell&#39;area di lavoro. </br>Per ridimensionare il pannello, trascinarne il bordo sinistro per ingrandirlo o ridurlo oppure fare doppio clic sul bordo per tornare alla larghezza predefinita. La tua larghezza viene memorizzata, anche quando accedi da un altro browser. Su uno schermo più piccolo, il pannello si adatta automaticamente alla finestra. Quando un pannello è ingrandito, non è possibile modificarne la larghezza. |

#### Impostazioni Designer

Le impostazioni di Designer cambiano l’aspetto e il comportamento del nuovo editor di scenari. Le impostazioni vengono salvate per l’utente e applicate a ogni scenario. Ti seguono su browser e dispositivi diversi. Non cambiano mai uno scenario o ciò che vedono i tuoi compagni di squadra. Le impostazioni sono disponibili anche quando si visualizza un’esecuzione in Cronologia e in Esecuzioni incomplete.

Per aprire le impostazioni di Designer, fare clic sul pulsante con ingranaggio accanto a **[!UICONTROL Visualizzazione compatta]**.

![Icona impostazioni Designer](assets/designer-settings-icon-new.png)

>[!NOTE]
>
>Se non trovi questo pulsante, significa che la tua organizzazione non ha attivato questa funzione.

Impostazioni area di lavoro:

| Impostazione | Dettagli |
| ---------- | ---------- |
| [!UICONTROL Pattern di sfondo] | Punti Select, una griglia o nessun pattern. |
| [!UICONTROL Colore di sfondo] | Select il grigio predefinito, uno dei sette colori visualizzati come cerchi o **[!UICONTROL Colore personalizzato]**. Workfront Fusion utilizza una tonalità chiara o scura del colore per migliorarne la leggibilità. |
| [!UICONTROL Tinta sfondo] | Select **[!UICONTROL Sottile]**, **[!UICONTROL Normale]** o **[!UICONTROL Forte]**. |
| [!UICONTROL Contrasto elevato] | Attiva per aumentare il contrasto dell’area di lavoro. |
| [!UICONTROL Minimap] | Mostrare o nascondere la mappa minima nell&#39;angolo inferiore destro dell&#39;area di lavoro. |
| [!UICONTROL Allinea alla griglia durante il trascinamento] | Allinea i moduli alla griglia quando li trascini. Questo richiede un motivo di sfondo a punti o a griglia. |
| [!UICONTROL Mostra ID modulo] | Mostra l’ID di ciascun modulo nell’area di lavoro. |

Impostazioni layout:

| Impostazione | Dettagli |
| ---------- | ---------- |
| [!UICONTROL Spaziatura per l&#39;allineamento automatico] | Select **[!UICONTROL Ravvicinato]**, **[!UICONTROL Normale]** o **[!UICONTROL Libero]**. Durante la modifica, l’area di lavoro viene ridisposta immediatamente. In caso contrario, la spaziatura viene applicata al successivo allineamento automatico. |
| [!UICONTROL Stile collegamento] | <p>Select **[!UICONTROL Curvo]** o **[!UICONTROL Diritto]**. I collegamenti retti hanno angoli arrotondati.</p><p>Questa impostazione non viene visualizzata nell’esperienza con marchio EMS, in cui i collegamenti sono visualizzati come una riga di punti.</p> |
| [!UICONTROL Dimensione testo] | Select **[!UICONTROL Small]**, **[!UICONTROL Regular]** o **[!UICONTROL Large]**. |

Per ripristinare i valori originali di tutte le impostazioni, fare clic su **[!UICONTROL Ripristina impostazioni predefinite]** nella parte inferiore delle impostazioni di Designer.

#### Layout personalizzato di uno scenario

Nella nuova esperienza, il modo in cui disponi uno scenario viene salvato solo per te. Le azioni seguenti modificano solo il layout personale:

* Spostamento dei moduli
* Allineamento automatico
* Attivazione o disattivazione della visualizzazione compatta
* Router pieghevoli o pieghevoli

Queste modifiche vengono salvate automaticamente. Non vengono conteggiati come modifiche allo scenario, non viene visualizzato un avviso di modifiche non salvate e non viene creata una nuova versione dello scenario. L’aggiunta, la rimozione e la configurazione di moduli modificano comunque lo scenario per tutti.

Considera quanto segue:

* Le opzioni Annulla e Ripristina sono applicabili alle modifiche apportate allo scenario e non ai moduli in movimento.
* Se si dispone dell&#39;accesso in sola visualizzazione a uno scenario, è comunque possibile attivare o disattivare la visualizzazione compatta e piegare i router in modo autonomo. Per spostare i moduli è necessario disporre dell’accesso di modifica.
* La cronologia e le esecuzioni incomplete mostrano la disposizione dello scenario.
* Lo scenario viene riaperto al livello di zoom e nella posizione in cui lo hai lasciato, nello stesso browser.

##### Condividere il layout

Nella sezione **[!UICONTROL Layout personale]** delle impostazioni di Designer sono disponibili le opzioni seguenti:

| Opzione | Dettagli |
| ---------- | ---------- |
| [!UICONTROL Imposta come layout predefinito] | Salva la disposizione come layout predefinito dello scenario, che gli utenti visualizzano finché non dispongono lo scenario stesso. In questo modo viene salvato anche lo scenario. È necessario poter accedere alle modifiche dello scenario. |
| [!UICONTROL Ripristina il layout condiviso] | Elimina la disposizione e visualizza il layout predefinito dello scenario. Questa opzione viene visualizzata solo dopo aver organizzato personalmente lo scenario. |

##### Proprietario del layout predefinito

L&#39;utente che ha selezionato più di recente **[!UICONTROL Imposta questo layout come predefinito]** è il proprietario del layout predefinito. In genere è l’utente che ha creato lo scenario. Quando il proprietario sposta i moduli, il layout predefinito cambia per tutti. La sezione **[!UICONTROL Layout personale]** comunica al proprietario: &quot;Hai impostato il layout predefinito di questo scenario, in modo che le modifiche lo aggiornino per tutti.&quot;

L’esperienza classica mostra sempre il layout predefinito.

#### Scelte rapide da tastiera

Queste scelte rapide consentono di lavorare nei pannelli senza spostare il mouse.

| Collegamento (Mac / Windows) | Funzionamento |
| ---------- | ---------- |
| **⌘Invio** / **Ctrl + Invio** | Conferma il pannello aperto (come **OK**). Funziona durante la digitazione. Se non è aperto alcun pannello, esegue lo scenario una volta. |
| **ESC** | Chiude il pannello aperto senza salvare. Se il pannello di mappatura è aperto, viene chiuso solo tale pannello. |
| **⌥←** / **⌥→** (Mac), **Alt + ←** / **Alt + →** (Windows) | Conferma il pannello e apre il modulo precedente o successivo. Disponibile anche come pulsante **‹ ›** nell&#39;intestazione del pannello. Funziona quando il cursore non si trova in un campo di testo. |
| **⌘Maiusc + Invio** / **Ctrl + Maiusc + Invio** | Conferma il pannello aperto ed esegue lo scenario una volta. Se il pannello presenta errori, non viene eseguito nulla. |
| **⌘K** / **Ctrl + K** | Apre Ricerca. |
| **?** | Mostra l&#39;elenco di tutte le scelte rapide di Progettazione scenari. Disponibile anche nel menu a tre punti, in **Scelte rapide da tastiera**. |

* I pannelli larghi mostrano un promemoria delle scelte rapide di conferma e annullamento nella parte inferiore.
* I pulsanti **Esegui una volta** e **Salva** mostrano le relative scelte rapide nelle descrizioni comandi.
* Quando passi al modulo successivo o precedente e questo è nascosto dietro il pannello o fuori schermo, l’area di lavoro si sposta quanto basta per mostrarlo.

## Utilizza l’editor di scenari nell’esperienza classica

* [Apri l’editor scenario e aggiungi un modulo: (Classic)](#open-the-scenario-editor-and-add-a-module-classic)
* [Azioni disponibili nell’editor di scenari (Classic)](#available-scenario-editor-actions-classic)

### Apri l’editor scenario e aggiungi un modulo: (Classic)

1. Fai clic su **[!UICONTROL Scenari]** ![Icona Scenari](assets/scenarios-icon.png) nel pannello a sinistra.
1. Fai clic sull&#39;icona del punto interrogativo ![icona domanda](assets/question-mark-full-size.png), quindi individua e fai clic sull&#39;app o sul servizio con cui vuoi iniziare. Per informazioni dettagliate sulla configurazione di un modulo, vedere [Configurare un modulo](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md).

### Azioni disponibili nell’editor di scenari (Classic)

* [Esegui lo scenario (classico)](#run-your-scenario-classic)
* [Pianificazione (classica)](#scheduling-classic)
* [Controlli (Classic)](#controls-classic)
* [Strumenti (Classic)](#tools-classic)
* [Preferiti (Classic)](#favorites-classic)

#### Esegui lo scenario (classico)

![pulsante esegui scenario](assets/run-your-scenario.png)

| Azione | Dettagli |
|----------|----------|
| Eseguire il test dello scenario | Verifica che lo scenario venga eseguito come previsto prima di attivarlo. Una volta attivato, lo scenario viene eseguito in base alla sua pianificazione. Se tutto non funziona come previsto, vedi [Gestione degli errori di aggiunta](/help/workfront-fusion/create-scenarios/config-error-handling/error-handling.md) per scoprire come gestire gli errori. |

#### Pianificazione (classica)

![pannello di pianificazione](assets/scheduling-scenario-editor.png)

| Azione | Dettagli |
| ---------- | ---------- |
| Pianificare lo scenario | Per impostazione predefinita, uno scenario viene eseguito ogni 15 minuti. Puoi modificare questa impostazione definendo quando e con quale frequenza viene eseguito uno scenario attivato. È possibile pianificare l&#39;esecuzione di scenari di fusione ogni 5 minuti. Per ulteriori informazioni, vedere [Pianificare uno scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md). |

#### Controlli (Classic)

Per visualizzare alcuni di questi controlli, potrebbe essere necessario fare clic sull&#39;icona dei tre punti nell&#39;area Controlli.

![pannello controlli](assets/controls-editor-scenario.png)

| Azione | Dettagli |
| ---------- | ---------- |
| Salva <p>![Icona Salva](assets/save-icon.png)</p> | <p>Dopo aver salvato lo scenario, sarà disponibile una nuova versione nel menu con tre punti, qualora tu debba accedervi in futuro. Le versioni dello scenario salvate in precedenza sono disponibili per 60 giorni dopo la creazione della versione dello scenario successiva. </p><p>Per mantenere la cronologia delle versioni dello scenario oltre i 60 giorni a scopo di audit, si consiglia di salvare e archiviare una blueprint dello scenario in un’altra posizione.</p> |
| Impostazioni scenario <p>![Icona impostazioni scenario](assets/scenario-settings-icon.png)</p> | Il pannello delle impostazioni dello scenario contiene le impostazioni avanzate per lo scenario. Per ulteriori informazioni sulle impostazioni disponibili, vedere [Configurare le impostazioni dello scenario](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md). |
| Note  <p>![Icona note](assets/notes-icon.png)</p> | Prendi nota dello scenario. Altri utenti possono visualizzare queste note quando si trovano nello scenario. |
| Allineamento automatico <p>![Icona Allineamento automatico](assets/auto-align-icon.png)</p> | Allinea automaticamente i moduli nello scenario. |
| Moduli di ricerca <p>![Moduli di ricerca](assets/search-modules-icon.png)  </p> | Immetti un termine di ricerca per individuare un modulo, quindi fai clic sui risultati della ricerca da portare al modulo. Puoi eseguire ricerche per nome del modulo, ID, tipo o applicazione. |
| Spiega flusso  <p>![Icona Spiega flusso](assets/explain-flow-icon.png) </p> | Visualizza un’animazione in cui i punti in movimento mostrano il modo in cui i dati scorrono nello scenario. |
| DevTool <p>![Icona DevTool](assets/devtool-icon.png)</p> | Utilizzando DevTool, puoi controllare tutte le esecuzioni manuali dello scenario, esaminare tutte le operazioni eseguite e visualizzare i dettagli di ogni chiamata API eseguita. Puoi vedere quale modulo, operazione o singola risposta ha causato l’errore e sfruttare queste informazioni per perfezionare lo scenario. Per ulteriori informazioni, vedere [Eseguire il debug di uno scenario](/help/workfront-fusion/manage-scenarios/debug-a-scenario.md). |
| Esporta blueprint  <p>![Icona Esporta blueprint](assets/export-blueprint-icon.png) </p> | Esporta una blueprint dello scenario corrente. |
| Esporta come modello headless  <p>![Icona Esporta come modello headless](assets/export-as-headless-template-icon.png) </p> | Esporta lo scenario come modello headless. |
| Importa blueprint  <p>![Icona Importa blueprint](assets/import-blueprint-icon.png) </p> | Importa una blueprint dello scenario esportato in precedenza. |
| Versione precedente  <p>![Icona versione precedente](assets//previous-version-icon.png) </p> | Visualizza le versioni precedenti di questo scenario. |

#### Strumenti (Classic)

![pannello strumenti](assets/tools-scenario-editor.png)

| Azione | Dettagli |
| ---------- | ---------- |
| Controllo del flusso | Configura le impostazioni per controllare il modo in cui i dati scorrono all’interno di esso. Per ulteriori informazioni, vedere [Controllo del flusso](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/flow-control.md). |
| Strumenti | La sezione Strumenti contiene diversi moduli utili che possono migliorare gli scenari. Per ulteriori informazioni, vedere [Strumenti](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md). |
| Parser testo | Utilizzare lo strumento parser di testo per analizzare il testo da utilizzare in altri moduli scenario. Il parser di testo non richiede una connessione. Per ulteriori informazioni, vedere [Parser di testo](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/text-parser.md). |

#### Preferiti (Classic)

![Pannello Preferiti](assets/favorites-scenario-editor.png)

È possibile utilizzare l&#39;icona Preferiti per aggiungere i moduli utilizzati spesso.

