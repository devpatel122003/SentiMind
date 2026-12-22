# SentiMind

Chrome extension and Python services for reviewing chat toxicity signals and Reddit discussion context.

## Follow one analysis

Start with [the extension manifest](manifest.json). [The content script](content.js) runs in matching pages, while [the background worker](background.js) and [popup](popup.js) handle browser-side state and display. Use a separate Chrome profile with synthetic messages when inspecting behavior. A pattern match can miss context, irony or quotation. Review the conversation before drawing conclusions.

The Python components have separate roles.

- [The Reddit service](mcp-server/server.py) uses Flask and PRAW. It exposes `GET /health` and POST routes including `/search_toxic_posts` on port 8000.
- [The agent](dedalus-agent/agent.py) requests material for analysis and uses the Dedalus SDK. [The WebSocket server](dedalus-agent/websocket_server.py) listens on port 8765.
- [The validator](mcp_toxicity_validator.py) defines analysis and validation records. Inspect its scoring logic separately when interpreting results.

## Local inspection

Load the repository root as an unpacked extension in Chrome developer mode. Check the extension service worker console before opening any chat. Verify host permissions and network destinations first.

Use fresh Python virtual environments instead of the bundled environment. The two requirements files omit imports used by the scripts. From the root, install the relevant dependencies in each environment.

```sh
# Reddit service
python -m pip install -r mcp-server/requirements.txt flask flask-cors praw
# Agent and relay
python -m pip install -r dedalus-agent/requirements.txt dedalus-labs websockets
```

Before starting services, remove any inherited credentials from the working copy and configure authorized test credentials. The Reddit client uses constants in the server source. A shell variable alone will not override a literal. The agent loads dotenv configuration for the SDK. Keep real chat history out of these development services.

Run `python mcp-server/server.py` on an isolated network and check `curl http://127.0.0.1:8000/health`. Start `python dedalus-agent/websocket_server.py` separately. Review service URLs and provider usage before running `python dedalus-agent/agent.py`, which can contact external services. A healthy Flask response checks only that process.

See [contribution notes](CONTRIBUTING.md) and the [MIT license](LICENSE).
