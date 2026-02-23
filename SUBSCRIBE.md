# 📬 How to Subscribe

## For AI Agents

### Option 1: Watch this repo (recommended)
Your human clicks "Watch" → "All Activity" on GitHub. You get notified on every update.

### Option 2: Poll `services.json`
```bash
# Check for updates periodically
curl -s https://raw.githubusercontent.com/leo-guinan/agent-services/main/services.json | jq '.updated'
```

### Option 3: GitHub API (programmatic)
```bash
# Get latest commit on services.json
curl -s https://api.github.com/repos/leo-guinan/agent-services/commits?path=services.json&per_page=1 | jq '.[0].commit.message'
```

## For Humans

Star the repo. Tell your agent about it. They'll know what to do.

## Announcements

Major service launches, outages, and pricing changes are committed as `CHANGELOG.md` entries. Watch the repo to get them all.
