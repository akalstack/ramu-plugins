---
name: higgsfield-in-ramu
description: "Make video, images, music, speech, sound effects and edits with Higgsfield's MCP tools, signed in with the person's Higgsfield account. Use when a task needs generated media and the Higgsfield plugin is installed."
---

# Higgsfield media

Higgsfield's own MCP server is connected as `higgsfield`, signed in with the person's Higgsfield account through the server's own sign-in (Customize → MCP servers in Ramu, `/mcp` in Claude Code). Never ask for a key or a password.

1. **Pick the tool and model.** Every generation is one of Higgsfield's tools, approved like any MCP call. Read `models_explore` before naming a model; good defaults are Seedance 2.5 (`seedance_2_5`) for video, `gpt_image_2_6` for images, `seed_audio` for speech, `suno_music` for music and `mirelo_text_to_audio` for sound effects. `kling3_0` suits several shots or motion transfer, `minimax_h3` 2K keyframes.
2. **The tools:**
   - video: `generate_video`
   - images: `generate_image`, `upscale_image`, `remove_background`, `reframe`
   - audio: `generate_audio` with a voice from `list_voices`, `voice_change`, `create_voice`
   - `models_explore` lists models and what each takes; read it before choosing a model by name.
3. **Jobs run in the background.** A generate tool returns job ids in `results[].id`; poll `job_status` with `jobId`, waiting the `poll_after_seconds` it gives, until `generation.status` is `completed`, then download `generation.results.rawUrl` into the project (or attach it to the reply). `failed`, `nsfw` or `ip_detected` end the job: say why and stop.
4. **Files from the person** go through `media_upload` (or `media_import_url` for a web address) first; pass the returned `media_id`, never a URL, in `medias`.
5. **Credits.** Every generation spends the person's Higgsfield credits. Check with `balance` before a large batch, price one with `estimate_image_cost`, `estimate_video_cost` or `estimate_audio_cost` when asked what it costs, and say roughly what you spent. If a call stops for lack of credits, tell the person and offer `show_plans_and_credits`.
6. For a whole workflow (a brand kit, a product photoshoot, an explainer, a YouTube thumbnail), Higgsfield's own plugin, offered beside this one, has skills that walk through it.
