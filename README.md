# Divith M — Student Portfolio and Registration Website

A simple, responsive multi-page website prepared using the details in the supplied resume PDF. The design intentionally avoids unnecessary animations and visual effects.

## Pages

- `index.php` — Home page and navigation.
- `resume.php` — Education, technical skills, project, achievements and strengths.
- `biodata.php` — Bio-data using the personal, contact and academic details present in the supplied resume.
- `registration.php` — Online application form.
- `submit.php` — PHP server-side validation and formatted submission result.
- `downloads/Divith_M_Resume.pdf` — Original resume PDF supplied for this website.

## Technologies

HTML5, CSS3, JavaScript, jQuery and PHP.

## Run locally

Install PHP 8.0 or later. Open a terminal in this project folder and run:

```bash
php -S localhost:8000
```

Open <http://localhost:8000> in a browser.

## Cloud deployment on Render

1. Create a GitHub repository.
2. Upload the **contents** of this folder directly into the repository root, including `Dockerfile` and `index.php`.
3. In Render, create a new Web Service and connect the repository.
4. Choose Docker as the runtime. Keep Root Directory blank when the files are at the repository root.
5. Keep Dockerfile Path as `./Dockerfile` and Docker Build Context Directory as `.`.
6. Deploy the service.

The free Render instance may sleep after inactivity. The first request after sleep can take longer while the service wakes up.

## Form behaviour

The form uses browser-side JavaScript / HTML validation and PHP server-side validation. Submitted values are escaped before being displayed. This demonstration displays the submitted record but does not save it to a database or send email.

## Source accuracy

The resume and bio-data use information visible in the uploaded resume. Personal details not provided in the source, such as date of birth, gender and residential address, are not invented or displayed as facts.
