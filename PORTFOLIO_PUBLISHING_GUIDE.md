# Publishing Projects to My Portfolio Website

This repository is the source of truth for the projects shown on my portfolio website.

## Add a new project

1. Create a new folder at the repository root. Keep one completed end-to-end project in each folder.
2. Add a `README.md` inside the folder. Include the project title, short summary, business problem, objectives, tools, process, verified findings, and screenshots where available.
3. Save the actual work files in the project folder. The portfolio website detects tools from file extensions and, where useful, the README text.
4. Commit and push the folder to the `main` branch. The website reads the public repository when a visitor opens or refreshes the Projects section; you do not need to edit the website's project list.

## How the categories are assigned

Each project folder is listed in **Full Projects**. The website also creates separate tool cards for the detected tools.

| Category on the website | What the scanner looks for |
|---|---|
| Excel | `.xlsx`, `.xlsm`, `.xls` files; it can also recognise clear Excel/PivotTable references in the README |
| SQL | `.sql` files or clear SQL/MySQL references |
| Power BI | `.pbix` files or a clear Power BI reference |
| Visualization | Tableau `.twb` / `.twbx` files, or Python visualization work that is described as such in the README |
| Others | Used when no supported tool can be identified |

## Suggested project folder layout

```text
MY-NEW-PROJECT/
├── README.md
├── data/
├── SQL/
│   └── analysis.sql
├── Excel/
│   └── analysis.xlsx
├── Power-BI/
│   └── report.pbix
├── Tableau/
│   └── dashboard.twbx
└── Screenshots/
    └── dashboard-preview.png
```

Only create the subfolders that apply. You can keep files directly in the project folder too.

## Important notes

- The complete project folder links from the **Full Projects** card.
- A tool-specific card links to the matching file or tool subfolder when the scanner can identify one.
- Use descriptive filenames and keep each project's README accurate.
- The scanner detects supported file types automatically. For tools without a recognised file type, explain the tool and visualization work clearly in the README.
- Screenshots are used as previews where a dashboard or screenshot image is available.
- The repository must remain public for the portfolio site to read it without authentication.
- The website uses a saved catalogue as a fallback if GitHub's public API is temporarily unavailable.
