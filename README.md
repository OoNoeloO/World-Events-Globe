# World Events Globe

Interactive 3D globe for exploring country history timelines, fun facts, and a geography quiz.

## Run Locally

Serve the folder with any static file server:

```powershell
python -m http.server 4173 --bind 127.0.0.1
```

Then open `http://127.0.0.1:4173`.

## Notes

- The app is a standalone static HTML file.
- It loads Globe.gl, D3, the Earth texture, and Natural Earth country GeoJSON from public CDNs.
- Country history details use built-in data first, then generated fallback summaries for countries without custom timelines.
