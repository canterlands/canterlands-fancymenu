# Important for Editing

You may replace (delete and re-upload new under the EXACT same name) `image.png` with a relevant image of your choice that fits the **15:13 aspect ratio** of the image space on the "FEATURED" section of the Canterlands title screen (other aspect ratios *technically work*, but will stretch). `image.png` is **automatically given rounded corners** on the client by FancyMenu. You may also type in **basic** markdown for `description.md` and `title.md` and it should be parsed on the client.

I would also personally recommend fading your image of choice out to the left into a `#00000000` (transparent) or `#E9D6BF` (widget background colour) for a nicer, more intended look- it is up to you though and it should still look good without.

## Presence and Updating

For clients to see a new, refreshed "FEATURED" section on their main menu, it may require a **client restart or ~1 hour wait**. There are **no fallbacks** for the marked `image.png`, `title.md` or `description.md` files not being present or reachable at a specific moment in time, you may see artifact text, empty boxes or just nothing in those cases. However, if `show-or-not.txt` is not reachable (e.g. when the client has no internet connection) or contains an invalid value, the featured widget will not show- which is kinda a fallback of sorts on its own.

## Enabling/Disabling The Featured Widget

Enable the widget by making the value within `show-or-not.txt` equal to `true`, in **full lowercase with no prior spaces, extra lines, or trailing whitespace** (spaces after the value). Disable the widget by doing the exact same with the value `false` (recommended), leaving an invalid value in there, or leaving it empty.
