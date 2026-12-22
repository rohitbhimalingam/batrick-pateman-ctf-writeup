# Batrick Pateman — 0x1337 Level 1 Special Challenge

A CTF write-up and analysis log for the **Batrick Pateman** Level 1 special image challenge from **0x1337**.

| Field | Details |
| :--- | :--- |
| **Category** | Image Analysis / Steganography / Forensics |
| **Points** | 500 |
| **Author** | `shaftbatrick-pateman` |
| **Flag Format** | `0x1337{<your_flag_here>}` |
| **Image** | `assets/challenge.png` (`685 × 25`, RGB) |
| **SHA-256** | `18A14AE8382393F214136A1D2D838353328F9D5525B75F789C05D9E6D79CC119` |

---

## Challenge Description

> This is a Level 1 special problem.
>
> *Look at that subtle full black on white coloring; the tasteful PIL rendering... Oh My God, it even has size 20 lucon font.*
>
> Remember to submit your flag in the format `0x1337{<your_flag_here>}`.

![Challenge Image](assets/challenge.png)

---

## Key Clues

- **Rendering Engine:** Python Imaging Library (`PIL` / `Pillow`), full black text on a white background.
- **Font:** `lucon.ttf` (Lucida Console) at **size 20**.
- **Image Geometry:** `685 × 25` pixels, composed of repeated grayscale blocks suspected to be **`5 × 5` pixels** each (`137 × 5` sample grid).

---

## Analysis & Process

### 1. Image Inspection
Examining `assets/challenge.png` (`685 × 25` RGB) showed repeated grayscale blocks spanning the full width of the image. Combined with the prompt's clues (`PIL`, black-on-white, `lucon` size 20), the image appears to be rendered text that was downsampled/pixelated into `5 × 5` blocks.

### 2. OCR Attempt
Standard OCR was tested against the image first, but failed to extract reliable characters due to the heavy blockiness and low vertical height (`25px`).

### 3. Template Matching Approach
Because the rendering pipeline (`PIL`), colors (black on white), font (`lucon`), and size (`20`) are all given directly in the prompt, the workflow shifted to visual and template matching:
1. Render candidate glyphs in `PIL` using `lucon.ttf` at size `20`.
2. Apply `5 × 5` block sampling/averaging to match the `137 × 5` grid in `assets/challenge.png`.
3. Compare generated glyph blocks against the extracted blocks from the challenge image.

### 4. Tested Candidates
Two strings produced during the initial visual/template matching attempts were tested and rejected:

| Candidate | Result |
| :--- | :--- |
| `bfuscationsobadtheJapanesewouldbedisappointedinyou` | Incorrect |
| `0x1337{obfuscationisbadthejapanesewouldbedisappointedinyou}` | Incorrect |

---

## Reproduction & Next Steps

To finish decoding and validate the exact flag against `assets/challenge.png`:

1. **Verify Block Grid:** Load the image in Python (`PIL` + `numpy`) and confirm uniform `5 × 5` grayscale blocks across the `685 × 25` canvas.
2. **Identify Block Function:** Determine whether each block represents the mean, median, top-left sample, or a quantized grayscale value of the original rendered text.
3. **Column-by-Column Matching:**
   - Measure the exact horizontal advance width of `lucon.ttf` at size `20` in `PIL`.
   - Brute-force match each character slot against the full printable ASCII set (accounting for casing, punctuation, and x/y pixel offsets).
4. **Verify Flag Format:** Wrap the confirmed string in `0x1337{...}` and validate against the challenge.

---

## Files

- `assets/challenge.png` — Recovered original challenge image (`685 × 25` RGB, SHA-256 above).
- `README.md` — Challenge description, clues, analysis steps, and reproduction guide.
