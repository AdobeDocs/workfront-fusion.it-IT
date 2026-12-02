---
title: Strutture di dati
description: Una struttura di dati è un documento che descrive in dettaglio il formato dei dati trasferiti ad Adobe Workfront Fusion. In base a questo documento, l’editor di scenari è in grado di capire quale modulo restituisce o riceve quale tipo di dati. I documenti della struttura dati vengono utilizzati in genere per la serializzazione/analisi dei formati di dati come JSON, XML, CSV e altri.
author: Becky
feature: Workfront Fusion
exl-id: 93abf8a5-a3a1-448e-834b-1cc81b88036b
TQID: 'https://experienceleague.adobe.com/e8cGFEEP3-wxExVZNNRG8bf-6CbpN56xGTGbHSV6MVg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 0af92f493d112c77e38ceab1cf131405def57c68
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 13%
---
# Strutture di dati

Una struttura di dati è un documento o un modello che descrive in dettaglio il formato dei dati elaborati in Adobe Workfront Fusion. In base a questo documento, l’editor di scenari è in grado di capire quale modulo restituisce o riceve quale tipo di dati. I documenti della struttura dati vengono utilizzati in genere per la serializzazione/analisi dei formati di dati come JSON, XML, CSV e altri.

È possibile creare una struttura dati dalla pagina Strutture dati o nelle impostazioni del modulo che richiede la specifica della struttura dati.

I tipi di dati supportati sono descritti nell&#39;articolo [Data types](/help/workfront-fusion/references/mapping-panel/data-types/item-data-types.md).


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
   <p>Se la tua organizzazione dispone di un pacchetto Workfront Select o Prime che non include Workfront Automation and Integration, dovrà acquistare Adobe Workfront Fusion.</p>
   </td> 
  </tr>
 </tbody> 
</table>

Per ulteriori dettagli sulle informazioni contenute in questa tabella, consulta [Requisiti di accesso nella documentazione](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md).

+++

## Visualizzare e gestire le strutture di dati

Nella pagina Strutture di dati sono elencate le strutture di dati di proprietà del team. Per ogni struttura, l’elenco mostra il nome della struttura, il relativo ID e se è abilitata la modalità Rigorosa.

Per visualizzare e gestire le strutture di dati:

1. Fai clic su **[!UICONTROL Strutture dati]** nel pannello a sinistra.
1. (Facoltativo) Per creare una struttura dati, fare clic su **Crea struttura dati**.

   Per istruzioni sulla creazione di una struttura dati, vedere [Configurare la struttura dati](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure) nell&#39;articolo Creare e gestire archivi dati.
1. (Facoltativo) Per individuare una struttura dati nell&#39;elenco, immetterne il nome o l&#39;ID nel campo **[!UICONTROL Ricerca]**.
1. (Facoltativo) Per visualizzare solo le strutture per le quali è abilitata o disabilitata la modalità Strict, filtra l&#39;elenco facendo clic sul menu a discesa nell&#39;intestazione della colonna **Strict**, quindi seleziona lo stato Strict per il quale vuoi filtrare.
1. (Facoltativo) Per visualizzare i campi e il contenuto nidificato di una struttura, fare clic su **[!UICONTROL Visualizza struttura]** per tale struttura.
1. (Facoltativo) Per visualizzare dove viene utilizzata una struttura, fare clic su **[!UICONTROL Visualizza elementi dipendenti]** per tale struttura.

   Vengono elencati gli archivi di dati e gli scenari che fanno riferimento alla struttura. Fai clic su un archivio dati o uno scenario per aprirlo.

1. (Facoltativo) Per modificare i campi o l&#39;impostazione Strict di una struttura, fai clic sul segno di spunta accanto a tale struttura di dati, quindi fai clic su **Modifica** nella barra nella parte inferiore dello schermo.

   Se gli archivi dati o gli scenari esistenti potrebbero essere interessati dalla modifica, prima di salvarla viene visualizzato un avviso.

1. (Facoltativo) Per eliminare una struttura, fai clic sul segno di spunta accanto a tale struttura di dati, quindi fai clic su **Elimina** nella barra nella parte inferiore della schermata.

   * Non è possibile eliminare una struttura utilizzata da un archivio dati.
   * Se gli scenari utilizzano la struttura, viene visualizzato un avviso. Per continuare, selezionare **[!UICONTROL Elimina comunque]**.
   * Se Fusion non è in grado di verificare se la struttura è in uso, non la elimina.

1. (Facoltativo) Per eliminare più strutture contemporaneamente, fai clic sul segno di spunta accanto alle strutture di dati che desideri eliminare, quindi fai clic su **Elimina** nella barra nella parte inferiore della schermata.

   Fusion ignora le strutture che non possono essere eliminate. Al termine, un riepilogo elenca ciò che è stato eliminato, ciò che è stato saltato e ciò che non è riuscito.

## Generatore struttura dati

Non è sempre necessario creare strutture di dati. Workfront Fusion è in grado di generare strutture di dati a partire da dati esistenti. Si fornisce un esempio di dati, quindi il generatore crea automaticamente una struttura di dati basata su tale esempio di dati. Se necessario, puoi quindi modificare manualmente la struttura dati creata.

Per generare una struttura dati, vedere [Configurare la struttura dati](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure) nell&#39;articolo Archivi dati.

![Generatore struttura dati](assets/data-structure-generator-350x341.jpg)
