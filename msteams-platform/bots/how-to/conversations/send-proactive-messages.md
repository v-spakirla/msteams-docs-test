---
title: Send proactive messages
description: Learn how to send proactive messages with your Teams agent using the Teams SDK.
ms.topic: article
ms.owner: nickwalk
ms.author: nickwalk
ms.localizationpriority: high
ms.date: 12/15/2026
zone_pivot_groups: teams-sdk-languages
---

# Proactive messages

A proactive message is any message sent by an agent that isn't in response to a request from a user. This message can include content, such as:

- Welcome messages
- Notifications
- Scheduled messages

To send a proactive message to a user, a group chat, or a team, your agent must have the requisite access to send the message. For a group chat or team, the app that contains your agent must be first installed in that location.

You can [proactively install your app using Microsoft Graph](#proactively-install-your-app-using-graph) in a team, if necessary, or use a [custom app policy](/microsoftteams/teams-custom-app-policies-and-settings) to install an app in your teams and for users in your organization. For certain scenarios, you must proactively install your app using Graph. For a user to receive proactive messages, install the app for the user or make the user a part of a team in which the app is installed.

Sending a proactive message is different from sending a regular message. Use the Teams SDK app-level send method outside an activity handler to send to an existing `conversationId`. If you don't have a conversation ID, first create the conversation or capture the ID from an incoming activity. Store the destination's service URL with the ID for later sends; service URL routing depends on the SDK language and version. You can't create a new group chat or a new channel in a team with proactive messaging.

To send a proactive message, follow these steps:

1. [Get the Microsoft Entra user ID, user ID, team ID, or channel ID](#get-the-user-aad-id-user-id-team-id-or-channel-id), if necessary.
1. [Create the conversation](#create-the-conversation), if necessary.
1. [Get the conversation ID](#get-the-conversation-id).
1. [Send the message](#send-the-message).

The code snippets in the [samples](#samples) section capture a personal conversation's destination when your app is installed and use it to send a proactive message later. For complete sample applications, see [code samples](#code-samples). To use proactive messages effectively, see [best practices for proactive messaging](#best-practices-for-proactive-messaging).

<a name='get-the-user-aad-id-user-id-team-id-or-channel-id'></a>
<a name='get-the-user-id-team-id-or-channel-id'></a>

## Get the Microsoft Entra user ID, user ID, team ID, or channel ID

You can create a new conversation with a user or a conversation thread in a channel and you must have the correct ID. You can receive or retrieve this ID using any of the following ways:

- When your app is installed in a particular context, you receive an `installationUpdate` activity with `action` set to `add`.
- When members are added to a context where your app is installed, a `conversationUpdate` activity contains `membersAdded`. For the Teams SDK handlers for these events, see [Teams agent events and activity handlers](~/bots/agent-activity-handler-reference.md).
- Every event that the agent receives contains the required information, which you can get from the agent context (activity context).
- You can retrieve the [list of channels](~/bots/how-to/get-teams-context.md) in a team where your app is installed.
- You can retrieve the [list of members](~/bots/how-to/get-teams-context.md) of a team where your app is installed.

Regardless of how you get the information, store the `tenantId` and then store either the `userId`, or `channelId` to create a new conversation. You can also use the `teamId` to create a new conversation thread in the general or default channel of a team. Ensure that the agent is installed in the team before you can send a proactive message to a channel.

- The `aadObjectId` is unique to the user and can be retrieved using the [Microsoft Graph API](/graph/api/user-list) to create a new conversation in personal chat. Ensure that the agent is installed in the personal scope before you can send a proactive message. If the agent isn't installed in a personal scope when sending a proactive message using the `aadObjectId`, the service returns a `403` error with a `ForbiddenOperationException` message.

- The `userId` is unique to your agent ID and a particular user. You can't reuse the `userId` between agents.

- The `channelId` is global.

Create the conversation, after you have the user or channel information.

> [!NOTE]
> In personal scope, you can address proactive messages using the user's Microsoft Entra ID object ID. Email addresses and User Principal Names (UPNs) can't be used to address proactive messages in any scope.

## Create the conversation

You can create the conversation if it doesn't exist or if you don't know the `conversationId`. Create the conversation only once, and store the resulting `conversationId` for future proactive messages.

To create a personal conversation, you need an `aadObjectId` or `userId`, `tenantId`, and `serviceUrl`. Use the Teams SDK [API client](../../../concepts/sdk-teams-api-client.md) to create the conversation, then store the returned conversation ID. Sending to an existing conversation ID is a separate operation.

> [!NOTE]
> In a REST conversation-creation request, set `members[].id` to the user's `aadObjectId` or Teams `userId`. When you use an SDK request model, set the corresponding member account ID, not the conversation ID.

For `serviceUrl`, use the value from an incoming activity triggering the flow or one of the global service URLs. If the `serviceUrl` isn't available from an incoming activity triggering the proactive scenario, use the following global URL endpoints:

- Public: `https://smba.trafficmanager.net/teams/`
- GCC: `https://smba.infra.gcc.teams.microsoft.com/teams`
- GCC High: `https://smba.infra.gov.teams.microsoft.us/teams`
- DoD: `https://smba.infra.dod.teams.microsoft.us/teams`

> [!WARNING]
>
> - These URLs are for proactive messages only. Avoid hardcoding them. Instead, store `serviceUrl` from the incoming activity with the conversation ID. If it's unavailable, use global URLs based on region and cloud.
> - For replies to messages, use `serviceUrl` from the incoming activity. In Teams SDK for .NET, read `context.Activity.ServiceUrl`. For more information, see [CoreActivity.ServiceUrl](/dotnet/api/microsoft.teams.core.schema.coreactivity.serviceurl?view=msteams-sdk-dotnet-latest&preserve-view=true).

You can get the conversation when the app is installed for the first time. After the conversation is created, [get the conversation ID](#get-the-conversation-id). The `conversationId` is available in the conversation update events.

The conversation ID is unique for each agent within a specific channel, even in a multitenant environment. Use the conversation ID to address the intended conversation.

If you don't have the `conversationId`, you can [proactively install your app using Graph](#proactively-install-your-app-using-graph) to get the `conversationId`.

## Get the conversation ID

Teams SDK app-level send methods accept a conversation ID. Get this ID from the conversation-creation response or from an incoming activity in the target context. Store the ID and the activity's service URL for later sends. Keep tenant and user identifiers with your destination records when you need them for lookup or conversation creation; they aren't separate required arguments to every send call.

After you get the appropriate address information, you can send your message.

## Send the message

Use the app-level send method with the stored conversation ID and your message. Conversation-creation parameters aren't required to send to an existing destination.

The examples in this article send using the installed app's identity; they don't require an `AgenticIdentity`. Sending as an Agentic User is a separate scenario that requires an agentic identity scope. For more information, see [Proactive messaging as an Agentic User](../../../concepts/agentic-identity/receiving-sending-messages.md#proactive-messaging).

::: zone pivot="teams-sdk-csharp"

Use `teams.SendAsync(conversationId, message, serviceUrl: serviceUrl)` and pass the stored service URL for destination-specific routing. For more information, see [TeamsBotApplication.SendAsync](/dotnet/api/microsoft.teams.apps.teamsbotapplication.sendasync?view=msteams-sdk-dotnet-latest&preserve-view=true).

::: zone-end

<a name="per-call-service-urls-in-typescript"></a>

::: zone pivot="teams-sdk-typescript"

For `@microsoft/teams.apps` 2.2.2, use `app.send(conversationId, message)` on an app configured for the destination. This release's `AppSendOptions` supports `agenticIdentity`, but not a per-call `serviceUrl`; set `serviceUrl` in the app configuration and use a separate app instance for a different URL. For more information, see [App](/javascript/api/teams-sdk-typescript/@microsoft/teams.apps/app?view=msteams-sdk-ts-latest&preserve-view=true) and [AppOptions](/javascript/api/teams-sdk-typescript/@microsoft/teams.apps/appoptions?view=msteams-sdk-ts-latest&preserve-view=true).

::: zone-end

::: zone pivot="teams-sdk-python"

Use `app.send(conversation_id, message, service_url=service_url)` and pass the stored service URL for destination-specific routing. For more information, see the [Teams SDK for Python reference](/python/api/msteams-sdk-python/).

::: zone-end

Don't assume that a previous activity configured the destination. See the [samples](#samples) section or the complete applications in [code samples](#code-samples).

To continue an existing discussion in a channel or in a chat that supports threading, send a reply in that discussion’s thread. Otherwise, send a new top-level message. For detailed implementation guidance, see [Use threads in channels and one-on-one agent chats](agent-chat-threads.md).

<a name="understand-who-blocked-muted-or-uninstalled-an-agent"></a>

### Handle blocked writes and agent uninstallation

Track agent uninstallation through the Teams SDK installation removal handlers. Teams sends an `installationUpdate` activity with `action` set to `remove` when the agent is uninstalled.

| Language | Teams SDK handler |
| --- | --- |
| C# | `OnUnInstall` |
| TypeScript | `app.on('install.remove', handler)` |
| Python | `@app.on_install_remove` |

Use the installation removal activity to update your stored installation state for the affected conversation. For more information, see [Teams agent events and activity handlers](~/bots/agent-activity-handler-reference.md).

When you send a proactive message from the agent to the user, a `403` response with `subCode: MessageWritesBlocked` indicates that the write is blocked and the message wasn't delivered. This response doesn't uniquely identify uninstallation or establish whether the user muted the conversation. The Teams SDK doesn't provide a documented API to detect a user's mute status.

To report failed sends, correlate the error with the user and conversation identifiers in your stored destination record. The following error response doesn't include the user's identity.

The following example shows a `403` response for a blocked write:

```http
HTTP/1.1 403 Forbidden
Cache-Control: no-store, must-revalidate, no-cache
Pragma: no-cache
Content-Length: 196
Content-Type: application/json; charset=utf-8
Server: Microsoft-HTTPAPI/2.0
Strict-Transport-Security: max-age=31536000; includeSubDomains
MS-CV: NXZpLk030UGsuHjPdwyhLw.5.0
ContextId: tcid=0,server=msgapi-canary-eus2-0,cv=NXZpLk030UGsuHjPdwyhLw.5.0
Date: Tue, 29 Mar 2022 17:34:33 GMT

{"errorCode":209,"message":"{\n  \"subCode\": \"MessageWritesBlocked\",\n  \"details\": \"Thread is blocked from message writes.\",\n  \"errorCode\": null,\n  \"errorSubCode\": null\n}"}
```

## Best practices for proactive messaging

Sending proactive messages to the users is an effective way to communicate with your users. However, from the user's perspective, the message appears unprompted. A welcome message may be the user's first interaction with your app. It's important to use this functionality and provide the complete information to the user to understand the purpose of this message.

### Welcome messages

When proactive messaging is used to send a welcome message to a user, the user might not know why they're receiving it. This may be the user's first interaction with your app, so it's an opportunity to create a good first impression. A good user experience ensures better adoption of the app. Poor welcome messages can lead the users to block your app. Write a clear welcome message and iterate on the welcome message if it isn't having the desired effect.

A good welcome message can include the following information:

- Reason for the message - It must be clear to the user why they're receiving the message. If you send a welcome message after your agent is installed in a team or group chat, post it in the installed conversation rather than sending individual welcome messages to every member. Explain where the agent was installed and who installed it. For more information, see [Send a message on installation](channel-and-group-conversations.md#send-a-message-on-installation).

- Your offer - Users must be able to identify what they can do with your app and what value can you bring to them.

- Next steps - Users should understand the next steps. For example, invite users to try out a command or interact with your app.

An installation event doesn't always represent a first interaction. When `channelData.settings.backgroundInstall` is `true`, store the destination but skip the welcome message and repeated onboarding.

### Notification messages

To send notifications using proactive messaging, ensure your users have a clear path to take common actions based on your notification. If user actions are required in a tab app, use activity feed notifications instead of an agent. Ensure users have a clear understanding of why they've received a notification. Good notification messages include the following items:

- What happened? A clear indication of what happened to cause the notification.

- What was the result? Clearly identify the item that changed and describe the update.

- Who or what triggered it? Who or what took action which caused the notification to be sent.

- What can users do in response? Make it easy for your users to take actions based on your notifications.

- How can users opt out? You must provide a path for users to opt out of more notifications.

To send messages to a large group of users, for example to your organization, proactively install your app using Graph.

To update or delete a proactive message sent by a notification-only agent:

1. Store the activity ID returned by the send operation, the conversation ID, and the destination service URL.

1. Outside an activity handler, use the app-level API client with the stored destination. To update a message, also supply an updated activity containing the replacement message content.

::: zone pivot="teams-sdk-csharp"

Use `teams.ConversationClient.UpdateActivityAsync(conversationId, activityId, updatedActivity, serviceUrl)` to update the message, or `teams.ConversationClient.DeleteActivityAsync(conversationId, activityId, serviceUrl)` to delete it. Pass the stored destination service URL as a `Uri` to route either operation. For more information, see [UpdateActivityAsync](/dotnet/api/microsoft.teams.core.conversationclient.updateactivityasync?view=msteams-sdk-dotnet-latest&preserve-view=true) and [DeleteActivityAsync](/dotnet/api/microsoft.teams.core.conversationclient.deleteactivityasync?view=msteams-sdk-dotnet-latest&preserve-view=true).

::: zone-end

::: zone pivot="teams-sdk-typescript"

Use `app.api.conversations.updateActivity(conversationId, activityId, updatedActivity)` to update the message, or `app.api.conversations.deleteActivity(conversationId, activityId)` to delete it. These methods use the API client's configured service URL, not a per-call URL argument. For `@microsoft/teams.apps` 2.2.2, use an initialized destination-specific app configured with the stored `serviceUrl`, as shown in [Samples](#samples), and call its API client. Don't change the service URL on a client shared across destinations. For more information, see [ConversationClient](/javascript/api/teams-sdk-typescript/@microsoft/teams.api/conversationclient?view=msteams-sdk-ts-latest&preserve-view=true).

::: zone-end

::: zone pivot="teams-sdk-python"

Use `await app.api.conversations.update_activity(conversation_id, activity_id, updated_activity, service_url=service_url)` to update the message, or `await app.api.conversations.delete_activity(conversation_id, activity_id, service_url=service_url)` to delete it. Pass the stored destination URL through the `service_url` keyword argument for either operation. For more information, see the [Teams SDK for Python reference](/python/api/msteams-sdk-python/).

::: zone-end

For more information about app-level API clients, see [Proactive API access](../../../concepts/sdk-teams-api-client.md#proactive-api).

### Scheduled messages

When using proactive messaging to send scheduled messages to users, schedule delivery using the recipient's time zone. This helps ensure that messages are delivered at a relevant time. Scheduled messages include:

- Why is the user receiving the message? Make it easy for your users to understand the reason for which they're receiving the message.

- What can users do next? Users can take the required action based on the message content.

## Proactively install your app using Graph

You can use the Graph API to proactively install your app for your users. Cache the destination from the `installationUpdate` activity with `action` set to `add`, or from a `conversationUpdate` activity your app receives.

You can only install apps that are in your organizational app catalog or the Microsoft Teams Store.

See [install apps for users](/graph/api/userteamwork-post-installedapps) in the Graph documentation and [proactive agent installation and messaging in Teams with Graph](../../../graph-api/proactive-bots-and-messages/graph-proactive-bots-and-messages.md).

### Examples

For Teams SDK applications, configure [agent runtime authentication](../../../agents-in-teams/configure-agent-runtime-authentication.md). Use the SDK conversation-creation APIs:

::: zone pivot="teams-sdk-csharp"

Use [ConversationClient.CreateConversationAsync](/dotnet/api/microsoft.teams.core.conversationclient.createconversationasync?view=msteams-sdk-dotnet-latest&preserve-view=true) with [ConversationParameters](/dotnet/api/microsoft.teams.core.conversationparameters?view=msteams-sdk-dotnet-latest&preserve-view=true).

::: zone-end

::: zone pivot="teams-sdk-typescript"

Use [ConversationClient.create](/javascript/api/teams-sdk-typescript/@microsoft/teams.api/conversationclient?view=msteams-sdk-ts-latest&preserve-view=true) with [CreateConversationParams](/javascript/api/teams-sdk-typescript/@microsoft/teams.api/createconversationparams?view=msteams-sdk-ts-latest&preserve-view=true).

::: zone-end

::: zone pivot="teams-sdk-python"

See the [Teams SDK for Python reference](/python/api/msteams-sdk-python/) and [API client guidance](../../../concepts/sdk-teams-api-client.md).

::: zone-end

For channel-specific destination and thread guidance, see [Channel and group chat conversations](channel-and-group-conversations.md) and [Use threads in channels and one-on-one agent chats](agent-chat-threads.md).

If you call the REST API directly, obtain a [bearer token for the conversation service](/azure/bot-service/rest-api/bot-framework-rest-connector-authentication?view=azure-bot-service-4.0&preserve-view=true&tabs=multitenant). This protocol authentication requirement is separate from using the Teams SDK. The `/v3/conversations` endpoint identifies the REST API version; it doesn't require a particular SDK version.

To update a message through REST, use the destination's `serviceUrl`, the conversation ID, and the activity ID returned by the original send:

```http
PUT {serviceUrl}/v3/conversations/{conversationId}/activities/{activityId}
```

```json
{
  "type": "message",
  "text": "This message has been updated"
}
```

If the call succeeds, the API returns the following response:

```json
{
  "id": "{{activityID}}"
}
```

- `serviceUrl` identifies the destination's conversation service endpoint. Set it to the stored incoming activity URL, not your agent's hosting URL.
- `conversationId` identifies the conversation containing the original message. Set it to the stored destination ID.
- `activityId` identifies the message that you want to update. Set it to the ID returned by the original send.

## Samples

The following examples show destination storage and proactive sends in an initialized Teams SDK app. Use `teams` for your .NET app instance and `app` for TypeScript or Python. Configure [runtime authentication](../../../agents-in-teams/configure-agent-runtime-authentication.md) before running your app.

Call the proactive send function from your application's background worker or scheduler after the installation handler stores the destination. Scheduling infrastructure isn't part of the Teams SDK. Replace the in-memory storage with persistent storage in production. These examples apply to personal installations; store destinations by conversation when your app also supports group chats or teams.

::: zone pivot="teams-sdk-csharp"

- **C# SDK v2.1**

  ```csharp
  using System.Collections.Concurrent;
  using Microsoft.Teams.Apps;

  var conversations = new ConcurrentDictionary<string, (string ConversationId, Uri? ServiceUrl)>();

  teams.OnInstall(async (context, cancellationToken) =>
  {
      var userId = context.Activity.From?.AadObjectId
          ?? throw new InvalidOperationException("The installation activity has no user object ID.");
      var conversationId = context.Activity.Conversation?.Id
          ?? throw new InvalidOperationException("The installation activity has no conversation ID.");
      conversations[userId] = (conversationId, context.Activity.ServiceUrl);
      if (context.Activity.ChannelData?.Settings?.Properties
          .TryGetValue("backgroundInstall", out var backgroundInstall) == true
          && backgroundInstall is System.Text.Json.JsonElement
          {
              ValueKind: System.Text.Json.JsonValueKind.True
          })
      {
          return;
      }

      await context.SendAsync("Thanks for installing. Your notifications will appear here.", cancellationToken);
  });

  async Task SendProactiveAsync(string userId)
  {
      if (!conversations.TryGetValue(userId, out var conversation))
      {
          throw new InvalidOperationException("No stored destination exists for this user.");
      }

      await teams.SendAsync(
          conversation.ConversationId,
          "Your requested reminder is ready.",
          serviceUrl: conversation.ServiceUrl);
  }
  ```

  - `userId` identifies the personal destination in your storage. Pass the stored Microsoft Entra object ID from your background worker.
  - `serviceUrl` routes the send to the stored endpoint. Set it to `context.Activity.ServiceUrl` from the installation activity.
  - `backgroundInstall` distinguishes an automatic installation from user-driven onboarding. Store the destination but skip the welcome message when its value is `true`.

- **C# SDK &lt;2.1 (legacy)**

  This example uses Teams SDK for .NET 2.0.8 and its earlier `Send` method. This version represents service URLs as strings. Use the C# SDK v2.1 example for the `SendAsync` pattern.

  ```csharp
  using System.Collections.Concurrent;
  using Microsoft.Teams.Apps.Activities;

  var conversations = new ConcurrentDictionary<string, (string ConversationId, string? ServiceUrl)>();

  teams.OnInstall(async (context, cancellationToken) =>
  {
      var userId = context.Activity.From?.AadObjectId
          ?? throw new InvalidOperationException("The installation activity has no user object ID.");
      var conversationId = context.Activity.Conversation?.Id
          ?? throw new InvalidOperationException("The installation activity has no conversation ID.");
      conversations[userId] = (conversationId, context.Activity.ServiceUrl);
      if (context.Activity.ChannelData?.Settings?.Properties
          .TryGetValue("backgroundInstall", out var backgroundInstall) == true
          && backgroundInstall is System.Text.Json.JsonElement
          {
              ValueKind: System.Text.Json.JsonValueKind.True
          })
      {
          return;
      }

      await context.Send("Thanks for installing. Your notifications will appear here.", cancellationToken);
  });

  async Task SendProactiveAsync(string userId)
  {
      if (!conversations.TryGetValue(userId, out var conversation))
      {
          throw new InvalidOperationException("No stored destination exists for this user.");
      }

      await teams.Send(
          conversation.ConversationId,
          "Your requested reminder is ready.",
          serviceUrl: conversation.ServiceUrl);
  }
  ```

  - `conversationId` selects the destination saved during installation. Pass this value to the app-level `Send` method from your background worker.
  - `serviceUrl` routes the send to the stored endpoint. Pass the saved string URL for this legacy SDK version.
  - `backgroundInstall` controls whether the welcome message is sent. Skip onboarding when its value is `true`, but retain the destination.

::: zone-end

::: zone pivot="teams-sdk-typescript"

This example targets `@microsoft/teams.apps` 2.2.2. It configures a destination-specific `App` because that release doesn't support `serviceUrl` in per-call send options.

```typescript
import { App } from "@microsoft/teams.apps";

const conversations = new Map<string, {
  conversationId: string;
  serviceUrl: string;
}>();

app.on("install.add", async ({ activity, send }) => {
  const userId = activity.from.aadObjectId;
  if (!userId) {
    throw new Error("The installation activity has no user object ID.");
  }
  const serviceUrl = activity.serviceUrl;
  if (!serviceUrl) {
    throw new Error("The installation activity has no service URL.");
  }
  conversations.set(userId, {
    conversationId: activity.conversation.id,
    serviceUrl,
  });
  if (activity.channelData?.settings?.backgroundInstall === true) {
    return;
  }

  await send("Thanks for installing. Your notifications will appear here.");
});

async function sendProactiveNotification(userId: string) {
  const conversation = conversations.get(userId);
  if (!conversation) {
    throw new Error("No stored destination exists for this user.");
  }

  const sender = new App({
    serviceUrl: conversation.serviceUrl,
  });
  await sender.initialize();
  await sender.send(conversation.conversationId, "Your requested reminder is ready.");
}
```

- `userId` selects the personal destination saved during installation. Pass the user's Microsoft Entra object ID from your background worker.
- `serviceUrl` configures the destination-specific app's conversation service endpoint. Set it to the stored incoming URL rather than changing the URL on an app used for other destinations.
- `backgroundInstall` controls whether the welcome message is sent. Skip onboarding when its value is `true`, but retain the destination.

The sender reads runtime credentials from environment variables, as described in [agent runtime authentication](../../../agents-in-teams/configure-agent-runtime-authentication.md). If your app configures credentials or a sovereign cloud in code, supply the same configuration to the sender. Initialize the sender without starting another HTTP listener. In production, reuse an initialized sender for destinations with the same service URL.

::: zone-end

::: zone pivot="teams-sdk-python"

```python
from microsoft_teams.api import InstalledActivity, MessageActivityInput
from microsoft_teams.apps import ActivityContext

conversations: dict[str, tuple[str, str | None]] = {}

@app.on_install_add
async def handle_install_add(ctx: ActivityContext[InstalledActivity]) -> None:
    user_id = ctx.activity.from_.aad_object_id
    if not user_id:
        raise ValueError("The installation activity has no user object ID.")
    conversations[user_id] = (ctx.activity.conversation.id, ctx.activity.service_url)
    settings = ctx.activity.channel_data.settings if ctx.activity.channel_data else None
    if settings and (settings.model_extra or {}).get("backgroundInstall") is True:
        return

    await ctx.send("Thanks for installing. Your notifications will appear here.")

async def send_proactive_notification(user_id: str) -> None:
    conversation = conversations.get(user_id)
    if not conversation:
        raise ValueError("No stored destination exists for this user.")
    conversation_id, service_url = conversation
    activity = MessageActivityInput(text="Your requested reminder is ready.")
    await app.send(conversation_id, activity, service_url=service_url)
```

- `user_id` selects the personal destination saved during installation. Pass the user's Microsoft Entra object ID from your background worker.
- `service_url` routes the send to the saved endpoint. Set it to the URL captured with the conversation ID.
- `backgroundInstall` is read from the settings model's extra properties. Skip the welcome message when its value is `True`.

::: zone-end

The following REST request creates a personal conversation. Unlike the SDK send examples, this operation obtains a conversation ID before you send further messages. Use a bearer token as described in [Examples](#examples).

```http
POST /v3/conversations
```

```json
{
  "bot": {
    "id": "28:10j12ou0d812-2o1098-c1mjojzldxcj-1098028n ",
    "name": "The Agent"
  },
  "members": [
    {
      "id": "29:012d20j1cjo20211"
    }
  ],
  "channelData": {
    "tenant": {
      "id": "197231joe-1209j01821-012kdjoj"
    }
  }
}
```

You must supply the user ID and the tenant ID. If the call succeeds, the API returns the following response object:

```json
{
  "id": "a:1qhNLqpUtmuI6U35gzjsJn7uRnCkW8NiZALHfN8AMxdbprS1uta2aT-jytfIlsZR3UZeg3TsIONNInBHsdjzj3PtfHuhkxxvS1jZZ61UAbw8fIdXcNSJyTJm7YvHFOgxo"
}
```

- `members[].id` identifies the user who receives the personal conversation. Set it to the user's Teams ID or Microsoft Entra object ID.
- `channelData.tenant.id` identifies the tenant for the personal conversation. Set it to the tenant ID captured from an incoming activity.
- `id` in the response identifies the resulting personal conversation. Store it for later Teams SDK app-level sends.

## Code samples

The following table provides code samples that incorporate basic conversation flow and proactive messaging into a Teams application using the Teams SDK:

| **Sample Name** | **Description** | **.NET** | **Node.js** | **Python** | **Manifest** |
| --------------- | -------------- | -------- | ------------- | -------- | -------- |
| Teams Conversation Basics | This sample app shows how to use different agent conversation events available in Teams SDK v2 for personal and teams scope. | [View](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-quickstart/dotnet/bot-quickstart) | [View](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-quickstart/nodejs/bot-quickstart) | [View](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-quickstart/python/bot-quickstart) | NA |
| Bot Proactive Message | This sample shows how to capture and store a conversation ID from an install activity and use it to send immediate and delayed proactive messages to a user. | [View](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-proactive-message/dotnet/bot-proactive-message) | [View](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-proactive-message/nodejs/bot-proactive-message) | [View](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-proactive-message/python/bot-proactive-message) | NA |

## Next steps

> [!div class="nextstepaction"]
> [Format agent messages](~/bots/how-to/format-your-bot-messages.md)

## See also

* [Channel and group chat conversations with an agent](~/bots/how-to/conversations/channel-and-group-conversations.md)
* [Use threads in channels and one-on-one agent chats](agent-chat-threads.md)
* [Teams API Client](../../../concepts/sdk-teams-api-client.md)
* [Teams SDK reference documentation](/microsoftteams/platform/reference/teams-sdk/)
