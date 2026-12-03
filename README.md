# The Simplest Fully Functional Chat App on the Internet

A complete peer-to-peer chat application in a **single HTML file**. No server. No build step. No dependencies to install. Just one file, 300 lines.

## What You Get

- **Direct messaging** - absolutely no server in between (all peers need to be online at the same time, like any peer-to-peer system)
- **Unlimited peers** - anyone can join a room, no cap (but no authentication or real identity - use public rooms at your own risk)
- **Chat history** - stored locally, fully synced to any new device or any new user as long as one online peer holds the history
- **File sharing** - send files up to 50MB, support clipboard paste, drag-and-drop (files are not stored - all parties must be online to receive)
- **Various features for convenient** - markdown support, image previews, presence tracking, shareable room links, sound notifications

## How It Works

Open the page, pick a name, pick a room. That's it. Share the room link with someone and start chatting. Everything runs in the browser - messages go directly between peers using WebRTC.

Chat history lives in your browser's localStorage. When a new peer joins, existing peers sync their history automatically, so nobody misses what was said (except files, which are not stored).

## Good Use Cases

- Quick throwaway chat rooms for a meeting, event, or game session
- Sharing files between your own devices without signing into anything
- A private conversation with someone you trust, using a hard-to-guess room name
- Teaching or learning - the entire app is 300 lines, easy to read and modify
- Self-hosting your own chat with zero infrastructure - just fork and deploy

## Tech Stack

All loaded from CDN, zero install:

- [Trystero](https://github.com/dmotz/trystero) (MQTT) - P2P WebRTC signaling
- [marked.js](https://github.com/markedjs/marked) - Markdown parsing
- [DOMPurify](https://github.com/cure53/DOMPurify) - HTML sanitization
- [github-markdown-css](https://github.com/sindresorhus/github-markdown-css) - Markdown styling

## DISCLAIMER - MUST READ

- **USE AT YOUR OWN RISK.**
- **THERE IS NO ENCRYPTION, NO AUTHENTICATION, AND NO GUARANTEE OF PRIVACY.**
- **ANYONE CAN JOIN ANY ROOM, READ ANY MESSAGES, AND DOWNLOAD ANY FILES**.
- **DO NOT USE THIS FOR SENSITIVE OR CONFIDENTIAL COMMUNICATION.**
- **THE AUTHOR TAKES NO RESPONSIBILITY FOR ANY LOSS, DAMAGE, OR CONSEQUENCE ARISING FROM THE USE OF THIS SOFTWARE.**
