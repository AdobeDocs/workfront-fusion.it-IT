---
title: Modifica webhook
description: È possibile modificare i webhook esistenti per i connettori Workfront e Workfront Planning.
author: Becky
feature: Workfront Fusion
exl-id: 86849d21-5a74-43f7-9ccf-dff4421cc981
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '379'
ht-degree: 3%
---
# Modifica webhook

Puoi modificare i webhook esistenti. Gli scenari che utilizzano questi webhook utilizzeranno la nuova configurazione in futuro, eliminando la necessità di creare un nuovo webhook e di assegnarlo manualmente a tutti gli scenari interessati.

I webhook possono essere modificati solo per i seguenti connettori:

* Workfront
* Pianificazione Workfront

>[!IMPORTANT]
>
>Quando si aggiorna un webhook, considera quanto segue:
>
>* Il webhook modificato viene trattato dagli abbonamenti agli eventi di Workfront come un nuovo abbonamento. La cronologia delle sottoscrizioni degli eventi non viene mantenuta per la configurazione del webhook precedente, in quanto viene considerata una sottoscrizione di evento separata.
>* Il passaggio dalla sottoscrizione precedente a quella nuova potrebbe non essere sincronizzato perfettamente. È quindi possibile ricevere un evento due volte (se il nuovo abbonamento inizia a essere eseguito prima che quello vecchio si fermi) o perdere un evento (se il vecchio abbonamento si arresta prima che quello nuovo inizi a essere eseguito).

## Modificare un webhook

Puoi modificare i webhook da uno scenario o dall’elenco Webhook.

### Modificare un webhook in uno scenario

>[!NOTE]
>
>Questa funzionalità è disponibile solo per gli scenari che dispongono di un modulo di attivazione immediata di Workfront o Workfront Planning.

1. Vai allo scenario che include il webhook da modificare.
1. Nel modulo trigger dello scenario, fare clic sul menu a discesa accanto al campo Webhook e selezionare **Modifica elemento**.

   Viene visualizzata la finestra di configurazione del webhook, compilata con la configurazione esistente.

1. Apporta le modifiche desiderate al webhook.
1. Fai clic su **Salva** per salvare il webhook e tornare al modulo.

### Modificare un webhook dall&#39;elenco Webhook

1. Nel menu di navigazione a sinistra, seleziona **Webhook** ![icona Webhook](assets/webhooks-icon.png).
1. Fare clic sulla casella di controllo accanto al webhook che si desidera modificare.
1. Nel banner blu nella parte inferiore della schermata, fai clic su **Modifica**.
1. Apporta le modifiche desiderate al webhook.
1. Fai clic su **Salva** per salvare il webhook e tornare all&#39;elenco dei webhook.

## Impostare la priorità di un webhook

Tutti gli scenari di un pool di lavoro condividono una coda. Quando molti scenari competono per i lavoratori, i messaggi provenienti da un webhook con una priorità più elevata vengono elaborati per primi. Un’esecuzione già in corso non viene interrotta.

Hai impostato la priorità di un webhook nella colonna **Priorità** della pagina **Webhook**. Gli amministratori di team, gli amministratori di organizzazione e i proprietari dell’organizzazione possono modificare la priorità di un webhook.

Per ulteriori informazioni, vedere [Priorità webhook](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#webhook-priority) nell&#39;articolo Scenari di accelerazione.
