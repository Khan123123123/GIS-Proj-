# Instagram Video Agent (Gemini + Scheduler)

This project creates an agent that:
1. Takes the user's preferred video type and posting schedule.
2. Builds a prompt for Gemini.
3. Generates a video.
4. Schedules/publishes it to Instagram.

## Important security note
Do **not** share Instagram username/password with any script. Use official OAuth tokens only.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Set environment variables:

```bash
export GEMINI_API_KEY="..."
export GEMINI_VIDEO_ENDPOINT="https://generativelanguage.googleapis.com/v1beta/video:generate"
export INSTAGRAM_USER_ID="..."
export INSTAGRAM_ACCESS_TOKEN="..."
```

## Usage

```bash
python agent.py \
  --topic "AI productivity hacks" \
  --style "clean, fast cuts" \
  --duration 20 \
  --schedule "2026-05-30T16:00:00Z" \
  --caption "3 AI hacks you should use today 🚀"
```

## Notes
- The Gemini endpoint/response shape can vary by model release. Update `gemini_generate_video` as needed.
- Instagram Graph API requires a professional account and app permissions.
