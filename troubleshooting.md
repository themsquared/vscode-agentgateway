# Troubleshooting

We hit each VS Code error below while building this guide. The two Cursor rows come from Cursor's own code and community reports, not from a test run. Start with the gateway log. It usually names the cause:

```bash
docker logs --since 5m agentgateway 2>&1 | grep -E 'error|status_code=(4|5)[0-9][0-9]' | tail -5
```

| What you see | Cause | Fix |
|---|---|---|
| Chat says `Last error: 502 token expired or invalid: 403`. The gateway log shows `reason=Guardrail` and `"guard": "regex", "action": "reject"` | Copilot puts an email address in its system prompt. A regex guardrail with `action: reject` blocks every chat request. | Use `action: mask` for the email rule, as in lab 001. The model then sees `<EMAIL_ADDRESS>` and the request goes through. |
| Chat says `` `temperature` is deprecated for this model `` (HTTP 400) for a Claude model | VS Code always sends `temperature` and `top_p`. Current Claude models reject `temperature`. | Add `temperature: "null"` and `top_p: "null"` under `transformation` on the `anthropic/*` model, as in lab 001. |
| Chat says `token expired or invalid: 401` for a Claude model. The gateway log shows `url.path=/v1/messages` and `no API Key found` | The model uses the Messages API type. VS Code then sends the key in `x-api-key`, and the gateway only reads `Authorization: Bearer`. | Set the model's `url` to `http://localhost:4000/v1/chat/completions` and remove `"apiType": "messages"`. The gateway translates for Anthropic. |
| Chat says `token expired or invalid: 401` for every model, and the gateway log shows `no API Key found` or an invalid key | The key in VS Code does not match `AGW_API_KEY`, or the gateway started without that variable. | Recreate the container with the right `AGW_API_KEY` exported (lab 001, Step 4). In VS Code, delete the `agentgateway` group in **Chat: Manage Language Models** and add it again with the right key (lab 002). |
| The Microsoft page shows an error after you sign in, and VS Code never gets the token | The app registration does not allow VS Code's redirect URI. | Add `http://127.0.0.1/` and `https://vscode.dev/redirect` under **Authentication > Mobile and desktop applications** (lab 001, Step 1, item 5). |
| After a failed or cancelled sign-in, **Authenticate** does nothing | VS Code is still holding the old sign-in attempt. | Run **Developer: Reload Window** from the Command Palette, then choose **Authenticate** again. |
| A tool call fails. The gateway log shows `body exceeded buffer limit` | The tool's response is larger than the gateway's MCP response buffer (2 MiB by default). DeepWiki's `read_wiki_contents` returns the whole wiki for a repo. | Use `ask_wiki_question` or `read_wiki_structure`, or tell the agent not to call `read_wiki_contents`, as the lab 004 agent does. |
| A tool call fails. The gateway log shows `upstream call timeout` | DeepWiki took too long to answer a broad question. | Ask a narrower question, or try again. |
| The custom agent runs on a different model than its `model:` line | The chat already had a model picked, or the `model:` value does not match. | Start a new chat and select the agent first. Write the model as `<model name> (customendpoint)`. |
| Chat, agents and MCP servers are missing | The folder is not trusted. | Run **Workspaces: Manage Workspace Trust** and trust the folder. |
| Cursor: the chat hangs and the gateway log shows nothing | Cursor calls custom models from its own servers, which can't reach `localhost`. | Give the gateway a public HTTPS address and use it, plus `/v1`, as **Override OpenAI Base URL** (lab 005, Step 1). |
| Cursor: the MCP sign-in ends with a Microsoft error page | The Entra app is missing Cursor's redirect URIs. | Add `cursor://anysphere.cursor-mcp/oauth/callback` and `http://localhost:8787/callback` under **Authentication > Mobile and desktop applications** (lab 001, Step 1, item 5). |

## Screenshots of the errors

The 403 from the email guardrail (`action: reject`):

![Chat error caused by the reject guardrail](images/90-error-403-guardrail.png)

The failed `read_wiki_contents` call (buffer limit), with the agent asking to try other tools:

![Failed Read Wiki Contents tool call](images/92-error-buffer-limit.png)
