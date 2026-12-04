---
title: Create & Explore Card Types in Teams
description: Learn about cards and card actions for conversational agents (bots) in Teams, including hero, thumbnail, and Adaptive Cards.
ms.localizationpriority: high
ms.topic: reference
ms.date: 12/01/2026
---

# Types of cards

Adaptive, hero, list, connector card for Microsoft 365 Groups, receipt, sign in, and thumbnail cards and card collections are supported in conversational agents (bots) for Microsoft Teams. Cards are structured message attachments that display rich content and actions. You can use [Teams SDK](../../teams-sdk-overview.md) to build conversational agents and send card attachments through bot messaging. The card types and features that Teams supports depend on where you use the card, as described in this article.

Before you identify the different card types, understand how to create a hero card, thumbnail card, or Adaptive Card.

## Create a hero card, thumbnail card, or Adaptive Card

To create a hero card, thumbnail card, or Adaptive Card from Developer Portal for Teams:

1. Go to [Developer Portal for Teams](https://dev.teams.microsoft.com/home).
1. Select **Design and build Adaptive Cards**.
1. Select **New card**.
1. Enter card name and select **Save**.
1. Select one of the cards from **Hero Card**, **Thumbnail Card**, or **Adaptive Card**.

   :::image type="content" source="../../assets/images/Cards/Herocarddetailsteams.PNG" alt-text="Screenshot shows an example of the configuration options for a hero card in the Adaptive Card editor in the Developer Portal.":::

1. Select **Save**.
1. Select **Send me this card**. The card is sent to you as a chat message.

## Card examples

For guidance on creating Adaptive Cards with Teams SDK in C#, TypeScript, and Python, see [Building Adaptive Cards](build-with-teams-sdk.md). The [Bot Cards sample](#code-samples) demonstrates Adaptive Card actions and visibility toggling in Teams SDK.

> [!NOTE]
> The Microsoft 365 app manifest schema and Adaptive Card schema are versioned independently. Use the [Microsoft 365 app manifest schema reference](/microsoft-365/extensibility/schema/?view=m365-app-1.31&preserve-view=true) for app configuration and the [Adaptive Cards documentation hub](https://adaptivecards.microsoft.com/) for card payloads.

The JSON examples in this article describe card attachments independently of an SDK. For Teams SDK attachment APIs, see:

* [TypeScript message attachments](https://github.com/microsoft/teams.ts/blob/main/packages/api/src/activities/message/message.ts): `MessageActivityInput` provides `addCard` for typed card content and `addAttachments` for attachment objects.
* [C# message attachments](https://github.com/microsoft/teams.net/blob/main/src/Microsoft.Teams.Apps/MessageActivityInput.cs): `MessageActivityInput` provides `AddAttachment` for `TeamsAttachment` objects.

## Card types

You can identify and use different types of cards based on your application requirements. The following table shows the types of cards available to you:

| Card type | Description |
| --- | --- |
| [Adaptive Card](#adaptive-card) | This card is highly customizable and can contain any combination of text, speech, images, buttons, and input fields. |
| [Hero card](#hero-card) | This card typically contains a single large image, one or more buttons, and a small amount of text. |
| [List card](#list-card) | This card contains a scrolling list of items. |
| [Connector card for Microsoft 365 Groups](#connector-card-for-microsoft-365-groups) | This card has a flexible layout with multiple sections, fields, images, and actions. |
| [Receipt card](#receipt-card) | This card provides a receipt to the user. |
| [Signin card](#sign-in-card) | This card enables your agent to request that a user signs in. |
| [Thumbnail card](#thumbnail-card) | This card typically contains a single thumbnail image, some short text, and one or more buttons. |
| [Card collections](#card-collections) | This card collection is used to return multiple items in a single response. |

## Features that support different card types

The **Bots** and **Bots in Teams** columns in this article refer to the bot messaging capability used by Teams SDK conversational agents. These tables describe support in Teams, not support across all Microsoft 365 Copilot agent types or hosts.

| Card type | Bots | Message extension previews | Message extension results | Dialogs (referred as task modules in TeamsJS v1.x) | Outgoing Webhooks | Incoming Webhooks | Connectors for Microsoft 365 Groups |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Adaptive Card | ✔️ | ❌ | ✔️ | ✔️ | ✔️ | ✔️ | ❌ |
| Connector card for Microsoft 365 Groups | ✔️ | ❌ | ✔️ | ❌ | ✔️ | ✔️ | ✔️ |
| Hero card | ✔️ | ✔️ | ✔️ | ❌ | ✔️ | ✔️ | ❌ |
| Thumbnail card | ✔️ | ✔️ | ✔️ | ❌ | ✔️ | ✔️ | ❌ |
| List card | ✔️ | ❌ | ❌ | ❌ | ✔️ | ✔️ | ❌ |
| Receipt card | ✔️ | ❌ | ❌ | ❌ | ❌ | ✔️ | ❌ |
| Sign in card | ✔️ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

> [!NOTE]
>
> * For Adaptive Cards in Incoming Webhooks, all native Adaptive Card schema elements, except `Action.Submit`, are fully supported. The supported actions are [**Action.OpenURL**](https://adaptivecards.microsoft.com/?topic=Action.OpenUrl), [**Action.ShowCard**](https://adaptivecards.microsoft.com/?topic=Action.ShowCard), [**Action.ToggleVisibility**](https://adaptivecards.microsoft.com/?topic=Action.ToggleVisibility), and [**Action.Execute**](/adaptive-cards/authoring-cards/universal-action-model#actionexecute).
>
> * Adaptive Card supports only Incoming Webhook connectors for Microsoft 365 groups type. For these connectors, you can send the Adaptive Card using the following [format](../../webhooks-and-connectors/how-to/connectors-using.md#send-adaptive-cards-using-an-incoming-webhook).

## Common properties for all cards

You can go through some common properties that are applicable to all cards.

> [!NOTE]
> Hero and thumbnail cards with multiple actions are automatically split into multiple cards in a carousel layout.

### Inline card images

The card can contain an inline image by including a link to the publicly available image. For performance purposes, it's highly recommended you host the image on a public Content Delivery Network (CDN).

Images are scaled up or down in size to maintain the aspect ratio for covering the image area. Images are then cropped from center to achieve the appropriate aspect ratio for the card.

Images must be at most 1024 × 1024 pixels and in PNG, JPEG, or GIF format. Animated GIF and SVG formats aren't supported.

The following table provides the properties of inline card images:

| Property | Type | Description |
| --- | --- | --- |
| url | URL | HTTPS URL to the image. |
| alt | String | Accessible description of the image. |

> [!NOTE]
> If a card includes an image URL that is redirected before the final image, the redirect in image URL is not supported. This occurs for images shared on the public cloud.

### Buttons

Buttons are shown stacked at the bottom of the card. Button text is always on a single line and is truncated if the text exceeds the button width. Any additional buttons beyond the maximum number supported by the card aren't shown.

For more information, see [card actions](~/task-modules-and-cards/cards/cards-actions.md).

### Card formatting

For more information on text formatting in cards, see [card formatting](~/task-modules-and-cards/cards/cards-format.md).

After identifying the common properties for all cards, you can now work with Adaptive Cards, which help you increase engagement and efficiency by adding your actionable content directly into the apps you use.

## Adaptive Card

[!INCLUDE [adaptive-card-redirect](../../includes/adaptive-card-redirect.md)]

An Adaptive Card is a customizable card that can contain any combination of text, speech, images, buttons, and input fields. For more information, see [Adaptive Cards](https://github.com/microsoft/AdaptiveCards/releases/tag/2020.07).

To explore Adaptive Card templates, see [Adaptive Card starter collection](design-effective-cards.md#adaptive-card-starter-collection).

### Support for Adaptive Cards

The following table provides the features that support Adaptive Cards:

| Bots in Teams | Tabs | Message extensions | Connectors |
| --- | --- | --- | --- |
| ✔️ | ❌ | ✔️ | ❌ |

> [!NOTE]
>
> * Teams platform supports v1.6 or earlier of Adaptive Card features for bot sent cards and action based message extensions.
> * Teams platform supports v1.6 or earlier of Adaptive Card features for other capabilities, such as cards sent by user (search based message extensions and link unfurling), and dialogs.
> * Positive or destructive action styling is not supported in Adaptive Cards on the Teams platform.
> * Test your full width Adaptive Card in narrow form factors such as mobile and meeting side panels to ensure that content is not truncated.
> * Adaptive Cards within Teams don't provide support for file or image uploads.
> * The `isEnabled` property for `Action.Submit` type in an Adaptive Card isn't supported in Teams.
> * Microsoft Teams mobile app supports Adaptive Cards up to version 1.6. Cards that use schema versions later than 1.6 might not render correctly or might have limited or inconsistent functionality on mobile devices. For best results, use Adaptive Cards within the version 1.6.

### Example of Adaptive Card

:::image type="content" source="~/assets/images/cards/adaptivecard.png" alt-text="Screenshot shows an example of an Adaptive Card.":::

The following code shows an example of an Adaptive Card:

```json
{
  "contentType": "application/vnd.microsoft.card.adaptive",
  "content": {
    "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
    "type": "AdaptiveCard",
    "version": "1.0",
    "body": [
      {
        "type": "Container",
        "items": [
          {
            "type": "TextBlock",
            "text": "Publish Adaptive Card schema",
            "weight": "bolder",
            "size": "medium"
          },
          {
            "type": "ColumnSet",
            "columns": [
              {
                "type": "Column",
                "width": "auto",
                "items": [
                  {
                    "type": "Image",
                    "url": "https://pbs.twimg.com/profile_images/3647943215/d7f12830b3c17a5a9e4afcc370e3a37e_400x400.jpeg",
                    "size": "small",
                    "style": "person"
                  }
                ]
              },
              {
                "type": "Column",
                "width": "stretch",
                "items": [
                  {
                    "type": "TextBlock",
                    "text": "Matt Hidinger",
                    "weight": "bolder",
                    "wrap": true
                  },
                  {
                    "type": "TextBlock",
                    "spacing": "none",
                    "text": "Created {{DATE(2017-02-14T06:08:39Z, SHORT)}}",
                    "isSubtle": true,
                    "wrap": true
                  }
                ]
              }
            ]
          }
        ]
      },
      {
        "type": "Container",
        "items": [
          {
            "type": "TextBlock",
            "text": "Now that we have defined the main rules and features of the format, we need to produce a schema and publish it to GitHub. The schema will be the starting point of our reference documentation.",
            "wrap": true
          },
          {
            "type": "FactSet",
            "facts": [
              {
                "title": "Board:",
                "value": "Adaptive Card"
              },
              {
                "title": "List:",
                "value": "Backlog"
              },
              {
                "title": "Assigned to:",
                "value": "Matt Hidinger"
              },
              {
                "title": "Due date:",
                "value": "Not set"
              }
            ]
          }
        ]
      }
    ],
    "actions": [
      {
        "type": "Action.ShowCard",
        "title": "Set due date",
        "card": {
          "type": "AdaptiveCard",
          "body": [
            {
              "type": "Input.Date",
              "id": "dueDate"
            }
          ],
          "actions": [
            {
              "type": "Action.Submit",
              "title": "OK"
            }
          ]
        }
      },
      {
        "type": "Action.ShowCard",
        "title": "Comment",
        "card": {
          "type": "AdaptiveCard",
          "body": [
            {
              "type": "Input.Text",
              "id": "comment",
              "isMultiline": true,
              "placeholder": "Enter your comment"
            }
          ],
          "actions": [
            {
              "type": "Action.Submit",
              "title": "OK"
            }
          ]
        }
      }
    ]
  }  
}
```

### Adaptive Cards best practices

Adaptive Cards must not display a horizontal scroll. To avoid horizontal scrolls, don’t specify a fixed width.

* **ColumnSets**

  * Avoid defining ColumnSets with more than three columns.
  * Don’t use explicit pixel width on more than one column in the set.
  * When using an explicit width, don’t specify a value that would make the column use more than one-fourth of the narrowest possible card width (for example, the width of a card in the meeting chat pane or in Microsoft 365 Copilot).
  * In general, 48 pixels is about the maximum explicit width you’d want to use, although there may be exceptions depending on the scenario.

* **Sizing images**
  * When using an image inside a ColumnSet with more than one Column, prefer specifying the size of the column that contains the image rather than the image itself (set the image’s size to “auto” or “stretch”).
  * If your image isn’t in a ColumnSet, it’s generally advisable to set its size to “auto” or “stretch”.
  * If using an explicit width in pixels, make sure it doesn’t exceed 3/4 of the narrowest card width.
  * When using explicit sizing in pixels, either set the width or the height, but not both. Setting only one will ensure your image has the proper aspect ratio.
  * In general, only set the width of the image, not the height, although there might be exceptions depending on the scenario.

#### Additional information on Adaptive Cards

> [!Note]
> The `speak` property in an Adaptive Card for Teams bots is supported for immersive readers only.

You can pass dynamic values in an Adaptive Card using the dollar symbol ($) and curly braces. For more information, see [Adaptive Cards Templating](/adaptive-cards/templating/).

Example:

```json
{ 
 "type": "TextBlock",
 "text": "${titleText}",
 "size": "default",
 "weight": "bolder"
}

```

Teams SDK resources:

* [Building Adaptive Cards in C#, TypeScript, and Python](build-with-teams-sdk.md)
* [Executing Actions](executing-actions.md)

To know more about Adaptive Cards, see [Adaptive Cards](/adaptive-cards/).

You can now work with a hero card, which is a multipurpose card used to visually highlight a potential user selection.

Your agent can mention tags in an Adaptive Card posted in supported standard channels. Tag mentions aren't supported in shared or private channels. For more information, see [Tag mention](../../bots/how-to/conversations/channel-and-group-conversations.md#tag-mention).

## Hero card

A card that typically contains a single large image, one or more buttons, and text.

### Support for hero cards

The following table provides the features that support hero cards:

| Bots in Teams | Message extensions | Connectors |
| --- | --- | --- |
| ✔️ | ✔️ | ❌ |

### Properties of a hero card

The following table provides the properties of a hero card:

| Property | Type | Description |
| --- | --- | --- |
| title | Rich text | Title of the card. Maximum two lines. |
| subtitle | Rich text | Subtitle of the card. Maximum two lines. |
| text | Rich text | Text appears under the subtitle. For formatting options, see [card formatting](~/task-modules-and-cards/cards/cards-format.md). |
| images | Array of images | Image displayed at the top of the card. Aspect ratio 16:9. |
| buttons | Array of action objects | Set of actions applicable to the current card. Maximum six. |
| tap | Action object | Activated when the user taps on the card itself. |

### Example of a hero card

:::image type="content" source="../../assets/images/Cards/hero.png" alt-text="Screenshot shows an example of a hero card.":::

The following code shows an example of a hero card:

```json
{
   "contentType": "application/vnd.microsoft.card.hero",
   "content": {
     "title": "Seattle Center Monorail",
     "subtitle": "Seattle Center Monorail",
     "text": "The Seattle Center Monorail is an elevated train line between Seattle Center (near the Space Needle) and downtown Seattle. It was built for the 1962 World's Fair. Its original two trains, completed in 1961, are still in service.",
     "images": [
       {
         "url":"https://upload.wikimedia.org/wikipedia/commons/thumb/4/49/Seattle_monorail01_2008-02-25.jpg/1024px-Seattle_monorail01_2008-02-25.jpg"
       }
     ],
    "buttons": [
      {
         "type": "openUrl",
         "title": "Official website",
         "value": "https://www.seattlemonorail.com"
       },
      {
        "type": "openUrl",
        "title": "Wikipedia page",
        "value": "https://en.wikipedia.org/wiki/Seattle_Center_Monorail"
       }
     ]
   }
}

```

### Additional information on hero cards

Teams SDK resources:

* [TypeScript hero card type](https://github.com/microsoft/teams.ts/blob/main/packages/api/src/models/card/hero-card.ts)
* [C# attachment model and card content types](https://github.com/microsoft/teams.net/blob/main/src/Microsoft.Teams.Apps/Schema/TeamsAttachment.cs)

Use the hero card content type, `application/vnd.microsoft.card.hero`, when you create the attachment. For attachment APIs, see [Card examples](#card-examples).

## List card

The list card has been added by Teams to provide functions beyond what the list collection can provide. The list card provides a scrolling list of items.

### Support for list cards

The following table provides the features that support list cards:

| Bots in Teams | Message extensions | Connectors |
| --- | --- | --- |
| ✔️ | ❌ | ❌ |

### Properties of a list card

The following table provides the properties of a list card:

| Property | Type | Description |
| --- | --- | --- |
| title | Rich text | Title of the card. Maximum two lines. |
| items | Array of list items | Set of items applicable to the card. |
| buttons | Array of action objects | Set of actions applicable to the current card. Maximum 6. |

### Example of a list card

The following code shows an example of a list card:

```json
{
  "contentType": "application/vnd.microsoft.teams.card.list",
  "content": {
    "title": "Card title",
    "items": [
      {
        "type": "file",
        "id": "https://contoso.sharepoint.com/teams/new/Shared%20Documents/Report.xlsx",
        "title": "Report",
        "subtitle": "teams > new > design",
        "tap": {
          "type": "imBack",
          "value": "editOnline https://contoso.sharepoint.com/teams/new/Shared%20Documents/Report.xlsx"
        }
      },
      {
        "type": "resultItem",
        "icon": "https://cdn2.iconfinder.com/data/icons/social-icons-33/128/Trello-128.png",
        "title": "Trello title",
        "subtitle": "A Trello subtitle",
        "tap": {
          "type": "openUrl",
          "value": "http://trello.com"
        }
      },
      {
        "type": "section",
        "title": "Manager"
      },
      {
        "type": "person",
        "id": "JohnDoe@contoso.com",
        "title": "John Doe",
        "subtitle": "Manager",
        "tap": {
          "type": "imBack",
          "value": "whois JohnDoe@contoso.com"
        }
      }
    ],
    "buttons": [
      {
        "type": "imBack",
        "title": "Select",
        "value": "whois"
      }
    ]
  }
}
```

## Connector card for Microsoft 365 Groups

You can work with a connector card for Microsoft 365 Groups that provides a flexible layout with multiple sections, fields, images, and actions. To use this card in a Teams bot, send it as an attachment with the content type `application/vnd.microsoft.teams.card.o365connector`. For differences in how bots and connectors handle card actions, see [Additional information on the connector card for Microsoft 365 Groups](#additional-information-on-the-connector-card-for-microsoft-365-groups).

### Support for connector cards for Microsoft 365 Groups

The following table provides the features that support connector cards for Microsoft 365 Groups:

| Bots in Teams | Message extensions | Connectors |
| --- | --- | --- |
| ✔️ | ✔️ | ✔️ |

### Properties of the connector card for Microsoft 365 Groups

The following table provides the properties of the connector card for Microsoft 365 Groups:

| Property | Type | Description |
| --- | --- | --- |
| title | Rich text | Title of the card. Maximum two lines. |
| summary | Rich text | Required if the card doesn't contain a text property, otherwise optional. The summary property is typically displayed in the notification pop-up in Teams, as a way to quickly determine what the card is all about.<br><br> **Do** always include a summary.<br> **Don't** include the details in the summary. For example, for a Twitter post, a summary might read **New tweet from @someuser** without mentioning the content of the tweet itself. |
| text | Rich text | Text appears under the subtitle. For formatting options, see [card formatting](~/task-modules-and-cards/cards/cards-format.md). |
| themeColor | HEX string | Color that overrides the [`accentColor`](/microsoft-365/extensibility/schema/root?view=m365-app-1.31#accentcolor&preserve-view=true) provided in the app manifest. |

For more information on the properties of the connector card for Microsoft 365 Groups, see [card fields](/outlook/actionable-messages/message-card-reference).

The `themeColor` property is part of the connector card payload, not the app manifest. The app manifest's `accentColor` property requires a six-digit hexadecimal color prefixed with `#`, such as `#4464ee`.

### Additional information on the connector card for Microsoft 365 Groups

Connector cards for Microsoft 365 Groups function properly in Microsoft Teams, including [`ActionCard` actions](/outlook/actionable-messages/card-reference#actioncard-action).

The important difference between using connector cards from a connector and using connector cards in your bot is the handling of card actions. The following table lists the difference:

| Connector | Bot |
| --- | --- |
| The endpoint receives the card payload through HTTP POST. | The `HttpPOST` action triggers an `invoke` activity that sends only the action ID and body to the bot. |

Each connector card can display a maximum of 10 sections, and each section can contain a maximum of five images and five actions.

> [!NOTE]
> Any additional sections, images, or actions in a message do not appear.

All text fields support Markdown and HTML. You can control which sections use Markdown or HTML by setting the `markdown` property in a message. By default, `markdown` is set to `true`. If you want to use HTML instead, set `markdown` to `false`.

If you specify the `themeColor` property, it overrides the [`accentColor`](/microsoft-365/extensibility/schema/root?view=m365-app-1.31#accentcolor&preserve-view=true) property in the app manifest.

To specify the rendering style for `activityImage`, you can set `activityImageType` as shown in the following table:

| Value | Description |
| --- | --- |
| `avatar` | Default, `activityImage` is cropped as a circle. |
| `article` | `activityImage` is displayed as a rectangle and retains its aspect ratio. |

For all other details about connector card properties, see [actionable message card reference](/outlook/actionable-messages/card-reference). The only connector card properties that Teams doesn't support are as follows:

* `heroImage`
* `hideOriginalBody`
* `startGroup` always treated as `true` in Teams
* `originator`
* `correlationId`

### Example of a connector card for Microsoft 365 Groups

The following code shows an example of a connector card for Microsoft 365 Groups:

```json
{
  "contentType": "application/vnd.microsoft.teams.card.o365connector",
  "content": {
    "@type": "MessageCard",
    "@context": "http://schema.org/extensions",
    "summary": "John Doe commented on Trello",
    "title": "Project Tango",
    "sections": [
        {
            "activityTitle": "John Doe commented",
            "activitySubtitle": "On Project Tango",
            "activityText": "\"Here are the designs\"",
            "activityImage": "http://connectorsdemo.azurewebsites.net/images/MSC12_Oscar_002.jpg"
        },
        {
            "title": "Details",
            "facts": [
                {
                    "name": "Labels",
                    "value": "Designs, redlines"
                },
                {
                    "name": "Due date",
                    "value": "Dec 7, 2016"
                },
                {
                    "name": "Attachments",
                    "value": "[final.jpg](http://connectorsdemo.azurewebsites.net/images/WIN14_Jan_04.jpg)"
                }
            ]
        },
        {
            "title": "Images",
            "images": [
                {
                    "image":"http://connectorsdemo.azurewebsites.net/images/MicrosoftSurface_024_Cafe_OH-06315_VS_R1c.jpg"
                },
                {
                    "image":"http://connectorsdemo.azurewebsites.net/images/WIN12_Scene_01.jpg"
                },
                {
                    "image":"http://connectorsdemo.azurewebsites.net/images/WIN12_Anthony_02.jpg"
                }
            ]
        }
    ],
    "potentialAction": [
        {
            "@context": "http://schema.org",
            "@type": "ViewAction",
            "name": "View in Trello",
            "target": [
                "https://trello.com/c/1101/"
            ]
        }
    ]
  }
}
```

## Receipt card

Teams supports receipt cards, which provide a receipt to the user. A receipt card typically contains a list of items, along with tax and total information.

### Support for receipt cards

The following table provides the features that support receipt cards:

| Bots in Teams | Message extensions | Connectors |
| --- | --- | --- |
| ✔️ | ❌ | ❌ |

Receipt cards aren't supported in message extension previews or results. For supported result card types, see [Respond to search commands](../../messaging-extensions/how-to/search-commands/respond-to-search.md#result-response-type).

### Example of a receipt card

:::image type="content" source="../../assets/images/Cards/receipt.png" alt-text="Screenshot shows an example of a receipt card.":::

The following code shows an example of a receipt card:

```json
{
  "contentType": "application/vnd.microsoft.card.receipt",
  "content": {
    "title": "John Doe",
    "facts": [
      {
        "key": "Order Number",
        "value": "1234"
      },
      {
        "key": "Payment Method",
        "value": "VISA 5555-****"
      }
    ],
    "items": [
      {
        "title": "Data Transfer",
        "image": {
          "url": "https://github.com/amido/azure-vector-icons/raw/master/renders/traffic-manager.png"
        },
        "price": "$ 38.45",
        "quantity": "368"
      },
      {
        "title": "App Service",
        "image": {
          "url": "https://github.com/amido/azure-vector-icons/raw/master/renders/cloud-service.png"
        },
        "price": "$ 45.00",
        "quantity": "720"
      }
    ],
    "total": "$ 90.95",
    "tax": "$ 7.50",
    "buttons": [
      {
        "type": "openUrl",
        "title": "More information",
        "image": "https://account.windowsazure.com/content/6.10.1.38-.8225.160809-1618/aux-pre/images/offer-icon-freetrial.png",
        "value": "https://azure.microsoft.com/en-us/pricing/"
      }
    ]
  }
}
```

### Additional information on receipt cards

The JSON example shows the receipt card attachment format. Use `application/vnd.microsoft.card.receipt` as the content type and the receipt object as the attachment content. For Teams SDK attachment APIs, see [Card examples](#card-examples).

> [!NOTE]
> The Teams SDK APIs linked in this article don't provide a typed receipt card helper. Use a generic attachment for the receipt payload rather than assuming that a typed helper is available.

## Sign in card

The sign in card in Teams requests that a user signs in. It supports the `signin` and `openUrl` actions.

The sign in action can be used from any card in Teams, not just the sign in card. For more information, see [Add authentication to your Teams bot](~/bots/how-to/authentication/add-authentication.md).

### Support for sign in cards

The following table provides the features that support sign in cards:

| Bots in Teams | Message extensions | Connectors |
| --- | --- | --- |
| ✔️ | ❌ | ❌ |

### Additional information on sign in cards

Teams SDK resources:

* [TypeScript sign in card type](https://github.com/microsoft/teams.ts/blob/main/packages/api/src/models/sign-in/sign-in-card.ts)
* [C# attachment model](https://github.com/microsoft/teams.net/blob/main/src/Microsoft.Teams.Apps/Schema/TeamsAttachment.cs)

Use `application/vnd.microsoft.card.signin` as the attachment content type. A sign in card isn't an OAuth card, which uses `application/vnd.microsoft.card.oauth`. For attachment APIs, see [Card examples](#card-examples).

## Thumbnail card

You can work with a thumbnail card that is used for sending a simple actionable message. A card that typically contains a single thumbnail image, one or more buttons, and text.

### Support for thumbnail cards

The following table provides the features that support thumbnail cards:

| Bots in Teams | Message extensions | Connectors |
| --- | --- | --- |
| ✔️ | ✔️ | ❌ |

:::image type="content" source="../../assets/images/Cards/thumbnail.png" alt-text="Screenshot shows an example of a thumbnail card.":::

### Properties of a thumbnail card

The following table provides the properties of a thumbnail card:

| Property | Type | Description |
| --- | --- | --- |
| title | Rich text | Title of the card. Maximum two lines. |
| subtitle | Rich text | Subtitle of the card. Maximum two lines. |
| text | Rich text | Text appears under the subtitle. For formatting options, see [card formatting](~/task-modules-and-cards/cards/cards-format.md). |
| images | Array of images | Image displayed at the top of the card. Aspect ratio 1:1 square. |
| buttons | Array of action objects | Set of actions applicable to the current card. Maximum 6. |
| tap | Action object | Activated when the user taps on the card itself. |

### Example of a thumbnail card

The following code shows an example of a thumbnail card:

```json
{
  "contentType": "application/vnd.microsoft.card.thumbnail",
  "content": {
    "title": "Bender",
    "subtitle": "tale of a robot who dared to love",
    "text": "Bender Bending Rodríguez is a main character in the animated television series Futurama. He was created by series creators Matt Groening and David X. Cohen, and is voiced by John DiMaggio",
    "images": [
      {
        "url": "https://upload.wikimedia.org/wikipedia/en/a/a6/Bender_Rodriguez.png",
        "alt": "Bender Rodríguez"
      }
    ],
    "buttons": [
      {
        "type": "imBack",
        "title": "Thumbs Up",
        "image": "http://moopz.com/assets_c/2012/06/emoji-thumbs-up-150-thumb-autox125-140616.jpg",
        "value": "I like it"
      },
      {
        "type": "imBack",
        "title": "Thumbs Down",
        "image": "http://yourfaceisstupid.com/wp-content/uploads/2014/08/thumbs-down.png",
        "value": "I don't like it"
      },
      {
        "type": "openUrl",
        "title": "I feel lucky",
        "image": "http://thumb9.shutterstock.com/photos/thumb_large/683806/148441982.jpg",
        "value": "https://www.bing.com/images/search?q=bender&qpvt=bender&qpvt=bender&qpvt=bender&FORM=IGRE"
      }
    ],
    "tap": {
      "type": "imBack",
      "value": "Tapped it!"
    }
  }
}
```

### Additional information

Teams SDK resources:

* [TypeScript thumbnail card type](https://github.com/microsoft/teams.ts/blob/main/packages/api/src/models/card/thumbnail-card.ts)
* [C# attachment model and card content types](https://github.com/microsoft/teams.net/blob/main/src/Microsoft.Teams.Apps/Schema/TeamsAttachment.cs)

Use the thumbnail card content type, `application/vnd.microsoft.card.thumbnail`, when you create the attachment. For attachment APIs, see [Card examples](#card-examples).

## Card collections

Card collections contain multiple Adaptive, hero, or thumbnail card attachments in one message. Set the message's `attachmentLayout` property to `carousel` for a horizontal carousel or `list` for a vertically stacked list.

### Carousel collection

The carousel layout shows a carousel of cards, optionally with associated action buttons. For Teams SDK layout APIs, see [Syntax for carousel collections](#syntax-for-carousel-collections).

#### Support for carousel collections

The following table provides the features that support carousel collections:

| Bots in Teams | Message extensions | Connectors |
| --- | --- | --- |
| ✔️ | ❌ | ❌ |

> [!NOTE]
> A carousel can display a maximum of ten cards per message.

#### Properties of a carousel card

Properties of a carousel card are same as the hero and thumbnail cards.

#### Example of a carousel collection

:::image type="content" source="../../assets/images/Cards/carousel.png" alt-text="Screenshot shows an example of a carousel collection.":::

The following code shows an example of a carousel collection:

```json
{
 "attachmentLayout": "carousel",
 "attachments":[
    {
      "contentType": "application/vnd.microsoft.card.adaptive",
      "content": {
        "type": "AdaptiveCard",
        "version": "1.0",
        "body": [
          {
            "type": "Container",
            "items": [
              {
                "type": "TextBlock",
                "size": "extraLarge",
                "weight": "bolder",
                "text": "Welcome to Employee Connect",
                "height": "stretch"
              },
              {
                "type": "TextBlock",
                "size": "medium",
                "weight": "bolder",
                "text": "Add events to your calendar",
                "height": "stretch"
              },
              {
                "type": "TextBlock",
                "weight": "bolder",
                "text": "The bot can send \r\rnotification to remind \r\ryou about the latest \r\revents and trainings.",
                "wrap": true,
                "height": "stretch"
              },
              {
                "type": "ColumnSet",
                "columns": [
                  {
                    "type": "Column",
                    "items": [],
                    "height": "stretch"
                  }
                ]
              },
              {
                "type": "ColumnSet",
                "columns": [
                  {
                    "type": "Column",
                    "items": [],
                    "height": "stretch"
                  }
                ]
              }
            ]
          }
        ],
        "actions": [
          {
            "type": "Action.Submit",
            "title": "Let's get started"
          }
        ]
      }
    },
    {
      "contentType": "application/vnd.microsoft.card.adaptive",
      "content": {
        "type": "AdaptiveCard",
        "version": "1.2",
        "body": [
          {
            "type": "Container",
            "items": [
              {
                "type": "TextBlock",
                "size": "large",
                "weight": "bolder",
                "text": "Employee connect"
              },
              {
                "type": "TextBlock",
                "text": "The bot can send notifications \r\rto remind you about the latest \r\r events and trainings",
                "wrap": true
              },
              {
                "type": "ColumnSet",
                "columns": [
                  {
                    "type": "Column",
                    "items": [],
                    "height": "stretch"
                  }
                ]
              },
              {
                "type": "ColumnSet",
                "columns": [
                  {
                    "type": "Column",
                    "items": [],
                    "height": "stretch"
                  }
                ]
              }
            ]
          }
        ],
        "actions": [
          {
            "type": "Action.Submit",
            "title": "Let's get started"
          }
        ]
      }
    },
    {
      "contentType": "application/vnd.microsoft.card.adaptive",
      "content": {
        "type": "AdaptiveCard",
        "version": "1.0",
        "body": [
          {
            "type": "Container",
            "items": [
              {
                "type": "TextBlock",
                "size": "large",
                "weight": "bolder",
                "text": "Employee Connect final"
              },
              {
                "type": "TextBlock",
                "weight": "bolder",
                "text": "Create and manage your tasks",
                "wrap": true
              },
              {
                "type": "TextBlock",
                "text": "The app identifies all your pending tasks \r\r and helps you manage everything at \r\r one place.",
                "wrap": true
              },
              {
                "type": "TextBlock",
                "weight": "bolder",
                "text": "Try these commands \r\r- Pending Submissions \r\r- Pending Approvals- My Tools",
                "wrap": true,
                "height": "stretch"
              }
            ]
          }
        ],
        "actions": [
          {
            "type": "Action.Submit",
            "title": "Let's get started"
          }
        ]
      }
    }
  ]
}
```

#### Syntax for carousel collections

Set `attachmentLayout` to `carousel` on the message that contains the card attachments. In Teams SDK, use the TypeScript [`withAttachmentLayout`](https://github.com/microsoft/teams.ts/blob/main/packages/api/src/activities/message/message.ts) method with the value `carousel`, or the C# [`WithAttachmentLayout`](https://github.com/microsoft/teams.net/blob/main/src/Microsoft.Teams.Apps/MessageActivityInput.cs) method with `AttachmentLayoutType.Carousel`.

### List collection

The list layout shows a vertically stacked list of cards, optionally with associated action buttons.

#### Support for list collections

The following table provides the features that support list collections:

| Bots in Teams | Message extensions | Connectors |
| --- | --- | --- |
| ✔️ | ✔️ | ❌ |

#### Example of a list collection

:::image type="content" source="../../assets/images/Cards/list.png" alt-text="Screenshot shows an example of a list collection.":::

Properties of list collections are same as the hero or thumbnail cards.

A list can display a maximum of 10 cards per message.

> [!NOTE]
> Some combinations of list cards aren't yet supported on iOS and Android.

#### Syntax for list collections

Set `attachmentLayout` to `list` on the message that contains the card attachments. In Teams SDK, use the TypeScript [`withAttachmentLayout`](https://github.com/microsoft/teams.ts/blob/main/packages/api/src/activities/message/message.ts) method with the value `list`, or the C# [`WithAttachmentLayout`](https://github.com/microsoft/teams.net/blob/main/src/Microsoft.Teams.Apps/MessageActivityInput.cs) method with `AttachmentLayoutType.List`.

## Cards not supported in Teams

The following card types aren't supported in Teams:

* Animation cards
* Audio cards
* Video cards

## Code samples

| Sample name | Description | TypeScript | C# | Python |
| --- | --- | --- | --- | --- |
| Bot Cards | Demonstrates Adaptive Card actions and visibility toggling with Teams SDK. | [View](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-cards/nodejs/bot-cards) | [View](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-cards/dotnet/bot-cards) | [View](https://github.com/OfficeDev/Microsoft-Teams-Samples/tree/main/samples/TeamsSDK/bot-cards/python/bot-cards) |

This sample focuses on Adaptive Cards. It doesn't demonstrate all the card types listed in this article. Follow the language-specific sample instructions to configure and install the app.

## See also

* [Cards and dialogs](../cards-and-task-modules.md)
* [Building Adaptive Cards](build-with-teams-sdk.md)
* [Executing Actions](executing-actions.md)
* [Up to date cards](~/task-modules-and-cards/cards/universal-actions-for-adaptive-cards/up-to-date-views.md)
* [Work with Universal Actions for Adaptive Cards](~/task-modules-and-cards/cards/universal-actions-for-adaptive-cards/work-with-universal-actions-for-adaptive-cards.md)
* [Adaptive Cards overflow menu](~/task-modules-and-cards/cards/cards-format.md#adaptive-cards-overflow-menu)
* [Create connectors for Microsoft 365 Groups](../../webhooks-and-connectors/how-to/connectors-creating.md)
