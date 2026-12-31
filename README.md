# PixelForge — Image Processing & Resizing Web App

**PixelForge** is a full-stack web application for uploading, resizing, and managing images on the fly. Built with **TypeScript**, **Express.js**, **Sharp**, and **Multer** on the backend, paired with a clean **Bootstrap 5** frontend, it provides fast image processing with an interactive gallery and unit-tested REST APIs.

---

## Features

- **Upload & Resize**: Upload `.jpg`, `.jpeg`, `.png`, or `.avif` images with custom target width and height dimensions.
- **On-Demand Gallery Resizing**: Browse uploaded images in the gallery and resize any existing image without re-uploading.
- **Resized Images Archive**: View and download previously processed images from the resized gallery.
- **Input Validation**: Validates file types, missing files, and numeric dimension constraints (`width > 0`, `height > 0`).
- **Automated Testing & Code Quality**: Tested with **Jasmine** and **Supertest**, and configured with **TypeScript**, **ESLint**, and **Prettier**.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Backend** | Node.js, Express.js, TypeScript, Sharp, Multer |
| **Frontend** | HTML5, CSS3, ES6 JavaScript, Bootstrap |
| **Testing** | Jasmine, Supertest |
| **Tooling** | ESLint, Prettier, Nodemon, `ts-node` |

---

## Project Structure

```text
FinalProjectUdacity/
├── frontend/
│   ├── assets/
│   │   ├── css/
│   │   │   ├── bootstrap.min.css
│   │   │   └── style.css
│   │   ├── designs/
│   │   │   └── udacity.svg
│   │   └── js/
│   │       ├── appresizer.js
│   │       ├── fetchgallery.js
│   │       ├── galleryresize.js
│   │       ├── modal.js
│   │       └── resetfields.js
│   └── index.html
├── images/                  # Uploaded original images
├── images_resized/          # Processed/resized images
├── spec/
│   ├── helpers/
│   ├── support/
│   │   └── jasmine.json
│   ├── test_images/
│   └── index.spec.ts        # API & image processing unit tests
├── src/
│   ├── routes/
│   │   ├── images.ts        # List original images
│   │   ├── images_resized.ts# List resized images
│   │   ├── resize.ts        # Resize an existing image
│   │   └── upload.ts        # Upload endpoint
│   └── index.ts             # Express app entry point & /upload handler
├── .eslintrc.json
├── .prettierrc
├── eslint.config.mjs
├── package.json
└── tsconfig.json
```

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended)
- **npm**

### Installation

1. Clone the repository:
   ```bash
   git clone git@github.com:pishoyzarif/finalprojectudacity.git
   cd finalprojectudacity
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```
   The server runs at `http://localhost:3000`.

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the Express server with `nodemon` and `ts-node` |
| `npm run build` | Compile TypeScript source files into `dist/` |
| `npm test` | Run Jasmine + Supertest unit tests |
| `npm run lint` | Run ESLint on `src/**/*.ts` |
| `npm run format` | Format TypeScript files with Prettier |

---

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Serves the web application frontend |
| `POST` | `/upload` | Uploads an image (`file`) and resizes it to `width` × `height` |
| `POST` | `/resize` | Resizes an existing image in `images/` by `filename`, `width`, and `height` |
| `GET` | `/images` | Returns a JSON list of original image filenames |
| `GET` | `/images_resized` | Returns a JSON list of resized image filenames |

---

## Author

**Pishoy Zarif**  
Built as the Udacity Full-Stack Web Development Final Project.

## License

ISC
