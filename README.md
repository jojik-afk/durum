# Le dürüm 🌯

Prezentace z francouzštiny (začátečníci, 3–5 minut): velmi kebaboidní prezentace o dürümu.
Postavená na [deedum](https://github.com/mojzis/deedum), který se tu používá jen jako knihovna.

- `content/index.md`: slajdy a speaker notes (francouzsky)
- `templates/slides.html`: kebabový vzhled
- `static/`: kreslené obrázky (dürüm, rožeň)
- `scenar.md`: text k přednesu s českým překladem a výslovností

## Spuštění

```sh
uv sync
uv run deedum serve      # náhled s automatickým rebuildem
uv run deedum build      # hotová prezentace v _site/index.html
```

V prezentaci: šipky / mezerník = další slajd, `f` = celá obrazovka, `n` = poznámky.
Po pushnutí do `main` ji GitHub Actions nasadí na GitHub Pages.
