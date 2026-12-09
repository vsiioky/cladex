# Changelog

What changed in each version of Cladex, newest first.

## 0.1.15 - 2026-12-09

- Opening a session that is closed or not on Remote Control now shows what was said, read from this computer.
- The switch that lets a phone start sessions that act without asking is now shown in `cladex status` and `cladex product list`.
- The first setup asks about that switch, in `cladex setup` and in the first run of the Mac program.
- The Mac program has the switch on the card of each AI agent.
- When the Claude CLI sign-in has ended, the status says so and names the fix: `claude auth login` in a terminal.
- Five days before that sign-in ends, the status and the Mac program say the date.
- A phone is told whether the mode that acts without asking is open on the computer, and a refusal carries its code.

## 0.1.14 - 2026-11-30

- The link to support Cladex is now ko-fi.com/vsiioky.

## 0.1.13 - 2026-11-30

- After the Mac program is updated, the background service now updates with it: no click on "Update the service" is needed.
- The install line does it too, also with `--no-open`: it prints one line of what happened and never fails the install for it.
- If the update of the service fails, the window shows the reason and waits for "Try again" instead of repeating.
- A service that is on the same or a higher version is left alone, and a service you stopped stays stopped.

## 0.1.12 - 2026-11-30

- The switch "Codex in the ChatGPT app" is removed for now: with it on, the ChatGPT app did not start.
- `cladex bridge on` is refused. `cladex bridge off` and `cladex bridge status` work as before.
- A bridge that was already on keeps its switch in Settings, only to turn it off.
- ChatGPT and the glasses see the same Codex sessions; a turn from the glasses shows in an open ChatGPT session once reopened.
- `cladex help` now says what `cladex dispatcher` does: list the dispatcher sessions and choose one.

## 0.1.11 - 2026-11-30

- Cladex keeps one dispatcher: a stray session in its folder no longer takes its place.
- The state of the dispatcher is visible on the computer: asleep, several sessions, or an expensive model.
- The session list on the phone tells what a working session is doing and shows your last request.
- Placeholder names are gone from the session list.
- Cladex shows how full the Claude 5 hour and 7 day limits are, before the first refusal. See it with `cladex status`.
- To stop reading the Claude limits, run `cladex limits off`.
- Skill bodies, compaction summaries, hook notes and service text are marked, so the phone no longer shows them as your message.
- The list of sessions follows the last real message, not a rename or a wake.
- Codex that Cladex finds connects by itself, also after a restart: no separate step to turn it on for the glasses.

## 0.1.10 - 2026-11-25

- On Mac, Cladex now connects ChatGPT directly to the shared Codex service as soon as it is ready.
- After updating, quit and reopen ChatGPT once. Later Cladex updates keep the connection open.
- Updating the Mac service avoids a second restart when the new version is already running.

## 0.1.9 - 2026-11-25

- The Codex permission picker shows full in every language. Update the Even Hub app to 0.4.15 to see it.

## 0.1.8 - 2026-11-25

- Refreshing Codex models needs just one click, keeping custom models and a backup, without restarting sessions.
- Full is available by default for Codex sessions started from the phone and glasses.
- The installer reports a missing download even when the system download tool returns success.

## 0.1.7 - 2026-11-25

- What is new is shown in English in every language of the program, without markup.
- The Codex card can refresh its model list, keeping custom models and a backup, without restarting sessions.
- The Codex card can allow or block Full from the phone, with confirmation before allowing it.
- Turning on the ChatGPT connection restores its login item if macOS disabled it.
- After restarting ChatGPT, you can continue the same local Codex chat on the Mac and glasses.

## 0.1.6 - 2026-11-24

- OpenClaw models appear by themselves after OpenClaw restarts.
- An old shared Codex service is named as such and can be updated with one button (`cladex product update codex`).
- When something is wrong, the window shows a page that describes the problem instead of the first setup.
- Commands in the window are buttons, and commands in Help are copied with one click.

## 0.1.5 - 2026-11-24

- The list of sessions on the phone and the glasses names each session by its title, its last answer or your first request.
- Sessions of one folder no longer all read as the folder name.
- A session started from the app is named by the first words of your task.
- Codex, Hermes and OpenClaw sessions without a name are no longer named by an id or by a word such as main.

## 0.1.4 - 2026-11-24

- The program shows what is new: before an update in Settings, Updates, and once after it on the main screen.
- `cladex update check` and `cladex update` print what is new.
- `cladex update` accepts `--yes`, like the other commands.

## 0.1.3 - 2026-11-24

- The same as 0.1.2 under a new number, made to check that updating works.

## 0.1.2 - 2026-11-24

- Updates: Cladex looks for a new version once a day and tells you when there is one.
- Update with one button in the window or with `cladex update`.
- Cladex installs a new version by itself only after you allow it.
- The daily check can be turned off.
- A Claude account that has used up its limit is now reported as a limit, not as a failure.
- The window no longer loses the service after many hours.
- Codex is found inside the ChatGPT app.
- A product that is not installed is no longer reported as found.
- A Support link in the sidebar.

## 0.1.1 - 2026-11-24

- The first setup no longer waits for the address of the computer.
- The address counts as working after the first request that comes from the internet.
- Hermes and OpenClaw, once turned on, are open to every connected phone.
- A full uninstall leaves nothing behind.
- Refused requests are written to the log with a reason.
- The installer shows the progress of the download.
- The Linux preview is checked on a real server.

## 0.1.0 - 2026-11-24

- The first release.
- For a Mac with an Apple chip, installed with one line.
- Can also be installed by an AI agent.
- Works with Claude Code, Codex, Hermes and OpenClaw.
