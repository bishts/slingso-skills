Set up Slingso in this assistant. Do what you can yourself, and give me any step that needs me one at a time, in plain words.

Slingso is one MCP server, "slingso", at https://agents.slingso.com/mcp (Streamable HTTP, OAuth sign-in). It brings everything, including its guide (get_guide): there is nothing else to install.

1. Check what you have now, from the tools actually loaded. If Slingso's tools are there and signed in, go to step 4.

2. Connect. Follow the line for this app; ask me which app this is if you're not sure.
   - Claude Code. Connect: `claude mcp add --transport http --scope user slingso https://agents.slingso.com/mcp`. Start a new session, then run /mcp, pick slingso and choose Authenticate.
   - Codex CLI. Connect: `codex mcp add slingso --url https://agents.slingso.com/mcp`, then `codex mcp login slingso`. The second command opens the sign-in in the browser.
   - Gemini CLI. Connect: `gemini mcp add --transport http --scope user slingso https://agents.slingso.com/mcp`. Start Gemini CLI, run /mcp auth slingso and sign in. Tell me once that Slingso hasn't been tested here.
   - Claude desktop app. Connect: Customize → Connectors → Add custom connector. Name it Slingso, enter https://agents.slingso.com/mcp, add it, then connect and sign in. Then start a new chat.
   - ChatGPT desktop app. Connect: `codex mcp add slingso --url https://agents.slingso.com/mcp`, then `codex mcp login slingso`. The app runs on Codex, so these work in it. The second opens the sign-in in the browser. Then start a new chat.
   - Gemini desktop app. Connect: Settings → Connectors → add a custom connector with the URL https://agents.slingso.com/mcp, then sign in. Then start a new chat. Works, but follows the guide loosely.
   - Grok desktop app. Connect: Connectors → New connector → Custom. Enter https://agents.slingso.com/mcp and sign in. Then start a new chat.
   - Anything else: add a remote MCP server at https://agents.slingso.com/mcp. Tell me once that Slingso hasn't been tested here.

3. Sign in. It happens in my browser, with my email and a one-time code. Start it, and tell me to approve it. Never ask me for a password, card or code in this chat.

4. Verify with one free call: `get_session`. Confirm it shows my email. If it fails, tell me the one thing to try next (often: start a new chat).

5. Finish in under 100 words: that Slingso is connected, that I'm signed in, and that I say "slingso init" next. Add one line: checks run in a browser on my computer, so this app will ask my permission then, and Slingso's Autopilot can run them for me instead. Don't run checks or anything paid during setup, and don't describe Slingso from memory.
