# Easyimate MCP Server

**Make narrated, animated explainer videos from Claude, ChatGPT, Claude Code, Cursor or VS Code.**

[Easyimate](https://easyimate.com) is an AI explainer video generator. This remote [MCP](https://modelcontextprotocol.io) server lets your AI assistant plan, make and change Easyimate videos right in the chat: you describe the video, Easyimate writes a plan with the narration, scenes and key frames, you approve it, and you get a finished MP4 with voiceover, music and SRT captions.

- **26 ready-made 2D looks**: whiteboard, chalkboard, motion graphics, flat characters, isometric infographics, animated maps, kinetic type, picture books and more
- **31 languages** for narration, on-screen text and captions
- **16:9, 9:16, 1:1 or 4:3**, up to 10 minutes, MP4 up to 4K plus SRT
- **Plan first**: nothing is rendered until you approve the plan; planning and plan changes are free
- **Free first video** (up to 2 minutes, 720p, small watermark)

```
Server URL:  https://easyimate.com/mcp
Transport:   Streamable HTTP
Auth:        OAuth (sign in with your Easyimate account)
```

Full setup guide: **https://easyimate.com/mcp-server**

---

## Install

You sign in with the same account you use on easyimate.com, so your video time and your videos are the same in the chat and on the website. There is nothing to install locally: it is a hosted remote server.

### Claude Code

```bash
claude mcp add --transport http easyimate https://easyimate.com/mcp
```

Then run `/mcp` in Claude Code and sign in.

### Claude (web, desktop and mobile)

1. Open **Customize → Connectors** and choose **Add custom connector**.
2. Name it `Easyimate` and paste `https://easyimate.com/mcp` as the server URL.
3. Click **Add**, then **Connect**, and sign in to Easyimate.

On Team and Enterprise plans, an Owner adds the connector in the organization settings first.

### Cursor

Add this to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global), then sign in when asked:

```json
{
  "mcpServers": {
    "easyimate": {
      "url": "https://easyimate.com/mcp"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`, then sign in when asked:

```json
{
  "servers": {
    "easyimate": {
      "type": "http",
      "url": "https://easyimate.com/mcp"
    }
  }
}
```

### ChatGPT

ChatGPT adds custom MCP servers in **developer mode**, which depends on your plan. Turn on developer mode in ChatGPT's settings, create a connector with the URL `https://easyimate.com/mcp` and sign in to Easyimate.

### Any other MCP client

Point it at `https://easyimate.com/mcp` (Streamable HTTP). The server publishes its OAuth metadata at `https://easyimate.com/.well-known/oauth-protected-resource/mcp` and a server card at `https://easyimate.com/.well-known/mcp/server-card.json`.

---

## Example prompts

Paste any of these into your assistant once the connector is added:

> Make a 45-second whiteboard video explaining how vaccines train the immune system, for 12-year-olds.

> Turn this script into a vertical captioned reel for Instagram and keep my words exactly: …

> A 30-second product launch video for our app, in the dark tech keynote look, in Spanish.

> Make a 60-second animated map video about the Silk Road, from Chang'an to Constantinople.

> A one-minute employee training video on how to spot a phishing email, flat motion graphics, calm corporate colours.

> Show me my videos and give me the download link for the last one.

> Change the last video: make the music less dark and the ending shorter.

Your assistant will ask for anything it still needs (format, look, language, voice, music) before it makes the video.

---

## How it works

1. **Brief.** Your assistant asks what the video is about and for whom, the length, the format and the look.
2. **Plan (free).** Easyimate writes a plan in a few minutes: the narration line by line, the scenes and a few key frames. Your assistant shows it to you; ask for changes as often as you like.
3. **Make.** You say "make it" and choose the language, voice and music. The video takes about 10 to 30 minutes; you get the MP4 and SRT links in the chat (and by email).
4. **Change.** Ask for changes to the finished video, up to 5 times per video.

Everything also appears in your [Easyimate studio](https://easyimate.com/app), where you can attach a logo or product photos and share the video.

---

## Tools

| Tool | What it does |
| --- | --- |
| `get_account` | Video time left, the looks, formats, languages and voices |
| `create_video` | Starts a new video: Easyimate writes the plan from your description or script (free) |
| `get_video` | Progress, the plan with its narration, scenes and key frames, and the MP4 and SRT links |
| `revise_plan` | Changes the plan before the video is made (free) |
| `make_video` | Makes the finished video from the approved plan; uses video time by its length, or nothing for your free first video |
| `change_video` | Changes a finished video (up to 5 times per video) |
| `list_videos` | Your recent videos |

---

## Demo: videos made with Easyimate

Every video below is an unedited Easyimate export, made from a short brief.

| | Video | Look |
| --- | --- | --- |
| [![El pequeño faro](https://img.youtube.com/vi/meE-0Aqn1pA/mqdefault.jpg)](https://youtu.be/meE-0Aqn1pA) | **El pequeño faro que tenía miedo a la oscuridad** – a children's story in Spanish, made through this MCP server | Watercolour picture book |
| [![The Silk Road](https://img.youtube.com/vi/cwa3CO407jA/mqdefault.jpg)](https://youtu.be/cwa3CO407jA) | **The Silk Road Explained** – a route drawn city by city on a real map | Animated map |
| [![Phishing training](https://img.youtube.com/vi/gxPsLbS4MXc/mqdefault.jpg)](https://youtu.be/gxPsLbS4MXc) | **How to Spot a Phishing Email** – a one-minute employee security training | Motion graphics |
| [![Orbit Smart Bottle](https://img.youtube.com/vi/al85nxOpbCE/mqdefault.jpg)](https://youtu.be/al85nxOpbCE) | **Orbit Smart Bottle** – a 30-second animated commercial | Motion graphics |
| [![What is a VPN](https://img.youtube.com/vi/7VJkQcQ7pqQ/mqdefault.jpg)](https://youtu.be/7VJkQcQ7pqQ) | **What Is a VPN? Explained in 30 Seconds** | Whiteboard |
| [![Photosynthesis](https://img.youtube.com/vi/o0_DlfFakJY/mqdefault.jpg)](https://youtu.be/o0_DlfFakJY) | **How Do Plants Make Their Own Food?** – a classroom lesson | Chalkboard |

More examples: **https://easyimate.com/examples** · YouTube: **[@easyimate](https://www.youtube.com/@easyimate)**

### A real session

The Spanish story above was made from a Claude session through this server. The brief sent to `create_video`:

```text
Un cuento infantil en español, unos 60 segundos, para niños de 4 a 7 años:
"El pequeño faro que tenía miedo a la oscuridad". Un faro pequeño en una isla
teme la noche; una gaviota amiga le recuerda que su luz ayuda a los barcos;
esa noche guía a un barquito pesquero a casa y descubre que su luz es más
fuerte que su miedo. Final tierno con una moraleja corta.
```

with `format: "16:9"` and `style: "watercolor-book"`. The assistant read the plan back with `get_video`, asked for one fix with `revise_plan` (a font for the "ñ" and a cropped island in the last scene), then called `make_video` with `language: "es"`, a warm Latin American voice and music. Result: a 56-second 1080p MP4 with Spanish captions.

---

## Pricing and accounts

- **Same account, same video time** as easyimate.com. Making a video uses video time by its final length (rounded to 5 seconds).
- **Planning is free**, and so are changes to the plan before the video is made. Failed videos are never charged.
- **Free first video**: up to 2 minutes, 720p, small watermark. It becomes available after you sign in on easyimate.com once.
- **First video $2.99** (up to 5 minutes, 1080p, no watermark) or plans from **$19/month**. See [pricing](https://easyimate.com/#pricing).

## What it can't make

3D animation, lifelike people who move and talk, songs with singing, or footage filmed specially for you. Easyimate makes 2D looks; realistic scenes come as real stock footage or photos with camera moves. Details: https://easyimate.com/features.md

## Privacy

The connector can read your Easyimate account (plan and video time) and your videos, and plan, make and change videos for you. It receives only what your assistant sends in each tool call, such as the description or the change you asked for, not your conversation. See the [privacy policy](https://easyimate.com/privacy) and [terms](https://easyimate.com/terms).

## Links

- Setup guide: https://easyimate.com/mcp-server
- Website: https://easyimate.com
- Docs for AI agents: https://easyimate.com/llms.txt
- Support: hello@easyimate.com

This repository holds the documentation and client configuration for the hosted Easyimate MCP server. The server itself runs at `https://easyimate.com/mcp`.
