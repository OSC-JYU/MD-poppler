
# md-poppler

MessyDesk service wrapper around `node-poppler`:
https://github.com/Fdawgs/node-poppler

## What This Service Does

- Accepts a PDF and a JSON message via multipart upload.
- Runs one Poppler task (`pdf2text`, `pdf2images`, `pdfimages`, `pdfinfo`, `thumbnail`).
- Stores output under `data/<uuid>/...`.
- Returns downloadable URIs under `/files/{dir}/{file}`.

Important: in MessyDesk, this service receives single-page PDFs (already split upstream). The implementation enforces page 1 for page-based conversion tasks.


## How to run locally?

Service can be run directly as normal node app, or it can be started manually as container , or it can be run as container with nomad.

If you are running MessyDesk locally, the easiest way is to run this is by starting it manually as container.

### Run as container (podman, docker)

Checkout this repo:

	git clone https://github.com/OSC-JYU/MD-poppler.git
	cd MD-poppler

Service must know where you MessyDesk installation stores its data. So create env file called `.env`:

	MD_PATH="/home/YOUR_USERNAME/MessyDesk"
	STORAGE_MODE="disk"

Make sure that you have podman or Docker installed. Then build:

	make build

then start:

	make start

hint: You can stop service later like this:

	make stop


Now you can check if service is running: http://localhost:8300/.

Service is now running but MessyDesk does not know it yet.

Next you must register it to MessyDesk by using MD-consumers. Checkout (if not already done so) MD-consumers outside of the MD-poppler directory.

	cd ..
	git clone https://github.com/OSC-JYU/MD-consumers.git
	cd MD-consumers
	npm install

Then register:

	TOPIC=md-poppler DEV_URL=localhost:8300 node src/index.mjs 

Now poppler service should be visible in Crunchers!

Press Ctrl + C when you want to remove registration from MessyDesk.




## API

Base URL (default): `http://localhost:8300`

The storage mode is picked at start-up:

- **Disk mode** when `MD_PATH` points at the MessyDesk root (the directory that contains `data/`): read the source PDF directly from `message.file.path` and write outputs under MessyDesk `data/<db>/tmp/...`. `/config` reports the `elg_fs` adapter.
- **HTTP mode** when `MD_PATH` is unset or has no `data/`, or with `STORAGE_MODE=http`: the multipart upload/download flow. `/config` reports the `poppler` adapter.

A request that uploads `content` is always handled in HTTP mode. `SERVICE_ADAPTER` overrides the adapter that `/config` reports. The service loads variables from local `.env` automatically at startup.

Example `.env`:

```bash
MD_PATH=/home/<user>/Projects/MessyDesk
STORAGE_MODE=disk
```

### `POST /process`

This endpoint supports two payload styles:

- `http` mode: multipart form-data fields `message` and `content` (current behavior).
- `disk` mode: JSON payload containing at least `task.id` and `file.path`.

Multipart form-data fields:

- `message`: JSON file with task definition
- `content`: input PDF file

`message` payload shape used by current service:

```json
{
	"task": {
		"id": "pdf2images",
		"params": {
			"resolution": 150
		}
	}
}
```

Poppler tasks run on the pages made by MD-pypdf_fs, so each task reads page 1 of its input.
The `pages` range of the descriptor is applied by MessyDesk, which picks the pages of a set before
queueing and does not send the param on. Params are read by name (`resolution` for `pdf2images`, the
thumbnail resolutions for `thumbnail`); anything else is ignored.

Supported task ids:

- `pdf2text`
- `pdf2images`
- `pdfimages`
- `pdfinfo`
- `thumbnail`

Successful response format:

```json
{
	"response": {
		"type": "stored",
		"uri": [
			"/files/020b358c-8815-4bcb-9d08-287aa13532e0/page_001.txt"
		]
	}
}
```

In `disk` mode, response `type` is `disk` and `files` uses filename-only `path` values, for example:

```json
{
	"response": {
		"type": "disk",
		"files": [
			{
				"path": "poppler_1234_page_001.txt",
				"label": "page_001.txt",
				"type": "text",
				"extension": "txt"
			}
		],
		"storage_mode": "disk"
	}
}
```

Adapter (`elg_fs`) forwards one `/api/nomad/process/files/tmp` call per file with filename-only `tmp_path`.

For task `thumbnail` in `disk` mode, files are written directly to the source PDF directory as:

- `preview.jpg`
- `thumbnail.jpg`

Common error responses:

- `400`: invalid message content (for example missing `task.id`, unsupported task, missing multipart fields)
- `415`: request is not multipart/form-data
- `500`: processing failure

### `GET /files/{dir}/{file}`

Downloads one generated file. The file is deleted after successful download.

## Local Run

```bash
npm install
node index.js
```

Run in disk mode (example):

```bash
STORAGE_MODE=disk MD_PATH=/path/to/MessyDesk node index.js
```

The server listens on port `8300` by default.

## Example Calls

Run from project root (`MD-poppler`):

### 1. Extract text

```bash
cat > /tmp/md-poppler-message.json <<'JSON'
{
	"task": {
		"id": "pdf2text",
		"params": {}
	}
}
JSON

curl -X POST http://localhost:8300/process \
	-F "message=@/tmp/md-poppler-message.json;type=application/json" \
	-F "content=@test/sample.pdf;type=application/pdf"
```

### 2. Render page image(s)

```bash
cat > /tmp/md-poppler-message.json <<'JSON'
{
	"task": {
		"id": "pdf2images",
		"params": {
			"resolution": 300
		}
	}
}
JSON

curl -X POST http://localhost:8300/process \
	-F "message=@/tmp/md-poppler-message.json;type=application/json" \
	-F "content=@test/sample.pdf;type=application/pdf"
```

## Testing

```bash
npm test
```

Current suite uses Node's built-in test runner (`node --test`) and covers helper behavior plus request validation paths.

## Docker

Build image:

```bash
make build
```

Run container:

```bash
make start
```

Useful targets:

- `make stop`
- `make restart`
- `make logs`
- `make bash`
- `make test`







