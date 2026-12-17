---
title: Serve MCP-generated HTML widgets
description: Learn how to share HTML widgets with Teams
ms.localizationpriority: high
author: nickwalkmsft
ms.topic: reference
ms.date: 12/08/2026
zone_pivot_groups: teams-sdk-languages
---

# Serve MCP-generated HTML widgets

An MCP-generated HTML widget is an interactive interface that an MCP server provides alongside a tool result. Your Teams agent reads the widget's HTML, sends it in an extended Markdown message, and forwards user-initiated tool calls to the originating MCP server. Users can interact with the tool's results directly in the conversation.

Use this walkthrough when an MCP server supplies the widget rather than your agent owning the HTML. To build your own widget, including its handshake, sizing, and agent-side tool handler, see [Send an HTML widget from an agent](send-html-widgets.md).

## Prerequisites

- A working Teams SDK agent available on a public HTTPS endpoint.
- An MCP server that provides MCP App tools and widget resources.

::: zone pivot="teams-sdk-typescript"

- A TypeScript agent and an MCP client using `Client` from [`@modelcontextprotocol/sdk`](https://github.com/modelcontextprotocol/typescript-sdk).

::: zone-end

::: zone pivot="teams-sdk-csharp"

- A C# agent and an MCP client using `McpClient` from the [`ModelContextProtocol` package](https://github.com/modelcontextprotocol/csharp-sdk). The examples use `ModelContextProtocol` 2.4.0 and `Microsoft.Teams.Apps` 2.2.1.

::: zone-end

::: zone pivot="teams-sdk-python"

- A Python agent and an MCP client using `ClientSession` from the [`mcp` package](https://github.com/modelcontextprotocol/python-sdk). The example below uses MCP Python SDK 2.x.

::: zone-end

The tool execution and forwarding examples also require:

- The [widget Markdown helper](send-html-widgets.md#put-the-widget-in-a-fenced-code-block), [tool-call handler](send-html-widgets.md#step-6-handle-tool-calls-in-the-agent), and [correlation helper](send-html-widgets.md#optional-identify-which-widget-is-calling) for your language from the agent-owned widget walkthrough. The combined handler below reuses your agent-owned tool handler for calls that aren't from MCP widgets.

## Widgets from MCP servers

Some MCP servers return a widget along with a tool's result: these tools are MCP App tools. Your agent can show those widgets in Teams the same way as its own widgets. It sends each widget in an extended Markdown message and forwards the widget's tool calls to the MCP server that provided it.

The examples use the MCP SDK's `Client` in TypeScript, `McpClient` in C#, or `ClientSession` in Python. They use the correlation ID from [Optional: identify which widget is calling](send-html-widgets.md#optional-identify-which-widget-is-calling) to route each widget's tool calls to the right MCP server.

Keep the MCP connection open while the agent serves widget callbacks. In this walkthrough, only MCP widgets set `correlationId`. The examples keep routes in memory. In production, persist each widget's correlation ID, conversation ID, and server connection settings, and reestablish the MCP connection after a restart. Don't try to serialize a live MCP client.

### Declare widget support

MCP servers only return widgets to clients that support them. Declare the `io.modelcontextprotocol/ui` extension and the `text/html;profile=mcp-app` MIME type when you create your MCP client. These client APIs belong to the MCP SDK for each language, not the Teams SDK.

::: zone pivot="teams-sdk-typescript"

```ts
import { Client } from "@modelcontextprotocol/sdk/client/index.js";

const client = new Client(
  { name: "My agent", version: "1.0.0" },
  {
    capabilities: {
      // Tells MCP servers that this client can display MCP App widgets.
      extensions: {
        "io.modelcontextprotocol/ui": {
          mimeTypes: ["text/html;profile=mcp-app"],
        },
      },
    },
  },
);
```

- `extensions` declares the widget formats your MCP client supports. Set `io.modelcontextprotocol/ui.mimeTypes` to `["text/html;profile=mcp-app"]` so the server can return MCP App widgets.

::: zone-end

::: zone pivot="teams-sdk-csharp"

```csharp
using System;
using System.Collections.Generic;
using System.Text.Json;
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

await using var transport = new HttpClientTransport(
    new HttpClientTransportOptions
    {
        Endpoint = new Uri("https://mcp.example.com/mcp"),
    });

await using var client = await McpClient.CreateAsync(
    transport,
    new McpClientOptions
    {
        ClientInfo = new Implementation { Name = "My agent", Version = "1.0.0" },
        Capabilities = new ClientCapabilities
        {
            Extensions = new Dictionary<string, object>
            {
                ["io.modelcontextprotocol/ui"] = JsonSerializer.SerializeToElement(
                    new { mimeTypes = new[] { "text/html;profile=mcp-app" } }),
            },
        },
    });
```

- `Endpoint` identifies the server that supplies MCP tools. Set this to your MCP server URL instead of `https://mcp.example.com/mcp`.
- `Extensions` declares the widget formats your MCP client supports. Set `io.modelcontextprotocol/ui.mimeTypes` to `["text/html;profile=mcp-app"]` so the server can return MCP App widgets.

::: zone-end

::: zone pivot="teams-sdk-python"

Run this code in your agent's asynchronous setup. Keep MCP tool calls inside the `ClientSession` context so the connection stays open while you use it.

```python
from mcp import ClientSession
from mcp.client.streamable_http import streamable_http_client

async with streamable_http_client("https://mcp.example.com/mcp") as (
    read_stream,
    write_stream,
):
    async with ClientSession(
        read_stream,
        write_stream,
        extensions={
            "io.modelcontextprotocol/ui": {
                "mimeTypes": ["text/html;profile=mcp-app"],
            },
        },
    ) as client:
        await client.initialize()
```

- `streamable_http_client` opens the connection to your MCP server. Replace `https://mcp.example.com/mcp` with your MCP server URL.
- `extensions` declares the widget formats your MCP client supports. Set `io.modelcontextprotocol/ui.mimeTypes` to `["text/html;profile=mcp-app"]` so the server can return MCP App widgets.

::: zone-end

### Call the tool and create the widget

An MCP App tool declares its widget with a `ui://` URI in the tool's `_meta.ui.resourceUri` field. The widget's HTML is a resource on the MCP server, which the agent reads with its MCP client's resource-reading API. The server can also declare the widget's domain, security policy, and permissions.

A widget produced by an MCP tool must include the `mcpUrl` field in its payload: the URL of the MCP server whose tool produced it.

> [!IMPORTANT]
> Always set `mcpUrl` on widgets produced by MCP tools. Teams uses it to run the widget on a dedicated domain, scoped to your agent's ID and to that MCP server's URL. This keeps widgets from different MCP servers isolated from each other and from your agent's own widgets. Without `mcpUrl`, an MCP widget runs on the domain scoped to your agent's ID only, and can call any service that accepts calls from that domain. See [Where widgets run](send-html-widgets.md#where-widgets-run).

::: zone pivot="teams-sdk-typescript"

Create `src/bot/mcp-widgets.ts`. Its imports cover the code in this section and in [Forward the widget's tool calls](#forward-the-widgets-tool-calls):

```ts
import { randomUUID } from "node:crypto";
import type { Client } from "@modelcontextprotocol/sdk/client/index.js";
import {
  CallToolResultSchema,
  type CallToolResult,
  type Tool,
} from "@modelcontextprotocol/sdk/types.js";
import type {
  IHtmlWidgetCallToolInvokeActivity,
  IHtmlWidgetCallToolResponse,
  IHtmlWidgetPayload,
  IHtmlWidgetPermissions,
  IHtmlWidgetSecurityPolicy,
} from "@microsoft/teams.api";
import { correlationIdOf } from "./correlation";

// The MIME type of MCP App widgets.
const MCP_APP_MIME_TYPE = "text/html;profile=mcp-app";

// A widget payload from an MCP tool. The correlationId and mcpUrl fields are
// not part of the published IHtmlWidgetPayload type yet.
export type McpWidgetPayload = IHtmlWidgetPayload & {
  correlationId: string;
  mcpUrl: string;
};

// Settings that an MCP server can declare for a widget, in the _meta.ui field
// of the widget's resource.
interface McpWidgetSettings {
  domain?: string;
  csp?: IHtmlWidgetSecurityPolicy;
  permissions?: IHtmlWidgetPermissions;
}

// Where tool calls from an MCP widget go.
interface McpWidgetRoute {
  // The client connected to the MCP server that provided the widget.
  client: Client;
  // The conversation that the widget was sent to.
  conversationId: string;
}

// The routes of the MCP widgets that this bot sent, by correlationId. In
// production, keep them in persistent storage: widgets in older messages can
// still call tools after your bot restarts.
const routes = new Map<string, McpWidgetRoute>();

// Returns the _meta.ui object of an MCP tool or resource, or undefined.
function uiMetadata(
  meta: Record<string, unknown> | undefined,
): object | undefined {
  const ui = meta?.ui;

  return typeof ui === "object" && ui !== null ? ui : undefined;
}

// Returns the ui:// URI of a tool's widget, or undefined if the tool has none.
function widgetUri(tool: Tool): string | undefined {
  const ui = uiMetadata(tool._meta);

  return ui && "resourceUri" in ui && typeof ui.resourceUri === "string"
    ? ui.resourceUri
    : undefined;
}

// Calls an MCP tool and, if the tool has a widget, creates the widget's
// payload.
//   client:         client connected to the MCP server that provides the tool.
//   serverUrl:      URL of that MCP server, the one the client connected to.
//                   Sent as the widget's mcpUrl. Its origin is the widget's
//                   domain if the server doesn't declare one.
//   conversationId: the conversation the widget will be sent to.
//   tool:           the tool, as returned by client.listTools().
//   args:           the tool's arguments.
// Returns the tool's result, and the widget's payload if the tool has a widget.
export async function callMcpTool(
  client: Client,
  serverUrl: string,
  conversationId: string,
  tool: Tool,
  args: Record<string, unknown>,
): Promise<{ result: CallToolResult; widget?: McpWidgetPayload }> {
  const result = CallToolResultSchema.parse(
    await client.callTool({ name: tool.name, arguments: args }),
  );
  const uri = widgetUri(tool);

  // No widget for tools without one, or when the tool failed.
  if (!uri || result.isError) {
    return { result };
  }

  // Read the widget's HTML and settings from the MCP server.
  const resource = await client.readResource({ uri });
  const content = resource.contents.find((item) => item.uri === uri);

  if (!content || content.mimeType !== MCP_APP_MIME_TYPE) {
    throw new Error("The MCP server did not return the tool's widget.");
  }

  // The HTML is either text, or base64-encoded binary data.
  const html =
    "text" in content
      ? content.text
      : Buffer.from(content.blob, "base64").toString("utf8");
  const settings: McpWidgetSettings = uiMetadata(content._meta) ?? {};

  // Remember where this widget's tool calls must go.
  const correlationId = randomUUID();

  routes.set(correlationId, { client, conversationId });

  return {
    result,
    widget: {
      type: "widget/mcp-ui",
      name: tool.title ?? tool.name,
      description: tool.description,
      domain: settings.domain ?? new URL(serverUrl).origin,
      html,
      securityPolicy: settings.csp,
      permissions: settings.permissions,
      // The tool's arguments and result. Teams passes them to the widget,
      // which typically renders the result.
      toolInput: args,
      toolOutput: result,
      // Teams passes this back with every tool call from the widget.
      correlationId,
      // The URL of the MCP server whose tool produced the widget. Teams runs
      // the widget on a dedicated domain scoped to the bot's ID and this URL.
      mcpUrl: serverUrl,
    },
  };
}
```

::: zone-end

::: zone pivot="teams-sdk-csharp"

Create `Bot/McpWidgets.cs`. Its imports and route store are also used by the forwarding code later in this article. Pass the `ProtocolTool` from a tool returned by `client.ListToolsAsync`:

```csharp
using System;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Text.Json;
using System.Text.Json.Nodes;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Teams.Apps.HtmlWidget;
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

#pragma warning disable ExperimentalTeamsHtmlWidget

public static partial class McpWidgets
{
    private const string MimeType = "text/html;profile=mcp-app";
    private sealed record Route(McpClient Client, string ConversationId);
    private static readonly ConcurrentDictionary<string, Route> Routes = new();

    private static JsonObject? UiMetadata(JsonObject? meta)
    {
        var ui = meta?["ui"];
        return ui is null ? null : ui as JsonObject
            ?? throw new JsonException("Widget metadata must be an object.");
    }

    public static async Task<(CallToolResult Result, HtmlWidgetPayload? Widget)> CallToolAsync(
        McpClient client,
        string serverUrl,
        string conversationId,
        Tool tool,
        IReadOnlyDictionary<string, object?> args,
        CancellationToken cancellationToken = default)
    {
        var result = await client.CallToolAsync(
            tool.Name, args, cancellationToken: cancellationToken);
        var uri = UiMetadata(tool.Meta)?["resourceUri"]?.GetValue<string>();
        if (uri is null || result.IsError is true)
        {
            return (result, null);
        }

        var resource = await client.ReadResourceAsync(
            uri, cancellationToken: cancellationToken);
        var content = resource.Contents.FirstOrDefault(item => item.Uri == uri);
        if (content is null || content.MimeType != MimeType)
        {
            throw new InvalidOperationException(
                "The MCP server did not return the tool's widget.");
        }

        var html = content switch
        {
            TextResourceContents text => text.Text,
            BlobResourceContents blob =>
                new UTF8Encoding(false, true).GetString(blob.DecodedData.Span),
            _ => throw new InvalidOperationException("Unsupported widget resource."),
        };
        var settings = UiMetadata(content.Meta);
        var domain = settings?["domain"]?.GetValue<string>()
            ?? new Uri(serverUrl).GetLeftPart(UriPartial.Authority);
        if (!Uri.TryCreate(domain, UriKind.Absolute, out var domainUri)
            || domainUri.Scheme != Uri.UriSchemeHttps)
        {
            throw new InvalidOperationException("The widget domain must be an HTTPS URL.");
        }

        var widget = new HtmlWidgetPayload
        {
            Name = tool.Title ?? tool.Name,
            Description = tool.Description,
            Domain = domain,
            Html = html,
            SecurityPolicy = settings?["csp"]?.Deserialize<HtmlWidgetSecurityPolicy>(),
            Permissions = settings?["permissions"]?.Deserialize<HtmlWidgetPermissions>(),
            ToolInput = args,
            ToolOutput = result,
            CorrelationId = Guid.NewGuid().ToString(),
            McpUrl = serverUrl,
        };
        Routes[widget.CorrelationId] = new Route(client, conversationId);
        return (result, widget);
    }
}

#pragma warning restore ExperimentalTeamsHtmlWidget
```

- `client` must be connected to the MCP server identified by `serverUrl`. `McpUrl` preserves that URL so Teams isolates the widget's hosting domain.
- `SecurityPolicy` and `Permissions` map the resource's `_meta.ui.csp` and `_meta.ui.permissions` to Teams SDK models.
- `ToolInput` and `ToolOutput` preserve the initial tool arguments and result. `CorrelationId` identifies the server-side route for later widget calls.

::: zone-end

::: zone pivot="teams-sdk-python"

Create `bot/mcp_widgets.py`. Its imports and route store are also used by the forwarding code later in this article. These examples use MCP Python SDK 2.x field names:

```python
import base64
from dataclasses import dataclass
from typing import Any
from urllib.parse import urlsplit
from uuid import uuid4

from mcp import ClientSession
from mcp.types import (
    BlobResourceContents,
    CallToolResult,
    PaginatedRequestParams,
    TextResourceContents,
    Tool,
)
from microsoft_teams.api import HtmlWidgetCallToolInvokeActivity
from microsoft_teams.api.models.html_widget import (
    HtmlWidgetCallToolResponse,
    HtmlWidgetPayload,
    HtmlWidgetPermissions,
    HtmlWidgetSecurityPolicy,
    McpUiCallToolResult,
)

from bot.correlation import correlation_id_of
from bot.dice_tool import tool_result

MCP_APP_MIME_TYPE = "text/html;profile=mcp-app"


@dataclass(frozen=True)
class McpWidgetRoute:
    client: ClientSession
    conversation_id: str


routes: dict[str, McpWidgetRoute] = {}


def ui_metadata(meta: dict[str, Any] | None) -> dict[str, Any] | None:
    ui = meta.get("ui") if meta is not None else None
    if ui is not None and not isinstance(ui, dict):
        raise ValueError("Widget metadata must be an object.")
    return ui


async def call_mcp_tool(
    client: ClientSession,
    server_url: str,
    conversation_id: str,
    tool: Tool,
    args: dict[str, Any],
) -> tuple[CallToolResult, HtmlWidgetPayload | None]:
    result = await client.call_tool(tool.name, arguments=args)
    tool_ui = ui_metadata(tool.meta)
    uri = tool_ui.get("resourceUri") if tool_ui is not None else None
    if uri is None or result.is_error:
        return result, None
    if not isinstance(uri, str):
        raise ValueError("The widget resource URI must be a string.")

    resource = await client.read_resource(uri)
    content = next((item for item in resource.contents if item.uri == uri), None)
    if content is None or content.mime_type != MCP_APP_MIME_TYPE:
        raise ValueError("The MCP server did not return the tool's widget.")

    if isinstance(content, TextResourceContents):
        html = content.text
    elif isinstance(content, BlobResourceContents):
        html = base64.b64decode(content.blob, validate=True).decode("utf-8")
    else:
        raise ValueError("Unsupported widget resource.")

    settings = ui_metadata(content.meta) or {}
    server = urlsplit(server_url)
    domain = settings.get("domain", f"{server.scheme}://{server.netloc}")
    if not isinstance(domain, str):
        raise ValueError("The widget domain must be an HTTPS URL.")
    origin = urlsplit(domain)
    if origin.scheme != "https" or not origin.hostname:
        raise ValueError("The widget domain must be an HTTPS URL.")

    csp = settings.get("csp")
    permissions = settings.get("permissions")
    correlation_id = str(uuid4())
    widget = HtmlWidgetPayload(
        name=tool.title or tool.name,
        description=tool.description,
        domain=domain,
        html=html,
        security_policy=(
            HtmlWidgetSecurityPolicy.model_validate(csp) if csp is not None else None
        ),
        permissions=(
            HtmlWidgetPermissions.model_validate(permissions)
            if permissions is not None else None
        ),
        tool_input=args,
        tool_output=result.model_dump(mode="json", by_alias=True, exclude_none=True),
        correlation_id=correlation_id,
        mcp_url=server_url,
    )
    routes[correlation_id] = McpWidgetRoute(client, conversation_id)
    return result, widget
```

- `client` must remain inside its initialized `ClientSession` context and connect to `server_url`. `mcp_url` preserves that URL so Teams isolates the widget's hosting domain.
- `security_policy` and `permissions` validate the resource's `_meta.ui` settings with the Teams SDK models, including their camelCase aliases.
- `tool_input` and `tool_output` preserve the initial tool arguments and result. `correlation_id` identifies the server-side route for later widget calls.

::: zone-end

### Send the widget

::: zone pivot="teams-sdk-typescript"

Call the MCP tool with `callMcpTool` instead of `client.callTool`. If the tool returned a widget, send it:

```ts
import { callMcpTool } from "./mcp-widgets";
import { widgetMarkdown } from "./widget-markdown";

// `client` is your MCP client, `tool` comes from client.listTools(), and
// `args` are the tool's arguments, for example chosen by your model.
const { result, widget } = await callMcpTool(
  client,
  "https://mcp.example.com/mcp",
  activity.conversation.id,
  tool,
  args,
);

if (widget) {
  await send({
    type: "message",
    textFormat: "extendedmarkdown",
    text: widgetMarkdown(widget),
  });
}

// Use `result` as you would for any MCP tool, for example by passing it back
// to your model.
```

::: zone-end

::: zone pivot="teams-sdk-csharp"

Inside your existing message handler, call `McpWidgets.CallToolAsync` with the connected `client`, the listed protocol `tool`, and its `args`:

```csharp
using System;
using Microsoft.Teams.Apps;
using Microsoft.Teams.Apps.Schema;

#pragma warning disable ExperimentalTeamsHtmlWidget

var conversationId = context.Activity.Conversation?.Id;
if (string.IsNullOrEmpty(conversationId))
{
    throw new InvalidOperationException("The message has no conversation ID.");
}

var (result, widget) = await McpWidgets.CallToolAsync(
    client,
    "https://mcp.example.com/mcp",
    conversationId,
    tool,
    args,
    cancellationToken);

if (widget is not null)
{
    await context.SendAsync(
        new MessageActivityInput
        {
            TextFormat = TextFormats.ExtendedMarkdown,
            Text = WidgetMarkdown.FromPayload(widget),
        },
        cancellationToken);
}

#pragma warning restore ExperimentalTeamsHtmlWidget
```

- `result` remains the MCP tool's result, whether or not a widget was produced. Pass it back to your model as you would for other MCP tools.
- `WidgetMarkdown.FromPayload` is the C# helper from the agent-owned widget walkthrough. Keep `TextFormat` set to `TextFormats.ExtendedMarkdown`.

::: zone-end

::: zone pivot="teams-sdk-python"

Inside your existing asynchronous message handler, call `call_mcp_tool` with the connected `client`, a `tool` from `client.list_tools()`, and its `args`:

```python
from microsoft_teams.api.activities.message import MessageActivityInput

from bot.mcp_widgets import call_mcp_tool
from bot.widget_markdown import widget_markdown

result, widget = await call_mcp_tool(
    client,
    "https://mcp.example.com/mcp",
    ctx.activity.conversation.id,
    tool,
    args,
)

if widget is not None:
    await ctx.send(
        MessageActivityInput(
            text_format="extendedmarkdown",
            text=widget_markdown(widget),
        )
    )
```

- `result` remains the MCP tool's result, whether or not a widget was produced. Pass it back to your model as you would for other MCP tools.
- `widget_markdown` is the Python helper from the agent-owned widget walkthrough. Keep `text_format` set to `"extendedmarkdown"`.

::: zone-end

An MCP widget's HTML already performs the handshake and reports its height. Send it unchanged. To add Markdown around an MCP widget, combine the fenced widget block with your other Markdown strings, as shown in [Mix markdown and widgets](send-html-widgets.md#mix-markdown-and-widgets).

Test the supplied widget on Teams mobile following the [responsive scaling guidance](ux-guidelines.md#responsive-scaling). If layout or interaction changes are needed, work with the MCP server owner.

> [!Note]
>
> If the supplied widget includes Teams deep links, ensure that they meet the requirements in [Supported Teams deep links](send-html-widgets.md#supported-teams-deep-links).

### Forward the widget's tool calls

When an MCP widget calls a tool, the agent forwards the call to the MCP server that provided the widget and returns the server's result to the widget.

::: zone pivot="teams-sdk-typescript"

Add the following code to `src/bot/mcp-widgets.ts`:

```ts
// Returns true if widgets may call this tool. MCP servers can restrict a tool
// to the model by setting its _meta.ui.visibility field to ["model"].
function isAvailableToWidgets(tool: Tool): boolean {
  const ui = uiMetadata(tool._meta);
  const visibility =
    ui && "visibility" in ui && Array.isArray(ui.visibility)
      ? ui.visibility
      : ["model", "app"];

  return visibility.includes("app");
}

// Builds a tool call response that reports an error to the widget.
function errorResult(text: string): IHtmlWidgetCallToolResponse {
  return {
    responseType: "htmlwidget/calltoolresult",
    callToolResult: {
      content: [{ type: "text", text }],
      structuredContent: {},
      isError: true,
    },
  };
}

// Forwards a tool call from an MCP widget to the MCP server that provided the
// widget, and returns the server's result to the widget.
// Returns undefined if the call does not come from an MCP widget.
export async function handleMcpWidgetTool(
  activity: IHtmlWidgetCallToolInvokeActivity,
): Promise<IHtmlWidgetCallToolResponse | undefined> {
  const correlationId = correlationIdOf(activity);

  // Only MCP widgets have a correlationId in this bot.
  if (!correlationId) {
    return undefined;
  }

  const route = routes.get(correlationId);

  // The widget must have been sent by this bot, to this conversation.
  if (!route || route.conversationId !== activity.conversation.id) {
    return errorResult("This widget is no longer available.");
  }

  // The tool must exist, and widgets must be allowed to call it. (If the
  // server has many tools, follow nextCursor to list all of them.)
  const { tools } = await route.client.listTools();
  const tool = tools.find((entry) => entry.name === activity.value.name);

  if (!tool || !isAvailableToWidgets(tool)) {
    return errorResult("Unknown tool: " + activity.value.name);
  }

  // Remove Teams' reserved __msteams__ property before forwarding the
  // arguments to the MCP server.
  const { __msteams__, ...args } = activity.value.arguments as Record<
    string,
    unknown
  >;
  const result = CallToolResultSchema.parse(
    await route.client.callTool({ name: tool.name, arguments: args }),
  );

  return {
    responseType: "htmlwidget/calltoolresult",
    callToolResult: {
      // Teams does not support resource_link items, so they are removed.
      content: result.content.filter((item) => item.type !== "resource_link"),
      // Always set these fields: fields you omit can reach the widget as null.
      structuredContent: result.structuredContent ?? {},
      isError: result.isError ?? false,
    },
  };
}
```

Then update the `widget.callTool` route from [Step 6](send-html-widgets.md#step-6-handle-tool-calls-in-the-agent), so that it sends tool calls from MCP widgets to `handleMcpWidgetTool`:

```ts
import type { IHtmlWidgetCallToolResponse } from "@microsoft/teams.api";
import { handleWidgetTool } from "./dice-tool";
import { handleMcpWidgetTool } from "./mcp-widgets";

app.on(
  "widget.callTool",
  async ({ activity }): Promise<IHtmlWidgetCallToolResponse> => {
    try {
      // Tool calls from MCP widgets go to their MCP server. All other tool
      // calls are handled by the bot itself.
      return (
        (await handleMcpWidgetTool(activity)) ?? handleWidgetTool(activity)
      );
    } catch (error) {
      // Safety net for unexpected failures, including MCP server errors.
      console.error("Widget tool failed.", error);

      return {
        responseType: "htmlwidget/calltoolresult",
        callToolResult: {
          content: [{ type: "text", text: "Something went wrong." }],
          structuredContent: {},
          isError: true,
        },
      };
    }
  },
);
```

::: zone-end

::: zone pivot="teams-sdk-csharp"

Append this partial class to `Bot/McpWidgets.cs`. `ListToolsAsync` retrieves all pages of tools before the handler checks visibility:

```csharp
#pragma warning disable ExperimentalTeamsHtmlWidget

public static partial class McpWidgets
{
    private static bool IsAvailableToWidgets(Tool tool)
    {
        var visibility = UiMetadata(tool.Meta)?["visibility"];
        return visibility is null || visibility is JsonArray values
            && values.Any(item => item is JsonValue value
                && value.TryGetValue<string>(out var text) && text == "app");
    }

    public static async Task<HtmlWidgetCallToolResponse?> HandleToolAsync(
        CallToolRequest? request,
        string conversationId,
        CancellationToken cancellationToken = default)
    {
        if (request is null)
        {
            return null;
        }

        var correlationId = WidgetCorrelation.IdOf(request);
        if (correlationId is null)
        {
            return null;
        }

        if (!Routes.TryGetValue(correlationId, out var route)
            || route.ConversationId != conversationId)
        {
            return HtmlWidgetCallToolResponse.FromError("This widget is no longer available.");
        }

        if (request.Arguments is not JsonElement { ValueKind: JsonValueKind.Object } raw)
        {
            return HtmlWidgetCallToolResponse.FromError("arguments must be an object.");
        }

        var tools = await route.Client.ListToolsAsync(cancellationToken: cancellationToken);
        var tool = tools.FirstOrDefault(item => item.Name == request.Name)?.ProtocolTool;
        if (tool is null || !IsAvailableToWidgets(tool))
        {
            return HtmlWidgetCallToolResponse.FromError("Unknown tool: " + request.Name);
        }

        var args = raw.EnumerateObject()
            .Where(item => item.Name != "__msteams__")
            .ToDictionary(item => item.Name, item => (object?)item.Value.Clone());
        var result = await route.Client.CallToolAsync(
            tool.Name, args, cancellationToken: cancellationToken);

        return new HtmlWidgetCallToolResponse
        {
            CallToolResult = new McpUiCallToolResult
            {
                Content = result.Content
                    .Where(item => item.Type != "resource_link")
                    .Select(item => JsonSerializer.Deserialize<McpUiCallToolResultContent>(
                        JsonSerializer.Serialize<ContentBlock>(item))
                        ?? throw new JsonException("Invalid tool result content."))
                    .ToList(),
                StructuredContent = result.StructuredContent is { } data ? data : new { },
                IsError = result.IsError ?? false,
            },
        };
    }
}

#pragma warning restore ExperimentalTeamsHtmlWidget
```

- `HandleToolAsync` returns `null` only for calls without an MCP widget correlation ID, so the combined handler can try the agent-owned tool handler.
- The route must belong to the current conversation. The handler checks tool visibility and removes `__msteams__` before calling the server.
- Result content is converted to Teams SDK models after filtering `resource_link`. The response always supplies content, structured content, and an error flag.

Replace the widget tool-call registration from [Step 6](send-html-widgets.md#step-6-handle-tool-calls-in-the-agent) with this combined handler:

```csharp
using System;
using Microsoft.Teams.Apps;
using Microsoft.Teams.Apps.HtmlWidget;

#pragma warning disable ExperimentalTeamsHtmlWidget

teams.OnWidgetCallTool(async (context, cancellationToken) =>
{
    try
    {
        var conversationId = context.Activity.Conversation?.Id;
        if (string.IsNullOrEmpty(conversationId))
        {
            throw new InvalidOperationException("The invoke has no conversation ID.");
        }

        var response = await McpWidgets.HandleToolAsync(
            context.Activity.Value, conversationId, cancellationToken)
            ?? DiceTool.Handle(context.Activity.Value);
        return InvokeResponse.Ok(response);
    }
    catch (Exception error)
    {
        Console.Error.WriteLine($"Widget tool failed: {error}");
        return InvokeResponse.Ok(
            HtmlWidgetCallToolResponse.FromError("Something went wrong."));
    }
});

#pragma warning restore ExperimentalTeamsHtmlWidget
```

::: zone-end

::: zone pivot="teams-sdk-python"

Append this code to `bot/mcp_widgets.py`. Follow `next_cursor` so tools on later pages remain available:

```python
def is_available_to_widgets(tool: Tool) -> bool:
    ui = ui_metadata(tool.meta)
    visibility = ui.get("visibility") if ui is not None else None
    return visibility is None or (
        isinstance(visibility, list) and "app" in visibility
    )


async def handle_mcp_widget_tool(
    activity: HtmlWidgetCallToolInvokeActivity,
) -> HtmlWidgetCallToolResponse | None:
    correlation_id = correlation_id_of(activity)
    if correlation_id is None:
        return None

    route = routes.get(correlation_id)
    if route is None or route.conversation_id != activity.conversation.id:
        return tool_result("This widget is no longer available.", is_error=True)

    raw = activity.value.arguments
    if not isinstance(raw, dict):
        return tool_result("arguments must be an object.", is_error=True)

    cursor: str | None = None
    tool: Tool | None = None
    while True:
        page = await route.client.list_tools(
            params=PaginatedRequestParams(cursor=cursor)
        )
        tool = next(
            (item for item in page.tools if item.name == activity.value.name),
            None,
        )
        if tool is not None or not page.next_cursor:
            break
        cursor = page.next_cursor

    if tool is None or not is_available_to_widgets(tool):
        return tool_result(f"Unknown tool: {activity.value.name}", is_error=True)

    args = {key: value for key, value in raw.items() if key != "__msteams__"}
    result = await route.client.call_tool(tool.name, arguments=args)
    content = [
        item.model_dump(mode="json", by_alias=True, exclude_none=True)
        for item in result.content
        if item.type != "resource_link"
    ]
    return HtmlWidgetCallToolResponse(
        call_tool_result=McpUiCallToolResult.model_validate(
            {
                "content": content,
                "structuredContent": (
                    result.structured_content
                    if result.structured_content is not None else {}
                ),
                "isError": result.is_error,
            }
        )
    )
```

- `handle_mcp_widget_tool` returns `None` only for calls without an MCP widget correlation ID, so the combined handler can try the agent-owned tool handler.
- The route must belong to the current conversation. The handler checks tool visibility and removes `__msteams__` before calling the server.
- Result content is validated with the Teams SDK model after filtering `resource_link`. The response always supplies content, structured content, and an error flag.

Replace the widget tool-call registration from [Step 6](send-html-widgets.md#step-6-handle-tool-calls-in-the-agent) with this combined handler:

```python
import logging

from microsoft_teams.api import HtmlWidgetCallToolInvokeActivity
from microsoft_teams.api.models.html_widget import HtmlWidgetCallToolResponse
from microsoft_teams.apps import ActivityContext

from bot.dice_tool import handle_widget_tool, tool_result
from bot.mcp_widgets import handle_mcp_widget_tool

logger = logging.getLogger(__name__)


@app.on_widget_call_tool
async def handle_widget_tool_call(
    ctx: ActivityContext[HtmlWidgetCallToolInvokeActivity],
) -> HtmlWidgetCallToolResponse:
    try:
        response = await handle_mcp_widget_tool(ctx.activity)
        if response is not None:
            return response
        return handle_widget_tool(ctx.activity)
    except Exception:
        logger.exception("Widget tool failed.")
        return tool_result("Something went wrong.", is_error=True)
```

::: zone-end

The MCP widget handler follows the same rules as any tool handler in Step 6 and adds these requirements:

- **Only forward calls from widgets you sent.** A call is forwarded only if its correlation ID is known and belongs to the same conversation.
- **Only forward tools that widgets may call.** A tool whose `_meta.ui.visibility` is `["model"]` is reserved for the model.
- **Remove `__msteams__` from the arguments.** It is meant for your agent, not for the MCP server.
- **Return the server's result.** Set `structuredContent` and `isError` even if the server omitted them, and remove `resource_link` content items, which Teams does not support.

## See also

- [Send HTML widgets](send-html-widgets.md)
- [User experience guidelines for HTML widgets in Microsoft Teams](ux-guidelines.md)
- [Accessibility guidelines for HTML widgets in Microsoft Teams](accessibility-guidelines.md)
