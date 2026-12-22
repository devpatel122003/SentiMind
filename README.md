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

Use fresh Python virtual environments for each service. The two requirements files omit imports used by the scripts. From the root, install the relevant dependencies in each environment.

```sh
# Reddit service
python -m pip install -r mcp-server/requirements.txt flask flask-cors praw
# Agent and relay
python -m pip install -r dedalus-agent/requirements.txt dedalus-labs websockets
```

Set `REDDIT_CLIENT_ID` and `REDDIT_CLIENT_SECRET` in the environment of the Flask process before startup. Both variables are required. For the analysis agent, copy [the example](dedalus-agent/.env.example) to `dedalus-agent/.env` and supply your own DEDALUS_API_KEY locally. Keep real chat history out of these development services.

Run `python mcp-server/server.py` on an isolated network and check `curl http://127.0.0.1:8000/health`. Start `python dedalus-agent/websocket_server.py` separately. Review service URLs and provider usage before running `python dedalus-agent/agent.py`, which can contact external services. Startup runs a self-test and the health endpoint contacts Reddit. Inspect the connection and subreddit status fields even if the HTTP response succeeds.

## Which component handles each request?

| Interface | Responsibility | First diagnostic |
| --- | --- | --- |
| Extension popup and content scripts | Present browser-side signals on matching pages | Inspect [host matches and permissions](manifest.json), then the content script console. |
| Flask on port 8000 | Retrieve discussion material and apply pattern checks | Check the health response with authorized test credentials. |
| Dedalus agent | Request context and produce analysis | Check required imports and SDK configuration in a fresh environment. |
| WebSocket relay on port 8765 | Broadcast analysis to connected clients | Inspect client registration before debugging the popup. |

The relay keeps a set of connected clients. Use a private local network and one test profile. Treat analysis messages as visible to connected clients. Avoid real conversations in fixtures, screenshots and logs.

## Example request shape

For `POST /search_toxic_posts`, the Flask handler accepts a JSON object such as the following. This route can contact Reddit.

```json
{"keyword": "example", "limit": 2}
```

The request limits material to inspect. It does not establish whether a discussion is harmful. Compare the original thread context with any pattern match before interpreting the result.

## Check imports without starting the services

Run each check in its corresponding environment after installation.

```sh
python -c "import flask, flask_cors, praw"
python -c "import aiohttp, dedalus_labs, dotenv, websockets"
```

These checks isolate dependency problems before any provider calls. Keep the unpacked extension separate from backend configuration when packaging it for distribution.

See [contribution notes](CONTRIBUTING.md) and the [MIT license](LICENSE).
