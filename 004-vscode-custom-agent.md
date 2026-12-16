# 004 - Create a custom agent

So far you picked the model and asked for the tool in every prompt. A custom agent saves those choices in a file. Anyone who opens the folder gets the same agent, with the same gateway model and the same gateway tools.

## Pre-requisites

- Labs [001](001-install-agentgateway.md) to [003](003-vscode-mcp-entra-oauth.md) are done
- **MCP: List Servers** shows `agentgateway` as **Running**

## Lab Objectives

- Write an `.agent.md` file that pins a gateway model and the gateway MCP tools
- Select the agent in Chat and run it

## Step 1: Write the agent file

VS Code loads custom agents from `.github/agents/` in the workspace. Create one:

```bash
mkdir -p ~/my-agent/.github/agents
cat > ~/my-agent/.github/agents/repo-researcher.agent.md <<'EOF'
---
name: Repo Researcher
description: Answers questions about public GitHub repos using DeepWiki through agentgateway.
model: Claude Sonnet 5.5 (agentgateway) (customendpoint)
tools: ['agentgateway/*']
---
You answer questions about public GitHub repositories.

- Use the `ask_wiki_question` tool from the agentgateway MCP server. Pass the repo as `owner/name`.
- Do not call `read_wiki_contents`. Its response is too large for the gateway's default 2 MiB buffer.
- Answer in short bullets and name the repo you looked at.
EOF
```

The header between the `---` lines sets up the agent:

- `model` is the model's name from lab 002 followed by its provider in parentheses. For models you add yourself, the provider is `customendpoint`. A name without the provider part only matches GitHub Copilot's own models.
- `tools: ['agentgateway/*']` gives the agent every tool from the `agentgateway` server in `.mcp.json`, and nothing else.

Everything under the header is the agent's instructions.

## Step 2: Run the agent

Open a new chat (Command Palette, **Chat: New Chat**). Click the mode picker at the bottom left of the chat box, where it says **Agent**. **Repo Researcher** is in the list.

![Agent picker with Repo Researcher](images/21-custom-agent-picker.png)

Choose **Repo Researcher** and ask a question:

```
What is agentgateway/agentgateway and what does its MCP authentication support?
```

Approve the tool calls with **Allow Once**, as in lab 003. The agent calls DeepWiki through the gateway and answers in bullets.

![Repo Researcher answer](images/22-custom-agent-answer.png)

> **Note:** VS Code keeps the model you last picked in a chat. If you chose a model in that chat before you switched to the agent, VS Code keeps your choice. In the screenshot above it stayed on GPT-5.4. Start a new chat and select the agent first to get the model from the agent file.

Optional next: [005 - Use the same gateway from Cursor](005-cursor-gateway-models-mcp.md). Do it before the cleanup below, because it uses the same gateway.

## Cleanup

Stop and remove the gateway:

```bash
docker rm -f agentgateway
```

In VS Code, remove the models: run **Chat: Open Language Models (JSON)** and delete the `agentgateway` entry, or delete the group from the **Chat: Manage Language Models** editor.

To sign VS Code out of the gateway, click the Accounts icon at the bottom left, choose **Manage Dynamic Authentication Providers...**, tick `localhost:4000`, and click **OK** to remove it.

If you created the Entra app only for this guide, delete `agentgateway-mcp` from **App registrations** in the Entra admin center.
