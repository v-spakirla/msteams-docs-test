---
title: Search Types & Usage in Adaptive Cards
description: In this module, learn how to use Input.ChoiceSet to implement static and dynamic typeahead search and dependent inputs in Adaptive Cards.
ms.topic: article
ms.localizationpriority: medium
ms.date: 12/17/2026
---

# Typeahead search in Adaptive Cards

> [!IMPORTANT]
>
> This documentation is considered legacy. For comprehensive information and resources related to typahead search in Adaptive Cards, visit the [Adaptive Cards documentation hub](https://adaptivecards.microsoft.com/?topic=dynamic-typeahead).
>
> :::image type="content" source="../../assets/images/adaptive-cards/new-adaptive-card-hub.png" alt-text="Screenshot shows the home page of the Microsoft Adaptive Cards website.":::
>
> The Adaptive Cards documentation hub offers complete and latest reference documentation, an updated Adaptive Card Designer, built-in JSON examples, design best practices, and a detailed release history of Adaptive Card features. For more information, see [introducing the Adaptive Cards documentation hub and new Adaptive Cards updates](https://devblogs.microsoft.com/microsoft365dev/introducing-the-adaptive-cards-documentation-hub-and-new-adaptive-cards-updates/#:~:text=Explore%20the%20latest%20adaptive%20card%20features%20and%20samples,productivity%E2%80%94all%20seamlessly%20integrated%20into%20your%20users%E2%80%99%20daily%20workflows.).

Typeahead search functionality in Adaptive Cards gives an enhanced search experience on `Input.ChoiceSet` component. It provides a list of choices to enter text in the search field. You can incorporate typeahead search with Adaptive Cards to search and select data.

You can use typeahead search for the following searches:

* [Static search](#static-typeahead-search)
* [Dynamic search](#dynamic-typeahead-search)

## Static typeahead search

Static typeahead search allows users to search from values specified within `Input.ChoiceSet` in the Adaptive Card payload. Static typeahead search can be used to show multiple choices to the user. The payload size in static search increases with number of choices specified in the payload.
As user starts entering the texts, the choices are filtered, which partially match the input. The dropdown list highlights the input characters that match the search.

The following image demonstrates static typeahead search:

![Graphical representation demonstrates the static typehead search.](~/assets/images/Cards/static-typeahead-search.gif)

## Dynamic typeahead search

Dynamic typeahead search is useful to search and select data from large data sets. The data sets are loaded dynamically from the dataset specified in the card payload. The typeahead functionality helps to filter out the choices as the user types.

# [Desktop](#tab/desktop)

:::image type="content" source="../../assets/images/Cards/dynamic-typeahead-search-desktop.png" alt-text="Dynamic typeahead search":::

:::image type="content" source="../../assets/images/Cards/dynamic-typeahead-search-desktop-2.png" alt-text="Dynamic typeahead search 2":::

# [Mobile](#tab/mobile)

Android and iOS mobile clients support typeahead search in Adaptive Cards.

**Scenario**

John is a store employee who works at an Xbox retail store. The store uses a bot to take new purchase requests from customers. A customer can search from the thousands of games available. Typeahead search in Adaptive Cards is used to search and select customers' choices.

**To use typeahead search in Adaptive Cards**

1. User A opens the store bot.
1. User A sends a command to the bot for a **New customer request**. The bot responds with the Adaptive Card that has `Input.ChoiceSet` component.
1. User A uses typeahead search to search and select the information based on the customer's choice.

The following image illustrates mobile experience of typeahead search:

![Graphical representation demonstrates the static typehead search.](~/assets/images/Cards/static-typeahead-search.gif)

---

> [!NOTE]
> You can't get rich card experiences with dynamic search, such as query-based message extensions.

## Implement typeahead search

`Input.ChoiceSet` is one of the important input components in Adaptive Cards. You can add a typeahead search control to `Input.ChoiceSet` component to implement typeahead search. You can search and select the required information with the following selections:

* Dropdown, such as expanded selection.
* Radio button, such as single selection.
* Checkboxes, such as multiple selections.

> [!NOTE]
>
> * The `Input.ChoiceSet` control is based on the style and `isMultiSelect` properties.
> * To use dynamic typeahead search in group chat, the user must add `groupchat` scope to the bot installation scope in the app manifest and install it to that particular group chat.
> * The number of options in the dropdown is limited to 15.

### Schema properties

The following properties are the new additions to the [`Input.ChoiceSet`](https://adaptivecards.microsoft.com/?topic=Input.ChoiceSet) schema to enable typeahead search:

| Property| Type | Required | Description |
|-----------|------|----------|-------------|
| style | Compact <br/> Expanded <br/> Filtered | No | Adds filtered style to the list of supported validations for static typeahead. |
| choices.data | Data.Query | No | Enables dynamic typeahead as the user types, by fetching a remote set of choices from a backend. |
| value | String | No | The initial choice (or set of choices) that must be selected. For multi-select, specify a comma-separated string of values. |

### Data.Query

| Property| Type | Required | Description |
|-----------|------|----------|-------------|
| type | Data.Query | Yes | Specifies that it's a Data.Query object. |
| dataset | String | Yes | Specifies the type of data that is fetched dynamically. |
| value | String | No | Populates for the invoke request to the bot with the input that the user provided to the `ChoiceSet`. |
| count | Number | No | Populates for the invoke request to the bot to specify the number of elements that must be returned. The bot ignores it if the users want to send a different amount. |
| skip | Number | No | Populates for the invoke request to the bot to indicate that users want to paginate and move ahead in the list. |
| associatedInputs | String | No | Specifies the input values associated with the `Data.Query` object. Allowed values: `auto`, `none` |

When you define the `associatedInputs` property under the `Data.Query` object and set it to `auto`, Teams includes all input values of the card in the data query request sent to the bot. If you set the value to `none`, Teams doesn't include any input values in the data query request. This property allows the bot to use input values as search filters to refine dynamic typeahead search. For more information, see [dependent inputs](#dependent-inputs).

### Example

The example payload which contains static and dynamic typeahead search with single and multi select options as follows:

```json
{
  "type": "AdaptiveCard",
  "body": [
    {
      "columns": [
        {
          "width": "1",
          "items": [
            {
              "size": null,
              "url": "https://urlp.asm.skype.com/v1/url/content?url=https%3a%2f%2fi.imgur.com%2fhdOYxT8.png",
              "height": "auto",
              "type": "Image"
            }
          ],
          "type": "Column"
        },
        {
          "width": "2",
          "items": [
            {
              "size": "extraLarge",
              "text": "Game Purchase",
              "weight": "bolder",
              "wrap": true,
              "type": "TextBlock"
            }
          ],
          "type": "Column"
        }
      ],
      "type": "ColumnSet"
    },
    {
      "text": "Please fill out the below form to send a game purchase request.",
      "wrap": true,
      "type": "TextBlock"
    },
    {
      "columns": [
        {
          "width": "auto",
          "items": [
            {
              "text": "Game: ",
              "wrap": true,
              "height": "stretch",
              "type": "TextBlock"
            }
          ],
          "type": "Column"
        }
      ],
      "type": "ColumnSet"
    },
    {
      "columns": [
        {
          "width": "stretch",
          "items": [
            {
              "choices": [
                {
                  "title": "Call of Duty",
                  "value": "call_of_duty"
                },
                {
                  "title": "Death's Door",
                  "value": "deaths_door"
                },
                {
                  "title": "Grand Theft Auto V",
                  "value": "grand_theft"
                },
                {
                  "title": "Minecraft",
                  "value": "minecraft"
                }
              ],
              "style": "filtered",
              "placeholder": "Search for a game",
              "id": "choiceGameSingle",
              "type": "Input.ChoiceSet"
            }
          ],
          "type": "Column"
        }
      ],
      "type": "ColumnSet"
    },
    {
      "columns": [
        {
          "width": "auto",
          "items": [
            {
              "text": "Multi-Game: ",
              "wrap": true,
              "height": "stretch",
              "type": "TextBlock"
            }
          ],
          "type": "Column"
        }
      ],
      "type": "ColumnSet"
    },
    {
      "columns": [
        {
          "width": "stretch",
          "items": [
            {
              "choices": [
                {
                  "title": "Static Option 1",
                  "value": "static_option_1"
                },
                {
                  "title": "Static Option 2",
                  "value": "static_option_2"
                },
                {
                  "title": "Static Option 3",
                  "value": "static_option_3"
                }
              ],
              "value": "Static_option_2",
              "isMultiSelect": true,
              "style": "filtered",
              "choices.data": {
                "type": "Data.Query",
                "dataset": "xbox"
              },
              "id": "choiceGameMulti",
              "type": "Input.ChoiceSet"
            }
          ],
          "type": "Column"
        }
      ],
      "type": "ColumnSet"
    },
    {
      "columns": [
        {
          "width": "auto",
          "items": [
            {
              "text": "Needed by: ",
              "wrap": true,
              "height": "stretch",
              "type": "TextBlock"
            }
          ],
          "type": "Column"
        },
        {
          "width": "stretch",
          "items": [
            {
              "id": "choiceDate",
              "type": "Input.Date"
            }
          ],
          "type": "Column"
        }
      ],
      "type": "ColumnSet"
    },
    {
      "text": "Buy and download digital games and content directly from your Xbox console, Windows 10 PC, or at Xbox.com.",
      "wrap": true,
      "type": "TextBlock"
    },
    {
      "text": "Earn points for what you already do on Xbox, then redeem your points on real rewards. Play more, get rewarded. Start earning today.",
      "wrap": true,
      "type": "TextBlock"
    }
  ],
  "actions": [
    {
      "data": {
        "msteams": {
          "type": "invoke",
          "value": {
            "type": "task/submit"
          }
        }
      },
      "title": "Request Purchase",
      "type": "Action.Submit"
    }
  ],
  "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
  "version": "1.2"
}
```

## Code snippets for invoke request and response

When a user types in a dynamic `Input.ChoiceSet`, Teams sends an `application/search` invoke activity to your app. Use a Teams SDK search handler to return matching choices. This is different from the `adaptiveCard/action` invoke used by `Action.Execute`.

### Invoke request

The following activity excerpt shows a query for the `xbox` dataset in the earlier card:

```json
{
    "name": "application/search",
    "type": "invoke",
    "value": {
        "queryText": "mine",
        "queryOptions": {
            "skip": 0,
            "top": 15
        },
        "dataset": "xbox"
    },
    "locale": "en-US",
    "localTimezone": "America/Los_Angeles"
}
```

* `dataset` identifies the collection that your handler searches. Set it to `xbox` to match the card's `choices.data.dataset`.
* `queryText` contains the text the user enters. In this example, `mine` matches `Minecraft`.
* `queryOptions` requests a result page. Here, `skip: 0` starts at the first match and `top: 15` requests up to 15 choices.

### Response

The following examples use Teams SDK search handlers. Add the handler to your configured [Teams SDK app](../../teams-sdk-overview.md). The examples include app initialization and startup; if you already have an app, reuse that instance instead.

Each handler searches a local game catalog, applies pagination after filtering, and returns at most 15 choices. Requests for datasets other than `xbox` return an empty result list. Replace the local catalog with your data source and add dataset routing as needed.

#### [.NET](#tab/csharp)

Use the `Microsoft.Teams.Apps` package. Register `OnSearch` before starting your ASP.NET Core app.

```csharp
using Microsoft.Teams.Apps;
using Microsoft.Teams.Apps.Handlers;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddTeamsBotApplication();
var webApp = builder.Build();
TeamsBotApplication app = webApp.UseTeamsBotApplication();

SearchResult[] games =
[
    new() { Title = "Minecraft", Value = "minecraft" },
    new() { Title = "Forza Horizon 5", Value = "forza_horizon_5" },
    new() { Title = "Sea of Thieves", Value = "sea_of_thieves" }
];

app.OnSearch((context, cancellationToken) =>
{
    var query = context.Activity.Value;
    var queryText = query?.QueryText ?? string.Empty;
    var skip = Math.Max(0, query?.QueryOptions?.Skip ?? 0);
    var top = Math.Clamp(query?.QueryOptions?.Top ?? 15, 0, 15);
    var results = games
        .Where(game => query?.Dataset == "xbox" &&
            game.Title?.Contains(queryText, StringComparison.OrdinalIgnoreCase) == true)
        .Skip(skip)
        .Take(top)
        .ToList();

    var response = new SearchResponse
    {
        Value = new SearchResponseValue { Results = results }
    };

    return Task.FromResult(new InvokeResponse<SearchResponse>(200, response));
});

webApp.Run();
```

* `OnSearch` registers the handler for search invoke activities. Use it instead of overriding a BotBuilder invoke handler.
* `SearchResponse.Value.Results` contains the choices for the dropdown. Set each result's `Title` to display text and `Value` to a stable identifier.
* `InvokeResponse<SearchResponse>` wraps the typed response for the SDK. Set its status to `200` for a successful search, including one with no matches.

#### [TypeScript](#tab/nodejs)

Use `App` from `@microsoft/teams.apps` and the response type from `@microsoft/teams.api`.

```typescript
import type { SearchInvokeResponse } from '@microsoft/teams.api';
import { App } from '@microsoft/teams.apps';

const app = new App();
const games = [
  { title: 'Minecraft', value: 'minecraft' },
  { title: 'Forza Horizon 5', value: 'forza_horizon_5' },
  { title: 'Sea of Thieves', value: 'sea_of_thieves' },
];

app.on('card.search', async ({ activity }): Promise<SearchInvokeResponse> => {
  const { dataset, queryText, queryOptions } = activity.value;
  const query = queryText.toLowerCase();
  const skip = Math.max(0, queryOptions?.skip ?? 0);
  const top = Math.max(0, Math.min(15, queryOptions?.top ?? 15));
  const results = games
    .filter((game) => dataset === 'xbox' &&
      game.title.toLowerCase().includes(query))
    .slice(skip, skip + top);

  return {
    statusCode: 200,
    type: 'application/vnd.microsoft.search.searchResponse',
    value: { results },
  };
});

app.start().catch(console.error);
```

* `card.search` routes the `application/search` invoke to your handler. Register this event instead of a generic invoke override.
* `activity.value` contains the typed search request from Teams. Use `queryText`, `dataset`, and `queryOptions` to select and filter your data.
* `value.results` supplies the matching dropdown choices to Teams. Return `title` for display and `value` for the submitted identifier.

#### [Python](#tab/python)

Use `App` from `microsoft-teams-apps` and the search models from `microsoft-teams-api`.

```python
import asyncio

from microsoft_teams.api import SearchInvokeActivity
from microsoft_teams.api.models.search import (
    SearchInvokeOptions,
    SearchInvokeResponseValue,
    SearchInvokeResult,
    SearchResponse,
)
from microsoft_teams.apps import ActivityContext, App

app = App()
games = [
    SearchInvokeResult(title="Minecraft", value="minecraft"),
    SearchInvokeResult(title="Forza Horizon 5", value="forza_horizon_5"),
    SearchInvokeResult(title="Sea of Thieves", value="sea_of_thieves"),
]


@app.on_card_search
async def handle_search(
    ctx: ActivityContext[SearchInvokeActivity],
) -> SearchResponse:
    request = ctx.activity.value
    query = request.query_text.lower()
    options = request.query_options or SearchInvokeOptions()
    skip = max(0, options.skip or 0)
    top = max(0, min(15, options.top if options.top is not None else 15))
    results = [
        game for game in games
        if request.dataset == "xbox" and query in game.title.lower()
    ][skip:skip + top]

    return SearchResponse(
        value=SearchInvokeResponseValue(results=results)
    )


if __name__ == "__main__":
    asyncio.run(app.start())
```

* `on_card_search` registers the handler for search invoke activities. Use this decorator instead of a BotBuilder `on_invoke_activity` override.
* `request.query_text` contains the text used to filter results. Use the snake-case SDK properties for the incoming camel-case JSON fields.
* `SearchResponse` supplies the typed search response to Teams. Set `value` to `SearchInvokeResponseValue(results=results)`; the model defaults to status code `200` and the search-response MIME type.

#### [JSON](#tab/json)

The following JSON is the successful search response body, not a BotBuilder `{ "status": 200, "body": ... }` return value. The TypeScript and Python handlers return this search-response shape; the .NET handler wraps it in `InvokeResponse<SearchResponse>`. Teams SDK handles the HTTP response.

```json
{
    "statusCode": 200,
    "type": "application/vnd.microsoft.search.searchResponse",
    "value": {
        "results": [
            {
                "title": "Minecraft",
                "value": "minecraft"
            }
        ]
    }
}
```

* `statusCode` indicates whether the search request succeeded. Set it to `200` when you return matching choices or an empty result list.
* `type` identifies the payload as a search response. Set it to `application/vnd.microsoft.search.searchResponse`.
* `value.results` contains the choices returned for this query. The query `mine` returns the display title `Minecraft` and identifier `minecraft`.

---

## Dependent inputs

> [!NOTE]
> Dependent inputs aren't available in [Government Community Cloud (GCC), GCC High, Department of Defense (DoD)](~/concepts/cloud-overview.md), and [Teams operated by 21Vianet](../../concepts/sovereign-cloud.md) environments.

You can design Adaptive Cards in Teams where the value of an input depends on the value of another. For example, consider an Adaptive Card with two `Input.ChoiceSet` dropdowns: one for selecting a country and another for selecting a specific city within that country. The first dropdown must filter the cities displayed in the second dropdown. This can be achieved by creating an `Input.ChoiceSet` dropdown with dynamic typeahead search that depends on one or more other inputs in the card.

### How it works

To create dependent inputs in an Adaptive Card, use the following properties:

1. **valueChangedAction**: Define this property on any input element, such as `Input.Text` or `Input.ChoiceSet`. This property allows you to define the `Action.ResetInputs` action, which triggers a data query request to the bot when a user changes the value of an input in the card.

1. **Action.ResetInputs**: This action resets the values of the inputs you specify under `targetInputIds` to their default values.

1. **associatedInputs**: Define this property under the [Data.Query](#dataquery) object. This property ensures that when Teams makes a data query request to your bot, it includes the values of all the inputs in the card.

### Action.ResetInputs

The `Action.ResetInputs` property resets the values of the inputs in an Adaptive Card. By default, the `Action.ResetInputs` property resets the values of all the inputs in an Adaptive Card. If you must reset particular input values, define the IDs of the elements containing those values in the `targetInputIds` property.

| Property| Type | Required | Description |
|---|---|---|---|
| `valueChangedAction` | Action.ResetInputs | ✔️ | Contains the `Action.ResetInputs` property. |
| `Action.ResetInputs` | String | ✔️ | Resets the input values. |
| `targetInputIds` | Array of strings | | Defines the IDs of the input values to be reset. |
| `id` | String | | A unique identifier for the action. |
| `requires` | Object | | A list of capabilities the action requires the host application to support. If the host application doesn't support at least one of the listed capabilities, the action isn't rendered, and its fallback is rendered if provided. |
| `fallback` | Object or String | | Defines an alternate action to render. Set the value to `drop` to ignore the action if `Action.ResetInputs` is unsupported or if the host application doesn't support all the capabilities specified in the `requires` property. |
| `iconUrl` | String | | A URL to an image to be displayed on the left of the action's title. Data URIs are supported. |
| `isEnabled` | Boolean | | Defines the `enabled` or `disabled` state of the action. A user can't select a disabled action. If the action is represented as a button, the button's style reflects this state. |
| `mode` | String | | Defines if the action is primary or secondary. Allowed values: `primary`, `secondary` |
| `style` | String | | Defines the style of the action, affecting its visual and spoken representations. Allowed values: `default`, `positive`, or `destructive` |
| `title` | String | | The title of the action, as it appears on a button. |
| `tooltip` | String | | The tooltip text to display when a user hovers over the action. |

### Example

Consider the earlier example: a card with two `Input.ChoiceSet` dropdowns that allow users to select a country and a city within that country. The following card payload demonstrates how to use the `valueChangedAction` and `associatedInputs` properties to implement the card.

* The `valueChangedAction` property is defined alongside the `country` input to ensure that whenever its value changes, the value of the `city` input is reset.
* Since the `city` input is required, resetting its value forces the user to select a new city whenever the value of `country` changes.
* With the `associatedInputs` property defined, when Teams sends a data query request to the bot, it includes the value of the `country` input. Thus, when the user starts typing in the `city` input, the card returns a list of cities for the selected country.

:::image type="content" source="../../assets/images/adaptive-cards/adaptive-card-dependent-input.png" alt-text="Screenshot shows an Adaptive Card with dependent inputs.":::

```json
{
    "type": "AdaptiveCard",
    "$schema": "https://adaptivecards.io/schemas/adaptive-card.json",
    "version": "1.5",
    "body": [
        {
            "size": "ExtraLarge",
            "text": "Country Picker",
            "weight": "Bolder",
            "wrap": true,
            "type": "TextBlock"
        },
        {
            "id": "country",
            "type": "Input.ChoiceSet",
            "label": "Select a country or region:",
            "choices": [
                {
                    "title": "USA",
                    "value": "usa"
                },
                {
                    "title": "France",
                    "value": "france"
                },
                {
                    "title": "India",
                    "value": "india"
                }
            ],
            "valueChangedAction": {
                "type": "Action.ResetInputs",
                "targetInputIds": [
                    "city"
                ]
            },
            "isRequired": true,
            "errorMessage": "Please select a country or region"
        },
        {
            "style": "filtered",
            "choices.data": {
                "type": "Data.Query",
                "dataset": "cities",
                "associatedInputs": "auto"
            },
            "id": "city",
            "type": "Input.ChoiceSet",
            "label": "Select a city:",
            "placeholder": "Type to search for a city in the selected country",
            "isRequired": true,
            "errorMessage": "Please select a city"
        }
    ],
    "actions": [
        {
            "title": "Submit",
            "type": "Action.Submit"
        }
    ]
}
```

The following code snippet shows an example of a bot invoke request for the card payload:

```json
{
    "name": "application/search",
    "type": "invoke",
    "value": {
        "queryText": "india",
        "queryOptions": {
            "skip": 0,
            "top": 15
        },
        "dataset": "cities",
        "data": {
            "country": "<value of the country input>"
        }
    }
}
```

## Code sample

| Sample name | Description | TypeScript | Python |
| --- | --- | --- | --- |
| Teams SDK Adaptive Card examples | Includes a dynamic typeahead card and its search handler. | [View](https://github.com/microsoft/teams.ts/tree/main/examples/cards) | [View](https://github.com/microsoft/teams.py/tree/main/examples/cards) |

For .NET, see the [Teams SDK search-handler API](https://github.com/microsoft/teams.net/blob/main/src/Microsoft.Teams.Apps/Handlers/AdaptiveCardHandlers.cs) and [search-handler tests](https://github.com/microsoft/teams.net/blob/main/test/Microsoft.Teams.Apps.UnitTests/SearchHandlerTests.cs). These are API and test references, not a standalone app sample.

> [!NOTE]
> These references cover dynamic typeahead search, not a complete dependent-input implementation. The snippets in this article search the `xbox` dataset without using associated input values. For the dependent-input request shape, see [Dependent inputs](#dependent-inputs).

## See also

* [Cards and dialogs](../cards-and-task-modules.md)
* [Universal Actions for Adaptive Cards](Universal-actions-for-adaptive-cards/Overview.md)
* [Media elements in Adaptive Card](media-elements-in-adaptive-cards.md)
* [Building Adaptive Cards](build-with-teams-sdk.md)
* [Microsoft Teams SDK overview](../../teams-sdk-overview.md)
