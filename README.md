# Cave Story Vietnamese Translation Patch


A full fan translation of *Cave Story* into Vietnamese, built on top of
[CSE2](https://github.com/Clownacy/CSE2) (Clownacy's Cave Story Engine 2).

---


## Requirements

- A copy of **Cave Story** game data. This patch contains **no original game
  assets**, so you need to supply your own legitimate copy.
- A build of **CSE2** that can display Vietnamese text (UTF-8 and a font with
  Vietnamese glyphs). [download here]((https://drive.google.com/drive/folders/1YkY2EeP-QUamRrZqQdHutqFkUsDpb3ls?usp=sharing))


## Notes for translators and modders

The scripts are standard encrypted TSC files, so they work with the normal
TSC tooling. If you edit them, keep these in mind:

- Use **CRLF** (`\r\n`) line endings. A bare `\n` can show up as a stray
  character in the message box.
- Save text as **UTF-8** without a BOM, in composed (NFC) form.
- Avoid trailing spaces at the end of lines. They still take up width.
- Commands are plain ASCII only. A stray accented letter inside a command
  (e.g. `<TÜR` instead of `<TUR`) will break it.
- Line widths used throughout: about 27 characters with a face portrait, about
  35 without.


Found a typo, a mistranslation or a display glitch? Please open an
[issue](../../issues) and include the map name and event number if you can.

## Credits

- **Cave Story** by Studio Pixel (Daisuke "Pixel" Amaya)
- **CSE2** by Clownacy and contributors
- **Translation, editing and script formatting:** TsukihimeRiTL
- **Testing:** Tsukihimeri6969

## Disclaimer

This is an unofficial fan project, not affiliated with or endorsed by Studio
Pixel or Nicalis. *Cave Story* and all related characters and assets belong to
their respective owners. The patch is free and not for sale.


