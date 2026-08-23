## Expose Your Localhost with ngrok

Exposes your local server to the internet — essential for testing **agent webhooks** and integrations.

### 1. Create an ngrok Account

Sign up for a free ngrok account and install ngrok:

[Download ngrok for Windows](https://ngrok.com/download/windows)

You can also install it using:

```bash
# macOS
brew install ngrok

# Windows
choco install ngrok
```

### 2. Configure Your Auth Token

Copy your **authtoken** from the ngrok dashboard and run:

```bash
ngrok config add-authtoken <YOUR_TOKEN>
```

### 3. Start the Tunnel

If your local agent server is running on port `8000`, start the tunnel:

```bash
ngrok http 8000
```

ngrok will provide a public URL that forwards requests to your local server.