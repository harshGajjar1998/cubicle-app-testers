# Mission: screen tour of the Cubicle app on this phone's settings

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## This app: Cubicle (HR, attendance and CRM for a company's staff)
- Staff use it to punch in and out, see their month, apply for leave, claim expenses, read company
  announcements and documents, look people up, and (for sales staff) follow up leads.
- **Sign in:** on the first screen tap **Use test account**, then **Sign in**. Do not type any other
  e-mail or password and do not use "Forgot password". The test account is a normal staff member.
- After sign-in you land on **Today**. Tabs at the bottom: Today, (Tasks or Approvals), (CRM), More.
- It talks to a live server: do NOT punch in/out, submit leave, expenses, requests, announcements or
  leads. Open those forms, check the layout and validation messages, then go back without sending.
- The intro animation at launch (Cubicle logo) is expected; it may be skipped by tapping.
- English only: other phone languages should still show English text, but dates and numbers in the
  phone's format are fine. Report text that is cut off or overlaps, not the language itself.

## Screen tour: open EVERY screen below, one screenshot each
This run checks that every screen looks right on many phones, text sizes and light/dark mode.
Open each screen, take one screenshot (scroll once if it is longer than the phone), then go back.
Tick them off in order; skip a screen only if this staff account cannot reach it, and say so.
1. Sign-in (before signing in; also with the keyboard open).
2. Today tab, scrolled to the bottom. Search (tap the search bar).
3. Tasks tab (or Approvals, whichever this account shows). CRM tab if shown.
4. More tab, then from it: Company list and one Company, Directory and one Person, Team,
   Noticeboard and one Announcement, Policies and one Policy, Company calendar.
5. Attendance (month view), Correct attendance form, Outside punch form (open only).
6. Leave (balance rings), Apply leave form (open only).
7. Payslips and one Payslip. Expenses and the New expense form (open only).
8. Requests and the New request form (open only). Reports: every tab.
9. CRM (if shown): one Lead, one Deal, the New lead form (open only).

For EACH screen check, at THIS phone's size, text size and theme:
- Text cut off, overlapping, or running out of its box; words broken in the middle.
- Buttons or tabs pushed off screen, hidden under the tab bar, notch or home bar.
- Charts: labels, legends and values readable and not clipped.
- Dark mode: text or icons too faint, white boxes left over, colours that look like light mode.
- Anything that looks different from how the same screen is meant to look (misaligned, squashed).

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use the test address pattern
  given in your persona (`email`), or `success+<persona>@simulator.amazonses.com`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (another e-mail such as `<persona>@example.com`,
  all lower case, a longer password, scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 70 actions (one screenshot per screen), then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check (adapt to your app)
1. First launch and onboarding until the main screen.
2. The persona's goal (personas.json, `goal`).
3. Layout on THIS device: cut text, buttons hidden by the keyboard, notch or home bar,
   large text sizes, dark mode contrast.
4. Error and empty states: no network answer, empty lists, wrong input.
5. Accessibility: when `screen.py` ends with an `accessibility check` line (controls with no
   name, touch targets under 48 dp / 44 pt), look at those controls on the screenshot. Report
   each kind once, with the screens where you saw it: minor, unless it stops a task.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - A table of every screen in the tour: OK / problem (with screenshot number) / not reachable.
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
