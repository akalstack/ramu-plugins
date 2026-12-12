---
name: meshy-game-assets
description: "Make 3D models for a game or a 3D scene with Meshy: characters, props, buildings, rigging, animation and 3D printing, sized for three.js, Godot or Unity. Use when a task needs a 3D model and the Meshy plugin is installed."
---

# Game assets with Meshy

Meshy's hosted MCP server is connected as `meshy` (`https://mcp.meshy.ai/mcp`), signed in with the person's Meshy account through the server's own sign-in (Customize → MCP servers in Ramu, `/mcp` in Claude Code). Meshy's API needs the Pro plan or above. Never call `curl` with a key, ask the person to paste one in the chat, install `meshy-cli` or run its sign-in. If a tool named below is missing, list the server's tools and use the one that does the same job.

1. **Make a model.** A plain prop (a coin, a crate, a tree) goes from a description: `meshy_text_to_3d` (model `meshy-7.1`, see step 7) makes an untextured preview, then `meshy_text_to_3d_refine` on its task id textures it. A picture (a photo the person sent, or concept art) goes through `meshy_image_to_3d`, textured in one task. Wait on each task with `meshy_get_task_status`, then save the GLB with `meshy_download_model` and a `save_to` path such as `assets/models/<name>.glb`.
2. **Look first, then shape.** For a character or anything that must look a certain way, get a picture first (one subject, plain background, three-quarter view, full body): one the person gives, or one made with an image tool they have. Show it, then make the model from it.
3. **Budget triangles.** Pass a `target_polycount`: about 5,000 for anything on a phone or repeated many times, 15,000 to 30,000 for a hero character on the desktop. Keep a whole phone scene near 50,000 triangles. For clean, part-separated game topology pass `model_type: "smart-topology"` (100 to 30,000 faces).
4. **Meshy's other tools** are approved like any MCP call, waited on and saved the same way:
   - a character that moves: `meshy_rig` on the model's task id, then `meshy_animate` with action ids from `meshy_list_animations` (walk, run, jump, idle; up to 10 clips in one file), or `meshy_text_to_motion` for a motion described in words
   - `meshy_retexture`, `meshy_remesh`, `meshy_convert` (FBX, OBJ, USDZ, STL, 3MF), `meshy_resize` to real-world size, `meshy_uv_unwrap`
   - printing: `meshy_analyze_printability` (free), `meshy_repair_printability`, `meshy_process_multicolor`, `meshy_send_to_slicer`
   - `meshy_list_models` and `meshy_list_tasks` find what was made before; reuse a model instead of making it again.
5. **Name and scale.** Name files for what they are (`fox.glb`, `coin.glb`). glTF measures in meters: a character about 1.7 tall, a coin about 0.05. Scale in code (`model.scale.setScalar(...)`) rather than asking for a new model.
6. **Use the model.**
   - three.js (an App or a web project): `import fox from './models/fox.glb'` or `ramuAsset('models/fox.glb')`, then `new GLTFLoader().loadAsync(url)`; play clips with `THREE.AnimationMixer`; clone a rigged model with `SkeletonUtils.clone`.
   - Godot: put the GLB in `res://assets/models/`; Godot imports it as a scene you instance.
   - Unity: put it in `Assets/Models/`; Unity imports GLB with the glTFast package.
7. **Credits.** Every task spends the person's Meshy credits: about 20 for a text preview and 10 more to texture it, 30 for a textured model from an image, 5 (15 textured) for Smart Topology, 5 to rig and 3 per animation. Check `meshy_check_balance` before a batch, say roughly what you spent, and cancel a task still pending with `meshy_cancel_task` (it is refunded). If a call stops for lack of credits, tell the person and carry on with shapes in code. Pass `meshy-7.1` or `latest` when you name a model: `meshy-7` stops making models after 31 December 2026.
8. Meshy's own skills (`meshy-3d-generation`, offered beside this plugin) choose models and pipelines for a project. They are written for the Meshy CLI: follow their choices, but run each step with the `meshy` tools above.
