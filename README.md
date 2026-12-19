# CV Builder

**A free, private CV and cover letter maker that runs in one HTML file. No sign-up, no server, no tracking.**

Fill in your details, pick a theme, and download a PDF or Word file. Everything happens in your browser, so your personal details never leave your computer.

![CV Builder: editor with the Normal theme](docs/screenshots/01-editor.png)

## Features

- **7 themes in 3 categories:** Professional, Modern and IT jobs. Each one has a live preview.
- **Edit on the page:** click any text to change it. Add, remove and reorder jobs, skills, projects and more. Removed something by mistake? Click Undo.
- **Your design:** choose a colour, a font and a text size. Light colours are darkened automatically so the text stays easy to read.
- **Reorder sections:** drag a section, or use the arrows, to change the order. Move it to another column, or hide it. Each personal detail (ID number, civil status...) can be shown or hidden on its own.
- **Photo box:** fixed size, with zoom and move so your face sits in the middle.
- **Cover letter:** matches your CV theme and warns you about parts you forgot to fill in.
- **Export:** PDF (one A4 page for most CVs) or Word (`.docx`, can be changed in Word).
- **Save and load JSON:** keep your whole CV in one file, or fill in a sample file and upload it.
- **Works on any screen:** desktop, tablet and phone.
- **Private by design:** no accounts, no cookies, no network requests. Your work is kept only in your browser.

## Screenshots

| Theme chooser | IT job theme |
|---|---|
| ![Theme chooser with live previews](docs/screenshots/03-theme-chooser.png) | ![IT job theme with skills first](docs/screenshots/02-it-theme.png) |

| Colour and font | Edit mode |
|---|---|
| ![Sidebar theme with a custom colour and font](docs/screenshots/05-colour-and-font.png) | ![Click any text to edit it](docs/screenshots/06-edit-mode.png) |

| Sections panel | Cover letter |
|---|---|
| ![Drag or use arrows to reorder sections](docs/screenshots/04-sections-panel.png) | ![Cover letter that matches the CV](docs/screenshots/07-cover-letter.png) |

| On a phone | Panel on a phone |
|---|---|
| <img src="docs/screenshots/08-mobile.png" alt="CV on a phone" width="300"> | <img src="docs/screenshots/09-mobile-sections.png" alt="Sections panel on a phone" width="300"> |

> The screenshots use made-up sample data.

## Quick start

There is nothing to install or build.

1. Download this repository, or just `index.html`.
2. Open `index.html` in Chrome, Edge, Firefox or Safari.
3. Click **Edit** and fill in your details, or open the **File** tab and **Upload JSON**.
4. Pick a theme in the **Design** tab.
5. Click **Download** and choose **PDF** or **Word**.

You can also publish it for free with GitHub Pages (Settings, then Pages, then deploy from the `main` branch).

### Tips for a good PDF

- In the print window choose **Save as PDF**, paper size **A4**.
- Turn **off** "Headers and footers", and turn **on** "Background graphics" if your browser shows that option.
- If a CV runs past one page, choose **Small** text size in the Design tab, or hide a section you don't need.

## Themes

| Name | Category | Look |
|---|---|---|
| Normal | Professional | Clean navy and white |
| Executive | Professional | Formal, serif font |
| Sidebar | Modern | Coloured side panel |
| Studio | Modern | Coloured header |
| IT Job | IT jobs | Skills first, teal |
| Tech Navy | IT jobs | Dark blue header |
| Simple IT | IT jobs | Plain black and white |

The **IT jobs** themes also show technologies used in each job and a Projects section, and they leave out ID number, gender, civil status and vaccination.

## The JSON file

Open **File**, then **Upload JSON**, to download a sample file. All fields are optional except `name`. Fields you leave out are simply not shown.

```json
{
  "name": "Nimal Perera",
  "title": "Full Stack Developer",
  "phones": ["+94 70 000 0000"],
  "email": "nimal@example.com",
  "address": "No. 1, Sample Road, Colombo",
  "links": [{ "label": "github.com/sample", "url": "https://github.com/sample" }],
  "summary": "Two or three sentences about you.",
  "dateOfBirth": "1998-01-31",
  "personal": [{ "label": "Nationality", "value": "Sri Lankan", "hideInIT": false }],
  "skills": [{ "group": "Languages", "items": ["JavaScript", "Python"] }],
  "qualities": ["Friendly", "Hard working"],
  "experience": [{
    "role": "Developer", "company": "Sample Tech", "period": "2023 – Present",
    "details": ["What you did"], "tech": ["React", "Node.js"]
  }],
  "projects": [{ "name": "Inventory System", "description": "What it does", "url": "https://example.com", "tech": ["React"] }],
  "certifications": [{ "name": "Certificate", "issuer": "Provider", "year": "2023" }],
  "education": [{ "name": "BSc in Computer Science", "school": "University", "year": "2021" }],
  "languages": [{ "name": "English", "level": 3 }],
  "activities": ["Member of the school cricket team"],
  "references": [{ "name": "Referee", "title": "Manager", "company": "Company", "phone": "011 000 0000", "email": "ref@example.com", "address": "Colombo" }],
  "declaration": "I hereby declare that the above details are true and accurate.",
  "letter": { "recipient": "Hiring Manager", "company": "Company", "subject": "Application for Developer", "greeting": "Dear Hiring Manager,", "body": ["First paragraph", "Second paragraph"], "closing": "Yours sincerely," }
}
```

Extra settings (added automatically when you use **Save JSON**):

| Field | Values |
|---|---|
| `theme` | `normal`, `executive`, `sidebar`, `studio`, `it`, `technavy`, `simple` |
| `design` | `{ "color": "#1b5fa8", "font": "arial", "size": "normal" }`. Fonts: `arial`, `calibri`, `verdana`, `georgia`, `times`. Sizes: `small`, `normal`, `large`. |
| `hidden` | Sections to hide, for example `["references", "dateOfBirth"]` |
| `layout` | Section order, for example `{ "classic": { "main": ["summary", "experience"], "side": ["languages"] } }` |
| `photo`, `photoPosition` | The picture (a data URL) and its `{ "zoom": 1, "x": 50, "y": 25 }` position |

Language `level` goes from 0 to 4 (the dots).

## Privacy

- Your details stay in your browser. The page makes no network requests and has no analytics.
- Changes are kept in your browser's local storage so you don't lose work. **Reset** in the File tab clears them.
- A saved JSON file contains everything, including parts you have hidden (ID number, address, phone). Treat it like a private document. Send employers the PDF, not the JSON.
- Do not commit a JSON file with real details to a public repository.

## How it works

The whole app is `index.html`: HTML, CSS and JavaScript with no dependencies and no build step.

- The CV is drawn from one data object, so every theme shows the same details.
- **PDF** uses the browser's print function, with a print layout that fits the CV to one A4 page when it can.
- **Word** is written directly as a `.docx` file (a zip of XML files) by a short function, so no library is needed.

## Browser support

Made and tested in Chrome. It uses current web features, so it should also work in recent versions of Edge, Firefox and Safari. Please open an issue if something looks wrong.

## Contributing

Ideas and fixes are welcome. Open an issue first for bigger changes. To try a change, edit `index.html` and refresh the page.

Ideas not built yet: Sinhala and Tamil headings and fonts, a CV checker (missing email, long dates), and several saved CVs.

## License

[MIT](LICENSE)
