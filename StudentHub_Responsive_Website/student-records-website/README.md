# StudentHub — Student Records Website

A responsive multi-page student records website built with HTML5, CSS3, Bootstrap 5 and vanilla JavaScript.

## Pages
- `index.html` — Home page and student-record overview.
- `about.html` — Project purpose, features and technology stack.
- `contact.html` — Validated contact form that sends a real HTTP POST request.
- `students.html` — Searchable/filterable student directory.
- `add-student.html` — Add a student record with duplicate-roll validation.
- `courses.html` — Course information cards.

## Run locally
1. Extract the project and open the `student-records-website` folder in VS Code.
2. Install the VS Code **Live Server** extension.
3. Right-click `index.html` and choose **Open with Live Server**.
4. Use the navigation bar to visit Home, About and Contact (and the student/course pages).

> Run through a local web server (Live Server), not by double-clicking the HTML file. Bootstrap is loaded from jsDelivr, so an internet connection is needed for Bootstrap styling and its responsive navigation toggle.

## Inspect real HTTP requests in Chrome DevTools
1. Open the website in Chrome using Live Server.
2. Press **F12** → **Network**. Enable **Preserve log** if desired, then reload the page.
3. Select the **Doc**, **CSS**, and **JS** filters and inspect the local page and asset requests. A successfully served local page should normally show **200 OK**.
4. Open `contact.html`, fill in all fields, and click **Send message**.
5. In Network, select **Fetch/XHR**. Find the request to `https://jsonplaceholder.typicode.com/posts`.
6. Inspect **Headers** (Request Method: `POST`, Status Code: normally `201 Created`) and **Payload** (the submitted demo fields). The page also displays the response status and returned test ID.

### Expected status codes
- `200 OK` — local HTML/CSS/JS resources served successfully by Live Server (successful resources may also be served from cache).
- `201 Created` — successful contact-form POST response from JSONPlaceholder.
- `4xx` / `5xx` — request or server error; inspect the Network response and Console for details. The external test API requires internet access and may be unavailable at times.

**Important:** JSONPlaceholder is a public testing API. It returns a simulated created record but does not permanently save the contact message. This project has no production backend or database. Student records are stored in browser `localStorage` and remain local to that browser.

## GitHub
The existing GitHub repository associated with the original CLI project is `https://github.com/vikash2006-vk/student-records-manager`. This website can be added in a separate folder named `student-records-website` so the original Python CLI files remain untouched.

From the root of the cloned repository, copy this entire folder into the repository, then run:

```bash
git add student-records-website
git commit -m "Add responsive StudentHub website"
git push origin main
```

If your default branch has a different name, replace `main` with that branch name.
