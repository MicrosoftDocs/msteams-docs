---
title: Conversations with an Agent
description: Learn about sending and receiving messages using an agent app
ms.topic: article
ms.localizationpriority: medium
ms.author: nickwalk
ms.reviewer: nickwalk
ms.date: 12/02/2026
zone_pivot_groups: teams-sdk-languages
---

# Send and receive messages

Conversational agents communicate with users through messaging, enabling seamless interactions. It can simulate real life conversations with users through text or voice interactions. You must ensure that agent conversations are interactive, dynamic, adaptive, and user friendly.

## Message content

Messages interaction between your agent and user can include different types of message content that:

| Content type | From user to agent | From agent to user |
| --- | :---: | :---: |
| [Rich text and emojis](#use-rich-text-message-and-emojis) | ✔️ | ✔️ |
| [Pictures](#use-picture-messages) | ✔️ | ✔️ |
| [Adaptive Cards](#use-adaptive-cards) | ❌ | ✔️ |

### Use rich text message and emojis

Your Teams agent can send rich text and emojis. Teams supports emojis through UTF-16, like U+1F600 for a grinning face.

### Use picture messages

To make agent messages pop, the user can add pictures as attachments:

- Pictures can be up to 1024 × 1024 pixels and 1 MB in PNG, JPEG, or GIF format. Animated GIFs aren't supported.
- You can specify the height and width of each image using XML. In Markdown, the image size defaults to 256×256. For example:
  - ✔️: `<img src="http://aka.ms/Fo983c" alt="Duck on a rock" height="150" width="223"></img>`.
  - ❌: `![Duck on a rock](http://aka.ms/Fo983c)`.

For more information on attachments, see [send messages and attachments](/microsoftteams/platform/teams-sdk/essentials/sending-messages/overview).

> [!NOTE]
>In **GCC High and DoD environments**, embed images in bot messages or cards as base64-encoded content because external image links cannot be rendered. For details, see [Limits and specifications for Microsoft Teams](/microsoftteams/limits-specifications-teams).

### Use Adaptive Cards

A conversational agent can include Adaptive Cards that simplify business workflows. Adaptive Cards offer rich customizable text, speech, images, buttons, and input fields. You can author Adaptive Cards in an agent and shown in multiple apps such as Teams, your website, and so on.

For more information, see:

- [Adaptive Cards](~/task-modules-and-cards/cards/cards-reference.md#adaptive-card).
- [Teams card reference](~/task-modules-and-cards/cards/cards-reference.md) for supported cards.

The following code shows an example of sending a simple Adaptive Card:

<details>
<summary>Example: Send a simple Adaptive Card</summary>

```json
{
  "type": "AdaptiveCard",
  "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
  "version": "1.5",
  "body": [
    {
      "items": [
        {
          "size": "large",
          "text": "Simple Adaptive Card example with a Textbox",
          "type": "TextBlock",
          "weight": "bolder",
          "wrap": true
        }
      ],
      "spacing": "extraLarge",
      "type": "Container",
      "verticalContentAlignment": "center"
    }
  ]
}
```

</details>

## Send and receive messages

Sending and receiving messages is the core functionality of an agent.

### Message size limits

[!INCLUDE [agent-message-size-limit](how-to/includes/agent-message-size-limit.md)]

In a chat, each message is an `Activity` object of type `messageType: message`. When someone sends a message, Microsoft Teams posts it to your agent. Teams sends a JSON object to your agent's messaging endpoint, and it allows only one endpoint for messaging. Your agent then checks the message to figure out its type and responds accordingly.

Basic conversations are managed through the Teams SDK, which handles the activity protocol between your agent and Teams. The Teams SDK offers the following features:

- Typed activity handlers for incoming messages and events.
- Tools to manage conversation flow and state.
- A Teams API client to send, update, and delete activities.

Your agent gets messages from Teams using the `Text` property and can send back single or multiple responses to users.

For more information, see [user attribution for agent messages](/microsoftteams/platform/messaging-extensions/how-to/action-commands/respond-to-task-module-submit?tabs=dotnet%2Cdotnet-1#user-attribution-for-bots-messages).

The following table lists the activity that your agent can receive and take action on:

| Message type                                                                  | Payload object               | Scope |
| ----------------------------------------------------------------------------- | ---------------------------- | ----- |
| [Receive a message activity](#receive-a-message-activity)                     | Message activity             | All   |
| [Receive edit message activity](#receive-edit-message-activity)               | Message edit activity        | All   |
| [Receive undelete message activity](#receive-undelete-message-activity)       | Message undelete activity    | All   |
| [Receive soft delete message activity](#receive-soft-delete-message-activity) | Message soft delete activity | All   |

### Receive a message activity

To receive a text message, use the `Text` property of an `Activity` object. In the agent's activity handler, use the activity context object's `Activity` property to read a single message request.

The following code shows an example of receiving a message activity:

::: zone pivot="teams-sdk-csharp"

- [Sample code reference](https://github.com/OfficeDev/Microsoft-Teams-Samples/blob/main/samples/TeamsJS/meetings-token-app/csharp/Bots/TokenBot.cs#L52)

# [C# SDK v2.1](#tab/dotnet-v2-1)

```csharp
teams.OnMessage(async (context, cancellationToken) =>
{
    await context.SendAsync($"Echo: {context.Activity.Text}", cancellationToken);
});
```

# [C# SDK<2.1(legacy)](#tab/dotnet-legacy)

```csharp
app.OnMessage(async context =>
{
    await context.Send($"Echo: {context.Activity.Text}");
});
```

::: zone-end

::: zone pivot="teams-sdk-typescript"

- [SDK reference](/javascript/api/botbuilder/teamsactivityhandler?view=botbuilder-ts-latest&preserve-view=true#botbuilder-teamsactivityhandler-onmessage)
- [Sample code reference](https://github.com/OfficeDev/Microsoft-Teams-Samples/blob/main/samples/TeamsSDK/bot-quickstart/nodejs/app.ts)

```typescript
app.on("message", async ({ activity, send }) => {
  await send(`Echo: '${activity.text}'`);
});
```

::: zone-end

::: zone pivot="teams-sdk-python"

- [SDK reference](/python/api/botbuilder-core/botbuilder.core.activityhandler?view=botbuilder-py-latest&preserve-view=true#botbuilder-core-activityhandler-on-message-activity)
- [Sample code reference](https://github.com/OfficeDev/Microsoft-Teams-Samples/blob/main/samples/TeamsSDK/bot-quickstart/python/app.py)

```python

@app.on_message
async def handle_message(ctx: ActivityContext[MessageActivity]):
    await ctx.send(f"Echo: {ctx.activity.text}")
```

::: zone-end

```json
{
  "type": "message",
  "id": "1485983408511",
  "timestamp": "2017-02-01T21:10:07.437Z",
  "localTimestamp": "2017-02-01T14:10:07.437-07:00",
  "serviceUrl": "https://smba.trafficmanager.net/amer/",
  "channelId": "msteams",
  "from": {
    "id": "29:1XJKJMvc5GBtc2JwZq0oj8tHZmzrQgFmB39ATiQWA85gQtHieVkKilBZ9XHoq9j7Zaqt7CZ-NJWi7me2kHTL3Bw",
    "name": "Megan Bowen",
    "aadObjectId": "7faf8ab2-3d56-4244-b585-20c8a42ed2b8"
  },
  "conversation": {
    "conversationType": "personal",
    "id": "a:17I0kl9EkpE1O9PH5TWrzrLNwnWWcfrU7QZjKR0WSfOpzbfcAg2IaydGElSo10tVr4C7Fc6GtieTJX663WuJCc1uA83n4CSrHSgGBj5XNYLcVlJAs2ZX8DbYBPck201w-"
  },
  "recipient": {
    "id": "28:c9e8c047-2a74-40a2-b28a-b162d5f5327c",
    "name": "Teams TestAgent"
  },
  "textFormat": "plain",
  "text": "Hello Teams TestAgent.Sending bold-italic rich text",
  "attachments": [
    {
      "contentType": "text/html",
      "content": "<div><div>Hello Teams TestAgent. Sending <strong>bold</strong>-<em>italic</em> rich text.</div>\n</div>"
    }
  ],
  "entities": [
    {
      "locale": "en-US",
      "country": "US",
      "platform": "Windows",
      "timezone": "America/Los_Angeles",
      "type": "clientInfo"
    }
  ],
  "channelData": {
    "tenant": {
      "id": "72f988bf-86f1-41af-91ab-2d7cd011db47"
    }
  },
  "locale": "en-US"
}
```

### Receive a read receipt

The **Read receipts** setting in Teams allow the sender of a chat message to be notified when their message was read by the recipient in one-on-one and group chats. After the recipient reads the message, the **Seen** :::image type="icon" source="../assets/icons/read_receipt_seen.png" border="false"::: appears next to the message. You also have the option to configure your agent to receive read receipt events through the **Read receipts** setting. The read receipt event helps you enhance user experience in the following ways:

- You can configure your agent to send a follow-up message if your app user hasn't read the message in the personal chat.

- You can create a feedback loop using read receipts to tune your agent’s experience.

> [!NOTE]
>
> - Read receipts are supported only in user to agent chat scenarios.
> - Read receipts for agents doesn’t support team, channel, and group chat scopes.
> - If an admin or user disables the **Read receipts** setting, the agent doesn't receive the read receipt event.

To receive read receipts events for your agent, ensure the following:

- Add the [RSC](~/graph-api/rsc/resource-specific-consent.md#rsc-permissions-for-chats-and-meetings) `ChatMessageReadReceipt.Read.Chat` permission in the [app manifest](/microsoft-365/extensibility/schema/root-authorization-permissions-resource-specific), as follows:

  # [App manifest v1.12 or later](#tab/app-manifest-v112-or-later)

  ```json

  "webApplicationInfo": {

       "id": "38f0ca43-1c38-4c39-8097-47f62c686500",
       "resource": ""
  },
  "authorization": {
      "permissions": {
      "orgwide": [],
       "resourceSpecific": [
          {
          "name": "ChatMessageReadReceipt.Read.Chat",
          "type": "Application"
          }
          ]
       }
   }

  ```

  # [App manifest v1.11 or earlier](#tab/app-manifest-v111-or-earlier)

  ```json

   "webApplicationInfo": {

       "id": "123456c8-67d2-4f54-b74e-408b195c4cbc",
       "resource": "https://AnyString",
       "applicationPermissions": [
       "ChatMessageReadReceipt.Read.Chat"
       ]
   }

  ```

---

You can also add RSC permissions through Graph API. For more information, see [`consentedPermissionSet`](/graph/api/userteamwork-teamsappinstallation-upgrade#http-request).

- Override the method `OnReadReceipt` with `context.Activity.Value.LastReadMessageId`.

  The `context.Activity.Value.LastReadMessageId`method is useful to determine if the message is read by the recipients. If the `compareMessageId` is less than or equal to the `LastReadMessageId`, then the message has been read. Override the `OnReadReceipt` method to receive read receipts with `context.Activity.Value.LastReadMessageId` method:

# [C# SDK v2.1](#tab/dotnet-v2-1)

```csharp
teams.OnReadReceipt(async (context, cancellationToken) =>
{
    var lastReadMessageId = context.Activity.Value.LastReadMessageId;
    await context.SendAsync("User read the agent's message", cancellationToken);
});
```

# [C# SDK<2.1(legacy)](#tab/dotnet-legacy)

```csharp
app.OnReadReceipt(async context =>
{
    var lastReadMessageId = context.Activity.Value.LastReadMessageId;
    await context.Send("User read the agent's message");
});
```

---

The following example shows a read receipts event request that an agent receives:

```json
{
  "name": "application/vnd.microsoft.readReceipt",
  "type": "event",
  "timestamp": "2023-08-16T17:23:11.1366686Z",
  "id": "f:b4783e72-9d7b-2ed9-ccef-ab446c873007",
  "channelId": "msteams",
  "serviceUrl": "https://smba.trafficmanager.net/amer/",
  "from": {
    "id": "29:1-8Iuh70W9pRqV8tQK8o2nVjxz33RRGDKLf4Bh7gKnrzN8s7e4vCyrFwjkPbTCX_Co8c4aXwWvq3RBLr-WkkVMw",
    "aadObjectId": "5b649834-7412-4cce-9e69-176e95a394f5"
  },
  "conversation": {
    "conversationType": "personal",
    "tenantId": "6babcaad-604b-40ac-a9d7-9fd97c0b779f",
    "id": "a:1xlimp68NSUxEqK0ap2rXuwC9ITauHgV2M4RaDPkeRhV8qMaFn-RyilMZ62YiVdqs8pp43yQaRKvv_U2S2gOS5nM-y_pOxVe4BW1qMGPtqD0Bv3pw-nJXF0zhDlZHMZ1Z"
  },
  "recipient": {
    "id": "28:9901a8b6-4fef-428b-80b1-ddb59361adeb",
    "name": "Test Agent"
  },
  "channelData": {
    "tenant": {
      "id": "6babcaad-604b-40ac-a9d7-9fd97c0b779f"
    }
  },
  "value": {
    "lastReadMessageId": "1692206589131"
  }
}
```

- Read receipt [admin setting](/microsoftteams/messaging-policies-in-teams#messaging-policy-settings) or [user setting](https://support.microsoft.com/office/use-read-receipts-for-messages-in-microsoft-teams-533f2334-32ef-424b-8d56-ed30e019f856) is turned on for the tenant for the agent to receive the read receipt events. The admin or the user must enable or disable the read receipt setting.

After the agent is enabled in a user to agent chat scenario, the agent promptly receives a read receipt event when the user reads the agent's message. You can track the user engagement by counting the number of events and you can also send a context aware message.

### Receive edit message activity

When you edit a message, the agent gets a notification of the edit message activity.

To get an edit message activity notification in an agent, register the `OnMessageUpdate` handler.

The following is an example of an edit message activity notification using `OnMessageUpdate` when a sent message is edited:

::: zone pivot="teams-sdk-csharp"

# [C# SDK v2.1](#tab/dotnet-v2-1)

```csharp
teams.OnMessageUpdate(async (context, cancellationToken) =>
{
    var eventType = context.Activity.ChannelData?.EventType;
    if (eventType == "editMessage")
        await context.SendAsync("message is updated", cancellationToken);
    else if (eventType == "undeleteMessage")
        await context.SendAsync("message is undeleted", cancellationToken);
});
```

# [C# SDK<2.1(legacy)](#tab/dotnet-legacy)

```csharp
app.OnMessageEdit(async context =>
{
    await context.Send("message is updated");
});
```

::: zone-end

::: zone pivot="teams-sdk-typescript"

```typescript
app.on("messageEdit", async ({ activity, send }) => {
  const editedMessage = activity.text;
  await send(`The edited message is ${editedMessage}`);
});
```

::: zone-end

```json
{
"type":"messageUpdate",
"timestamp":"2022-10-28T17:19:39.4615413Z",
"localTimestamp":"2022-10-28T10:19:39.4615413-07:00",
"id":"1666977568748",
"channelId":"msteams",
"serviceUrl":"https://smba.trafficmanager.net/amer/",
"from": {
    "id":"29:1BLjP9j3_PM4mubmQZsYPx7jDyLeLf_YVA9sVPV08KMAFMjJWB_EUGveb9EVDh9TslNp9qjnzEBy3kgw01Jf1Kg",
    "name":"Mike Wilber",
    "aadObjectId":"520e4d1e-2108-43ee-a092-46a9507c6200"
},
"conversation":{
    "conversationType":"personal",
    "tenantId":"528dbe3f-15e0-4e37-84a1-00cc305847dd","id":"a:1pweuGJ44RkB90tiJNQ_I6g3vyuP4CYA_f-v6f0Vd-Bs3Ce85C73Ah1y8TvyjESsTHWjjgw-gnsuIuCUOWkfOCq6qaUYsk2_-fj93XXXHUMAUzhFFvTnaCU7V4WiMqRPB"
},
"recipient":{
    "id":"28:0d569679-ab4c-479a-b0d8-238b6e6b1149",
    "name":"TestAgent"
},
"entities":[
    {
        "locale":"en-US",
        "country":"US",
        "platform":"Web",
        "timezone":"America/Los_Angeles",
        "type":"clientInfo"
    }
],
"channelData":{
    "eventType":"editMessage",
    "tenant":{"id":"528dbe3f-15e0-4e37-84a1-00cc305847dd"}
},
"locale":"en-US",
"localTimezone":"America/Los_Angeles"
} 
```

```http
PUT {Service URL of your agent}/v3/conversations/{conversationId}/activities/{activityId}
```

```json
{
  "type": "message",
  "text": "This message has been updated"
}
```

### Send a message

To send a text message, specify the string you want to send as an activity. In the agent's activity handler, use the turn context object's `context.SendAsync(...)` method to send a single message response. Use the object's `multiple context.SendAsync(...) calls` method to send multiple responses.

The following code shows an example of sending a message when a user is added to a conversation:

::: zone pivot="teams-sdk-csharp"

- [SDK reference](/microsoftteams/platform/teams-sdk/essentials/sending-messages/overview)

- [Sample code reference](https://github.com/OfficeDev/Microsoft-Teams-Samples/blob/main/samples/TeamsSDK/Archived/bot-teams-authentication/csharp/Bots/TeamsBot.cs#L29)

# [C# SDK v2.1](#tab/dotnet-v2-1)

```csharp
teams.OnMembersAdded(async (context, cancellationToken) =>
{
    foreach (var member in context.Activity.MembersAdded)
    {
        if (member.Id != context.Activity.Recipient.Id)
        {
            await context.SendAsync("Hello and welcome!", cancellationToken);
        }
    }
});
```

# [C# SDK<2.1(legacy)](#tab/dotnet-legacy)

```csharp
app.OnMembersAdded(async context =>
{
    foreach (var member in context.Activity.MembersAdded)
    {
        if (member.Id != context.Activity.Recipient.Id)
        {
            await context.Send("Hello and welcome!");
        }
    }
});
```

::: zone-end

::: zone pivot="teams-sdk-typescript"

- [SDK reference](/microsoftteams/platform/teams-sdk/essentials/sending-messages/overview)
- [Sample code reference](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-quickstart/nodejs)

```typescript
app.on("membersAdded", async ({ activity, send }) => {
  for (const member of activity.membersAdded ?? []) {
    if (member.id !== activity.recipient.id) {
      await send(`Welcome to the team ${member.name}`);
    }
  }
});
```

::: zone-end

::: zone pivot="teams-sdk-python"

- [SDK reference](/microsoftteams/platform/teams-sdk/essentials/sending-messages/overview)
- [Sample code reference](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-quickstart/python)

```python
@app.on_members_added
async def handle_members_added(ctx: ActivityContext):
    for member in ctx.activity.members_added:
        if member.id != ctx.activity.recipient.id:
            await ctx.send(f"Welcome your new team member {member.id}")
```

::: zone-end

```json
{
  "type": "message",
  "from": {
    "id": "28:c9e8c047-2a34-40a1-b28a-b162d5f5327c",
    "name": "Teams TestAgent"
  },
  "conversation": {
    "id": "a:17I0kl8EkpE1O9PH5TWrzrLNwnWWcfrU7QZjKR0WSfOpzbfcAg2IaydGElSo10tVr4C7Fc6GtieTJX663WuJCc1uA83n4CSrHSgGBj5XNYLcVlJAs2ZX8DbYBPck201w-",
    "name": "Convo1"
  },
  "recipient": {
    "id": "29:1XJKJMvc5GBtc2JwZq0oj8tHZmzrQgFmB25ATiQWA85gQtHieVkKilBZ9XHoq9j7Zaqt7CZ-NJWi7me2kHTL3Bw",
    "name": "Megan Bowen"
  },
  "text": "My agent's reply",
  "replyToId": "1632474074231"
}
```

```http
HTTP Request: {Service URL of your agent}/v3/conversations/{conversationId}/activities
```

```json
{
  "type": "message",
  "from": {
    "id": "28:c9e8c047-2a34-40a1-b28a-b162d5f5327c",
    "name": "Teams TestAgent"
  },
  "conversation": {
    "id": "a:17I0kl8EkpE1O9PH5TWrzrLNwnWWcfrU7QZjKR0WSfOpzbfcAg2IaydGElSo10tVr4C7Fc6GtieTJX663WuJCc1uA83n4CSrHSgGBj5XNYLcVlJAs2ZX8DbYBPck201w-",
    "name": "Convo1"
  },
  "recipient": {
    "id": "29:1XJKJMvc5GBtc2JwZq0oj8tHZmzrQgFmB25ATiQWA85gQtHieVkKilBZ9XHoq9j7Zaqt7CZ-NJWi7me2kHTL3Bw",
    "name": "Megan Bowen"
  },
  "text": "My agent's reply"
}
```

> [!NOTE]
>
> - Message splitting occurs when a text message and an attachment are sent in the same activity payload. Teams splits this activity into two separate activities, one with a text message and the other with an attachment. As the activity is split, you do not receive the message ID in response, which is used to [update or delete](~/bots/how-to/update-and-delete-bot-messages.md) the message proactively. It is recommended to send separate activities instead of depending on message splitting.
> - Messages sent can be localized to provide personalization. For more information, see [localize your app](../concepts/build-and-test/apps-localization.md).

Messages sent between users and agents include internal channel data within the message. This data allows the agent to communicate properly on that channel. The Teams SDK allows you to modify the message structure.

### Send a typing indicator

Users expect a timely response to their messages. If your agent takes time to call an external service or execute a query without acknowledging the message, users might send the request again or assume the agent isn't working.

Send a typing indicator to let the user know that your agent received the message and is preparing a response. A typing indicator is an activity with its `type` set to `typing`, rather than a text message. Send the indicator before starting the operation, then send the response when it's ready.

The following examples use a three-second delay to simulate processing and make the typing indicator visible. In your agent, replace the delay with the asynchronous operation that prepares the response.

::: zone pivot="teams-sdk-csharp"

The following example uses C# SDK v2.1:

```csharp
teams.OnMessage(async (context, cancellationToken) =>
{
    await context.TypingAsync(cancellationToken);
    // Example delay only. Replace with your asynchronous operation.
    await Task.Delay(3000, cancellationToken);
    await context.SendAsync("Your request is complete.", cancellationToken);
});
```

::: zone-end

::: zone pivot="teams-sdk-typescript"

```typescript
app.on('message', async ({ send }) => {
  await send({ type: 'typing' });
  // Example delay only. Replace with your asynchronous operation.
  await new Promise((resolve) => setTimeout(resolve, 3000));
  await send('Your request is complete.');
});
```

::: zone-end

::: zone pivot="teams-sdk-python"

```python
import asyncio

from microsoft_teams.api import MessageActivity, TypingActivityInput
from microsoft_teams.apps import ActivityContext

@app.on_message
async def handle_message(ctx: ActivityContext[MessageActivity]):
    await ctx.send(TypingActivityInput())
    # Example delay only. Replace with your asynchronous operation.
    await asyncio.sleep(3)
    await ctx.send("Your request is complete.")
```

::: zone-end

The following JSON shows a typing indicator activity:

```json
{
  "type": "typing"
}
```

To show more detailed progress, such as the steps your agent is working on and their status, see [Plans and steps for Teams agents](../agents-in-teams/integrate-ai/agent-plans.md).

### Receive undelete message activity

When you undelete a message, the agent gets a notification of the undelete message activity.

Undelete activities arrive through the `OnMessageUpdate` handler in Teams SDK 2.1.0.

The following is an example of an undelete message activity notification when a deleted message is restored:

::: zone pivot="teams-sdk-csharp"

# [C# SDK v2.1](#tab/dotnet-v2-1)

```csharp
teams.OnMessageUpdate(async (context, cancellationToken) =>
{
    if (context.Activity.ChannelData?.EventType == "undeleteMessage")
    {
        await context.SendAsync("message is undeleted", cancellationToken);
    }
});
```

> [!NOTE]
> In Teams SDK 2.1, all matching handlers run in sequence. If you already handle `undeleteMessage` in the `OnMessageUpdate` handler shown in [Receive edit message activity](#receive-edit-message-activity), don't register this handler as well, or your agent responds twice.

# [C# SDK<2.1(legacy)](#tab/dotnet-legacy)

```csharp
app.OnMessageUndelete(async context =>
{
    await context.Send("message is undeleted");
});
```

::: zone-end

::: zone pivot="teams-sdk-typescript"

```typescript
app.on("messageUndelete", async ({ activity, send }) => {
  const undeletedMessage = activity.text;
  await send(
    `Previously the message was deleted. After undeleting, the message is now: "${undeletedMessage}"`,
  );
});
```

::: zone-end

```json
{
  "type": "messageUpdate",
  "timestamp": "2022-10-28T17:19:39.4615413Z",
  "localTimestamp": "2022-10-28T10:19:39.4615413-07:00",
  "id": "1666977568748",
  "channelId": "msteams",
  "serviceUrl": "https://smba.trafficmanager.net/amer/",
  "from": {
    "id": "29:1BLjP9j3_TM4mubmQZsYEo7jDyLeLf_YVA9sVPVO7KMAFMjJWB_EUGveb9EVDh9LgoNp9qjnzEBy4kgw83Jf1Kg",
    "name": "Alex Wilber",
    "aadObjectId": "976e4d1e-2108-43ee-a092-46a9507c5606"
  },
  "conversation": {
    "conversationType": "personal",
    "tenantId": "528dbe3f-15e0-4e37-84a1-00cc305847dd",
    "id": "a:1tewuGJ44RkB90tiJNQ_I4q8vyuN5CYA_f-v6f0Vd-Bs3Ce85C73Ah1y8TvyjESsTHWjjgw-gnsuIuCUOWkfOCq6qaUYsk2_-fj93XXXHUMAUzhFFvTnaCU7V4WiMqXQL"
  },
  "recipient": {
    "id": "28:0d469698-ab9d-479a-b0d8-758b6e6b1234",
    "name": "Testbot"
  },
  "entities": [
    {
      "locale": "en-US",
      "country": "US",
      "platform": "Web",
      "timezone": "America/Los_Angeles",
      "type": "clientInfo"
    }
  ],
  "channelData": {
    "eventType": "undeleteMessage",
    "tenant": { "id": "528dbe3f-15e0-4e37-84a1-00cc305847dd" }
  },
  "locale": "en-US",
  "localTimezone": "America/Los_Angeles"
}
```

```http
PUT {Service URL of your agent}/v3/conversations/{conversationId}/activities/{activityId}
```

```json
{
  "type": "message",
  "text": "This message has been updated"
}
```

### Receive soft delete message activity

When you soft delete a message, the agent gets a notification of the soft delete message activity.

Soft delete activities arrive through the `OnMessageDelete` handler in Teams SDK 2.1.0.

The following example shows a soft delete message activity notification when a message is soft deleted:

::: zone pivot="teams-sdk-csharp"

# [C# SDK v2.1](#tab/dotnet-v2-1)

```csharp
teams.OnMessageDelete(async (context, cancellationToken) =>
{
    var eventType = context.Activity.ChannelData?.EventType;
    if (eventType == "softDeleteMessage")
        await context.SendAsync("message is soft deleted", cancellationToken);
});
```

# [C# SDK<2.1(legacy)](#tab/dotnet-legacy)

```csharp
app.OnMessageSoftDelete(async context =>
{
    await context.Send("message is soft deleted");
});
```

::: zone-end

::: zone pivot="teams-sdk-typescript"

```typescript
app.on("messageSoftDelete", async ({ activity, send }) => {
  const messageId = activity.id;
  await send(`The deleted message id is ${messageId}`);
});
```

::: zone-end

```json
{
  "type": "messageDelete",
  "timestamp": "2022-10-28T17:19:43.1612052Z",
  "localTimestamp": "2022-10-28T10:19:43.1612052-07:00",
  "id": "1666977568748",
  "channelId": "msteams",
  "serviceUrl": "https://smba.trafficmanager.net/amer/",
  "from": {
    "id": "29:1BLjP9j3_TM4mubmQZsYEo7jDyLeLf_YVA9sVPVO7KMAFMjJWB_EUGveb9EVDh9LgoNp9qjnzEBy4kgw83Jf1Kg",
    "name": "Alex Wilber",
    "aadObjectId": "976e4d1e-2108-43ee-a092-46a9507c5606"
  },
  "conversation": {
    "conversationType": "personal",
    "tenantId": "528dbe3f-15e0-4e37-84a1-00cc305847dd",
    "id": "a:1tewuGJ44RkB90tiJNQ_I4q8vyuN5CYA_f-v6f0Vd-Bs3Ce85C73Ah1y8TvyjESsTHWjjgw-gnsuIuCUOWkfOCq6qaUYsk2_-fj93XXXHUMAUzhFFvTnaCU7V4WiMqXQL"
  },
  "recipient": {
    "id": "28:0d469698-ab9d-479a-b0d8-758b6e6b1235",
    "name": "Testagent"
  },
  "entities": [
    {
      "locale": "en-US",
      "country": "US",
      "platform": "Web",
      "timezone": "America/Los_Angeles",
      "type": "clientInfo"
    }
  ],
  "channelData": {
    "eventType": "softDeleteMessage",
    "tenant": { "id": "528dbe3f-15e0-4e37-84a1-00cc305847dd" }
  },
  "locale": "en-US",
  "localTimezone": "America/Los_Angeles"
}
```

### Update and delete messages sent from agent

Your agent can dynamically update messages after sending them instead of having them as static snapshots of data. Messages can also be deleted using the Teams SDK `context.Api.Conversations.Activities.DeleteAsync(...)` method.

> [!NOTE]
> An agent can't update or delete messages sent by the user in Microsoft Teams.

#### Update messages

You can use dynamic message updates for scenarios, such as poll updates, modifying available actions after a button press, or any other asynchronous state change.

It is not necessary for the new message to match the original in type. For example, if the original message contains an attachment, the new message can be a simple text message.

::: zone pivot="teams-sdk-csharp"

[Sample code reference](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-quickstart/dotnet)

To update an existing message, pass a new `Activity` object with the existing activity ID to the context.Api.Conversations.Activities.UpdateAsync(...)` method of the `TurnContext` class.

# [C# SDK v2.1](#tab/dotnet-v2-1)

```csharp
teams.OnMessage(async (context, cancellationToken) =>
{
    // Send initial message
    var response = await context.SendAsync("Your Message", cancellationToken);
    var conversationId = context.Activity.Conversation.Id;
    var activityId = response.Id;

    var updatedActivity = new MessageActivityInput().WithText("The new text for the activity");

    await context.Api.Conversations.Activities.UpdateAsync(conversationId, activityId, updatedActivity, cancellationToken);
});
```

# [C# SDK<2.1(legacy)](#tab/dotnet-legacy)

```csharp
app.OnMessage(async context =>
{
    // Send initial message
    var response = await context.Send("Your Message");
    var conversationId = context.Activity.Conversation.Id;
    var activityId = response.Id;

    var updatedActivity = new MessageActivity("The new text for the activity");

    await context.Api.Conversations.Activities.UpdateAsync(conversationId, activityId, updatedActivity);
});
```

::: zone-end

::: zone pivot="teams-sdk-typescript"

- [SDK reference](/javascript/api/teams-sdk-typescript/@microsoft/teams.apps/activitycontext?view=msteams-sdk-ts-latest&preserve-view=true)
- [Sample code reference](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-quickstart/nodejs)

To update an existing message, pass a new `Activity` object with the existing activity ID to the `api.conversations.activities(conversationId).update(...)` method of the activity context object.

```typescript
app.on("message", async ({ activity, api, send }) => {
  // Send initial message
  const response = await send("Your Message");
  const conversationId = activity.conversation.id;
  const activityId = response.id;

  await api.conversations.activities(conversationId).update(activityId, {
    type: "message",
    text: "The new text for the activity",
  });
});
```

::: zone-end

::: zone pivot="teams-sdk-python"

- [SDK reference](/microsoftteams/platform/teams-sdk/essentials/api)
- [Sample code reference](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-quickstart/python)

To update an existing message, pass a new `Activity` object with the existing activity ID to the `ctx.api.conversations.activities(conversation_id).update(...)` method of the `ActivityContext` object.

```python
@app.on_message
async def handle_message(ctx: ActivityContext[MessageActivity]):
    # Send initial message
    response = await ctx.send("Your Message")
    conversation_id = ctx.activity.conversation.id
    activity_id = response.id

    await ctx.api.conversations.activities(conversation_id).update(
        activity_id, MessageActivityInput(text="The new text for the activity")
    )
```

::: zone-end

> [!NOTE]
> You can develop Teams apps in any web-programming technology and call the Teams messaging REST endpoints directly. To do so, you must implement authentication security procedures with your API requests. For more information, see [Teams API client](/microsoftteams/platform/teams-sdk/essentials/api).

To update an existing activity within a conversation, include the `conversationId` and `activityId` in the request endpoint. To complete this scenario, you must cache the activity ID returned by the original post call.

```http
PUT /v3/conversations/{conversationId}/activities/{activityId}
```

| Request | Response |
| --- | --- |
| An `Activity` object. | A `ResourceResponse` object. |

Now that you have updated messages, update the existing card on button selection for incoming activities.

#### Update cards

To update the existing card on button selection, you can use `ReplyToId` of incoming activity.

::: zone pivot="teams-sdk-csharp"

[Sample code reference](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-cards/dotnet)

To update existing card on a button selection, pass a new `Activity` object with updated card and `ReplyToId` as activity ID to the `context.Api.Conversations.Activities.UpdateAsync(...)` method of the `TurnContext` class.

# [C# SDK v2.1](#tab/dotnet-v2-1)

```csharp
teams.OnMessage(async (context, cancellationToken) =>
{
    var conversationId = context.Activity.Conversation.Id;
    var activityId = context.Activity.ReplyToId;

    TeamsAttachment attachment = TeamsAttachment.CreateBuilder()
        .WithAdaptiveCard(JsonSerializer.SerializeToElement(card))
        .Build();
    var updatedActivity = new MessageActivityInput().AddAttachment(attachment);

    await context.Api.Conversations.Activities.UpdateAsync(conversationId, activityId, updatedActivity, cancellationToken);
});
```

# [C# SDK<2.1(legacy)](#tab/dotnet-legacy)

```csharp
app.OnMessage(async context =>
{
    var conversationId = context.Activity.Conversation.Id;
    var activityId = context.Activity.ReplyToId;

    var updatedActivity = new MessageActivity();
    updatedActivity.Attachments.Add(card.ToAttachment());

    await context.Api.Conversations.Activities.UpdateAsync(conversationId, activityId, updatedActivity);
});
```

::: zone-end

::: zone pivot="teams-sdk-typescript"

- [SDK reference](/javascript/api/teams-sdk-typescript/@microsoft/teams.apps/activitycontext?view=msteams-sdk-ts-latest&preserve-view=true)
- [Sample code reference](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-cards/nodejs)

To update existing card on a button selection, pass a new `Activity` object with updated card and `replyToId` as activity ID to the `api.conversations.activities(conversationId).update(...)` method of the activity context object.

```typescript
app.on("message", async ({ activity, api }) => {
  const conversationId = activity.conversation.id;
  const activityId = activity.replyToId;

  await api.conversations.activities(conversationId).update(activityId, {
    type: "message",
    attachments: [card],
  });
});
```

::: zone-end

::: zone pivot="teams-sdk-python"

- [SDK reference](/microsoftteams/platform/teams-sdk/essentials/api)
- [Sample code reference](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-cards/python)

To update existing card on a button selection, pass a new `Activity` object with updated card and `reply_to_id` as activity ID to the `ctx.api.conversations.activities(conversation_id).update(...)` method of the `ActivityContext` object.

```python
@app.on_message
async def handle_update_card(ctx: ActivityContext[MessageActivity]):
    conversation_id = ctx.activity.conversation.id
    activity_id = ctx.activity.reply_to_id

    await ctx.api.conversations.activities(conversation_id).update(
        activity_id, MessageActivityInput().add_card(card)
    )
```

::: zone-end

> [!NOTE]
> You can develop Teams apps in any web programming technology and call the Teams messaging REST endpoints directly. To do this, you must implement authentication security procedures with your API requests. For more information, see [Teams API client](/microsoftteams/platform/teams-sdk/essentials/api).

To update an existing activity within a conversation, include the `conversationId` and `activityId` in the request endpoint. To complete this scenario, you must cache the activity ID returned by the original post call.

```http
PUT /v3/conversations/{conversationId}/activities/{activityId}
```

| Request | Response |
| --- | --- |
| An `activity` object. | A `ResourceResponse` object. |

Now that you have updated cards, you can delete messages using the Teams SDK.

#### Delete messages

In the Teams SDK, every message has its unique activity identifier. Messages can be deleted using the `context.Api.Conversations.Activities.DeleteAsync(...)` method.

::: zone pivot="teams-sdk-csharp"

[Sample code reference](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-quickstart/dotnet)

To delete a message, pass that activity's ID to the `context.Api.Conversations.Activities.DeleteAsync(...)` method of the `TurnContext` class.

# [C# SDK v2.1](#tab/dotnet-v2-1)

```csharp
teams.OnMessage(async (context, cancellationToken) =>
{
    var conversationId = context.Activity.Conversation.Id;

    foreach (var activityId in _list)
    {
        await context.Api.Conversations.Activities.DeleteAsync(conversationId, activityId, cancellationToken);
    }
});
```

# [C# SDK<2.1(legacy)](#tab/dotnet-legacy)

```csharp
app.OnMessage(async context =>
{
    var conversationId = context.Activity.Conversation.Id;

    foreach (var activityId in _list)
    {
        await context.Api.Conversations.Activities.DeleteAsync(conversationId, activityId);
    }
});
```

::: zone-end

::: zone pivot="teams-sdk-typescript"

[Sample code reference](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-quickstart/nodejs)

To delete a message, pass that activity's ID to the `api.conversations.activities(conversationId).delete(...)` method of the activity context object.

```typescript
app.on("message", async ({ activity, api }) => {
  const conversationId = activity.conversation.id;

  for (const activityId of activityIds) {
    await api.conversations.activities(conversationId).delete(activityId);
  }
});
```

::: zone-end

::: zone pivot="teams-sdk-python"

- [SDK reference](/microsoftteams/platform/teams-sdk/essentials/api)
- [Sample code reference](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-quickstart/python)

To delete that message, pass that activity's ID to the `ctx.api.conversations.activities(conversation_id).delete(...)` method of the `ActivityContext` object.

```python
@app.on_message
async def handle_delete(ctx: ActivityContext[MessageActivity]):
    conversation_id = ctx.activity.conversation.id

    for activity_id in _list:
        await ctx.api.conversations.activities(conversation_id).delete(activity_id)
```

::: zone-end

To delete an existing activity within a conversation, include the `conversationId` and `activityId` in the request endpoint.

```http
DELETE /v3/conversations/{conversationId}/activities/{activityId}
```

| **Request and response** | **Description**                                                                                                |
| ------------------------ | -------------------------------------------------------------------------------------------------------------- |
| N/A                      | An HTTP status code indicating the outcome of the operation. Nothing is specified in the body of the response. |

## Quoted replies

Quoted replies let your agent reference a previous message in the conversation. When a user sends a message that quotes another message, your agent receives structured metadata about the quoted content. Your agent can also send messages that quote previous messages.

### Receive quoted replies

::: zone pivot="teams-sdk-csharp"

When a user quotes a message and sends it to your agent, the quoted reply metadata is available on the inbound activity. Use the `GetQuotedMessages` method to access all quoted reply entities.

# [C# SDK v2.1](#tab/dotnet-v2-1)

```csharp
teams.OnMessage(async (context, cancellationToken) =>
{
    var quotes = context.Activity.GetQuotedMessages();

    if (quotes.Count > 0)
    {
        var quote = quotes[0].QuotedReply;
        await context.ReplyAsync(
            $"You quoted message {quote.MessageId} from {quote.SenderName}: \"{quote.Preview}\"", cancellationToken);
    }
});
```

# [C# SDK<2.1(legacy)](#tab/dotnet-legacy)

```csharp
app.OnMessage(async context =>
{
    var quotes = context.Activity.GetQuotedMessages();

    if (quotes.Count > 0)
    {
        var quote = quotes[0].QuotedReply;
        await context.Reply(
            $"You quoted message {quote.MessageId} from {quote.SenderName}: \"{quote.Preview}\"");
    }
});
```

::: zone-end

::: zone pivot="teams-sdk-typescript"

When a user quotes a message and sends it to your agent, the quoted reply metadata is available on the inbound activity. Use the `getQuotedMessages` method to access all quoted reply entities.

```typescript
app.on("message", async ({ activity, reply }) => {
  const quotes = activity.getQuotedMessages();

  if (quotes.length > 0) {
    const quote = quotes[0].quotedReply;
    await reply(
      `You quoted message ${quote.messageId} from ${quote.senderName}: "${quote.preview}"`,
    );
  }
});
```

::: zone-end

::: zone pivot="teams-sdk-python"

When a user quotes a message and sends it to your agent, the quoted reply metadata is available on the inbound activity. Use the `get_quoted_messages` method to access all quoted reply entities.

```python
@app.on_message
async def handle_message(ctx: ActivityContext[MessageActivity]):
    quotes = ctx.activity.get_quoted_messages()

    if quotes:
        quote = quotes[0].quoted_reply
        await ctx.reply(
            f"You quoted message {quote.message_id} from {quote.sender_name}: \"{quote.preview}\""
        )
```

::: zone-end

### Send quoted replies

Automatic quoting requires the incoming activity's `id` to be a plain numeric message ID, as it is for messages, edits, and deletes. If the ID has another format, such as `f:<guid>` on a card action or invoke, the reply is sent without a quote, using the same placement as a context-level send.

To quote from a card action or invoke handler, explicitly quote the message containing the card using its `replyToId` (`reply_to_id` in Python). Use `QuoteAsync()` in C# SDK 2.1 or later (`Quote()` in SDK 2.0), or `quote()` in TypeScript and Python. Quoting and thread placement are separate. See [Use threads in channels and one-on-one agent chats](how-to/conversations/agent-chat-threads.md).

::: zone pivot="teams-sdk-csharp"

When your agent calls `ReplyAsync()` in SDK 2.1 or later (`Reply()` in SDK 2.0), the SDK adds a quoted reply entity referencing the inbound message if its ID meets the requirements above. The reply appears as a quoted reply in Teams.

# [C# SDK v2.1](#tab/dotnet-v2-1)

```csharp
teams.OnMessage(async (context, cancellationToken) =>
{
    // ReplyAsync() automatically quotes the inbound message
    await context.ReplyAsync("Got it!", cancellationToken);
});
```

# [C# SDK<2.1(legacy)](#tab/dotnet-legacy)

```csharp
app.OnMessage(async context =>
{
    // Reply() automatically quotes the inbound message
    await context.Reply("Got it!");
});
```

---

To quote a different message in the same conversation (not the inbound message), use `QuoteAsync()` in SDK 2.1 or later (`Quote()` in SDK 2.0) with the message ID you want to quote.

# [C# SDK v2.1](#tab/dotnet-v2-1)

```csharp
teams.OnMessage(async (context, cancellationToken) =>
{
    // Quote a specific message by its ID
    var parentMessageId = "1772050244572";
    await context.QuoteAsync(parentMessageId, "Referencing an earlier message", cancellationToken);
});
```

# [C# SDK<2.1(legacy)](#tab/dotnet-legacy)

```csharp
app.OnMessage(async context =>
{
    // Quote a specific message by its ID
    var parentMessageId = "1772050244572";
    await context.Quote(parentMessageId, "Referencing an earlier message");
});
```

::: zone-end

::: zone pivot="teams-sdk-typescript"

When your agent calls `reply()`, the SDK adds a quoted reply entity referencing the inbound message if its ID meets the requirements above. The reply appears as a quoted reply in Teams.

```typescript
app.on("message", async ({ reply }) => {
  // reply() automatically quotes the inbound message
  await reply("Got it!");
});
```

To quote a different message in the same conversation (not the inbound message), use the `quote()` method with the message ID you want to quote.

```typescript
app.on("message", async ({ quote }) => {
  // Quote a specific message by its ID
  const parentMessageId = "1772050244572";
  await quote(parentMessageId, "Referencing an earlier message");
});
```

::: zone-end

::: zone pivot="teams-sdk-python"

When your agent calls `reply()`, the SDK adds a quoted reply entity referencing the inbound message if its ID meets the requirements above. The reply appears as a quoted reply in Teams.

```python
@app.on_message
async def handle_message(ctx: ActivityContext[MessageActivity]):
    # reply() automatically quotes the inbound message
    await ctx.reply("Got it!")
```

To quote a different message in the same conversation (not the inbound message), use the `quote()` method with the message ID you want to quote.

```python
@app.on_message
async def handle_message(ctx: ActivityContext[MessageActivity]):
    # Quote a specific message by its ID
    parent_message_id = "1772050244572"
    await ctx.quote(parent_message_id, "Referencing an earlier message")
```

::: zone-end

### Build quoted replies for proactively sending messages

::: zone pivot="teams-sdk-csharp"

For proactive scenarios (using `teams.SendAsync()`) or when quoting multiple messages, use the `AddQuote()` method on a message activity. Pass the message ID and an optional response text.

# [C# SDK v2.1](#tab/dotnet-v2-1)

```csharp
var parentMessageId = "1772050244572";
var firstMessageId = "1772050244573";
var secondMessageId = "1772050244574";

// Single quote with response below it
var msg = new MessageActivityInput()
    .WithText("Here is my response")
    .AddQuote(parentMessageId);
await teams.SendAsync(conversationId, msg, cancellationToken: cancellationToken);

// Multiple quotes with interleaved responses
msg = new MessageActivityInput()
    .WithText("response to first")
    .AddQuote(firstMessageId)
    .AddQuote(secondMessageId, "response to second");
await teams.SendAsync(conversationId, msg, cancellationToken: cancellationToken);

// Grouped quotes — omit response to group quotes together
msg = new MessageActivityInput()
    .WithText("see below for previous messages")
    .AddQuote(firstMessageId)
    .AddQuote(secondMessageId, "response to both");
await teams.SendAsync(conversationId, msg, cancellationToken: cancellationToken);
```

# [C# SDK<2.1(legacy)](#tab/dotnet-legacy)

```csharp
var parentMessageId = "1772050244572";
var firstMessageId = "1772050244573";
var secondMessageId = "1772050244574";

// Single quote with response below it
var msg = new MessageActivity()
    .AddQuote(parentMessageId, "Here is my response");
await app.Send(conversationId, msg);

// Multiple quotes with interleaved responses
msg = new MessageActivity()
    .AddQuote(firstMessageId, "response to first")
    .AddQuote(secondMessageId, "response to second");
await app.Send(conversationId, msg);

// Grouped quotes — omit response to group quotes together
msg = new MessageActivity("see below for previous messages")
    .AddQuote(firstMessageId)
    .AddQuote(secondMessageId, "response to both");
await app.Send(conversationId, msg);
```

::: zone-end

::: zone pivot="teams-sdk-typescript"

For proactive scenarios (using `app.send()`) or when quoting multiple messages, use the `addQuote()` method on a message activity. Pass the message ID and an optional response text.

```typescript
import { MessageActivity } from "@microsoft/teams.api";

const parentMessageId = "1772050244572";
const firstMessageId = "1772050244573";
const secondMessageId = "1772050244574";

// Single quote with response below it
let msg = new MessageActivity().addQuote(
  parentMessageId,
  "Here is my response",
);
await app.send(conversationId, msg);

// Multiple quotes with interleaved responses
msg = new MessageActivity()
  .addQuote(firstMessageId, "response to first")
  .addQuote(secondMessageId, "response to second");
await app.send(conversationId, msg);

// Grouped quotes — omit response to group quotes together
msg = new MessageActivity("see below for previous messages")
  .addQuote(firstMessageId)
  .addQuote(secondMessageId, "response to both");
await app.send(conversationId, msg);
```

::: zone-end

::: zone pivot="teams-sdk-python"

For proactive scenarios (using `app.send()`) or when quoting multiple messages, use the `add_quote()` method on a message activity. Pass the message ID and an optional response text.

```python
from microsoft_teams.api.activities.message import MessageActivityInput

parent_message_id = "1772050244572"
first_message_id = "1772050244573"
second_message_id = "1772050244574"

# Single quote with response below it
msg = (MessageActivityInput()
    .add_quote(parent_message_id, "Here is my response"))
await app.send(conversation_id, msg)

# Multiple quotes with interleaved responses
msg = (MessageActivityInput()
    .add_quote(first_message_id, "response to first")
    .add_quote(second_message_id, "response to second"))
await app.send(conversation_id, msg)

# Grouped quotes — omit response to group quotes together
msg = (MessageActivityInput(text="see below for previous messages")
    .add_quote(first_message_id)
    .add_quote(second_message_id, "response to both"))
await app.send(conversation_id, msg)
```

::: zone-end

## Teams channel data

The `channelData` object contains Teams-specific information and is a definitive source for team and channel IDs. Optionally, you can cache and use these IDs as keys for local storage. The `App` in the SDK pulls out important information from the `channelData` object to make it accessible. However, you can always access the original data from the activity context object.

The `channelData` object isn't included in messages in personal conversations, as these take place outside of a channel.

A typical `channelData` object in an activity sent to your agent contains the following information:

- `eventType`: Teams event type passed only in cases of channel modification events.
- `tenant.id`: Microsoft Entra tenant ID passed in all contexts.
- `team`: Passed only in channel contexts, not in personal chat.
  - `id`: GUID for the channel.
  - `name`: Name of the team passed only in cases of team rename events.
- `channel`: Passed only in channel contexts, when the agent is mentioned or for events in channels in teams, where the agent is added.
  - `id`: GUID for the channel.
  - `name`: Channel name passed only in cases of channel modification events.
- `channelData.teamsTeamId`: Deprecated. This property is only included for backward compatibility.
- `channelData.teamsChannelId`: Deprecated. This property is only included for backward compatibility.
- `convertedFromConversation.id`: In membership update and installation scenarios, avoid sending welcome messages if this property is present.
- `settings.backgroundInstall`: When `true` in an installation activity, indicates that Teams installed the agent automatically.
- `app`: Available in one-on-one (personal-app) conversations. Contains the app ID and the installed manifest version of the app associated with the activity. In some scenarios, `channelData.app` may not be provided, such as when the agent isn't installed for the user or when multiple apps map to a single bot ID. Your agent must handle the case where this field is absent.
  - `id`: The app ID.
  - `version`: The manifest version of the installed app.

### Example channelData object

The following code shows an example of channelData object (channelCreated event):

```json
"channelData": {
    "eventType": "channelCreated",
    "tenant": {
        "id": "72f988bf-86f1-41af-91ab-2d7cd011db47"
    },
    "channel": {
        "id": "19:693ecdb923ac4458a5c23661b505fc84@thread.skype",
        "name": "My New Channel"
    },
    "team": {
        "id": "19:693ecdb923ac4458a5c23661b505fc84@thread.skype"
    }
}
```

## Status codes from agent conversational APIs

Ensure to handle these errors appropriately in your Teams app. The following table lists the error codes and the descriptions under which the errors are generated:

| Status code | Error code and message values | Description | Retry request | Developer action |
| ---------------- | ----------------- | ----------------- | ---------------- | ---------------- |
| 400 | **Code**: `Bad Argument` <br/> **Message**: *scenario specific | Invalid request payload provided by the agent. See error message for specific details. | No | Reevaluate request payload for errors. Check returned error message for details. |
| 401 | **Code**: `BotNotRegistered` <br/> **Message**: No registration found for this agent. | The registration for this agent wasn't found. | No | Verify the agent ID and password. Ensure the bot ID (Microsoft Entra ID) is registered in the Teams Developer Portal or via Azure bot channel registration in Azure with 'Teams' channel enabled. |
| 403 | **Code**: `BotDisabledByAdmin` <br/> **Message**: The tenant admin disabled this agent | Admin blocked interactions between user and the agent app. Admin needs to allow the app for the user inside of app policies. For more information, see [app policies](/microsoftteams/app-policies). | No | Stop posting to conversation until interaction with agent is explicitly initiated by a user in the conversation indicating that the agent is no longer blocked. |
| 403 | **Code**: `BotNotInConversationRoster` <br/> **Message**: The agent isn't part of the conversation roster. | The agent isn't part of the conversation. App needs to be reinstalled in conversation. | No | Before attempting to send another conversation request, wait for an [`installationUpdate`](agent-activity-handler-reference.md#install-update-event) event, which indicates that the agent is added again. |
| 403 | **Code**: `ConversationBlockedByUser` <br/> **Message**: User blocked the conversation with the agent. | User blocked the agent in personal chat or a channel through moderation settings. | No | Delete the conversation from cache. Stop attempting to post to conversations until interaction with agent is explicitly initiated by a user in the conversation, indicating that the agent is no longer blocked. |
| 403 | **Code**: `ForbiddenOperationException` <br/> **Message**: Agent isn't installed in user's personal scope | Proactive message is sent by an agent, which isn't installed in a personal scope. | No | Before attempting to send another conversation request, install the app in personal scope. |
| 403 | **Code**: `InvalidBotApiHost` <br/> **Message**: Invalid agent api host. For GCC tenants, call `https://smba.infra.gcc.teams.microsoft.com`. | The agent called the public API endpoint for a conversation that belongs to a GCC tenant. | No | Update the service URL for the conversation to `https://smba.infra.gcc.teams.microsoft.com` and retry the request. |
| 403 | **Code**: `NotEnoughPermissions` <br/> **Message**: *scenario specific | Agent doesn't have required permissions to perform the requested action. | No | Determine the required action from the error message. |
| 404 | **Code**: `ActivityNotFoundInConversation` <br/> **Message**: Conversation not found. | The message ID provided couldn't be found in the conversation. Message doesn't exist or it is deleted. | No | Check if message ID sent is an expected value. Remove the ID if it was cached. |
| 404 | **Code**: `ConversationNotFound` <br/> **Message**: Conversation not found. | Conversation wasn't found as it doesn't exist or is deleted. | No | Check if conversation ID sent is an expected value. Remove the ID if it was cached. |
| 412 | **Code**: `PreconditionFailed` <br/> **Message**: Precondition failed, please try again. | A precondition failed on one of our dependencies due to multiple concurrent operations on the same conversation. | Yes | Retry with exponential backoff. |
| 413 | **Code**: `MessageSizeTooBig` <br/> **Message**: Message size too large. | The size of the incoming request was too large. For more information, see [format your agent messages](/microsoftteams/platform/bots/how-to/format-your-bot-messages). | No | Reduce the payload size. |
| 429 | **Code**: `Throttled` <br/> **Message**: Too many requests. Also returns when to retry after. | Too many requests sent by the agent. For more information, see [rate limit](/microsoftteams/platform/bots/how-to/rate-limit). | Yes | Retry using `Retry-After` header to determine backoff time. |
| 500 | **Code**: `ServiceError` <br/> **Message**: *various | Internal server error. | No | Report the issue in [Teams SDK repository](../developer-support-feedback.md#get-help-and-share-feedback). |
| 502 | **Code**: `ServiceError` <br/> **Message**: *various | Service dependency issue. | Yes | Retry with exponential backoff. If the issue persists, report the issue in [Teams SDK repository](../developer-support-feedback.md#get-help-and-share-feedback). |
| 503 | | Service is unavailable. | Yes | Retry with exponential backoff. If the issue persists, report the issue in [Teams SDK repository](../developer-support-feedback.md#get-help-and-share-feedback). |
| 504 | | Gateway Timeout. | Yes | Retry with exponential backoff. If the issue persists, report the issue in [Teams SDK repository](../developer-support-feedback.md#get-help-and-share-feedback). |

### Status codes retry guidance

The general retry guidance for each status code is listed in the following table, agent must avoid retrying status codes that aren't specified:

| Status code | Retry strategy |
| ---------------- | ----------------- |
| 403 | Retry by calling the GCC API `https://smba.infra.gcc.teams.microsoft.com` for `InvalidBotApiHost`. |
| 412 | Retry using exponential backoff. |
| 429 | Retry using `Retry-After` header to determine the wait time in seconds and in between requests, if available. Otherwise, retry using exponential backoff with thread ID, if possible. |
| 502 | Retry using exponential backoff. |
| 503 | Retry using exponential backoff. |
| 504 | Retry using exponential backoff. |

## Request headers of the agent

The current outgoing requests to the agent don't contain in the header or URL any information that helps agents route the traffic without unpacking the entire payload. The activities are sent to the agent through a URL similar to https://<your_domain>/api/messages. Requests are received to show the conversation ID and tenant ID in the headers.

### Request header fields

Two non-standard request header fields are added to all the requests sent to agents, for both asynchronous flow and synchronous flow. The following table provides the request header fields and their values:

| Field key | Value |
| ---------------- | ----------------- |
| x-ms-conversation-id | The conversation ID corresponding to the request activity if applicable and confirmed or verified. |
| x-ms-tenant-id | The tenant ID corresponding to the conversation in the request activity. |

If the tenant or conversation ID isn't present in the activity or wasn't validated on the service side, the value is empty.

:::image type="content" source="../assets/images/bots/requestheaderfields.png" alt-text="Image shows header fields.":::

### Receive only at-mentioned messages

To enable your agents to get only those channel or chat messages where your agent is @mentioned, you must filter the messages. Use the following code snippet to enable your agent to receive only those messages where it's @mentioned:

# [C# SDK v2.1](#tab/dotnet-v2-1)

```csharp
teams.OnMessage(async (context, cancellationToken) =>
{
    if (!context.Activity.GetMentions().Any(mention => mention.Mentioned.Id.Equals(context.Activity.Recipient.Id, StringComparison.OrdinalIgnoreCase)))
    {
        return;
    }

    await context.SendAsync("Using RSC the agent can receive messages across channels or chats in team without being @mentioned.", cancellationToken);
});
```

# [C# SDK<2.1(legacy)](#tab/dotnet-legacy)

```csharp
app.OnMessage(async context =>
{
    if (!context.Activity.GetMentions().Any(mention => mention.Mentioned.Id.Equals(context.Activity.Recipient.Id, StringComparison.OrdinalIgnoreCase)))
    {
        return;
    }

    await context.Send("Using RSC the agent can receive messages across channels or chats in team without being @mentioned.");
});
```

---

If you want your agent to receive all messages, then you don't need to filter the @mention messages.

## Next step

[Channel and group chat conversations with an agent](how-to/conversations/channel-and-group-conversations.md)

## See also

- [Conversation events in your Teams agent](agent-activity-handler-reference.md)
