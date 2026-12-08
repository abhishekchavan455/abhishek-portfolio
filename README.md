# Abhishek Chavan — Static Portfolio

This folder contains the static HTML/CSS/JavaScript version of the portfolio. It does not require PHP, MySQL, XAMPP or a server-side runtime.

## Preview locally
- Open `index.html` in a browser, or use VS Code Live Server.
- Internet access is needed for Google Fonts, Bootstrap and Bootstrap Icons CDNs.

## Deploy to Netlify using GitHub
1. Create a new public GitHub repository, for example `abhishek-portfolio`.
2. Upload the **contents of this folder** (not the parent folder) to the repository root.
3. Sign in at https://app.netlify.com/ using GitHub.
4. Choose **Add new project** → **Import an existing project** → GitHub.
5. Select `abhishek-portfolio`.
6. Set build command to blank / none.
7. Set publish directory to `.` (repository root).
8. Deploy. Netlify will provide a free `*.netlify.app` URL.
9. In Netlify, open **Site configuration** / **Domain management** to change the generated site name if the name is available.

Netlify will automatically redeploy after you push future changes to the connected GitHub branch.

## Important notes
- The contact form uses `mailto:`. It opens the visitor's email app with a prefilled message; it does not submit/store messages on a server. For a web-based form, connect Netlify Forms or Formspree separately.
- The project cards currently link to the GitHub profile because individual repository URLs were not included in the supplied source.
- Update the resume by replacing `assets/files/Abhishek_Chavan_Rajesh_Java_Developer.pdf` with your latest PDF while keeping the same filename.
- Update the portrait by replacing `assets/images/profile.jpg` while keeping the same filename.
- Review all public contact details and education percentages before publishing.
- The original PHP admin area, database connection, installer, and SQL database are intentionally not included in this static version.
