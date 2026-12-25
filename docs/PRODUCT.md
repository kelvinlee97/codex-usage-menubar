# Product principles: Codex Usage Menubar

## Who it is for

People who use Codex on a Mac and want to know how much they have left before they hit the limit.

## The one question

"How much do I have left?" The menu bar answers it without a click. Everything else is detail.

## Standards

1. **The five-hour window comes first.** The menu bar shows Codex's primary window, normally five hours. The seven-day window, reset times and credit balance live in the popover.
2. **Always "left", never "used".** Do not mix the two.
3. **Honest numbers.** Show 0% only when nothing is left and 100% only when nothing is used. Never guess a missing value.
4. **Old data must look old.** If a refresh fails, keep the last numbers, dim the menu bar label, and show when they are from and what went wrong.
5. **Errors tell the user what to do.** "Codex CLI was not found. Install Codex or set CODEX_CLI_PATH." is the standard.
6. **Cost nothing to leave running.** Poll every 120 seconds, sooner when a window resets, back off after failures, stop during sleep.
7. **Say it is unofficial** in the app and the README.

## Constraints

- The data comes from an undocumented Codex protocol that can change at any time. Breakage must be visible, not silent.
- The bundle ID `com.kelvin.codexbalance` never changes. Login items depend on it.
- macOS 14 or later, Apple silicon and Intel.

## Not doing

Usage history, charts, notifications, other AI providers, managing the Codex account, and Windows or Linux versions.

## A change is good when

- The answer in the menu bar is faster to read or more trustworthy.
- It works on a Mac without Codex installed, by explaining itself.
- `./script/qa.sh` passes against a current Codex version.

## To confirm with Kelvin

- The "Not doing" list is inferred, notifications in particular.
- How users learn about updates. There is no updater today.
