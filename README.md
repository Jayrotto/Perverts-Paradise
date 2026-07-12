# Perverts Paradise

A Dalamud plugin for FFXIV that uses [Glamourer](https://github.com/Ottermandias/Glamourer)'s IPC to apply "The Emperor's New Robe" and "The Emperor's New Breeches" to nearby female player characters, with an optional Rule 63 mode that converts nearby male characters to female first.

This is a **local visual override only** — it changes what appears on your own screen and does not affect what other players see or their actual game state. Requires [Penumbra](https://github.com/xivdev/Penumbra) and [Glamourer](https://github.com/Ottermandias/Glamourer) to both be installed and running.

## Installation

1. In-game, open Dalamud settings with `/xlsettings`
2. Go to the **Experimental** tab
3. Scroll down to **Custom Plugin Repositories**
4. Paste this URL into the input box and click the **+** button to add it:
   ```
   https://raw.githubusercontent.com/Jayrotto/Perverts-Paradise/refs/heads/main/repo.json
   ```
5. Click **Save**
6. Open the plugin installer with `/xlplugins`, search for **Perverts Paradise**, and install it

## Usage

- `/encon` — toggles outfit application on/off. A confirmation message prints to chat when toggled.
- `/encr63` — toggles Rule 63 conversion on/off independently of the outfit toggle.
- `/encs` — opens the settings window.

While enabled, the plugin rescans nearby player characters roughly every 6 seconds and:
- Applies the outfit to any female character it finds (excluding Lalafell)
- If Rule 63 is enabled, converts any male character it finds to female first (excluding Lalafell), then applies the outfit to them in the same pass

Both effects keep reasserting themselves on every scan, so they'll override any Glamourer changes the target makes in the meantime.

The plugin ignores the character screen and glamour plate preview of your own character, so trying on gear there won't get overridden.

## Settings (`/encs`)

- **Stay active between client restarts** — auto-enables outfit application on load instead of requiring `/encon` every session
- **Apply shirt / Apply bottoms** — toggle each piece of the outfit independently
- **Convert male characters to female** — same toggle as `/encr63`
- **Glamourer Design name** — see Rule 63 setup below

## Rule 63 setup (one-time, per person using the plugin)

Rule 63 conversion works by applying a **Glamourer Design** that you import once — the plugin can't push this to your Glamourer library automatically, so each person installing the plugin needs to do this once themselves.

1. Open Glamourer, go to any actor, and find the option to import a design from a clipboard/share code
2. Paste this code:
   ```
   Bh+LCAAAAAAAAAq0V11T6joU/S95vcVJ0vTzTQWUO+DxAkcfzpyHSHchY2m5SarDcfzvd9JWbClW5g74hJm119pf2Tt9Q0ORwANIJbIUhdRCowhSLWIBEoUoptgNgienR2Mn6jGb8x4PArfnU/C5yyIAG5CFriVwLbK0zzWgEFFM3R5mPWrPsR9SEjL3wrOZ7zhBD7MQY2ShMVd6EAm9g3s9QueEhY4XUu/CcwIPU+cvjEv4HV8b5mmegGsjC/VBLaTYGFEUImShYSYXEE0hkvwVhTFPFFhoCgr0ZfTC0wVE/S0oFOLqdA7rTSa53M5Aa5EuVc3oBWTb6jpLMpMSZKF/crF47oMSyxSFWuZgoTk3DL9+W+hRCg33MtOw0BDtWAf/5mKzhlSj8A1NuEhveRqZ3yMN61GEQuL5JChSqfTO6nKzSbbN/2aai7R51LSpALj6RVGI3y30I473FRkNWOC6ASE72TKYSrX2T8VZOzlG8xZ4M0SMbXpY6wQRXmXRtq7mObZzOjHb24uNp5FqBuf67gnrZ8jqgmNYNvQow9g5X78MAXRdzg4oOZ/agMtmMn3XJPxccneweG7cBJuw86k9SqH0fnjsjOFNhyJdmvld787gpN25pzg+oOg73hmTesuL9pytstdDt/vdQg8CJP9orE6cMoP9DY3UPFsuEzO0DwIfgW/MuulgK8ZQmheSNwlXyiyPt/LMJMVnjFEWMDfAAfFZ2/o6Vzpbiz9QrIksgsSYmaXFF8XZA09yQOG+qYVuII3KClQQ0hjk1YCcbzfQhbkFsVzpGgK3hK4TntYAfgswbLpKWoBbLqTS26SBMstvHyeWq8T4o+pA2lacPYu02s+fuKAtPNhCAZvuBekd9nGf0uvwcB/bztuQLwRPhsB1LoEcD6XHQ+3joex4qHM81D0e6nVCx7Dki+2ca51lncAS0iq+GT3t4j/J7LXeS/TLDhlD/E2DDLYwW/HGbWp7N1vzJBlJ8V0D32WqTuS0AH+bV23HlZpkuV51IsZio7Qo916HJ2OxaSXTbfszydUigQlX6pvqiGQ/S23XrnKlZ9XM62oeuOeifEB/OQV3qOIVr8ws7wx3h28H3b7tj6BTaER8eAXcc8nXoKFcPTuJny+TPNFikxTfVp9KFx3B/nz5EceqfIp9pOYAvizHPEuLHN6DXECq+fILdtPcY7F+4sko1ZAqobf7ZodEiqn5P+zMdO6LOM7LHp+aouAL6rvUYw610I0EMAv+gmLPL59iV1WkxGUedvwDq4EL2ebEBuxTVuP8PPrg/Dw5wLkb6CdjNckebOte2sQzYXk1PuIWodMaX5EdcrgIJ+SrpvGu/StOQmyPOiyoV8cQ4MCvVcehASPk4BDptwvuFn9+PY0BJoGLa5TYfGc4rm84k82KF4ZGFbcz24cFT/Ydt4lNCDU99Kni+45LTCw7lRo7K/uwfYsnXIMUPDGXuJiw5nvPfOGPRfpcPysgziSUh5exNrf61+/39/8AAAD//w==
   ```
3. Save the imported design. Note the exact name it's saved under (or rename it to something you'll remember)
4. In-game, run `/encs` and type that exact name into the **Glamourer Design name** field
5. Enable Rule 63 with the checkbox or `/encr63`

The design only changes the Gender field — it won't touch anything else about the target's appearance.

## Requirements

- [Penumbra](https://github.com/xivdev/Penumbra)
- [Glamourer](https://github.com/Ottermandias/Glamourer)

## Notes

- This only affects your own client's rendering of other players — it is not visible to anyone else and does not modify their actual data.
- Item lookups are done by name at runtime rather than hardcoded IDs, so this should keep working across patches as long as the item names don't change.
- Lalafell characters are excluded from both outfit application and Rule 63 conversion.
