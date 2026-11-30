# Set up Salesforce Playwright QA

For Claude Code, helping someone set up this kit in their Salesforce project. They may not be technical and may have little installed. Work through the steps in order. Each step is **check, then fix if needed, then check again**. Say short, plain lines to the user as you go; the lines in quotes are what to say. Never paste raw command output at them unless they ask.

Three rules hold throughout:

- **No passwords in chat.** Never ask for, type or handle a password or any credential. Installers and the browser ask the user directly, and they type their own password there.
- **The org is read-only during setup.** Setup signs in to the sandbox and reads it. It creates nothing in the org: test users come later, in the starter prompt, after the user approves the plan.
- **Nothing leaves this machine.** Setup writes nothing to Jira, Drive, Slack or email.

**Which branch.** You fetched this file from `https://raw.githubusercontent.com/bbold-bb/salesforce-playwright-qa/<branch>/SETUP.md`. Note `<branch>` (normally `main`) and use the same one wherever `<branch>` appears below.

**Which folders.** The *project folder* is the folder this session was opened in: the user's Salesforce project, where QA will live. The *kit folder* is `~/salesforce-playwright-qa`, a reference copy of this repo that setup keeps up to date. Never edit the kit folder; the project gets its own copies of the templates.

## Before you start

Say this first, as written:

"I'll check what's already set up, install what's missing, sign you in to your sandbox, and then set QA up in this project with you. You'll see prompts asking you to allow commands and downloads, and to read the kit's folder in your home folder. Allow is right for these steps, and I'll say what each one is for just before it appears."

Then, before every command or download that will raise an approval prompt, say in one plain line what the next prompt is for, such as "Next you'll be asked to allow a download of the Node.js installer from nodejs.org." Never change the user's permission settings or modes, and never write permission rules.

## 1. Detect

1. Run `uname -sm`. `Darwin arm64` is a Mac with Apple Silicon, `Darwin x86_64` an Intel Mac. The kit is built and tested on macOS only: on anything else, say "This kit has only been set up on a Mac so far, so I'll stop here. The setup guide in the kit's docs folder lists what it needs." and stop.
2. Confirm the project folder. Run `pwd` and `git rev-parse --show-toplevel`. Ask one question: "I'll set QA up in <folder name>. Is that your project?" with the options "Yes", "No, I opened the wrong folder". On "No", say "Open your project's folder from the folder control under the prompt box, then paste the setup line again." and stop. If it isn't a git repository, say so in one line and carry on: the kit works without git, but the user should know their QA files won't be tracked.
3. Check whether QA is already set up here: the project has a `.claude/skills/salesforce-playwright-qa/SKILL.md` and a folder with a `playwright/lib/salesforce.ts` (normally `qa/`). If both exist, this is an **update**: run steps 2 to 4, then go to step 8.

Tell the user in one line what you found, for example "You're on a Mac with Apple Silicon, setting up QA in my-project for the first time."

## 2. Check everything, then ask once

Run every check in steps 3 to 6 without changing anything. Show a short table: each item (the kit, Git, Python with Polars, Node.js, Salesforce CLI, Google Chrome, sandbox sign-in, Jira and Drive connectors) and whether it's ready or missing.

If anything in steps 3 and 4 is missing, ask one question: "I'll install <the missing items> from <each one's official source: GitHub for the kit, Apple for Git, python.org for Python, PyPI for Polars, nodejs.org for Node.js, Salesforce for the CLI>. Each installer's standard license terms apply. OK to go ahead?" Download nothing before a yes. On a no, stop and say they can paste the setup line again any time.

If nothing is missing, skip to step 5.

## 3. The kit

**Check.** `~/salesforce-playwright-qa/.git` exists, `git -C ~/salesforce-playwright-qa remote get-url origin` ends in `bbold-bb/salesforce-playwright-qa.git` (or without `.git`), and after `git -C ~/salesforce-playwright-qa fetch --quiet origin <branch>` the folder is on `<branch>` with nothing behind: `git -C ~/salesforce-playwright-qa status -sb` shows no `behind`.

**Fix.**

- No folder: `git clone --branch <branch> https://github.com/bbold-bb/salesforce-playwright-qa.git ~/salesforce-playwright-qa`. Git comes in step 4, so if `git` is missing, install it first.
- Behind: `git -C ~/salesforce-playwright-qa pull --ff-only`.
- A folder that isn't this repo, or a pull that fails because the copy was edited: don't delete or reset anything. Say "There's already a folder at ~/salesforce-playwright-qa that I can't update safely. Rename or move it, then paste the setup line again." and stop this step.

Check again. Note the kit's commit (`git -C ~/salesforce-playwright-qa rev-parse --short HEAD`): step 7 and step 8 use it.

## 4. Tools

Install in this order, since later ones use earlier ones. Before each installer that opens a window, say "The <name> installer will open. Click through it; it may ask for your own Mac password, which you type into the installer, not here." Then wait until the user says it finished.

**Git.** Check: `git --version`. Fix: `xcode-select --install`, which opens Apple's installer for its command line tools.

**Python 3.11 or later, with Polars.** The build check and the data audit use Polars, which needs Python 3.11 or later. Apple's own `python3` is older, so it counts as missing.

- Check: `python3 -c "import sys; print(sys.version_info >= (3, 11))"` prints `True`, then `python3 -c "import polars"` prints nothing.
- Fix Python: find the current installer on python.org and open it:

  ```
  PKG=$(curl -fsSL https://www.python.org/downloads/macos/ | grep -o 'python-3\.[0-9]*\.[0-9]*-macos11\.pkg' | head -1) &&
  V=$(echo "$PKG" | sed -E 's/python-([0-9.]+)-macos11\.pkg/\1/') &&
  curl -fsSL -o "$TMPDIR/$PKG" "https://www.python.org/ftp/python/$V/$PKG" &&
  open "$TMPDIR/$PKG"
  ```

  If the shell still finds the old one after the install, use `/usr/local/bin/python3` for the rest of this session.
- Fix Polars: `python3 -m pip install --user polars`. If pip says the environment is externally managed, that `python3` isn't python.org's: use `/usr/local/bin/python3` instead.

**Node.js 20 or later.** Check: `node --version` prints `v20` or later. Fix: open the current long-term support installer from nodejs.org:

```
curl -fsSL -o "$TMPDIR/node-index.tab" https://nodejs.org/dist/index.tab &&
V=$(awk -F'\t' 'NR>1 && $10!="-" {print $1; exit}' "$TMPDIR/node-index.tab") &&
curl -fsSL -o "$TMPDIR/node-$V.pkg" "https://nodejs.org/dist/$V/node-$V.pkg" &&
open "$TMPDIR/node-$V.pkg"
```

**Salesforce CLI.** Check: `sf --version`. Fix: open Salesforce's installer (`sf-x64.pkg` instead on an Intel Mac):

```
curl -fsSL -o "$TMPDIR/sf.pkg" "https://developer.salesforce.com/media/salesforce-cli/sf/channels/stable/sf-arm64.pkg" &&
open "$TMPDIR/sf.pkg"
```

If `sf` is still "not found" afterwards, use `/usr/local/bin/sf` for the rest of this session.

**Google Chrome.** Check: `/Applications/Google Chrome.app` exists. Playwright drives the installed Chrome, not a browser of its own. Fix: don't download it yourself. Say "Please install Google Chrome from google.com/chrome, then tell me when it's done."

Check each again after its fix.

## 5. Sandbox sign-in

**Check.** Run `sf org list --json`. If sandboxes are signed in, ask which one QA runs against, with each alias as an option and "Sign in to another sandbox" last. Then `sf org display -o <alias> --json` succeeds and shows a Connected status.

**Fix.** Ask what to call it (suggest a short alias, such as `qa-sandbox`), and whether the sandbox has its own sign-in address (My Domain). Say "Your browser will open to the Salesforce sign-in page. Sign in with your sandbox login on the tab that opens, then come back here." Then run this with a 10-minute timeout, since it waits until the browser sign-in finishes:

```
sf org login web --alias <alias> --instance-url <the My Domain address, or https://test.salesforce.com>
```

**Check again** with `sf org display -o <alias> --json`. Then make sure it's a sandbox, since QA never runs in production: `sf data query -o <alias> -q "SELECT IsSandbox FROM Organization" --json` returns `true`. If it returns `false`, say so and ask for a sandbox instead.

Note the alias: step 7 uses it.

## 6. Connectors

Both are optional. Without them, setup still works; Claude just can't read the QA sub-tasks or publish evidence.

**Check** by using each one, read-only: find one issue in the user's Jira project with the Atlassian connector, and run one search with the Google Drive connector.

**Fix.** Say "In Claude, click + next to the prompt box and choose Add connectors. Connect Atlassian for Jira and Google Drive for evidence, if your project uses them. Tell me when that's done, or say skip." If a connector still doesn't show up, ask them to start a new session, since connectors load when a session starts.

## 7. Set QA up in the project

Show the final table: each item and whether it's ready.

Then say "Everything's installed. Now I'll set QA up in this project with you. I'll ask about your project a group of questions at a time, and nothing is written until you've seen where it goes."

Read `~/salesforce-playwright-qa/docs/starter-prompt.md` and follow **The prompt** in it as if the user had pasted it, with these filled in:

- `<path to the kit>` is `~/salesforce-playwright-qa`.
- `<folder in this repo>`: ask, suggesting `qa/`.
- `<Jira key>`: ask when step 7 of the prompt reaches it. If they don't have a QA sub-task yet, stop after step 6 of the prompt and say they can pick up from there any time.
- Step 1 of the prompt (what's set up on this machine) is done: skip it. Use the sandbox alias from step 5 wherever the prompt or the interview needs it, and don't ask for it again.

## 8. Update an existing project

Only when step 1 found QA already set up.

1. Read `<qa folder>/.kit-version` for the kit commit the project was set up from. Show the Change Log rows in `~/salesforce-playwright-qa/README.md` dated after that commit's date (`git -C ~/salesforce-playwright-qa show -s --format=%cs <commit>`), as plain lines.
2. List what changed in the templates since then: `git -C ~/salesforce-playwright-qa diff --stat <commit> HEAD -- templates/`.
3. For each changed file, compare the project's copy with the kit's version at `<commit>` (`git -C ~/salesforce-playwright-qa show <commit>:<path>`):
   - The project's copy is unchanged from `<commit>`: it can take the new version as is.
   - The project changed it (config blocks, specs, `personas.json`, `SKILL.md` paths): show the kit's change and where it would go, and merge it by hand, keeping the project's own values.
4. Ask one question: "Bring these updates into the project?" with "Yes, all of them", "Let me pick" and "Not now". Change nothing before the answer.
5. After the update, write the kit's new commit to `<qa folder>/.kit-version` and tell the user which files changed, so they can review and commit them.

With no `.kit-version`, don't replace any file: show the diff between each project file and the kit's current version, and let the user choose, file by file. Then write `.kit-version`.

## If a step fails

Try once more where that makes sense (a download that timed out, a sign-in window closed by accident). If it still fails, stop that step and tell the user, in one or two plain sentences, what didn't work and the one thing to do next. Then carry on with any steps that don't depend on it, and list what's still missing in the step 7 table. Paste the setup line again later to pick up where this left off.
