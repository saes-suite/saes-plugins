# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [Released]

## [1.4.3] — 2026-12-16 (@rorro6787)

### Changed

- Added a link to the renamed [`saes-studio`](https://github.com/saes-suite/saes-studio) umbrella workspace in `README.md`.

## [1.4.2] — 2026-12-15 (@rorro6787)

### Added

- Documented jMetal `<instance>.<m>D` reference front matching in `pareto.load_directory()` and the `normalize: bool = True` parameter on `FrontCollection.to_indicators_dataset()` and `pareto.coverage()` in `saes-python-api/SKILL.md`.

## [1.4.1] — 2026-12-11 (@rorro6787)

### Added

- Documented `epsilon` and `reference_optima` parameters on `saes.profiles()` / `saes.compute_performance_profiles()` and the Nadeau & Bengio correlation parameter `rho` on `saes.tost()` / `saes.statistics.tost()` in `saes-python-api/SKILL.md`.

### Fixed

- Corrected the `rho` guidance for repeated $k$-fold cross-validation in `saes-methodology/SKILL.md` (`rho = 1/k = n_test / (n_train + n_test)`, e.g., `1/10` for 10-fold CV so that `rho / (1 - rho) = 1/9`).

## [1.4.0] — 2026-12-09 (@rorro6787)

### Added

- Documented Apache Parquet loading support in `saes.load()` and the optional `saes[parquet]` (`pyarrow>=15.0.0`) installation extra in `saes-python-api/SKILL.md`.

## [1.3.0] — 2026-12-03 (@rorro6787)

- No updates for this version

## [1.2.0] — 2026-12-02 (@rorro6787)

### Added

- Documented all 9 bundled datasets in `saes.datasets` (`list_datasets`, `describe_datasets`, `load_dataset`, `dataset_path`, `load_metaheuristics`, `load_zcat_benchmark`, `load_ml_multidataset`, `load_continuous_blackbox`, `load_moo_indicators`, `load_ml_benchmark`, `load_continuous_optimization`, `load_optimization_scores`, `load_optimization_low_scale`), `saes.inspect_csv`, and `saes.repair_csv` in `saes-python-api/SKILL.md`.
- Documented the curated bundled Pareto front collection helpers in `saes.plugins.pareto` (`list_bundled_collections`, `describe_bundled_collections`, `bundled_collection_path`, `load_bundled_collection`, `load_zdt_fronts`, `load_dtlz_fronts`) in `saes-python-api/SKILL.md`.
- Added explicit `GPL-3.0-or-later` license metadata to `.claude-plugin/marketplace.json` and `plugins/saes/.claude-plugin/plugin.json`.

### Fixed

- Updated minimum target library floor in `saes-python-api/SKILL.md` to `saes >= 2.1.0` and fixed a minor duplicate-word typo in its frontmatter description.

## [1.1.0] — 2026-11-27 (@rorro6787)

### Added

- Documented `saes.PluginRegistry` (`saes.plugins`), `saes.SAESPlugin`, `saes.PluginManifest`, and the built-in `pareto` plugin plotting/EAF APIs in `saes-python-api/SKILL.md`.

## [1.0.0] — 2026-11-24 (@rorro6787)

### Changed

- Updated `.github/workflows/release.yml` to authenticate release stamp pushes and GitHub Releases via the `saes-release-bot` GitHub App (`actions/create-github-app-token@v1`) so protected `main` rulesets remain enforced.
- **Breaking (v1.0.0)**: Migrated all `saes-plugins` skills (`saes-python-api`, `saes-methodology`, `saes-reporting-viz`), manifests, and documentation from `saesV2` to canonical **`saes >= 2.0.0`** (`pip install saes`, `import saes`).
- Synchronized skills with all `saes` 2.0 public APIs: explicit `paired=False` default, Lilliefors & Anderson–Darling normality checkers, Brunner–Munzel test, effect-size CI helpers (`cohens_d_ci`, `eta_squared_ci`, `vargha_delaney_a12_ci`, `cliffs_delta_ci`, `effect_size_forest`), 11 multiple-testing adjustments + Shaffer & Bergmann–Hommel, post-hoc tests (`tukey_hsd`, `games_howell`, `dunnett`, `dunn`, `conover_iman`), blocked omnibus tests (`friedman_aligned_ranks`, `quade`, `rm_anova`), Bayesian correlated $t$-test & Plackett–Luce ranking, MDES sensitivity & TOST equivalence testing, `plackett-luce` / `effect-size-forest` plotters, and `TestRegistry` / `TableRendererRegistry` extensibility APIs.

## [0.2.1] — 2026-11-20 (@rorro6787)

### Added
- Automatic git tag (`vX.Y.Z`) creation and GitHub Release publishing in `.github/workflows/release.yml`.

## [0.2.0] — 2026-11-19 (@rorro6787)

### Added
- Initial Claude Code plugin marketplace (`.claude-plugin/marketplace.json`) and `saes` plugin (`plugins/saes/.claude-plugin/plugin.json`).
- Core `saesV2` Python development skills: `saes-python-api`, `saes-methodology`, and `saes-reporting-viz`.
- Versioning, release stamping (`scripts/release_stamp.js`), plugin validation (`scripts/validate.py`), `Makefile`, and GitHub Actions CI/CD workflows (`.github/workflows/tests.yml`, `.github/workflows/release.yml`).

