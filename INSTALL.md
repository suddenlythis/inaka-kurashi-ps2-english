# Installing Inaka Kurashi: Life on a Southern Island, the English translation (v1.0)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Inaka Kurashi - Minami no Shima no Monogatari (Japan)** (SLPS-20222), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Inaka Kurashi - Minami no Shima no Monogatari (Japan).bin` | 724,735,872 bytes | `5d4792869186d6050601423588fa252d3eef693a` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation 2 emulator such as PCSX2, or a console that runs disc images. Put Inaka Kurashi - Minami no Shima no Monogatari (English).cue from the zip next to the patched file and open that cue.

## What is in the zip

| File | What it is |
|---|---|
| `InakaKurashi-EN-v1.0.xdelta` | The patch |
| `Inaka Kurashi - Minami no Shima no Monogatari (English).cue` | Goes next to the patched file |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Inaka Kurashi - Minami no Shima no Monogatari (Japan).bin`
2. XDelta patch = `InakaKurashi-EN-v1.0.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Inaka Kurashi - Minami no Shima no Monogatari (English).bin`.

### With the command line

```
xdelta3 -d -s "Inaka Kurashi - Minami no Shima no Monogatari (Japan).bin" "InakaKurashi-EN-v1.0.xdelta" "Inaka Kurashi - Minami no Shima no Monogatari (English).bin"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Inaka Kurashi - Minami no Shima no Monogatari (English).bin` | 724,735,872 bytes | `c5ab6c35ae266ead86767699d7b7d38e796f6119` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
