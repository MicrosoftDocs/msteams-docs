---
title: Test and debug your Teams app locally or in the cloud
description: Learn options for testing and debugging Microsoft Teams agents and apps locally, through a local HTTPS tunnel in Teams, or in a cloud-hosted environment.
ms.localizationpriority: medium
ms.topic: article
ms.date: 11/30/2026
---

<a id="choose-a-test-setup-and-debug-your-teams-agent-or-app"></a>

# Choose a test setup and debug your Teams app

Teams apps can include conversational agents or bots, tabs, and other capabilities. Choose a testing setup based on the capability you're testing. In this article, the agent or bot runtime is the server-side code that handles messages and activities. The Teams app is the complete experience defined by an app manifest and installed through an app package.

* **Purely local**: For agents and bots with a locally running messaging endpoint, you can test your experience in [Microsoft 365 Agents Playground](~/toolkit/debug-your-agents-playground.md), a local testing environment that simulates agent and bot interactions without tunneling or Teams app and bot registration. Agents Playground doesn't support declarative agents. For other content, you can run locally in your browser and address content through `http://localhost`.
* **Locally hosted in Teams**: Run your app's services locally and expose them through an HTTPS tunnel using [Microsoft dev tunnels](/azure/developer/dev-tunnels/get-started). Then [create a Teams app package](~/concepts/build-and-test/apps-package.md) and [upload it to Teams](~/concepts/deploy-and-publish/apps-upload.md). You can interact with the app in the Teams client while debugging its locally running services.
* **Cloud-hosted in Teams**: Host your app's services on an externally accessible server or cloud provider of your choice. Then [create a Teams app package](~/concepts/build-and-test/apps-package.md) and [upload it to Teams](~/concepts/deploy-and-publish/apps-upload.md) to test the complete experience.

Run the experience from your own computer for purely local or local Teams testing. By doing this, you can compile and run within your integrated development environment and take full advantage of techniques, such as breakpoints and step debugging.

> [!NOTE]
> For production-scale debugging and testing, we recommend that you follow your own company guidelines to ensure you are able to support testing, staging, and deployment through your own processes.

Use multiple manifests and packages to maintain separation between production and development services. For example, you might choose to register separate development and production bots and create appropriate packages to upload them in your testing environment. We also recommend that you upload and test your production package before submitting your app for publishing in our Microsoft Teams Store or distributing to customers.

## Purely local

Use Microsoft 365 Agents Playground to test your agent's or bot's core logic, exchange messages, and preview Adaptive Cards in a browser. This workflow applies to agents and bots with a locally running messaging endpoint, not declarative agents. You can also use mock data and activity triggers to simulate supported Teams scenarios, such as a member joining a team. You don't need a Microsoft 365 developer tenant for anonymous local testing.

> [!NOTE]
> Agents Playground simulates supported Teams activities and APIs, including roster calls, with mock data. It doesn't process your app manifest or reproduce every Teams feature. For supported scenarios and restrictions, see [Agents Playground limitations](~/toolkit/debug-your-agents-playground.md#limitations). Test your app in the Teams client to validate real service integration and features that aren't supported in Agents Playground.

Before launching Playground, choose the channel and authentication settings for your local project:

* To simulate Teams-specific activities, select the `msteams` channel. Agents Toolkit launches Playground with the `emulator` channel by default. Change it with the `DEFAULT_CHANNEL_ID` environment variable or use `--channel-id msteams` for a standalone launch. For more information, see [Multiple channel support](~/toolkit/debug-your-agents-playground.md#multiple-channel-support).
* Agents Playground supports anonymous and authenticated testing. For anonymous testing, use your project's local development configuration. If your agent or bot requires authentication, configure Microsoft Entra ID app registrations for Playground and the agent or bot runtime. These identity configurations are distinct from the Teams app package and bot registration. For setup details, see [Configure Agents Playground for authentication](~/toolkit/debug-your-agents-playground.md#configure-agents-playground-for-authentication). Keep local development settings separate from production settings, and don't disable production authentication for local testing.

To debug an agent or bot project with Microsoft 365 Agents Toolkit in Visual Studio Code:

1. Install the [Agents Playground prerequisites](~/toolkit/debug-your-agents-playground.md#prerequisites).
1. Open your agent or bot project. If it doesn't have an Agents Playground debug configuration, follow [Debug an existing app with Agents Playground](~/toolkit/debug-your-agents-playground.md#debug-an-existing-app-with-agents-playground) to configure it.
1. Apply the channel and authentication settings described above to your local debug configuration. If you change environment variables after Playground starts, stop and restart the debug session to apply them.
1. Set breakpoints in your agent's or bot's message or activity handlers.
1. Open **Run and Debug** (`Ctrl+Shift+D`), select the **Debug in Microsoft 365 Agents Playground** configuration, and press **F5**. The configuration might include **(Preview)** in its name. Agents Playground opens in a browser.
1. Send a message to your agent or bot, inspect its responses and Adaptive Cards, and step through your code when a breakpoint is reached. Use activity triggers to test events supported by the selected channel.

If you run your agent or bot runtime independently of Agents Toolkit, install and launch the standalone Playground as described in [Test your agent locally in Microsoft 365 Agents Playground](/microsoft-365/agents-sdk/test-with-toolkit-project#start-your-project-by-cloning-or-with-the-cli). Run the runtime locally and set Playground's `--app-endpoint` option to its actual messaging endpoint, using the port configured in your project.

## Locally hosted

For HTTPS-based testing in Teams, the services your app uses must be publicly accessible over HTTPS. You can publish your code to the cloud or expose your app's locally running services with tunneling software. For a conversational capability, the agent or bot runtime runs locally, while you interact with the agent or bot through the Teams client over a public HTTPS tunnel.

Use [Microsoft dev tunnels](/azure/developer/dev-tunnels/get-started) to create a public HTTPS address for your locally running service.

To create and host a dev tunnel:

1. Install the `devtunnel` CLI for your operating system. For instructions, see [Install dev tunnels](/azure/developer/dev-tunnels/get-started#install).
1. Start your local service and note the port where it listens.
1. In a separate terminal, sign in, create a tunnel, configure its port, and start hosting it. The following example uses port `3978`. Replace `3978` with your local service's port before running the commands.

   ```console
   devtunnel user login
   devtunnel create --allow-anonymous
   devtunnel port create -p 3978
   devtunnel host
   ```

   The `--allow-anonymous` option lets Teams reach the tunnel without an interactive tunnel sign-in. You still need to sign in to host the tunnel.

   > [!CAUTION]
   > Anonymous tunnel access makes your local endpoint publicly accessible. Use development services only, and keep your agent or bot's authentication enabled. Tunnel access settings don't replace application authentication.

1. Copy the HTTPS service URL printed by `devtunnel host`, such as `https://<tunnel-id>-3978.<region>.devtunnels.ms`. Don't copy the inspection URL. Leave the tunnel running.

To let Teams reach your locally hosted services through the tunnel, update the URLs that point to those services to use the dev tunnel HTTPS address. Depending on your app's capabilities, these URLs may appear in your code, configuration files, or `manifest.json`. Preserve the required URL paths and leave unrelated URLs unchanged.

For an agent or bot built with Teams SDK, also update the messaging endpoint in its bot registration. This setting tells Teams where to deliver messages to the locally running agent or bot. Set it to the dev tunnel HTTPS address followed by `/api/messages`, for example, `https://<tunnel-id>-3978.<region>.devtunnels.ms/api/messages`. A conversational agent also uses a bot registration to configure message delivery.

To update an existing bot registration in [Developer Portal for Teams](https://dev.teams.microsoft.com):

1. Go to **Tools** > **Bot management** and select your existing bot.
1. Select **Configure**.
1. Under **Delivery method**, select **HTTPS endpoint**, enter the dev tunnel HTTPS URL followed by `/api/messages`, and select **Save**.

For details, see [Configure the agent's bot registration](/microsoftteams/platform/agents-in-teams/configure-delivery-methods-for-agents#configure-the-agents-bot-registration). If you manage an Azure Bot resource in the Azure portal instead, see [Configure messaging endpoint](~/bots/how-to/authentication/bot-sso-register-aad.md#configure-messaging-endpoint).

> [!NOTE]
> Creating a different tunnel changes its address. If the address changes, update the affected service URLs and the messaging endpoint in your existing bot registration before testing again. You don't need to create a new bot registration. If you haven't registered your agent or bot yet, see [Register, install, and chat in Teams](~/agents-in-teams/quickstart-create-agent-teams-sdk.md#register-install-and-chat-in-teams).

After updating these settings, keep the agent or bot runtime and the dev tunnel running. Upload and install the Teams app package that includes the agent or bot, then send it a message in Teams to verify connectivity and test Teams-specific functionality.

## Cloud-hosted

You can use any externally addressable service to host your development and production code and their HTTPS endpoints. There's no expectation that your capabilities reside on the same service. We require all domains to be accessed from your Teams apps listed in the [`validDomains`](/microsoft-365/extensibility/schema/root#validdomains) object in the `manifest.json` file.

> [!NOTE]
> To ensure a secure environment, be explicit about the exact domain and subdomains you reference and those domains must be in your control. For example, `*.azurewebsites.net` is not recommended, however `contoso.azurewebsites.net` is recommended.

## Load and run your experience

To load and run your experience within Teams, create a Teams app package and upload it into Teams. The package includes the app manifest that defines the app's capabilities; it doesn't contain the agent or bot runtime code. Packaging and uploading aren't required for testing in Agents Playground. Always test your Teams app in the Teams client before moving it to production. For more information, see:

* [Create the package for your Microsoft Teams app](~/concepts/build-and-test/apps-package.md).
* [Upload your app in Microsoft Teams](~/concepts/deploy-and-publish/apps-upload.md).

## Next step

> [!div class="nextstepaction"]
> [Add test data to your environment](~/concepts/build-and-test/test-data.md)

## See also

* [Microsoft 365 Agents Playground](~/toolkit/debug-your-agents-playground.md)
* [Host a dev tunnel](~/agents-in-teams/quickstart-create-agent-teams-sdk.md#host-a-dev-tunnel)
* [Test by uploading to Teams](../../bots/how-to/debug/locally-with-an-ide.md#test-by-uploading-to-teams)
* [Dev Tools for Microsoft Teams tabs](../../tabs/how-to/developer-tools.md)
* [Test app behavior in different environment](../../toolkit/test-app-behavior.md)
