# Quiet Structure — photo.jisong.dev

A static photography portfolio for GitHub Pages.

## Structure

```text
.
├── index.html
├── style.css
└── assets/
    └── images/
```

## Deploy with GitHub Pages

1. Create a repository, for example `photo-jisong`.
2. Upload all files in this folder.
3. Go to **Settings → Pages**.
4. Select **Deploy from a branch**.
5. Branch: `main`, folder: `/root`.
6. Add a `CNAME` file containing:

```text
photo.jisong.dev
```

7. In your DNS provider, add a CNAME record:

```text
photo → <your-github-username>.github.io
```

## Edit

- Change titles/captions in `index.html`.
- Change layout/colors in `style.css`.
