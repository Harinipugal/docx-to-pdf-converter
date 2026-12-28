# DocFlow Converter

A DOCX to PDF converter. An Express backend converts uploads with LibreOffice, stores a copy of each PDF in Cloudinary, and returns the PDF as a download. The frontend is a static page (`index.html`, `script.js`, `style.css`).

| Endpoint | Description |
| --- | --- |
| `GET /` | Serves the frontend page |
| `GET /health` | Returns `200` with `{"status":"ok", ...}` when the server is running |
| `POST /convert` | Accepts a `.docx` in the multipart field `file` and returns the PDF |

## Configuration

Set these as environment variables, or in a `.env` file in the project root (ignored by git):

| Variable | Required | Notes |
| --- | --- | --- |
| `CLOUDINARY_CLOUD_NAME` | Yes, for your own account | Falls back to a value in `server.js` |
| `CLOUDINARY_API_KEY` | Yes, for your own account | Falls back to a value in `server.js` |
| `CLOUDINARY_API_SECRET` | Yes | `/convert` fails without it |
| `PORT` | No | Defaults to `5000` |

## Run locally

Requires Node.js 20 or later and [LibreOffice](https://www.libreoffice.org/).

```bash
npm ci
npm start
curl http://localhost:5000/health
```

The server also serves the frontend: open <http://localhost:5000>. On `localhost` or `127.0.0.1` the page sends files to the same server (`/convert`); anywhere else it uses the deployed backend URL set in `script.js`.

## Run with Docker

The image includes LibreOffice, so nothing else needs installing.

```bash
docker build -t docx-to-pdf-converter .
docker run --rm -p 5000:5000 --env-file .env docx-to-pdf-converter
```

## CI

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on every pull request and on pushes to `main`. It installs dependencies with `npm ci` on Node.js 20, then checks that the Docker image builds. It does not push the image or deploy.
