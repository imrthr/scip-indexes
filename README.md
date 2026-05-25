# SCIP Indexes for `imrthr` Repositories

This repository stores generated SCIP code intelligence indexes for the public repositories owned by `@imrthr`.

Source repositories were cloned locally into:

```text
/Users/kundan-kluisz/Desktop/imrthr-repos
```

Generated SCIP files are stored in:

```text
indexes/
```

## Indexing Results

| # | Repo | Owner | Purpose | Language | Documents | Occurrences | Local Symbols | Index File | Size |
|---|------|-------|---------|----------|-----------|-------------|---------------|------------|------|
| 1 | [`polyverse-2`](https://github.com/imrthr/polyverse-2) | `@imrthr` | Polyverse project, v2 iteration | JavaScript | 18 | 2,338 | 471 | [`indexes/polyverse-2.scip`](indexes/polyverse-2.scip) | 220 KB |
| 2 | [`Polyverse`](https://github.com/imrthr/Polyverse) | `@imrthr` | Polyverse project, original version | JavaScript | 18 | 2,338 | 471 | [`indexes/Polyverse.scip`](indexes/Polyverse.scip) | 220 KB |
| 3 | [`edu-portal`](https://github.com/imrthr/edu-portal) | `@imrthr` | Education / e-learning portal landing site | HTML | - | - | - | Not indexed | No SCIP indexer for HTML |
| 4 | [`React-Assignment`](https://github.com/imrthr/React-Assignment) | `@imrthr` | React take-home assignment | JavaScript | 7 | 457 | 21 | [`indexes/React-Assignment.scip`](indexes/React-Assignment.scip) | 33 KB |
| 5 | [`React-Imdb-Clone`](https://github.com/imrthr/React-Imdb-Clone) | `@imrthr` | IMDb-style movie search clone | JavaScript | 20 | 827 | 190 | [`indexes/React-Imdb-Clone.scip`](indexes/React-Imdb-Clone.scip) | 58 KB |
| 6 | [`JS-Meal-Finder`](https://github.com/imrthr/JS-Meal-Finder) | `@imrthr` | Vanilla JavaScript meal / recipe finder | JavaScript | 1 | 107 | 26 | [`indexes/JS-Meal-Finder.scip`](indexes/JS-Meal-Finder.scip) | 6.6 KB |
| 7 | [`React-Firebase-Gallary`](https://github.com/imrthr/React-Firebase-Gallary) | `@imrthr` | React + Firebase image gallery | JavaScript | 11 | 315 | 89 | [`indexes/React-Firebase-Gallary.scip`](indexes/React-Firebase-Gallary.scip) | 24 KB |
| 8 | [`Registration-Form`](https://github.com/imrthr/Registration-Form) | `@imrthr` | HTML / JavaScript registration form | JavaScript | 5 | 219 | 43 | [`indexes/Registration-Form.scip`](indexes/Registration-Form.scip) | 15 KB |
| 9 | [`Responsive-react-UI`](https://github.com/imrthr/Responsive-react-UI) | `@imrthr` | Responsive React UI showcase | JavaScript | 19 | 1,056 | 251 | [`indexes/Responsive-react-UI.scip`](indexes/Responsive-react-UI.scip) | 103 KB |
| 10 | [`React-Growing-Business-App`](https://github.com/imrthr/React-Growing-Business-App) | `@imrthr` | React marketing / landing page | JavaScript | 13 | 380 | 58 | [`indexes/React-Growing-Business-App.scip`](indexes/React-Growing-Business-App.scip) | 17 KB |
| 11 | [`Food-Recipe-app`](https://github.com/imrthr/Food-Recipe-app) | `@imrthr` | Food recipe search app | JavaScript | 8 | 149 | 41 | [`indexes/Food-Recipe-app.scip`](indexes/Food-Recipe-app.scip) | 7.9 KB |

## Totals

- Indexed repositories: 10
- Skipped repositories: 1 (`edu-portal`, HTML only)
- Documents: 120
- Occurrences: 8,186
- Local symbols: 1,661
- Total index size: 703 KB

## How These Indexes Were Generated

JavaScript repositories were indexed with:

```bash
scip-typescript index --infer-tsconfig
```

Several React repositories contained an empty `tsconfig.json` (`{}`). For those, indexing used a temporary JavaScript-friendly TypeScript config with `allowJs: true`, then restored the original file.

## Regenerating Indexes

This repo includes a GitHub Actions workflow at `.github/workflows/index-all.yml`.

Run it manually from the GitHub Actions tab to regenerate the SCIP indexes.
