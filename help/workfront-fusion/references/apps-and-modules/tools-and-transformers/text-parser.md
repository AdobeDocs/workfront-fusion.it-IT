---
title: Parser testo
description: È possibile utilizzare lo strumento parser di testo per analizzare il testo da utilizzare in altri moduli dello scenario di Adobe Workfront Fusion. Il parser di testo non richiede una connessione.
author: Becky
feature: Workfront Fusion, Digital Content and Documents
exl-id: 885d714e-fc09-41a2-89dc-ebe29a355e43
TQID: 'https://experienceleague.adobe.com/0hUSiU9zD2vHGXsZkhcfuKYQJrdP6CAjjwEn06CDLNM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2e3a811de0e4336305997cbf46e86db3553f4770
workflow-type: tm+mt
source-wordcount: '1324'
ht-degree: 11%
---
# [!UICONTROL Parser di testo]

È possibile utilizzare lo strumento [!UICONTROL parser di testo] per analizzare il testo da utilizzare in altri moduli di Adobe Workfront Fusion. Il parser [!UICONTROL Text] non richiede una connessione.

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



## Informazioni API parser di testo

Il connettore parser di testo utilizza quanto segue:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Tag API</td> 
   <td>v2</td> 
  </tr>
 </tbody> 
 </table>

## [!UICONTROL Moduli parser di testo] e relativi campi

Quando configuri [!UICONTROL moduli parser di testo], Adobe Workfront Fusion visualizza i campi elencati di seguito. Un titolo in grassetto in un modulo indica un campo obbligatorio.

Se visualizzi il pulsante Map (Mappa) sopra un campo o una funzione, puoi utilizzarlo per impostare variabili e funzioni per tale campo. Per ulteriori informazioni, consulta [Mappare le informazioni da un modulo a un altro](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md).

![Pulsante di attivazione/disattivazione Mappa](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

### Trasformatori

* [[!UICONTROL Ottieni elementi da HTML]](#get-elements-from-html)
* [[!UICONTROL Ottieni elementi dal testo]](#get-elements-from-text)
* [[!UICONTROL Da HTML a testo]](#html-to-text)
* [[!UICONTROL Corrispondenza pattern]](#match-pattern)
* [[!UICONTROL Replace]](#replace)

#### [!UICONTROL Ottieni elementi da HTML]

Recupera gli elementi desiderati dal codice HTML.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!UICONTROL Continua l'esecuzione della route anche se il modulo non trova corrispondenze]</td> 
   <td> <p>Abilita questa opzione per garantire che il modulo non interrompa lo scenario se non restituisce alcun risultato.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Tipo di elemento]</td> 
   <td> <p> Select il tipo di elemento che desideri recuperare dal codice HTML. </p> 
    <ul> 
     <li>[!UICONTROL Image]</li> 
     <li>[!UICONTROL Link]</li> 
     <li>[!UICONTROL elementi iFrame]</li> 
    </ul> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL HTML] </td> 
   <td> <p>Immetti o mappa il codice HTML da cui desideri recuperare i tipi di elemento specificati.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL Ottieni elementi dal testo]

Analizza gli elementi dal testo in base al pattern specificato.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!UICONTROL Testo di input]</td> 
   <td> <p>Immettere o mappare il testo che si desidera analizzare.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Pattern]</td> 
   <td> <p>Select il motivo che riflette gli elementi che si desidera analizzare dal testo.</p> <p>Per immettere un'espressione regolare personalizzata, selezionare Personalizzato dall'elenco, quindi immettere l'espressione personalizzata nel campo Regex personalizzato.</td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Ignora occorrenze duplicate]</td> 
   <td> <p>Selezionare questa casella per ignorare le occorrenze duplicate di un elemento di testo.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL Da HTML a testo]

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!UICONTROL HTML] </td> 
   <td> <p>Immetti il codice HTML da convertire in testo normale.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Interruzione di riga] </td> 
   <td> <p>Select il tipo di nuova riga (interruzione di riga).</p> </td> 
  </tr> 
  <tr> 
   <td> <p>[!UICONTROL Intestazioni in maiuscolo]</p> </td> 
   <td> <p>Abilita questa opzione per convertire in testo maiuscolo il testo racchiuso nei tag di intestazione (ad esempio &lt;h2&gt; &lt;/h2&gt;).</p> </td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL Corrispondenza pattern]

Il modulo [!UICONTROL Match pattern] consente di trovare ed estrarre elementi stringa che corrispondono a un pattern di ricerca da un determinato testo. Questo modulo utilizza espressioni regolari (note anche come regex o regexp).

Un’espressione regolare è una sequenza di caratteri in cui ogni carattere è un metacarattere, con un significato speciale, o un carattere regolare con un significato letterale. Questi caratteri e metacaratteri identificano un pattern che può essere utilizzato per la ricerca di testo. Ad esempio, se si desidera cercare i nomi, è possibile impostare un&#39;espressione regolare per cercare un motivo costituito da due parole consecutive che iniziano con lettere maiuscole. Le espressioni regolari sono uno strumento utile per la ricerca e la manipolazione del testo.

Una discussione sulle espressioni regolari va oltre lo scopo di questo articolo. Si consiglia di utilizzare le risorse seguenti:

* Per l&#39;elenco completo dei metacaratteri, vedere [Espressioni regolari](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) nei documenti Web MDN.
* Per un&#39;esercitazione sulla creazione di espressioni regolari, consigliamo [RegexOne](https://regexone.com/).
* Per la sperimentazione con espressioni regolari, consigliamo il sito Web [Espressioni regolari 101](https://regex101.com/). Select the ECMAScript (JavaScript) FLAVOR nel pannello a sinistra.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!UICONTROL Pattern] </td> 
   <td> <p>Immettete il pattern di espressione regolare. </p> <p class="example" data-mc-autonum="<b>Example: </b>"><span class="autonumber"><span><b>Esempio: </b></span></span> <code>&#91;+-&#93;?(\d+(\.\d+)?|\.\d+)(&#91;eE&#93;&#91;+-&#93;?\d+)?</code> estrae tutti i numeri nel testo specificato.</p> <p>Nota:  <p>Il modello deve contenere almeno un gruppo di acquisizione tra parentesi <code>()</code>. Se il modello non contiene gruppi di acquisizione, il bundle di output è vuoto.</p> </p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Corrispondenza globale]</td> 
   <td> <p>Abilita questa opzione per recuperare tutte le corrispondenze nel testo. Ogni corrispondenza viene generata in un bundle separato. Se questa opzione è disattivata, il modulo recupera solo la prima voce.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Distinzione maiuscole/minuscole]</td> 
   <td> <p> Abilita questa opzione per questo modulo per trattare il testo con distinzione tra maiuscole e minuscole.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Multiline] </td> 
   <td> <p>Abilitare questa opzione per assicurarsi che i metacaratteri iniziale e finale (<code>^</code> e <code>$</code>) corrispondano all'inizio o alla fine di ogni riga, non solo all'inizio o alla fine dell'intera stringa di input.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Singleline]</td> 
   <td>Abilita questa opzione per garantire che il periodo (.) corrisponde ai caratteri di nuova riga (<code>\n</code>).</td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Continua l'esecuzione della route anche se il modulo non restituisce alcun risultato]</td> 
   <td> <p>Abilita questa opzione per garantire che il modulo non interrompa lo scenario se non restituisce alcun risultato.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Testo] </td> 
   <td> <p>Immettere o mappare il testo che si desidera associare al motivo.</p> </td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL Replace]

Cerca un valore o un&#39;espressione regolare specificata nel testo immesso e sostituisce il risultato con il nuovo valore.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!UICONTROL Pattern] </td> 
   <td> <p>Immettere il termine di ricerca. È inoltre possibile utilizzare un'espressione regolare. Per ulteriori dettagli sull'espressione regolare, fare riferimento al modulo <a href="#match-pattern" class="MCXref xref">[!UICONTROL Match Pattern]</a>.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Nuovo valore]</td> 
   <td> <p> Immettere il valore che si desidera sostituire al termine di ricerca.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Corrispondenza globale]</td> 
   <td> <p>Abilita questa opzione per recuperare tutte le corrispondenze nel testo. Ogni corrispondenza viene generata in un bundle separato. Se questa opzione è disattivata, il modulo recupera solo la prima voce.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Distinzione maiuscole/minuscole]</td> 
   <td> <p> Abilita questa opzione per questo modulo per trattare il testo con distinzione tra maiuscole e minuscole.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Multiline] </td> 
   <td> <p>Abilitare questa opzione per assicurarsi che i metacaratteri iniziale e finale (<code>^</code> e <code>$</code>) corrispondano all'inizio o alla fine di ogni riga, non solo all'inizio o alla fine dell'intera stringa di input.</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Singleline]</td> 
   <td>Abilita questa opzione per garantire che il periodo (.) corrisponde ai caratteri di nuova riga (<code>\n</code>).</td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Testo] </td> 
   <td> <p>Immettere il testo in cui eseguire la ricerca.</p> </td> 
  </tr> 
 </tbody> 
</table>

### Scraping dei dati

Il raschiamento dei dati, a volte chiamato web scraping, estrazione dei dati o web harvesting, è il processo di raccolta dei dati dai siti web e di archiviazione nel database locale o nei fogli di calcolo. Se desideri estrarre i dati da un sito web e non hai familiarità con le espressioni regolari, puoi utilizzare uno strumento di raschiamento dei dati.

Se lo strumento di scarto dati fornisce un&#39;API REST, puoi connetterti tramite i nostri moduli universali [[!UICONTROL HTTP]](/help/workfront-fusion/references/apps-and-modules/apps-and-modules-toc.md#universal-connectors) e [Webhook](/help/workfront-fusion/references/apps-and-modules/universal-connectors/webhooks-updated.md).

## Risoluzione dei problemi relativi al parser di testo

Utilizza queste informazioni se non riesci a ottenere un parser di testo per produrre alcun output.

>[!BEGINSHADEBOX]

Esempio:

Il modulo deve analizzare il tipo di file di un documento di file &quot;filename.docx&quot; e l’estensione del nome file varia da DOCX a PDF a CSV.

L&#39;espressione che si può scegliere di utilizzare in questo caso è [!DNL \..+]

Questa espressione regolare normalmente darebbe luogo a una corrispondenza completa.

Tuttavia, l’implementazione di questa espressione nel parser di testo non produce una corrispondenza:

![Nessuna corrispondenza](/help/workfront-fusion/references/apps-and-modules/assets/text-parser-you-dont-get-a-match-350x365.png)

Il motivo è che la &quot;i&quot; mostra solo il numero di corrispondenze per partita, quindi in questo caso abbiamo 2 corrispondenze, quindi dopo la &quot;i&quot; c&#39;è un valore numerico 1 e 2. Il caso d’uso prevede che, se dovesse essere necessario far corrispondere o trasmettere dati attraverso un filtro, solo il secondo valore corrispondente sia possibile specificare quale valore è rappresentato dal valore numerico.

![Corrispondenza](/help/workfront-fusion/references/apps-and-modules/assets/text-parser-matches-350x355.png)

Per ottenere i valori di corrispondenza necessari per aggiungere parentesi alla parte da analizzare, ad esempio per estrarre da &quot;filename.docx&quot; - solo &quot;docx&quot;, in base all&#39;espressione regex utilizzata per questo scenario, le parentesi devono essere applicate a \.(.+)

Questo acquisisce il DOCX, lo inserisce in un gruppo e lascia il &quot;.&quot; fuori di esso.

![Ottieni corrispondenze](/help/workfront-fusion/references/apps-and-modules/assets/text-parser-get-matches-350x592.png)

Nell&#39;output mostrato nell&#39;immagine seguente, il gruppo di cattura corrisponderà a qualsiasi carattere (ad eccezione dei terminatori di riga).

![Output](/help/workfront-fusion/references/apps-and-modules/assets/text-parser-output-350x389.png)

Un’altra soluzione alternativa che incorpora anche regex è l’utilizzo della funzione replace

`{{replace("abcdefghijklmno pqr stuvw xyz.docx"; "/.\./"; ".")}}`

Quindi sostituisci `abcdefghijklmno pqr stuvw xyz.docx` con la tua effettiva variabile di nome file.

>[!ENDSHADEBOX]
