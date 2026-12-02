# AI Hairstyle Library · AI 发型库

784 men's hairstyle front portraits for design reference — bilingual (中文 / English), pure static site, published with GitHub Pages.

784 款男性发型正面脸图，供发型设计参考；中英文双语；纯静态网页，通过 GitHub Pages 发布。

## What's inside

- `index.html` — the whole site: search (Chinese + English), 18 category filters, sort, random pick, session favorites, detail modal with copy-prompt / download, lazy loading with a load-more button.
- `assets/front/` — 784 AI-redrawn front portraits (780×780 JPEG, pure white background). Every face is a fictional face generated from a text prompt; no real person's photograph was used as input. See the disclaimer on the site.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

## Deploy

GitHub Pages, from the `main` branch, folder `/ (root)`. A `.nojekyll` file is included so Pages serves the site as-is.

## License

- Site code: MIT License.
- Images: **not** covered by the MIT License. They are provided for hairstyle design reference only — see the disclaimer section in the page footer. If you believe your likeness appears in any image, please open an Issue in this repository (https://github.com/arv-228/AI-Male-Hairstyle-library/issues) for prompt removal.
