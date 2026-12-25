# Admission Placement Recommender

Recommends universities and courses to candidates from their subjects and grades.

## Features

- Candidates enter their subjects and grades to see matching courses
- University details such as state, ownership, website and contact
- Admins manage schools, courses and entry requirements

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/Academic_Admission_Placement.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_assets_folder.zip`, `extract_css_folder.zip`, `extract_js_folder.zip`, `admin/extract_assets_folder.zip`.
4. Create a MySQL database named `admission_placement` and import `sql/admission_placement.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `db/db.php`.
6. Start Apache and MySQL, then open `http://localhost/Academic_Admission_Placement/`.

## Database tables

`admin`, `courses`, `prerequisites`, `school_courses`, `states`, `subjects`, `universities`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `db/` | Database files |
| `sql/` | Database file |
