# st-hud-dist

Static single-file HTML HUD build artifacts mirrored via jsDelivr CDN.

## Directory Convention

Each project stores immutable versioned releases and an optional `dev` snapshot under its own slug directory:

```text
st-hud-dist/
├── lingyue/
│   ├── v1.0.0/
│   │   └── status-bar.html
│   └── dev/
│       └── status-bar.html
└── README.md
```

## CDN Mirror Endpoints

Fetch the compiled single-file HTML via jsDelivr mirrors (with fallback order recommended for Mainland China):

1. `https://testingcf.jsdelivr.net/gh/<GITHUB_USER>/st-hud-dist@main/<slug>/<version>/status-bar.html`
2. `https://fastly.jsdelivr.net/gh/<GITHUB_USER>/st-hud-dist@main/<slug>/<version>/status-bar.html`
3. `https://cdn.jsdelivr.net/gh/<GITHUB_USER>/st-hud-dist@main/<slug>/<version>/status-bar.html`

> **Release Policy**: Never overwrite an existing `vX.Y.Z` directory after publishing; always increment the version folder so CDN caches remain deterministic and immutable.
