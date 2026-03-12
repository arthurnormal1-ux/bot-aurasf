# Minecraft AFK Bot

## Overview
A Minecraft AFK bot that automatically joins and stays on an Aternos server to keep it online 24/7. Built with Mineflayer and includes an Express web dashboard for monitoring.

## Features
- Auto-connects to a configured Minecraft server
- Smart reconnection with exponential backoff
- Anti-AFK movement (circle walk, look around, random jumps)
- Auto-auth (login/register) support
- Chat message broadcasting
- Discord webhook notifications (optional)
- Web dashboard at `/` showing bot status, uptime, and coordinates
- Self-ping keep-alive for Render.com deployments

## Architecture
- **index.js** - Main entry point: Express server + Mineflayer bot logic
- **settings.json** - Configuration file for server, bot account, and feature toggles

## Configuration
Edit `settings.json` to configure:
- `server.ip` / `server.port` - Minecraft server address
- `bot-account.username` - Bot's in-game name
- `utils.auto-auth` - Auto login/register password
- `discord.webhookUrl` - Optional Discord notifications

## Running
- **Development**: `npm start` (port 5000)
- **Production**: Deployed as a VM (always-running) on Replit

## Notes
- The bot will attempt to connect to the configured Minecraft server on startup
- Connection errors (ECONNRESET, etc.) are normal when the Minecraft server is offline; the bot retries automatically
- The web dashboard at port 5000 always stays up regardless of bot connection status
