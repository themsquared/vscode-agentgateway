# 002 - Add the gateway models to VS Code

In this lab you add GPT-5.4 and Claude Sonnet 5.5 to VS Code. Both come from agentgateway through one "Custom Endpoint" model provider, and VS Code only stores the gateway API key.

## Pre-requisites

- Lab [001](001-install-agentgateway.md) is done and `docker logs agentgateway` shows `loaded config`
- VS Code 1.150 or newer
- The `AGW_API_KEY` value you printed in lab 001

## Lab Objectives

- Open a folder in VS Code and trust it
- Add a Custom Endpoint model provider that points at agentgateway
- Pick a gateway model in Chat and send a first message

## Step 1: Open a folder for your agent

Create an empty folder. You add files to it in labs 003 and 004.

```bash
mkdir -p ~/my-agent
```

In VS Code, choose **File > Open Folder...** and open `~/my-agent`.

If VS Code shows the Copilot welcome screen, you can skip the GitHub sign-in. Click **Continue without Signing In**. Models you bring yourself work without a GitHub account.

![VS Code welcome screen with Continue without Signing In](images/01-welcome-continue-without-signin.png)

VS Code asks whether you trust the folder. Click **Trust Folder & Continue**. Chat, agents and MCP servers stay switched off in folders you have not trusted.

![Trust folder dialog](images/02-trust-folder.png)

## Step 2: Open the Language Models editor

Open the Command Palette with **Cmd+Shift+P** (macOS) or **Ctrl+Shift+P** (Windows and Linux), type `Manage Language Models`, and press Enter on **Chat: Manage Language Models**.

![Command Palette with Chat: Manage Language Models](images/03-palette-manage-language-models.png)

The Language Models editor opens. It lists the models VS Code can use. Click **Add Models**.

![Language Models editor](images/04-language-models-editor.png)

## Step 3: Add agentgateway as a Custom Endpoint

From the **Add Models** menu, choose **Custom Endpoint**. This provider works with any server that speaks the OpenAI Chat Completions API, and agentgateway does.

![Add Models menu with Custom Endpoint](images/05-add-models-custom-endpoint.png)

VS Code asks three questions at the top of the window.

1. Group name: type `agentgateway` and press Enter. This is the label you see in the model picker.

   ![Group name prompt](images/06-group-name.png)

2. API key: paste your `AGW_API_KEY` value and press Enter. VS Code keeps it in the operating system's secret store. It sends it to the gateway as `Authorization: Bearer <key>`, which is the header the gateway checks.

   ![API key prompt](images/07-api-key.png)

3. API type: choose **Chat Completions**.

   ![API type picker](images/08-api-type.png)

> **Note:** Choose Chat Completions for the Anthropic models too. The gateway translates the request for Anthropic. If you choose the Messages API type, VS Code sends the key in an `x-api-key` header, and the gateway rejects it with 401 because it reads the key from `Authorization`.

## Step 4: List the models

VS Code now opens `chatLanguageModels.json` with a `models` entry for you to fill in. Leave the `name`, `vendor`, `apiKey` and `apiType` lines as VS Code wrote them. The `apiKey` line points at the secret VS Code stored, something like `${input:chat.lm.secret.2882ebd4}`.

Replace the `models` array with this one:

```json
"models": [
  {
    "id": "openai/gpt-5.4",
    "name": "GPT-5.4 (agentgateway)",
    "url": "http://localhost:4000/v1/chat/completions",
    "toolCalling": true,
    "vision": true,
    "maxInputTokens": 128000,
    "maxOutputTokens": 16000
  },
  {
    "id": "anthropic/claude-sonnet-5-5",
    "name": "Claude Sonnet 5.5 (agentgateway)",
    "url": "http://localhost:4000/v1/chat/completions",
    "toolCalling": true,
    "vision": true,
    "maxInputTokens": 128000,
    "maxOutputTokens": 16000
  }
]
```

The `id` is the model name VS Code sends to the gateway. The `openai/` or `anthropic/` prefix picks the provider, and the gateway removes it before it calls the provider. `toolCalling: true` is required: agent mode only offers models that can call tools.

Your file should look like this. Save it with **Cmd+S** or **Ctrl+S**.

![chatLanguageModels.json with two gateway models](images/09-models-json.png)

> **Note:** To edit this file later, run **Chat: Open Language Models (JSON)** from the Command Palette.

Go back to the **Language Models** tab. Both models are listed under **agentgateway**, with the Tools and Vision capabilities.

![Language Models editor listing the two gateway models](images/10-models-listed.png)

## Step 5: Chat through the gateway

Open the Chat view with **Ctrl+Cmd+I** (macOS) or **Ctrl+Alt+I** (Windows and Linux). Click the model picker at the bottom of the chat box, then click the **agentgateway** tab. Choose **Claude Sonnet 5.5 (agentgateway)**.

![Model picker with the agentgateway tab open](images/11-model-picker.png)

Type a message and press Enter:

```
Whats your favorite poem? Answer in one line, then tell me which model you are.
```

![First chat reply through agentgateway](images/12-first-chat.png)

Confirm that the request went through the gateway:

```bash
docker logs --since 2m agentgateway 2>&1 | grep 'chat/completions' | grep -o -E 'http.response.status_code=[0-9]+|gen_ai.request.model=[^ ]+' | tail -2
```

Expected output:

```
http.response.status_code=200
gen_ai.request.model=claude-sonnet-5-5
```

The model name in the log has no `anthropic/` prefix because the gateway removed it before it called Anthropic.

Next: [003 - Connect the MCP server with Entra sign-in](003-vscode-mcp-entra-oauth.md).
