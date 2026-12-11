# 🖼️ pGallery

pGallery is a small PHP image gallery that displays files from `image_folder/` and supports uploading multiple images through AJAX and deleting gallery items.

## ✨ Features

- 📤 Upload multiple image files in one request
- 🖼️ Browse images stored in the gallery folder
- 🗑️ Delete an image from the gallery
- 📱 Responsive interface built with Materialize CSS

## 🧰 Technology

- PHP
- HTML, CSS, and JavaScript
- jQuery and AJAX
- Materialize CSS
- SweetAlert

The current implementation stores images directly in `image_folder/`; it does not use a database.

## 🚀 Run locally

1. Install PHP with a compatible web server.
2. Ensure the web server can write to `image_folder/`.
3. From the repository root, start PHP's local development server:

   ```bash
   php -S localhost:8000
   ```

4. Open `http://localhost:8000/` in a browser.

Frontend libraries are included under `node_modules/`.

## 📂 Project structure

| Path | Purpose |
| --- | --- |
| `index.php` | Gallery view, upload interface, and AJAX requests |
| `upload_form.php`, `upload_modal.php` | Image upload form and modal |
| `process/upload_image.php` | Image upload handler |
| `process/controller.php` | Gallery listing and delete handler |
| `image_folder/` | Stored gallery images |

## 🔒 Privacy and safe use

- This repository is public, and images committed under `image_folder/` can be viewed or downloaded by anyone. Review the existing files and ensure they are approved for public access; remove personal or confidential images if they should not be public.
- Do not upload images containing private individuals, identification documents, confidential work, or other sensitive information unless you have authorization.
- Uploaded images are stored as files on the server. Protect the gallery and its storage directory from unauthorized access.
- Do not commit credentials, private URLs, or other environment-specific settings.
