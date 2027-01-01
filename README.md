# Digital business card

A flipping business card with contact buttons, a QR code and a "Save to contacts" button.

**Live site:** https://13braich.github.io/

It is a plain web page: nothing to install and no build step.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole card: text, design and script |
| `photo.jpg` | The photo on the card and in the saved contact |
| `preview.jpg` | The picture shown when the link is shared (1200 x 630) |
| `fonts/` | The Inter Tight font and its licence |

## Changing your details

Open `index.html` and search for `EDIT ME`. There are two places:

1. **Top of the file:** the title, description and preview text used when the link is shared.
2. **The card itself:** name, job title, location, photo and links.

Some details appear more than once, so search for the old text and change every copy:

- **Name:** front of the card, back of the card, the photo description and the top of the file.
- **Email and phone:** the `href`, `data-value` and `aria-label` of each button. The phone number is also in the WhatsApp link.

"Save to contacts" reads its details from the card, so it updates by itself. The QR code uses the `canonical` address at the top of the file.

To change the photo, replace `photo.jpg` with a new JPEG of the same name. `preview.jpg` is a fixed picture, so make a new one if the photo, name or job title changes.

## Trying it on a computer

Run this in the project folder, then open http://localhost:8000:

```bash
python3 -m http.server 8000
```

Check both iPhone and desktop sizes before publishing.

## Publishing

GitHub Pages publishes the `main` branch, so **anything merged into `main` goes live**, usually within a minute or two. Make changes on another branch and open a pull request first.

This repository is public. Never add passwords, keys or private notes.
