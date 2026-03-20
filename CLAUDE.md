# Project: ya-game-SectorOfDeath

## Project Type
Game development with Python/Pygame

## Framework
This project uses the AI Development Framework via symbolic links:
- commands/ -> ../AID-ai-dev-framework/commands
- agents/ -> ../AID-ai-dev-framework/agents
- skills/ -> ../AID-ai-dev-framework/skills
- mcp/ -> ../AID-ai-dev-framework/mcp

## Language Rules
- Communicate with user: Russian
- Tech docs, code comments, prompts: English
- User-facing docs (README): Russian

## Behavior
- No filler words, no "Great question!"
- NEVER use AskUserQuestion tool
- Use TodoWrite for multi-step tasks
- Use TeamCreate for multi-agent tasks

## Security
- NEVER ask for secrets in chat
- Secrets go to .env files or GitHub Secrets
- ALWAYS add secrets to .gitignore

## Game Concept
SectorOfDeath - a space shooter game
- Player controls a spaceship
- Shoot enemies, avoid asteroids
- Score system, levels, power-ups

## Tech Stack
- Language: Python 3.8+
- Framework: Pygame
- Testing: pytest
- CI/CD: GitHub Actions

## Project Structure
ya-game-SectorOfDeath/
├── src/               # Game source code
├── tests/             # Unit tests
├── assets/            # Images, sounds, fonts
├── commands/          # Symlink to framework
├── agents/            # Symlink to framework
├── skills/            # Symlink to framework
├── .claude/           # Claude Code config
└── CLAUDE.md          # This file

## Python Environment
- Automatic venv management via .claude/scripts/
- Create venv when needed: python3 -m venv venv && source venv/bin/activate
- Install pygame: pip install pygame
- Save dependencies: pip freeze > requirements.txt

## Important
- NEVER commit venv/ to git
- NEVER commit node_modules/
- NEVER commit .env files
- Framework files are symlinked, not copied
- Update framework: cd ../AID-ai-dev-framework && git pull
