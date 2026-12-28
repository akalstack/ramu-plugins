# Contributing

This repository is Ramu's plugin index. It lists plugins at three trust levels, and Ramu shows the level everywhere a plugin appears:

| Level | Where it lives | Who vouches for it |
| --- | --- | --- |
| **Ramu official** | A folder in [`plugins/`](plugins) | Akalstack made it and signed it with Akalstack's key. |
| **Verified** | The author's own repository, pinned to a commit | The author signed that commit with the key named in the entry, and an Akalstack maintainer reviewed it against the checklist below. |
| **Community** | The author's own repository, pinned to a commit | The author signed it, but nobody reviewed it yet. Ramu asks a second time before installing it. |

Plugins from outside Akalstack are never added to `plugins/`: they stay in their author's repository, and the index pins them.

## Listing a community plugin

1. Build the plugin in its own repository, in Claude Code's plugin layout, with Ramu's fields under `extensions["dev.getramu"]` in `.claude-plugin/plugin.json`. Start with `ramu plugin new <name>` or the [template](https://github.com/akalstack/ramu-plugin-template), and run `ramu plugin dev .` to try it in a thread while you work. The manifest is documented in [Ramu's plugin guide](https://github.com/akalstack/ramu/blob/main/docs/guide/plugins.md).
2. Run `ramu plugin check .` until it reports no problems. It also prints the permissions Ramu will ask the person for: read them as a stranger would.
3. Sign the commit you want listed. With an SSH key:

   ```sh
   git config gpg.format ssh
   git config user.signingkey ~/.ssh/id_ed25519.pub
   git commit -S -m "Release 1.0.0"
   git push
   ```

   `ramu plugin check .` says whether the newest commit is signed. An armoured GPG key works as well.

4. Open a pull request here adding one entry to `.claude-plugin/marketplace.json`, pinned to the full 40-character commit and naming your public key:

   ```json
   {
     "name": "render",
     "source": { "source": "github", "repo": "acme/render-plugin", "sha": "<the signed commit>" },
     "description": "Deploy to Render through its CLI.",
     "author": { "name": "Acme" },
     "category": "deploy",
     "keywords": ["render", "deploy"],
     "extensions": {
       "dev.getramu": {
         "trust": "community",
         "signingKey": "ssh-ed25519 AAAA… you@acme.com",
         "signals": ["render.yaml"],
         "adds": { "connectors": ["Render"], "skills": 1, "cli": "render" }
       }
     }
   }
   ```

   `{ "source": "url", "url": "https://…", "sha": "…" }` works for other Git hosts. `adds` must match what the plugin really adds: Browse shows it before anything is fetched. Ramu refuses to install an entry without both `sha` and `signingKey`.

CI runs `ramu plugin check` on every plugin in the index. A community entry is merged once CI passes and the entry is complete; it is listed as **Community** until it is reviewed.

## Becoming Verified

A community plugin becomes **Verified** when a maintainer has reviewed the pinned commit and removes `"trust": "community"` from its entry in a signed commit. Ask for a review in the pull request that lists the plugin, or in a later one.

The reviewer checks the exact commit in `sha`, never a branch:

**Identity and signature**
- [ ] The pinned commit is signed, and the signature verifies against `signingKey`.
- [ ] The key belongs to the author: the same key signs their other releases, or they confirm it from an account tied to the repository.
- [ ] `name` is not confusingly close to an official plugin or another listed one.

**Permissions** (from `ramu plugin check`)
- [ ] Every read-only CLI prefix in `cli.reads` only reads. Nothing that deploys, deletes, writes, signs in or prints a secret (`secrets list` is fine; `secrets show` or `env pull` is not).
- [ ] Every MCP server is the service's own, or the plugin's own published package pinned to an exact version (no `@latest`, no unpinned `npx`).
- [ ] Deliver targets run only the plugin's CLI, their `start` and `rollback` arguments do what the label says, and production steps are separate from preview ones.
- [ ] Routine templates do what their description says, and `readOnly` is set when they only read.
- [ ] Skills don't tell agents to skip approvals, run commands outside `platform_cli`, or ask the person to paste secrets into the chat.

**Network domains**
- [ ] `network` names every domain the servers, CLI, sign-ins and health checks reach, and nothing else.
- [ ] Every domain belongs to the service or to the author, and every server address is https.

**Secrets**
- [ ] Each connector key asks only for what the plugin needs, and its `scope` text tells the person which narrowest token to make (a read-only or project-scoped token where the service has one).
- [ ] A token's `account.url` is the service's own "who am I" endpoint on one of the listed domains.
- [ ] No secret is hard-coded, logged, or sent anywhere but the service it belongs to.

Once verified, every update is a pull request that moves `sha` to a newer commit signed by the same key, and the reviewer checks what changed against the same list. A change of `signingKey` needs the author to explain why in the pull request, and the plugin goes back to **Community** until it is reviewed again.

## Official plugins

Official plugins are maintained by Akalstack in `plugins/<name>/`. Each one:

- passes `ramu plugin check plugins/<name>`;
- has an entry in `.claude-plugin/marketplace.json` with `"source": "./plugins/<name>"` and an `adds` summary;
- declares every network domain, connector key and read-only command it uses;
- bumps `version` in both its manifest and its entry when it changes. Official plugins stay on 1.x; a new major version is the maintainer's decision, never an agent's.

## Signatures

Ramu refuses the index unless its newest commit is signed with Akalstack's key, which ships inside Ramu. A maintainer lands every pull request in a commit signed with that key. Sign your own commits too: CI refuses a pull request with unsigned commits.
