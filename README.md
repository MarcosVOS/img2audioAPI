# img2audioAPI

HTTP API that turns a photo into spoken audio, so that a blind or low-vision
user can point a camera at something and hear what is in front of them.

![Python 3.11](https://img.shields.io/badge/python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

This is the backend half of an assistive-wearable idea: camera glasses send a
frame, the API answers with an MP3 the wearer can listen to immediately. Only
the API lives in this repository — there is no device firmware here, and the
HTTP contract was deliberately kept small enough that an ESP32-class client can
speak it with one multipart POST and no SDK.

It is not an OCR endpoint with speech bolted on. The vision prompt asks for the
visible text *and* the kind of image, the general context, anything important,
and what any people in frame appear to be doing — because "a receipt, total
R$ 48,90" is useful to a blind user and a bare string dump is not.

## Quick start

Requires Python 3.11+ and an OpenAI API key with access to `gpt-4.1-mini` and
`gpt-4o-mini-tts`.

```bash
git clone https://github.com/MarcosVOS/img2audioAPI.git
cd img2audioAPI

python -m venv venv
source venv/bin/activate          # Windows: .\venv\Scripts\activate
pip install -r requirements.txt

echo 'OPENAI_SECRET="sk-..."' > .env

uvicorn main:app --reload
```

`uvicorn` must be started from the repository root — `config.py` is a top-level
module and the `app` package imports it by that name.

Then, in another terminal:

```bash
curl http://localhost:8000/status
# {"status":"ok"}

# describe an image and get the narration back as audio
curl -X POST http://localhost:8000/api/v1/img2audio \
  -F "file=@photo.jpg" --output scene.mp3

# the two halves are also usable on their own
curl -X POST http://localhost:8000/api/v1/img2text -F "file=@photo.jpg"
curl "http://localhost:8000/api/v1/text2audio?text=Bom%20dia" --output speech.mp3
```

Interactive docs: <http://localhost:8000/docs>

## API

| Method | Path | Request | Response |
| --- | --- | --- | --- |
| `GET` | `/status` | — | `{"status": "ok"}` |
| `POST` | `/api/v1/img2text` | multipart `file`, JPG/JPEG/PNG, ≤ 10 MB | `{"text": "..."}` |
| `GET` | `/api/v1/text2audio` | query `text`, 1–5000 chars | `audio/mpeg` stream |
| `POST` | `/api/v1/img2audio` | multipart `file`, JPG/JPEG/PNG, ≤ 10 MB | `audio/mpeg` stream |

Audio responses carry `Content-Disposition: attachment; filename=speech.mp3`.
Rejected uploads return `400` with a reason; upstream failures return `500`.

## How it fits together

```mermaid
flowchart LR
    C[Camera client] -->|multipart image| E["POST /api/v1/img2audio"]
    E --> S[ImageToAudioService]
    S --> T[ImageToTextService]
    T -->|TextExtractor port| V["OpenAI gpt-4.1-mini (vision)"]
    S --> A[TextToAudioService]
    A -->|AudioConverter port| TTS["OpenAI gpt-4o-mini-tts"]
    A -->|audio/mpeg| C
```

```
app/
├── api/v1/endpoints/      HTTP layer: validation, status codes, streaming
├── application/services/  use cases; ImageToAudio composes the other two
├── domain/
│   ├── services/          ports: TextExtractor, AudioConverter (ABCs)
│   ├── models/            Image
│   └── infrastructure/    OpenAI adapters for those ports
└── dependencies/          providers wired through FastAPI Depends
config.py                  pydantic-settings, reads OPENAI_SECRET from .env
main.py                    app factory, /status, router registration
```

The two OpenAI calls sit behind abstract base classes in `domain/services/`, so
`ImageToTextService` and `TextToAudioService` never import the `openai` package.
Swapping to Tesseract, Whisper or a local TTS means writing one adapter and one
line in `app/dependencies/`.

## Technical decisions

**`img2audio` composes the other two services rather than calling OpenAI twice.**
`ImageToAudioService` depends on `ImageToTextService` and `TextToAudioService`,
not on the adapters. The end-to-end flow gets no code path of its own, so there
is nothing to keep in sync when the extraction prompt changes. The cost is an
extra indirection for anyone reading the chain top to bottom.

**Audio is streamed, never written to disk.** The TTS response is read into a
`BytesIO` and returned as a `StreamingResponse`. This keeps the service stateless
and deployable to an App Service instance with an ephemeral filesystem, at the
price of holding the whole MP3 in memory — acceptable for the 5000-character
ceiling, not for long documents.

**Ports are abstract base classes, not `Protocol`.** ABCs fail loudly at
instantiation if an adapter forgets a method, which matters more here than the
structural typing a `Protocol` would allow, since there is exactly one adapter
per port today.

**Uploads are validated before the model is called.** Extension and a 10 MB
ceiling are checked in the endpoint, so a bad request costs nothing in API
credits. The size check still reads the whole body into memory first — the limit
protects the bill, not the process.

## Known limitations

- **The OpenAI client is synchronous inside `async def` handlers.** Both
  adapters use the blocking `openai.OpenAI` client, so each call occupies the
  event loop for its full duration. Fine for one wearer, wrong under
  concurrency. The fix is `AsyncOpenAI` and `await`; the ports already have
  `async` signatures, so no layer above changes.
- **No authentication or rate limiting.** Every endpoint spends real API credits
  and is open to anyone who can reach the host. A deployed instance needs an API
  key header and a per-client quota before it is public.
- **`text2audio` is a `GET` with the text in the query string.** Convenient for
  a browser and for `curl`, but it caps practical input well below the declared
  5000 characters and puts user content in access logs. It should be a `POST`
  with a JSON body.
- **No tests.** The deploy workflow has the test step commented out. The ports
  exist precisely so the services can be tested against fakes with no network;
  that is the next commit worth making.
- **`environment.yml` has drifted** and is missing `openai` and
  `pydantic-settings`. Use the `requirements.txt` path above; the conda file is
  stale.
- **Voice and tone are hardcoded** (`coral`, in Portuguese) in
  `TextToAudioService`, and upstream exception text is passed straight into the
  `500` detail.

## Deployment

`.github/workflows/main_img2audio.yml` builds on every push to `main` and
deploys to Azure App Service using OIDC federated credentials, so no publish
profile or long-lived secret is stored in the repository. `gunicorn` is in
`requirements.txt` for that environment; `/status` is the health probe.

## License

MIT — see [LICENSE](LICENSE).
