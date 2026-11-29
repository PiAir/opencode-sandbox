# OpenCode 2.0 in a sandbox with Docker Desktop

These files accompany the following video:

- ▶ **English:** [OpenCode 2.0 in a Docker Sandbox](https://www.youtube.com/watch?v=IGjiQLE4G9o)
- ▶ **Dutch:** [Hoe draai je OpenCode 2.0 in een Sandbox](https://youtu.be/zheHoxJlrpE)

They let you run the AI agent OpenCode 2.0 in an isolated Linux environment (a *sandbox*) on your Windows 11 computer. Of the files on your computer, the agent can only access those in your project folder.

The language models do not run in the sandbox. By default, the project is set up for NOLAI (chat.nolai.nl), but you can also use **OpenAI, Claude (Anthropic), OpenRouter** or another OpenAI-compatible provider. See [Using another provider](#using-another-provider).

---

## What's included?

| File | What it does |
|---|---|
| `docker-compose.yml` | The recipe for the sandbox: a Linux container with Node.js that runs OpenCode 2.0 as a server on port **4069**. |
| `opencode.jsonc` | The OpenCode configuration, including the NOLAI models (Qwen 3.8, Clef 27B and others). |
| `.env.example` | A template for your own `.env` file, which holds your password and API key. |
| `.gitignore` | Keeps `.env` and other local files out of Git. |
| `LICENSE` | The MIT License, which covers the files in this project. |
| `README.md` | This guide. |

## What do you need?

- A computer running **Windows 11** (64-bit), with administrator rights.
- An **internet connection**. Docker downloads the Linux environment the first time, and OpenCode is installed from the internet when the container starts.
- An **API key** for NOLAI or another provider (see step 4).

Already have WSL 2 and Docker Desktop? Go straight to step 3.

---

## Step 1: Install WSL 2

On Windows, Docker Desktop runs on top of WSL 2 (Windows Subsystem for Linux).

1. **Right-click the Start button** and choose **Terminal (Admin)**.
2. Type this command and press Enter:

   ```powershell
   wsl --install --no-distribution
   ```

   The `--no-distribution` option skips installing Ubuntu. You don't need it, because Docker sets up its own small Linux environment.
3. **Restart your computer.**

## Step 2: Install Docker Desktop

1. Download Docker Desktop for Windows from the official site: https://docs.docker.com/desktop/setup/install/windows-install/
2. Run the installer (`Docker Desktop Installer.exe`).
3. Make sure **"Use WSL 2 instead of Hyper-V"** is selected.
4. Finish the installation, start Docker Desktop and accept the terms. You don't need to create an account.

**Save resources (optional).** Open the settings in Docker Desktop (the gear icon at the top right):

- **General:** clear *Start Docker Desktop when you sign in to your computer*. Docker then only starts when you ask it to.
- **Resources → Advanced:** turn on **Resource Saver**. Docker then frees up memory when no containers are running.
- **Kubernetes:** leave this off. It uses a lot of memory and you don't need it here.

Docker Desktop is running when you see the **whale icon** in your taskbar.

## Step 3: Prepare your project folder

1. Put these files in a folder where the agent is allowed to work, for example `C:\Users\<your name>\Projects\opencode-sandbox`. If you downloaded a ZIP file, extract it there.
   **This is the only folder on your computer that is shared with the agent.** Only put files in it that the agent may read and change.
2. Make a copy of `.env.example` and name it **`.env`**: a dot, then `env`, with nothing after it.
3. Open `.env` in Notepad and fill in your password:

   ```
   MY_PASSWORD=choose-a-strong-password
   ```

   You will use `MY_PASSWORD` to log in to OpenCode. You add your API key in step 4.

> ⚠️ **Watch out with Notepad:** Notepad sometimes adds `.txt` to the file name when you save. You then end up with `.env.txt` or `docker-compose.yml.txt`, and the sandbox won't work.
> In File Explorer, turn on **View → Show → File name extensions** to see the real file names. In **Save as**, choose *All files (\*.\*)*.

## Step 4: Add an API key

OpenCode provides the hands (the *harness* that does the work). The brains are the language models, which run at a provider. You need an API key to use them.

**Using NOLAI?** You need an account on chat.nolai.nl.

1. Log in at https://chat.nolai.nl.
2. Create an API key. In chat.nolai.nl (Open WebUI), this is usually under **Settings → Account → API keys**.
3. Paste the key after `NOLAI_API_KEY=` in your `.env`.

The available models are listed in `opencode.jsonc`. You don't need to change anything there.

**Not using NOLAI?** Follow [Using another provider](#using-another-provider), then continue with step 5.

## Step 5: Start the sandbox

1. Make sure Docker Desktop is running (the whale icon in your taskbar).
2. Open a regular **PowerShell** or **Terminal** window. Use Windows itself, not WSL or Ubuntu.
3. Go to your project folder:

   ```powershell
   cd "C:\Users\<your name>\Projects\opencode-sandbox"
   ```

4. Start the sandbox in the background:

   ```powershell
   docker compose up -d
   ```

   The first time takes a while. Docker downloads the Linux environment, then the container installs OpenCode 2.0 and starts the server.
5. Check the logs to see whether the server is running:

   ```powershell
   docker compose logs -f
   ```

   Wait for the line `server listening on http://0.0.0.0:4069`. Press **Ctrl+C** to stop following the logs; the sandbox keeps running.

## Step 6: Connect

**In your browser (the easiest way)**

1. Go to **http://localhost:4069**.
2. Do you see a screen asking you to connect to a server? Click **"Use password"**.
3. Log in with the password from your `.env` (`MY_PASSWORD`).

**With the OpenCode desktop app (optional)**

1. Install the desktop app separately on Windows (see https://opencode.ai).
2. By default, the app looks for a server at a different address. Choose the option to set your own server address (*Custom Server URL*) and enter `http://localhost:4069`.
3. Log in with the same password.

## Step 7: Get to work

1. In the chat, choose which model to use, for example **Qwen 3.8** or **Clef 27B** if you use NOLAI. You can choose a different model for each conversation.
2. Give the agent a task, such as the one from the video:

   > Download the publicly available exam results from DUO (the Dutch Education Executive Agency), analyze them, and create an Excel workbook and a Word report with charts.

3. The agent writes and runs its scripts in the sandbox. Files it saves in `/workspace` appear in your project folder in Windows.

---

## Using another provider

You can use one provider or several side by side. Everything in `.env` is passed to the sandbox, so you don't need to change `docker-compose.yml`.

### OpenAI, Claude or OpenRouter

OpenCode has built-in support for these providers. Once you add an API key, their models appear automatically. You don't need to add a `providers` section to `opencode.jsonc`.

| Provider | Get an API key | Add to `.env` | Example model for `opencode.jsonc` |
|---|---|---|---|
| OpenAI | https://platform.openai.com/api-keys | `OPENAI_API_KEY=...` | `openai/gpt-6.2-sol` |
| Claude (Anthropic) | https://platform.claude.com/settings/keys | `ANTHROPIC_API_KEY=...` | `anthropic/claude-sonnet-5-5` |
| OpenRouter | https://openrouter.ai/settings/keys | `OPENROUTER_API_KEY=...` | `openrouter/anthropic/claude-sonnet-5.5` |

1. Create an API key with your provider. You may need to set up billing or buy credits first.
2. Open `.env`, remove the `#` in front of your provider's line and fill in your key. Put a `#` in front of `NOLAI_API_KEY` if you don't use NOLAI. For Claude, for example:

   ```
   MY_PASSWORD=choose-a-strong-password
   #NOLAI_API_KEY=your-nolai-key
   ANTHROPIC_API_KEY=your-anthropic-key
   ```

3. Optional: set a default model in `opencode.jsonc`. Remove the `//` in front of the `"model"` line and enter the model you want:

   ```jsonc
   "model": "anthropic/claude-sonnet-5-5",
   ```

   Model names change over time, and your account may not have access to every model. The model picker shows which models OpenCode offers. With OpenRouter, the model ID includes the name of the original provider, so it has two slashes.
4. Start the sandbox (step 5). If it is already running, restart it:

   ```powershell
   docker compose down
   docker compose up -d
   ```

The NOLAI models stay in the model list even without a NOLAI key, but they won't work. To hide them, remove the `nolai` section from `opencode.jsonc`. If you do, make sure a default model on the `"model"` line doesn't start with `nolai/`.

> 💡 **API use is usually billed separately.** The API keys in this guide don't use a ChatGPT or Claude subscription. An agent can make many model calls for a single task, so set a spending limit with your provider where possible.

### Another OpenAI-compatible provider

For another service with an OpenAI-compatible API, such as your organization's own Open WebUI server, add a provider to `opencode.jsonc`. Put it inside the existing `"providers"` section, next to `"nolai"`, with a comma between the two:

```jsonc
"my-provider": {
  "name": "My provider",
  "env": ["MY_PROVIDER_API_KEY"],
  "package": "@opencode/ai/providers/openai-compatible",
  "settings": {
    "baseURL": "https://llm.example.com/v1"
  },
  "models": {
    "my-model": {
      "name": "My model",
      "modelID": "model-name-at-the-provider"
    }
  }
}
```

1. Replace the example address and model details with those from your provider. `modelID` must exactly match the provider's model name. Choose a model that supports tool calling, because the agent needs it to do its work.
2. Add the key to `.env`, using the same name as in `"env"`: `MY_PROVIDER_API_KEY=...`
3. Restart the sandbox. If you set this as your default model, use `my-provider/my-model`.

For a server running on your own Windows computer, use `host.docker.internal` in `baseURL` instead of `localhost`. Inside the sandbox, `localhost` refers to the sandbox itself.

See the OpenCode documentation for more options: [providers](https://opencode.ai/docs/providers/) and [models](https://opencode.ai/docs/models).

---

## Useful commands

Run these in PowerShell, in your project folder.

| Task | Command |
|---|---|
| Start the sandbox | `docker compose up -d` |
| Follow the logs | `docker compose logs -f` (press Ctrl+C to stop) |
| Stop the sandbox | `docker compose down` |
| Restart after changing `.env`, `docker-compose.yml` or `opencode.jsonc` | `docker compose down`, then `docker compose up -d` |
| Start over completely (also deletes OpenCode's stored settings and session history) | `docker compose down -v` |

None of these commands delete the files in your project folder. Even `docker compose down -v` only deletes the settings and session history that OpenCode stores in Docker.

The sandbox starts again automatically when Docker Desktop starts (`restart: unless-stopped`). If you don't want that, stop it with `docker compose down`.

## What can and can't the sandbox do?

- ✅ Of the files on your computer, the agent can **only access those in your project folder**.
- ✅ Tools and packages that the agent installs system-wide **stay in the sandbox**, so they don't clutter up Windows. Anything it saves in `/workspace`, including packages installed there, ends up in your project folder.
- ⚠️ The sandbox **does have network access**. The agent can use the internet and may be able to reach other devices on your network.
- ✕ There is **no graphical environment**. The agent can't open or control Windows programs such as Word, Excel or your browser.
- 🔧 **Is a tool missing?** Ask the agent to install it, for example: *"Install python3 and git with apt-get."* The installation stays in the sandbox. After `docker compose down` and `up`, the container starts clean, so the agent has to install the tool again if it needs it.

## Staying safe

- **Never share your `.env` file.** Don't email it or put it in a shared folder or Git repository. The included `.gitignore` keeps it out of Git, unless it was already committed or you force-add it.
- **`.gitignore` does not protect ZIP files.** If you share this project as a ZIP, include `.env.example` but not your own `.env`. Also check for other personal files in the folder.
- **The agent can see your API keys.** The `.env` file is in the project folder, and the keys are available in the sandbox. Use separate keys that you can revoke, and revoke them if you have any doubts.
- **Check where your data goes.** Your prompts and any file contents the agent uses are sent to the provider of the model you choose. With OpenRouter, they are also passed on to the provider that runs the model. Check the terms and your organization's rules before working with personal or confidential data.
- **Check which model is selected.** OpenCode also lists its own hosted models under the provider name `opencode`, even if you haven't added a key for them. If you choose one, your data goes to that service instead of your own provider. Setting a default model in `opencode.jsonc` helps avoid this, but still check the model before you start.
- **Choose a strong `MY_PASSWORD`.** Depending on your firewall settings, port 4069 may also be reachable from other devices on your network. Anyone who can reach it and knows the password can use your OpenCode. To allow access only from your own computer, change the line under `ports` in `docker-compose.yml` to `"127.0.0.1:4069:4069"`.

## Troubleshooting

| Problem | Solution |
|---|---|
| `docker` is not recognized | Start Docker Desktop, then open a **new** PowerShell window. |
| `no configuration file provided` | You are not in the project folder, or the file is named `docker-compose.yml.txt` (see the Notepad warning in step 3). |
| `env file .env not found` | You haven't copied `.env.example` to `.env` yet, or the file is named `.env.txt`. |
| The container keeps restarting | Look for the error message in `docker compose logs -f`. |
| The page doesn't load in the browser | Wait until the logs show `server listening on http://0.0.0.0:4069`. The first start takes longer. |
| The desktop app can't find the server | By default, the app looks at a different address. Enter `http://localhost:4069` as the server address. |
| You can't log in | Check `MY_PASSWORD` in `.env`. Then restart with `docker compose down` and `docker compose up -d`. |
| Your provider's models don't appear | Right after startup, the list can be empty for a few seconds. Wait a moment and refresh the page. If that doesn't help, check that the key's name in `.env` is correct and that there is no `#` in front of it. For NOLAI or a provider you added yourself, also check `opencode.jsonc`. Then restart the sandbox. |
| Models appear, but you get an error when you use one | Check that the API key is valid, that you have enough credit, and that your account has access to the model. A model can appear in the list even if the key is invalid. |
| Port 4069 is already in use | Another program is using the port. Stop that program or use another port, as explained below. |

**Want to use another port?** In `docker-compose.yml`, change 4069 in three places: twice under `ports` and once after `--port`. Then restart the sandbox and open the new address in your browser.

## License

The files in this project are available under the [MIT License](LICENSE). OpenCode, Docker Desktop and the model providers have their own licenses and terms.
