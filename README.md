# AI Helper for Burp Suite

Sends the HTTP requests you select in Burp to an AI and shows possible vulnerabilities.
Works with Claude, OpenAI, OpenRouter, Groq, DeepSeek, NVIDIA, Ollama, LM Studio and compatible services.

**Status:** version 1.2.1. An early version that has not been fully tested in Burp yet.

## Install

You need Burp Suite 2024.12 or newer, and an API key or a local AI server.

1. Download [ai-helper-1.2.1.jar](ai-helper-1.2.1.jar).
2. In Burp, open **Extensions > Installed** and click **Add**.
3. Set **Extension type** to **Java**, select the file and click **Next**.
4. Open the new **AI Helper** tab, then **Settings**. Click **Add...**, choose your AI service, enter your key and model, and save.
5. Click **Test connection**.

## Use

Right-click one or more requests and choose **Extensions > AI Helper**. Check the preview, then click **Send**.

## Before you use it

- Your selected traffic goes to the AI service you choose. Only use it on targets you are allowed to test.
- Secrets are masked, but masking can miss some. Always read the preview.
- Burp stores API keys and results without encryption.
- The AI's findings are suggestions. Test each one yourself.

Includes [Gson](https://github.com/google/gson) (Apache License 2.0).
