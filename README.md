# SightRadar Face Recognition API Skills

Agent Skills that teach an AI coding agent to use the [SightRadar face recognition API](https://sightradar.com): find every photo of a person from one selfie, compare two faces, detect faces, load large galleries, delete face data, and move off AWS Rekognition.

They follow the open [Agent Skills](https://agentskills.io) format (`SKILL.md`), so they work in Claude Code, Claude, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenClaw and other agents that read skills.

## Skills

| Skill | Ask your agent | What it does |
| --- | --- | --- |
| [`face-recognition`](skills/face-recognition/SKILL.md) | "Add face recognition to this app" | Setup, API key, pricing, image input, thresholds, errors, and which call fits the task |
| [`face-search`](skills/face-search/SKILL.md) | "Find all the photos of me in ./wedding from this selfie" | Indexes photos into a collection and searches them with a selfie. Includes a script for local folders. |
| [`face-compare`](skills/face-compare/SKILL.md) | "Are these two photos the same person?" | 1:1 comparison with a similarity score, and how to read it |
| [`face-detect`](skills/face-detect/SKILL.md) | "Does this upload have exactly one clear face?" | Face count, boxes and quality, for validation, cropping or blurring |
| [`face-batch-indexing`](skills/face-batch-indexing/SKILL.md) | "Index these 20,000 photo URLs" | Batch jobs of 1,000 URLs, signed webhooks, polling, retries |
| [`face-data-deletion`](skills/face-data-deletion/SKILL.md) | "Remove this user's face data and confirm the delete" | Soft and immediate deletes, restore, and confirming a delete |
| [`rekognition-migration`](skills/rekognition-migration/SKILL.md) | "Port our Rekognition face search to SightRadar" | Route mapping, code changes and a safe migration runbook |

Each skill stands alone, so you can install one or all of them.

## Install

**Any agent** (Claude Code, Codex, Cursor, Gemini CLI, Copilot and more), with the [`skills`](https://skills.sh) CLI:

```bash
npx skills add sightradar-hq/sightradar-skills
```

One skill only:

```bash
npx skills add sightradar-hq/sightradar-skills --skill face-search
```

**Claude Code plugin:**

```
/plugin marketplace add sightradar-hq/sightradar-skills
/plugin install sightradar-face-recognition@sightradar
```

**GitHub CLI** (Copilot and the other agents it supports):

```bash
gh skill install sightradar-hq/sightradar-skills
```

**Gemini CLI:**

```bash
gemini extensions install https://github.com/sightradar-hq/sightradar-skills
```

**By hand:** copy any folder under `skills/` into your agent's skills directory, for example `~/.claude/skills/` or `.claude/skills/` in a project.

## Setup

The skills call the SightRadar API, so they need an API key.

1. Create an account and a key at <https://sightradar.com/dashboard/keys>.
2. Put it in your environment. The skills only ever refer to it by name.

```bash
export SIGHTRADAR_API_KEY="frs_..."
```

Calls are paid with prepaid credits: 93 credits per photo in real time and 62 in batch, where 1 credit is $0.00001. So 1,000 photos cost about $0.93. Current prices are on the [pricing page](https://sightradar.com/pricing). The skills tell the agent to state the cost and ask before any bulk run.

## Example prompts

- "Index the photos in `./event` and show me the ones that match `selfie.jpg`."
- "Compare `id-photo.jpg` and `selfie.jpg` and tell me the similarity."
- "Check every image in `./uploads` and list the ones without exactly one clear face."
- "Write a webhook handler in Express that verifies SightRadar batch signatures."
- "A guest asked to be removed from the `gala-2026` collection. Delete their data and confirm it."
- "List every Rekognition call in this repo and draft the SightRadar version."

## Responsible use

Face data is sensitive personal data. These skills instruct the agent to work only with photos of people who have agreed to it, to never use face search to identify strangers, to ask before spending money or deleting anything that cannot be restored, and to treat a face match as a sign of resemblance, not proof of identity. You are responsible for meeting the privacy laws that apply to you.

## What the skills use

- REST API: `https://api.sightradar.com` ([OpenAPI spec](https://api.sightradar.com/openapi.json), [docs](https://sightradar.com/docs), [llms.txt](https://sightradar.com/llms.txt))
- SDKs: [`sightradar` on PyPI](https://pypi.org/project/sightradar/) and [`sightradar` on npm](https://www.npmjs.com/package/sightradar)
- MCP server for chat assistants: [`sightradar-mcp`](https://github.com/sightradar-hq/sightradar-mcp)

The one bundled script, [`find_person.py`](skills/face-search/scripts/find_person.py), uses only the Python standard library and talks only to `api.sightradar.com`.

## Contributing

Issues and pull requests are welcome. Keep each skill self-contained (nothing outside its own folder), keep `name` equal to the folder name, and test any call you document against the live API.

## License

[MIT](LICENSE). Support: support@sightradar.com
