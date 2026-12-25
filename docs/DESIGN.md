# Design principles: Codex Usage Menubar

## Character

It should feel like part of macOS. If someone notices the design, it is probably doing too much.

## Menu bar

- Text only: `Codex 88%`. No icon, color or animation.
- Use monospaced digits so the width does not jump.
- `…` means loading, `—` means unavailable, and dimmed text means the last refresh failed.
- Keep the label a single `Text`. `MenuBarExtra` drops anything after the first view.

## Popover

1. 320pt wide, 16pt padding, one column, no scrolling.
2. Order: five-hour window, seven-day window, credit balance, update time, errors, settings, links.
3. Each window shows its name, percent left, a bar and the reset time.
4. **Native SwiftUI controls, system fonts and semantic colors only.** That gives light mode, dark mode and contrast settings for free.
5. Bar color carries meaning: accent normally, orange at 20% or less, red below 10%. The number is always beside it, so color is never the only signal.
6. Relative time for resets, with the exact time on hover.
7. Leave out a row that has no data. Do not show zeros or placeholders.

## Behavior

- Refreshing does not blank the current numbers or move the layout more than needed.
- Errors sit in the popover with a Retry button. No alerts or system notifications.
- ⌘R refreshes and ⌘Q quits.

## Accessibility

Icon-only buttons and progress bars have VoiceOver labels. The menu bar label reads as a sentence, including when data is stale.

## Avoid

Custom themes, gradients, logos from OpenAI or Codex, and anything that suggests this is an official app.

## Before shipping

Check light and dark mode, loading, no Codex installed, a failed refresh with old data, 0%, 9%, 20% and 100%.
