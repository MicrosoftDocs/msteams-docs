---
title: Stream Agent Messages
description: Stream agent messages in Microsoft Teams to show real-time informative updates and progressive responses. Learn how to implement streaming with Teams SDK or REST API.
ms.date: 12/04/2026
ms.topic: article
zone_pivot_groups: teams-sdk-languages
---

# Stream agent messages

A Teams agent can provide realtime updates about its status as it prepares a chat response to a user, then stream the response content into the conversation as it's being generated. Using these techniques, agents can clearly acknowledge receipt of user messages, communicate liveness, and maximize overall responsiveness.

::: zone pivot="teams-sdk-csharp"

> [!NOTE]
> Implementing the streaming experience shown here with Teams SDK requires package `Microsoft.Teams.Apps` version 2.1.0 or newer. Agents using older versions of Teams SDK can only use the streaming API in one-on-one conversations between an agent and a user, and informative updates and response generation will render in a legacy experience.

::: zone-end

::: zone pivot="teams-sdk-python"

> [!NOTE]
> Implementing the streaming experience shown here with Teams SDK requires package `microsoft-teams-apps` version 2.0.15 or newer. Agents using older versions of Teams SDK can only use the streaming API in one-on-one conversations between an agent and a user, and informative updates and response generation will render in a legacy experience.

::: zone-end

::: zone pivot="teams-sdk-typescript"

> [!NOTE]
> Implementing the streaming experience shown here with Teams SDK requires package `@microsoft/teams.apps` version 2.0.14 or newer. Agents using older versions of Teams SDK can only use the streaming API in one-on-one conversations between an agent and a user, and informative updates and response generation will render in a legacy experience.

::: zone-end

## User experience

Message streaming consists of two phases: optional informative updates followed by message content streaming.

### Informative updates

Informative updates are short texts that an agent can optionally display while preparing to stream a response to a user message. They're shown directly beneath the chat message to which the agent is responding, not in message bubbles, and are accompanied by an animated icon. Each new update the agent sends replaces the previous one.

:::image type="content" source="../assets/images/bots/stream-informative-update.png" alt-text="Screenshot of an informative update under the user's request." lightbox="../assets/images/bots/stream-informative-update.png":::

Updates don't create notifications or trigger the unread message badge for the conversation. In group chats, channels, and meeting chats, informative updates are displayed to everyone in the conversation.

### Message content streaming

Message content streaming appends chunks of message content into a conversation bubble as an agent emits them.

:::image type="content" source="../assets/images/bots/stream-response-start.png" alt-text="Screenshot of the agent's response as it starts streaming." lightbox="../assets/images/bots/stream-response-start.png":::

Emitting the first content chunk creates the bubble and stops the display of informative updates. The bubble's position in the conversation remains fixed as streamed content is appended, and the bubble animates when the agent signals that streaming is complete.

Streamed messages sent using extended Markdown mode render their formatting progressively to provide a smooth reading experience. See [Format agent messages](how-to/format-your-bot-messages.md) for more information.

## General developer considerations for streaming

An agent can maintain only one open stream per conversation, but can have streams open in multiple conversations concurrently. Message handlers can run concurrently, so serialize turns per conversation or finalize an in-flight stream before starting another stream in the same conversation.

Each informative update text must not be more than 1 kb or 1000 characters.

Once an agent begins emitting streamed content, any further informative updates it emits will not be displayed.

[Extended Markdown mode](how-to/format-your-bot-messages.md) is compatible with message content streaming and enables progressively rendered formatting.

Streams time out 10 minutes after the agent writes the first informative update or content chunk. After that, the service rejects further chunks for that message with a `403 ContentStreamNotAllowed` error and the message `Content stream finished due to exceeded streaming time.` Pacing requests doesn't extend this wall-clock limit.

> [!IMPORTANT]
> An informative update starts the same 10-minute window as a response chunk. If lengthy preparation is required before any output is available, complete that work before opening the stream so that it doesn't consume the streaming window.

Informative updates and message content streaming are intended for responding to specific user messages within the context of the received message's activity handler. They're not supported in [proactive messaging scenarios](how-to/conversations/send-proactive-messages.md).

Some messaging features, such as attachment, AI labels, feedback buttons, and sensitivity labels are only rendered once the agent finishes streaming. For more information, see [attachments](/azure/bot-service/rest-api/bot-framework-rest-connector-add-rich-cards), [AI Content Labels](~/bots/how-to/bot-messages-ai-generated-content.md), and [user feedback controls](~/agents-in-teams/integrate-ai/user-feedback-controls.md).

## Implement streaming with Teams SDK

The stream is exposed on the incoming message activity context. Use the stream object to send informative updates, emit content chunks, and finalize the response when generation is complete. The SDK handles throttling for you, so you can emit chunks as your model produces them without manually pacing each request. In TypeScript and Python, the SDK closes the stream automatically when the handler ends if you haven't closed it explicitly. In C#, you must explicitly close the stream with `writer.FinalizeResponseAsync(finalActivity)`.

::: zone pivot="teams-sdk-csharp"

Use `TeamsStreamingWriter` to write informative updates and stream content from the message context. After appending all content chunks, explicitly close the stream by calling `writer.FinalizeResponseAsync(finalActivity)` with the final message activity. The C# SDK doesn't close the stream automatically when the handler returns. When the streamed response uses richer formatting, set the final message activity's `TextFormat` property to `extendedmarkdown`. Some message features, such as AI labels or cards, are rendered only after the stream closes.

```csharp
teams.OnMessage(async (context, cancellationToken) =>
{
  TeamsStreamingWriter writer = TeamsStreamingWriter.CreateFromContext(context);

  await writer.SendInformativeUpdateAsync("Reviewing the latest project status...", cancellationToken);
  await Task.Delay(1000, cancellationToken);

  var finalActivity = new Activity
  {
    Type = ActivityTypes.Message,
    TextFormat = "extendedmarkdown",
    Text = """
    ## Project status

    - [x] API tests passed
    - [x] Deployment checks completed
    - [ ] Final sign-off pending

    The release is on track for Friday.
    """
  };

  await writer.AppendResponseAsync(finalActivity.Text, cancellationToken);
  await writer.FinalizeResponseAsync(finalActivity);
});
```

The emitted content can include markdown headings, task lists, and emphasis to improve readability while the message streams in. If you include additional message features such as an AI label or card, they render only after the stream is closed.

### Chunk pacing and errors

In SDK 2.1 or later, `TeamsStreamingWriter` accumulates response text and paces streamed sends roughly 500 milliseconds apart. Each `AppendResponseAsync()` call appends its chunk to the buffer, but if less than 500 milliseconds has passed since the previous send, the call returns without sending. Otherwise, it sends the accumulated text inline as part of the awaited call.

There's no trailing timer. A final chunk buffered within that interval is sent by the next eligible `AppendResponseAsync()` call or by `FinalizeResponseAsync()`. Always finalize the response to flush the remaining text. Don't add a delay for each generated token; the streaming path already handles pacing.

`TeamsStreamingWriter` doesn't retry failed sends. In SDK 2.2 or later, it handles streaming timeouts internally, but other streaming errors propagate to the handler.

### Handle a streaming timeout

In SDK 2.2 or later, if a stream exceeds the 10-minute limit, `writer.TimedOut` becomes `true`. The SDK stops sending streamed chunks but continues buffering generated text. Calling `writer.FinalizeResponseAsync()` updates the original message in place with the full buffered text, so the response isn't lost when streaming times out.

### Continue a response beyond 10 minutes

For a long-running response, hand off from streaming to ordinary message updates before the 10-minute window closes. This pattern uses `TeamsStreamingWriter` in SDK 2.2 or later:

1. Track elapsed time from the first informative update or response chunk, not from the start of the handler.
1. Stream normally, then call `writer.FinalizeResponseAsync()` before the limit, for example after nine minutes. Keep track of whether the handoff has occurred separately from the follow-up message ID.
1. Send one follow-up message with `context.SendAsync()` and retain its returned `SendActivityResponse.Id`. Include only text generated after the handoff, because the finalized streamed message already contains the earlier text.
1. Accumulate subsequent text and edit the follow-up message with `context.Api.Conversations.UpdateActivityAsync()`, using the conversation ID and the follow-up message ID. Pace these edits in seconds, for example every three seconds, rather than sending an update for each token.
1. When generation ends, send a final update with all remaining continuation text. If no handoff was needed, finalize the stream instead.

`FinalizeResponseAsync()` doesn't return the finalized message or expose its ID, so this pattern uses a separate follow-up message. `context.SendAsync()` always creates a new activity, even if the supplied activity contains an ID; use `UpdateActivityAsync()` to edit the follow-up.

The response from `context.SendAsync()` and its `Id` can be null. Without a message ID, the continuation can't be edited. Don't send another follow-up merely because the ID is missing.

Ordinary activity updates aren't subject to the streaming time limit, but they remain subject to normal activity throttling. Check `writer.TimedOut` to detect whether the stream exceeded its window before the handoff.

### Start another streamed message

In SDK 2.2 or later, calling `writer.AppendResponseAsync()` after finalizing a stream resets the writer's buffered state and starts a separate message with a new stream ID and a new 10-minute window. It doesn't reopen or extend the finalized message. Use this for a genuinely separate answer, not to extend the streaming window for a single response.

::: zone-end

::: zone pivot="teams-sdk-typescript"

Use the `stream` object on the incoming message activity context to send informative updates and emit content chunks. `stream.update` can be called multiple times with different update text, and `stream.emit` writes a chunk of message content into the active conversation bubble. The SDK handles throttling for you, so you can emit chunks as your model produces them without manually pacing requests. If you don't close the stream explicitly, the SDK finalizes it automatically when the message handler exits.

Use `stream.emit` to write a chunk of content to the stream. Chunks will be rendered into the message as soon as they are received by Teams. After the first call to `stream.emit`, informative updates will no longer be shown and `stream.update` will have no effect.

```typescript
app.on('message', async ({ activity, stream }) => {
  stream.update("Preparing a project status update...");
  await new Promise(resolve => setTimeout(resolve, 1000));

  const summary = [
    '## Project status',
    '',
    '- [x] API tests passed',
    '- [x] Build completed',
    '- [ ] Final sign-off pending',
    '',
    'The rollout is still on track for Friday.'
  ].join('\n');

  // AI labels and cards render only after the stream is closed.
  stream.emit(new MessageActivityInput(summary).withTextFormat('extendedmarkdown'));
});
```

The same pattern works for multi-part responses that stream progressively, using extended Markdown to render headings, lists, and inline emphasis as each chunk arrives.

::: zone-end

::: zone pivot="teams-sdk-python"

Use the `stream` object on the incoming message activity context to send informative updates and emit content chunks. `stream.update` can be called multiple times with different update text, and `stream.emit` writes a chunk of message content into the active conversation bubble. The SDK handles throttling for you, so you can emit chunks as your model produces them without manually pacing requests. If you don't close the stream explicitly, the SDK finalizes it automatically when the message handler exits.

Use `stream.emit` to write a chunk of content to the stream. Chunks will be rendered into the message as soon as they are received by Teams. After the first call to `stream.emit`, informative updates will no longer be shown and `stream.update` will have no effect.

```python
@app.on_message
async def handle_message(ctx: ActivityContext[MessageActivity]):
    ctx.stream.update("Preparing a status update...")
    await asyncio.sleep(1)

    status = """## Project status

- [x] API tests passed
- [x] Build completed
- [ ] Final sign-off pending

The rollout is still on track for Friday.
"""

    # AI labels and cards render only after the stream is closed.
    ctx.stream.emit(MessageActivityInput(text=status).with_text_format("extendedmarkdown"))
```

For a more natural streaming experience, emit a sequence of markdown-formatted text chunks and let Teams progressively render them as they arrive.

```python
@app.on_message
async def handle_message(ctx: ActivityContext[MessageActivity]):
    ctx.stream.update("Starting the *extended* markdown stream...", "markdown")
    await asyncio.sleep(1)

    for message in [
        "### Release summary\n\n- [x] Build complete\n- [x] Tests passed\n",
        "- [ ] Final sign-off pending\n\nThe app is ready to ship once approval is received.\n",
        "**Important:** package validation is still running in the background.",
    ]:
        await asyncio.sleep(0.5)
        ctx.stream.emit(MessageActivityInput(text=message).with_text_format("extendedmarkdown"))
```

::: zone-end

### Informative updates and attachments

> [!NOTE]
> Teams no longer supports stopping a streamed message through stream cancellation. Starting with Teams SDK 2.2, the SDK's stream cancellation APIs are deprecated, and the cancellation property always returns `false`. Don't rely on them to stop generation. To remove an informative update from the UI, [delete the streaming informative message](#delete-a-streaming-informative-message) instead.

::: zone pivot="teams-sdk-csharp"

`writer.SendInformativeUpdateAsync()` throws `InvalidOperationException` if response content has already started.

`writer.Cancelled` is obsolete in SDK 2.2 and later and always returns `false`. Remove any code that depends on it.

`FinalizeResponseAsync()` accepts a final activity containing only attachments. If no streamed message exists, it sends that activity as a new message.

::: zone-end

::: zone pivot="teams-sdk-typescript"

`stream.update()` is ignored after response text has accumulated.

`stream.canceled` and `StreamCancelledError` are deprecated in SDK 2.2 and later. `stream.canceled` always returns `false`. Remove any code that depends on them.

A stream needs response text or an informative update to create its message. If its only output is attachments, `stream.close()` doesn't create a message. Use `send()` to send those attachments instead.

::: zone-end

::: zone pivot="teams-sdk-python"

`ctx.stream.update()` is ignored after response text has accumulated.

`ctx.stream.canceled` is deprecated in SDK 2.2 and later and always returns `False`. `ctx.stream.emit()` no longer raises `StreamCancelledError`. Remove any code that depends on stream cancellation.

A stream needs response text or an informative update to create its message. If its only output is attachments, `ctx.stream.close()` doesn't create a message. Use `ctx.send()` to send those attachments instead.

::: zone-end

### Streaming in threads

The first request for a streamed message follows the context-level message placement rules in [Use threads in channels and one-on-one agent chats](how-to/conversations/agent-chat-threads.md#choose-where-a-message-goes). In a one-on-one chat, a stream responding to an L2 message starts in that thread. A stream responding to L1 starts at the top level. In a channel, the stream starts in the incoming message's thread.

The SDK uses the reply chain route only when the incoming activity supplies the reply chain and containing chat or channel IDs. Without those IDs, it uses the incoming conversation. Only the first request uses the reply chain route. Later chunks use the incoming conversation and the stream ID returned by the first request.

If the first reply chain request returns HTTP `404` in a channel, the SDK retries through the incoming conversation, keeping the stream in the channel thread. It doesn't fall back in a one-on-one chat.

::: zone pivot="teams-sdk-csharp"

Create the writer with `TeamsStreamingWriter.CreateFromContext(context)` to apply this placement. The routing options are internal, so a writer can't otherwise be started in a reply chain.

The first request can be sent by `AppendResponseAsync()`, `SendInformativeUpdateAsync()`, or `FinalizeResponseAsync()`. An error from that request is thrown by the awaited call.

::: zone-end

::: zone pivot="teams-sdk-typescript"

The handler's `stream` already has this placement configured. For a custom activity sender, `IActivitySender.createStream(ref, options)` accepts the experimental `StreamOptions` type with `replyChain: { chatOrChannelId, replyChainId }`. The channel `404` fallback applies only when `ref.conversation.conversationType` is `channel`.

An error from the first chunk is logged rather than thrown by `stream.emit()`.

::: zone-end

::: zone pivot="teams-sdk-python"

The handler's `ctx.stream` already has this placement configured. When constructing an `HttpStream` yourself, pass `StreamOptions(StreamReplyChain(chat_or_channel_id, reply_chain_id))` as `options`. Both option types are experimental.

The first chunk is sent by a background task. An error from that request is raised in that task, not by `ctx.stream.emit()`.

::: zone-end

## Implement streaming via REST API

Despite its name, content streaming does not depend on HTTP streaming or similar technologies. At the HTTP API level, it's implemented as a sequence of requests. Each request either sets a new informative update text to be displayed or updates the contents of the streamed message.

### Open a stream

To begin streaming, send an activity payload to the `/conversations/<conversationId>/activities` endpoint including the following required payload values (in addition to other required values):

- `type`: `typing`
- `replyToId`: The ID of the user message being responded to. Optional in one-on-one conversations, but streaming and informative updates will render in a legacy experience.
- `text`: The first informative update text. If skipping the informative update phase, the first content chunk.
- `entities[0].type`: `streamInfo`
- `entities[0].streamType`: `informative`. If skipping the informative update phase and sending the first content chunk, set to `streaming`.
- `entities[0].streamSequence`: 1

```json
POST /conversations/<conversationId>/activities HTTP/1.1

{
  "type": "typing",
  "serviceurl": "<https://smba.trafficmanager.net/amer/>",
  "channelId": "msteams",
  "from": {
    "id": "<botId>",
    "name": "<BotName>"
  },
  "conversation": {
    "conversationType": "personal",
    "id": "<conversationId>"
  },
  "recipient": {
    "id": "<recipientId>",
    "name": "<recipientName>",
    "aadObjectId": "<recipient aad objecID>"
  },
  "locale": "en-US",
  "replyToId": "<userMessageId>",
  "text": "Searching through documents...",
  "entities":[
    {
      "type": "streaminfo",
      "streamType": "informative",
      "streamSequence": 1
    }
  ]
}
```

The `201 Created` response will include a JSON payload with an `id` property whose value must be used as the `entities.streamId` value in all subsequent requests.

### Send informative updates and message content updates

Once the stream is open, send additional requests using the stream's ID to display informative updates and stream message content. Include the following payload follows:

- `type`: `typing`
- `replyToId`: The ID of the user message being responded to. Optional in one-on-one conversations, but streaming and informative updates will render in a legacy experience.
- `text`: The new informative update text to display, or the entirety of the message content generated to this point
- `entities[0].type`: `streamInfo`
- `entities[0].streamType`: `informative` if setting a new informative update text, `streaming` if updating the message content
- `entities[0].streamSequence`: \<Incremented with each request sent\>

Once you begin sending message content, do not send any further informative updates, as they will not be displayed.

When streaming message content, each request represents a full message update, not just new content to be appended. Accumulate content locally as it is generated and send the entire accumulated value as the payload's `text` with each request. Requests that attempt to change content provided in previous request will result in a `403 ContentStreamNotAllowed` error with the message `Request streamed content should contain the previously streamed content`.

Each streaming request can include additional `entities` values representing message features, but most features will not be rendered in the Teams client until the stream is closed.

The service is rate-limited to 1 per second, per stream. Buffer generated content to throttle requests as necessary.

```json
POST /conversations/<conversationId>/activities HTTP/1.1 
{
  "type": "typing",
  "serviceurl": "https://smba.trafficmanager.net/amer/",
  "channelId": "msteams",
  "from": {
    "id": "<botId>",
    "name": "<BotName>"
  },
  "conversation": {
    "conversationType": "personal",
    "id" : "<conversationId>"
  },
  "recipient": {
    "id": "<recipientId>",
    "name": "<recipientName>",
    "aadObjectId": "<recipient aad objecID>"
  },
  "locale": "en -US",
  "replyToId": "<userMessageId>",
  "text": "Searching through emails...",
  "entities":[
    {
      "type": "streaminfo",
      "streamId": "a-0000l",
      "streamType": "informative",
      "streamSequence": 2
    }
  ],
}
```

### Delete a streaming informative message

If your agent decides that an informative update is no longer needed while it's streaming, delete the streaming message to remove the informative update directly from the Teams UI.

Use the activity ID returned in the `id` property of the initial `201 Created` response. This is the same value used as `streamId` in subsequent streaming requests, not the ID of the user message the agent is responding to.

Send the following request using the conversation's `serviceUrl` and `conversationId`, and a Bot Connector access token:

```http
DELETE {serviceUrl}/v3/conversations/{conversationId}/activities/{activityId}
Authorization: Bearer {bot-connector-token}
```

### Close the stream

Once message generation is complete, close the stream by sending a message activity with the following payload properties:

- `type`: `message`
- `replyToId`: The ID of the user message being responded to. Optional in one-on-one conversations, but streaming and informative updates will render in a legacy experience.
- `text`: The complete message contents
- `entities[0].type`: `streamInfo`
- `entities[0].streamId`: The `id` value obtained from the initial response
- `entities[0.streamType`: `final`

Do not include `entities[0].streamSequence` in the final request payload.

```json
POST /conversations/<conversationId>/activities HTTP/1.1
{
  "type": "message",
  "serviceurl" : "https://smba.trafficmanager.net/amer/ ",
  "channelId": "msteams",
  "from": {
    "id": "<botId>",
    "name": "<BotName>"
  },
  "conversation": {
    "conversationType": "personal",
    "id" : "<conversationId>"
  },
  "recipient": {
    "id" : "recipientId>",
    "name": "<recipientName>",
    "aadObjectId": "<recipient aad objecID>"
  },
  "locale": "en-US",
  "replyToId": "<userMessageId>", // ID of the user's message that the agent is responding to. Required in conversations other than one-on-one chats.
  "text": "A brown fox jumped over the fence.", // (required) first streaming content.
  "entities":[
    {
      "type": "streaminfo",
      "streamId": "a-0000l", // // (required) must be present for any subsequent request after the first chunk.
      "streamType": "final", // (required) final is only allowed for the last message of the streaming.
    }
  ],
}
```

## Response codes

The following are the success and error codes:

### Success codes

| Http status code | Return value | Description |
| --- | --- | --- |
| `201` | `streamId`, this is the same as `activityId` such as `{"id":"1728640934763"}` | The agent returns this value after sending the initial streaming request. </br> For any subsequent streaming requests, the `streamId` is required. |
| `202` | `{}` | Success code for any subsequent streaming requests. |

### Error codes

| Http status code | Error code | Error message | Description |
| --- | --- | --- | --- |
| `202` | `ContentStreamSequenceOrderPreConditionFailed` | `PreCondition failed exception when processing streaming activity.` | Few streaming requests might arrive out of sequence and get dropped. The most recent streaming request, determined by `streamSequence`, is used when requests are received in a disordered manner. Ensure to send each request in a sequential manner. |
| `400` | `BadRequest` | Depending on the scenario, you might encounter various error messages such as `Start streaming activities should include text` | The incoming payload doesn't adhere to or contain the necessary values. |
| `403` | `ContentStreamNotAllowed` | `Content stream is not allowed` | The streaming API feature isn't allowed for the user or agent. |
| `403` | `ContentStreamNotAllowed` | `Content stream is not allowed on an already completed streamed message` | An agent can't continuously stream on a message that has already streamed and completed. |
| `403` | `ContentStreamNotAllowed` | `Content stream finished due to exceeded streaming time.` | The agent exceeded the 10-minute streaming limit, measured from the first informative update or content chunk. |
| `403` | `ContentStreamNotAllowed` | `Message size too large` | The agent sent a message that exceeds the current [message size](~/bots/how-to/format-your-bot-messages.md) restriction. |
| `403` | `ContentStreamNotAllowed` | `Request streamed content should contain the previously streamed content` | The incoming content for the stream message does not contain what has been already streamed. |
| `429` | NA | `API calls quota exceeded` | The number of messages streamed by the agent has exceeded quota. |

## Code sample

| Sample name | Description | Node.js | C# | Python |
| --- | --- | --- | --- | --- |
| Teams SDK streaming sample | This sample shows how to stream agent responses and use extended Markdown formatting in the latest SDKs. | [View](https://github.com/microsoft/teams-sdk/tree/release/v1/js/samples/04.ai-apps/a.teamsChefBot) | [View](https://github.com/microsoft/teams-sdk/tree/release/v1/dotnet/samples) | [View](https://github.com/microsoft/teams.py/tree/main/examples/stream) |
| Streaming + extended Markdown sample | This sample demonstrates progressive rendering of markdown-formatted output while content is still streaming. | [View](https://github.com/microsoft/teams-sdk/tree/release/v1/js/samples/04.ai-apps/a.teamsChefBot) | NA | [View](https://github.com/microsoft/teams-sdk/tree/release/v1/python/samples/04.ai.h.chainedActions.listBot-streaming) |

## See also

- [Format your bot messages](how-to/format-your-bot-messages.md)
- [AI Content Labels](~/bots/how-to/bot-messages-ai-generated-content.md)
- [User feedback controls](~/agents-in-teams/integrate-ai/user-feedback-controls.md)
- [Teams SDK](/microsoftteams/platform/teams-ai-library/welcome)
- [Best practices and features checklist for Teams agents](how-to/teams-conversational-ai/agents-best-practices-features-checklist.md)
