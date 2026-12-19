# AI Helper for Burp Suite

Sends the HTTP requests you select in Burp to an AI and shows possible vulnerabilities.
Works with Claude, OpenAI, OpenRouter, Amazon Bedrock, Azure OpenAI, Google Gemini, Mistral, xAI, Groq, DeepSeek,
NVIDIA, Hugging Face, Together AI, Ollama, LM Studio and other compatible services.

**Status:** version 1.10.0. An early version that has not been fully tested in Burp yet.

## Install

You need Burp Suite 2024.12 or newer, and an API key or a local AI server.

1. Download [ai-helper-1.10.0.jar](ai-helper-1.10.0.jar).
2. In Burp, open **Extensions > Installed** and click **Add**.
3. Set **Extension type** to **Java**, select the file and click **Next**.
4. Open the new **AI Helper** tab, then **Settings**. Click **Add...**, choose your AI service, enter your key, and save.
5. Under **Models**, click **Load models**, then double-click a model to use it as the main model (or type its name).
6. Click **Test connection**.

## Use

Right-click one or more requests and choose **Extensions > AI Helper**. Check the preview, then click **Send**.
Untick **Mask secrets** in the preview to send that one request or batch without masking.

On the **Results** tab, **Add to Burp issues...** adds the findings to Burp's issue list (Burp Professional), and
**Open test in Repeater...** opens a test the AI suggested in a new Repeater tab. Nothing is sent until you click Send.

Select exactly two requests (both with responses) and choose **Compare the two responses with AI** to have the AI
compare them in one call (useful for access-control and IDOR checks).

**AI passive scan** (Settings > Options, Burp Professional, off by default) sends in-scope Proxy responses to the AI
automatically and raises findings as tentative Burp issues. It only runs while you turn it on; it is scope-gated,
deduplicated, skips non-text and large responses, and is capped per hour. Because it sends traffic to the AI with no
per-request click, and even masked traffic can leak data and each response costs money, it asks you to confirm the
first time you enable it. The setting is global and stays on across restarts and projects until you turn it off.

The **Chat** and **AI requests** tabs can **Export** a session to Markdown or JSON. The AI requests tab also has a
quick-pick list of common goals, editable in Settings > Options.

For Amazon Bedrock, change the region in the base URL. For Azure OpenAI, replace YOUR-RESOURCE with your resource name.

The **Chat** tab lets you ask the AI anything with any provider you added. Pick the provider and model beside
**Ask**; the model list loads once per session. The preview can be turned off per project with
"Don't ask again in this project". Press Enter to send, Shift+Enter for a new line. Your messages show on the
right, the AI's on the left. You can rename a chat, and the list shows its name. If a free OpenRouter model fails,
other free models are tried automatically. A long chat costs more each turn; over the memory limit
(Settings > Options) you are asked once per project to start a new one. Chats are saved in the Burp project
while saving is on, and you can delete them.

## Before you use it

- Your selected traffic goes to the AI service you choose. Only use it on targets you are allowed to test.
- Secrets are masked, but masking can miss some. Always read the preview.
- Burp stores API keys and results without encryption.
- The AI's findings are suggestions. Test each one yourself.

Includes [Gson](https://github.com/google/gson) (Apache License 2.0).
