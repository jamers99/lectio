# Lectio

A clean Bible reader for Linux. On [Omarchy](https://omarchy.org) it uses your Omarchy colours and font, and changes with your theme.

![Lectio](preview.png)

- KJV, ASV, ESV and NLT. KJV and ASV work offline.
- Type a reference like `jn 3:16` to go there, or words to search.
- Point at a footnote or cross-reference to read it, and click its references to follow them.
- Select verses and copy them with the reference.
- Works from the keyboard, with Vim keys. Remembers where you were.

## Install

```bash
git clone https://github.com/jamers99/lectio
lectio/install.sh
```

Open Lectio from the app launcher, or run `lectio`. Press `?` to see the keys.

Needs Python 3.11+, `python-gobject`, `webkit2gtk-4.1` and `wl-clipboard`. Omarchy includes them all; on other distros, install them from your package manager. Copying text needs Wayland.

## Translations

KJV and ASV download the first time you open them, then work offline.

ESV comes from Crossway's API and NLT from [API.Bible](https://api.bible). Get free keys from [api.esv.org](https://api.esv.org/account/create-application/) and [api.bible](https://api.bible/sign-up), add the NLT to your API.Bible plan, then add the keys to `~/.config/lectio/config.toml`:

```toml
esv_key = "..."
api_bible_key = "..."
font = "Literata"  # optional, the font for the text
```

Search uses the online search for ESV and NLT, so it finds modern wording, and the offline text for KJV and ASV.

To add another public domain translation, add one line to `TRANSLATIONS` in `lectio` using its ID from [bible_databases](https://github.com/scrollmapper/bible_databases/tree/master/formats/json):

```python
"BSB": {"copyright": "Berean Standard Bible. Public domain."},
```

Other API.Bible translations take one line too, using the abbreviation API.Bible lists, once they are on your plan:

```python
"CSB": {"fetch": functools.partial(fetch_api_bible, "CSB"), "search": functools.partial(search_api_bible, "CSB"),
        "key": "api_bible_key", "signup": "https://api.bible/sign-up", "copyright": "..."},
```

Other online translations need a fetch function like `fetch_esv`.

## Tests

```bash
python3 -m unittest discover -s tests
node --test tests/*.test.mjs
```

## Remove

```bash
rm ~/.local/bin/lectio ~/.local/share/applications/io.github.jamers99.lectio.desktop \
  ~/.local/share/icons/hicolor/scalable/apps/io.github.jamers99.lectio.svg
rm -rf ~/.local/share/lectio ~/.local/share/io.github.jamers99.lectio ~/.cache/io.github.jamers99.lectio ~/.config/lectio
```
