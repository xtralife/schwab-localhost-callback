# schwab-localhost-callback

A public `https` callback page for the Schwab Trader API. It forwards the OAuth code to your app on
`127.0.0.1`, without a certificate warning.

Not affiliated with or endorsed by Charles Schwab. The hosted pages come without any guarantee.
For full control, [publish your own copy](#publish-your-own-copy).

## Why

Schwab only accepts callback URLs that start with `https`. A desktop or command-line app that waits for the
code on its own computer therefore needs a certificate for `127.0.0.1`, and with a self-signed one the
browser shows a warning at every sign-in.

These pages have a real certificate, so the warning goes away:

1. Your app opens Schwab's sign-in page in the browser.
2. Schwab sends the browser to the page here, with `?code=...&session=...&state=...` in the address.
3. The page sends the browser on to `http://127.0.0.1:<port>/` with the same `?code=...` part, unchanged.
4. Your app, which listens on that port, reads the code.

## Pick a callback URL

| Your app listens on | Callback URL |
|---|---|
| `http://127.0.0.1:8080/` (default) | `https://xtralife.github.io/schwab-localhost-callback/` |
| `http://127.0.0.1:8080/` | `https://xtralife.github.io/schwab-localhost-callback/8080/` |
| `http://127.0.0.1:3000/` | `https://xtralife.github.io/schwab-localhost-callback/3000/` |
| `http://127.0.0.1:8000/` | `https://xtralife.github.io/schwab-localhost-callback/8000/` |
| `http://127.0.0.1:5000/` | `https://xtralife.github.io/schwab-localhost-callback/5000/` |

On a Mac, AirPlay Receiver may already be using port 5000.

You can open any of these addresses yourself. Without an answer from Schwab, the page only shows which port
it belongs to.

## Set it up

1. In [Schwab's developer portal](https://developer.schwab.com), add the callback URL to your app. Schwab may
   have to approve the change before you can sign in again.
2. Use exactly the same address, including the `/` at the end, as the `redirect_uri` in your app: once for the
   sign-in page, and again when you exchange the code for tokens.
3. Let your app listen on the port with plain `http`. It needs no certificate.

An app or library that runs its own `https` server on `127.0.0.1` doesn't need these pages and won't work
with them.

## What your app has to do

- **Listen on `127.0.0.1` only**, not on all network interfaces, and only while a sign-in is in progress.
- **Start listening before you open the browser.**
- **Send a new random `state` with every sign-in**, and ignore every answer that has a different one.
  Otherwise any website could send your app a false answer.
- **Decode the code once.** It arrives URL-encoded, for example with `%40` for `@`.
- **Exchange the code right away.** It expires after about 30 seconds.
- **Keep the code, the App Secret and the tokens out of your logs.**

### Example in Python

It needs only the standard library, and works the same way in any other language.

```python
import os
import secrets
import webbrowser
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qsl, urlencode, urlsplit

CALLBACK_URL = "https://xtralife.github.io/schwab-localhost-callback/"
PORT = 8080

state = secrets.token_urlsafe(32)
answer = {}


class Callback(BaseHTTPRequestHandler):
    def do_GET(self):
        query = dict(parse_qsl(urlsplit(self.path).query))
        expected = query.get("state") == state and "code" in query
        self.send_response(200 if expected else 400)
        self.send_header("Content-Type", "text/plain")
        self.end_headers()
        self.wfile.write(b"Done. You can close this tab." if expected else b"Not the expected answer.")
        if expected:
            answer.update(query)

    def log_message(self, *args):
        pass  # The default log would show the code.


with ThreadingHTTPServer(("127.0.0.1", PORT), Callback) as server:
    server.timeout = 1
    webbrowser.open("https://api.schwabapi.com/v1/oauth/authorize?" + urlencode({
        "response_type": "code",
        "client_id": os.environ["SCHWAB_CLIENT_ID"],
        "redirect_uri": CALLBACK_URL,
        "state": state,
    }))
    while not answer:
        server.handle_request()

code = answer["code"]  # Already decoded. Exchange it now, with the same redirect_uri.
```

## Is it safe?

- The host `127.0.0.1` and the port are written into each page. Nothing in the address can change them, so
  nobody can use these pages to send a code to another computer.
- The pages store nothing, set no cookies, and load nothing from anywhere else.
- **The code does pass through this site.** It's part of the address, so GitHub's servers receive it, and
  whoever controls this repository could change the pages to collect codes.
- A code alone isn't enough to reach an account. Exchanging it also takes your App Secret, which never goes
  through these pages. **Never put the App Secret into a callback URL.**

If you'd rather not rely on somebody else's page, publish your own.

## Publish your own copy

1. Fork this repository. Its name becomes part of the callback URL, so choose it before you register the
   address: GitHub Pages doesn't forward the old address after a rename.
2. In your copy, open **Settings > Pages**, choose **Deploy from a branch**, and select `main` and `/ (root)`.
3. Register `https://<your user name>.github.io/<repository>/` at Schwab.

**For another port**, copy one of the folders, name it after the port, and replace the old port number
everywhere in its `index.html`. If your app expects a path such as `/callback`, add it to the address in the
script.

## If something goes wrong

| What you see | What it means |
|---|---|
| The browser can't connect to `127.0.0.1` | Your app isn't listening, or it's listening on a different port than the page. The code is still in the address bar and can be copied from there for about 30 seconds. |
| Another program answers | It's using the same port. Stop it, or register the page for a different port. |
| Schwab shows an error instead of the sign-in page | The `redirect_uri` doesn't match the registered address exactly, or the change in the portal isn't approved yet. |
| The page stays open and shows its port number | The address contains no answer from Schwab, or JavaScript is turned off. |
| The code is refused | It's older than about 30 seconds, was already used, was decoded twice or not at all, or came with a different `redirect_uri`. |

## License

[MIT](LICENSE)
