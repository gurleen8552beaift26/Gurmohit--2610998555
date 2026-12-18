# HTML Practical File

**Student Name:** Gurmohit Singh  
**Roll Number:** 2610998555  
**University:** Chitkara University

This project is my HTML practical file. The home page (`index.html`) lists all 8 practicals as clickable cards. Practical 1 opens a theory PDF, and Practicals 2 to 8 each open their own page showing the practical title, requirements, live output and the complete source code.

## List of Practicals

| No. | Practical | Lab Plan | Opens |
|-----|-----------|----------|-------|
| 1 | Client–Server Architecture and Observation of HTTP Requests and Responses using Browser Developer Tools | Lab 1–2 | `practical1.pdf` |
| 2 | Basic Blog Webpage using Semantic HTML | Lab 3–6 | `practical2.html` |
| 3 | Contact Form, Product Table, Favicon and Meta Tags | Lab 7–10 | `practical3.html` |
| 4 | Internal, External and Inline CSS: Selectors, Precedence and Specificity | Lab 11–12 | `practical4.html` |
| 5 | CSS Text Formatting, Box Model and CSS Units | Lab 13–16 | `practical5.html` |
| 6 | Responsive Navigation Bar using Flexbox and Media Queries | Lab 17–20 | `practical6.html` |
| 7 | CSS Pseudo-classes, Pseudo-elements and Animation | Lab 21–26 | `practical7.html` |
| 8 | Bootstrap Grid System, Utility Classes and GitHub Pages Deployment | Lab 27–30 | `practical8.html` |

## Folder Structure

```
.
├── index.html            Home page (index of practicals)
├── practical1.pdf        Practical 1 theory (PDF)
├── practical2.html       Practical 2 page (code + output)
├── practical3.html
├── practical4.html
├── practical5.html
├── practical6.html
├── practical7.html
├── practical8.html
├── README.md
├── .nojekyll
├── assets/               University logo
├── css/                  style.css (site design), code.css (code colours)
├── js/                   main.js (Copy Code buttons)
└── programs/             The runnable practical programs
    ├── practical2/       blog.html, about.html, images/
    ├── practical3/       index.html, favicon.png, favicon.ico
    ├── practical4/       index.html, style.css
    ├── practical5/       index.html
    ├── practical6/       index.html
    ├── practical7/       index.html, images/
    └── practical8/       index.html
```

Each page `practicalN.html` shows the source code of the program stored in `programs/practicalN/`. The code can be copied with the **Copy Code** button, saved in a file and run on its own in any browser.

## How to Open the Project

1. Download or clone the repository and extract the folder.
2. Double-click `index.html` to open it in a web browser.
3. Click any practical card. Use **Back to Home** to return.

No installation is needed. Practical 8 loads Bootstrap 5 from a CDN, so it needs an internet connection.

## Publishing on GitHub Pages

1. Create a new public repository on GitHub.
2. Upload **all files and folders of this project** so that `index.html` is in the root of the repository.
3. Open the repository **Settings**, then **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and the `/ (root)` folder, then click **Save**.
6. After a minute the site is available at `https://<your-username>.github.io/<repository-name>/` and opens `index.html` by default.

All links in the project are relative, so they work the same on a computer and on GitHub Pages.
