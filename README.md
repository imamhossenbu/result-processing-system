<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="Result Processing System cover with a sample of its code">

# Result Processing System

**Marks entry for teachers and results for students**

<img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">

</div>

---

## Features

- Sign-in for teachers and students
- Teachers add students and enter or update marks
- Grade points worked out from the marks
- Students see their own results by course and credit

## Database

The app connects to a MySQL database named `university_result`. Set your own connection details in `dbconnect.php`. There is no schema file in this repository.

## Run locally

```bash
git clone https://github.com/imamhossenbu/result-processing-system.git
cd result-processing-system
php -S localhost:8000
```
