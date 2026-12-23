---
title: Dynamically Guide Users with Suggested Actions
description: Learn how to create and handle suggested actions for your Microsoft Teams bot to help users continue conversations.
ms.topic: how-to
ms.localizationpriority: medium
zone_pivot_groups: teams-sdk-languages
ms.date: 12/23/2026
---

# Dynamically guide users with suggested actions

Suggested actions help users continue conversations with your bot by presenting context-specific next steps in the chat.

:::image type="content" source="~/assets/images/Cards/suggested-actions.png" alt-text="Bot suggested actions." border="false" lightbox="~/assets/images/Cards/suggested-actions.png":::

For guidance on commands that help users start a conversation, see [Create prompt starters](prompt-starters.md).

## Suggested actions

Suggested actions help users with ideas of what to ask next, based on the previous response or conversation. Your agent should offer context-specific suggestions to the user, rather than generic or fixed ones. You can use your agent's large language model (LLM) to generate up to three suggestions along with its responses. Then, you can extract these suggestions and present them as options for the user to choose. You can build the following suggested actions in your agent:

- `imBack`: Set `activity.suggestedActions` to an object containing an `actions` list. Set each card action's `type` to `imBack` to send its value as a chat message when the user selects the button.
- `Action.Compose`: Use `Action.Compose` to prefill the compose box with a message (including tags, @mentions, and rich content like emojis, GIFs, and other semantic objects).
- `Action.Submit`: Use `Action.Submit` for suggested action buttons in agent responses for [slash commands](~/agents-in-teams/agent-slash-commands.md) that trigger server-side logic via an invoke activity (no user-visible chat message).

> [!IMPORTANT]
> The bot can parse up to three actions. Even if you include more than three actions, Teams displays only the first three.

When a user selects a button, it remains visible and accessible on the rich cards. Suggested actions are supported in all scopes:

- `personal`: In one-on-one chats, actions are shown as smart replies, so only the actions from the last message appear.
- `team` and `groupChat`: In group chats and channels, actions are always saved with the message.

# [Personal chat](#tab/pc)

:::image type="content" source="~/assets/images/bots/suggested-action-personal-chat.png" alt-text="Image shows suggested actions in a personal chat in a desktop client." border="false" lightbox="~/assets/images/bots/suggested-action-personal-chat.png":::

# [Group chat](#tab/gc)

:::image type="content" source="~/assets/images/bots/suggested-action-gc.png" alt-text="Image shows suggested actions in a group chat in a desktop client." border="false" lightbox="~/assets/images/bots/suggested-action-gc.png":::

# [Channel](#tab/channel)

:::image type="content" source="~/assets/images/bots/suggested-action-channel.png" alt-text="Image shows suggested actions in a channel in a desktop client." border="false" lightbox="~/assets/images/bots/suggested-action-channel.png":::

---

> [!NOTE]
>
> `SuggestedActions` aren't supported for chat bots with attachments for any conversation type.

Here are some examples that show how to implement and experience suggested actions using `imBack`, `Action.Compose`, and `Action.Submit`:

# [`imBack`](#tab/iamback)

To add suggested actions to a message, set the activity object's `suggestedActions` property to an object containing an `actions` list. Each card action in the list represents a button displayed to the user.

The following is an example to implement suggested actions using `imBack`:

``` json
{
  "type": "message",
  "from": {
    "id": "12345678",
    "name": "sender's name"
  },
  "conversation": {
    "id": "abcd1234",
    "name": "conversation's name"
  },
  "recipient": {
    "id": "1234abcd",
    "name": "recipient's name"
  },
  "text": "What are the tasks for the day.",
  "inputHint": "expectingInput",
  "suggestedActions": {
    "actions": [
      {
        "type": "imBack",
        "title": "Create a new query identifying overdue tasks",
        "value": "Create a new query identifying overdue tasks"
      },
      {
        "type": "imBack",
        "title": "Create a new work item for this feature",
        "value": "Create a new work item for this feature"
      }
    ]
  },
  "replyToId": "5d5cdc723"
}
```

- `type` - Determines how Teams handles the selected button. Set this to `imBack` so selecting the button sends its value as a chat message.
- `value` - Supplies the message text sent by the user. Set this to the task request, such as `Create a new query identifying overdue tasks`, so your agent receives the selected request.

# [`Action.Compose`](#tab/actioncompose)

Use `Action.Compose` to prefill the compose box with a message. The message can include tags, @mentions, emojis, GIFs, and other rich content.

The following code snippet shows an example of implementing `Action.Compose`:

```json
{ 
  Type: “Action.Compose”, 
  Title: “button title”, 
  Value: { 
      type: “Teams.chatMessage”, 
      data: <GraphAPI Chat Message Object> 
  } 
}
```

The pseudocode uses the following values:

- `Type` - Selects the action that prefills the compose box. Set this to `Action.Compose` so selecting the button prepares a message instead of sending it.
- `Value.type` - Identifies the kind of message to compose. Set this to `Teams.chatMessage` so the value describes a Teams chat message.
- `Value.data` - Supplies the content of the composed message. Replace `<GraphAPI Chat Message Object>` with a Microsoft Graph [`chatMessage`](/graph/api/resources/chatmessage?view=graph-rest-1.0&preserve-view=true) object so the compose box receives the intended content.

> [!NOTE]
> If the app receiving the message doesn't support `Action.Compose`, it displays an error message.

# [`Action.Submit`](#tab/actionsubmit)

Use `Action.Submit` for suggested action buttons that run server-side agent or bot logic without posting a user-visible message. When a user selects the button, Teams sends an invoke activity instead of a regular message activity. Include a structured payload in `value` so your app can route and process the action consistently through existing invoke handlers.

Use `Action.Submit` to add suggested action buttons to [agent responses to slash commands](~/agents-in-teams/agent-slash-commands.md), so users can choose a next step without disrupting the conversation.

This pattern is particularly useful for the targeted messages workflow where an agent asks whether a targeted message should be resent as public. For more information, see [Targeted messages in Teams](~/agents-in-teams/targeted-messages.md).

Bot payload (outgoing from bot):

```json

{
  "suggestedActions": {
    "actions": [{
      "type": "Action.Submit",
      "title": "Approve",
      "value": {
        "vote": "approve"
      }
    }]
  }
}
```

- `type` - Determines how Teams handles the selected button. Set this to `Action.Submit` so selecting the button sends an invoke activity instead of a chat message.
- `value` - Supplies the structured payload sent to your handler. Set this to `{"vote":"approve"}` so your handler can identify the selected vote.

> [!NOTE]
> The `value` is an object (not a string) that carries the data.

To handle the incoming action and read its structured payload, use the Teams SDK handlers shown in [Teams SDK implementation](#teams-sdk-implementation).

## Teams SDK implementation

Use the page pivot to view Teams SDK snippets for creating and handling `Action.Submit` suggested actions.

> [!NOTE]
> The `Action.Submit` APIs are currently marked as experimental in Teams SDK.

::: zone pivot="teams-sdk-csharp"

- **C# SDK v2.1**

  ```csharp
  #pragma warning disable ExperimentalTeamsSuggestedAction
  using System.Text.Json.Nodes;
  using Microsoft.Teams.Apps;
  using Microsoft.Teams.Apps.Schema;

  teams.OnMessage(async (context, cancellationToken) =>
  {
      var reply = new MessageActivityInput()
          .WithText("Approve or reject the request:")
          .WithSuggestedActions(new SuggestedActions().AddActions(
              new SuggestedAction
              {
                  Type = ActionTypes.Submit,
                  Title = "Approve",
                  Value = JsonNode.Parse("""{"vote":"approve"}""")
              },
              new SuggestedAction
              {
                  Type = ActionTypes.Submit,
                  Title = "Reject",
                  Value = JsonNode.Parse("""{"vote":"reject"}""")
              }));

      await context.SendAsync(reply, cancellationToken);
  });

  teams.OnSuggestedActionSubmit(async (context, cancellationToken) =>
  {
      var payload = context.Activity.Value is { } value
          ? value.ToJsonString()
          : "<none>";

      await context.SendAsync(
          new MessageActivityInput().WithText($"Got vote: {payload}"),
          cancellationToken);

      return new InvokeResponse(200);
  });
  ```

  - `Type` - Determines how Teams handles the selected button. Set this to `ActionTypes.Submit` so selecting the button invokes your suggested-action handler.
  - `Value` - Supplies the structured payload sent to your handler. Set this to a JSON node containing `{"vote":"approve"}` or `{"vote":"reject"}` so your handler can distinguish the choices.

- **C# SDK <2.1 (legacy)**

  ```csharp
  #pragma warning disable ExperimentalTeamsSuggestedAction
  using System.Text.Json;
  using Microsoft.Teams.Api;
  using Microsoft.Teams.Api.Activities;
  using CardAction = Microsoft.Teams.Api.Cards.Action;
  using CardActionType = Microsoft.Teams.Api.Cards.ActionType;

  var reply = new MessageActivity("Approve or reject the request:")
  {
      SuggestedActions = new SuggestedActions
      {
          Actions =
          {
              new CardAction(CardActionType.Submit)
              {
                  Title = "Approve",
                  Value = new { vote = "approve" }
              },
              new CardAction(CardActionType.Submit)
              {
                  Title = "Reject",
                  Value = new { vote = "reject" }
              }
          }
      }
  };

  await context.Send(reply);

  teams.OnSuggestedActionSubmit(async (ctx, cancellationToken) =>
  {
      var payload = ctx.Activity.Value is JsonElement value
          ? value.GetRawText()
          : "<none>";
      await ctx.Send($"Got vote: {payload}", cancellationToken);
  });
  ```

  - `CardActionType.Submit` - Selects the action type passed to the constructor. Use this value so selecting the button invokes your suggested-action handler.
  - `Value` - Supplies the structured payload sent to your handler. Set this to `new { vote = "approve" }` or `new { vote = "reject" }` so your handler can distinguish the choices.

::: zone-end

::: zone pivot="teams-sdk-typescript"

```typescript
import { MessageActivity, type SuggestedActions } from "@microsoft/teams.api";

const reply = new MessageActivity("Approve or reject the request:");
reply.suggestedActions = {
  to: [],
  actions: [
    { type: "Action.Submit", title: "Approve", value: { vote: "approve" } },
    { type: "Action.Submit", title: "Reject", value: { vote: "reject" } }
  ]
} satisfies SuggestedActions;

await send(reply);

app.on("suggested-action.submit", async ({ send, activity }) => {
  const payload = activity.value != null ? JSON.stringify(activity.value) : "<none>";
  await send(`Got vote: ${payload}`);
});
```

- `type` - Determines how Teams handles the selected button. Set this to `Action.Submit` so selecting the button invokes your suggested-action handler.
- `value` - Supplies the structured payload sent to your handler. Set this to `{ vote: "approve" }` or `{ vote: "reject" }` so your handler can distinguish the choices.

::: zone-end

::: zone pivot="teams-sdk-python"

```python
import json
from microsoft_teams.api import MessageActivityInput
from microsoft_teams.api.models.card.card_action import CardAction
from microsoft_teams.api.models.card.card_action_type import CardActionType
from microsoft_teams.api.models.suggested_actions import SuggestedActions

reply = MessageActivityInput(
    text="Approve or reject the request:"
).with_suggested_actions(
    SuggestedActions(
        to=[],
        actions=[
            CardAction(
                type=CardActionType.SUBMIT,
                title="Approve",
                value={"vote": "approve"},
            ),
            CardAction(
                type=CardActionType.SUBMIT,
                title="Reject",
                value={"vote": "reject"},
            ),
        ],
    )
)

await ctx.send(reply)

@app.on_suggested_action_submit
async def handle_suggested_action_submit(ctx):
    payload = json.dumps(ctx.activity.value)
    await ctx.send(f"Got vote: {payload}")
```

- `type` - Determines how Teams handles the selected button. Set this to `CardActionType.SUBMIT` so selecting the button invokes your suggested-action handler.
- `value` - Supplies the structured payload sent to your handler. Set this to `{"vote": "approve"}` or `{"vote": "reject"}` so your handler can distinguish the choices.

::: zone-end

---

## See also

- [Highlight agent capabilities with prompt starters](prompt-starters.md)
- [Agents in Teams](~/agents-in-teams/overview.md)
- [Conversations with an agent](~/bots/build-conversational-capability.md)
- [Building Adaptive Cards](~/task-modules-and-cards/cards/build-with-teams-sdk.md)
