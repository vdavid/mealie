# NASPOLYA.md: the Mealie build David's NAS runs

This fork (`vdavid/mealie`, a public GitHub fork of [mealie-recipes/mealie](https://github.com/mealie-recipes/mealie)) is mainly where David's upstream PRs come from. The `naspolya/v*` branches are something else: an upstream release plus patches that aren't released yet, built into the image the family recipe app on David's home NAS ("naspolya") runs. The deployment side (compose, sops env, backups, the exit path) lives in the infra repo: `~/projects-git/vdavid/infra/nas/services/mealie/CLAUDE.md` → "The fork".

## Naming

- **Branches**: `naspolya/v<upstream tag>`, for example `naspolya/v3.33.0`: the upstream tag plus one commit per patch, plus one commit with this doc and the workflow. Don't confuse them with the PR branches (`feat/…`, based on `mealie-next`): a PR branch is what goes upstream and stays untouched here; a `naspolya/` branch carries a cherry-pick of it, adapted to the release.
- **Image**: `ghcr.io/vdavid/mealie:v<upstream tag>-naspolya.<run number>`, plus the moving `v<upstream tag>-naspolya`. Built for linux/amd64 (the NAS is x86) by `.github/workflows/naspolya-image.yml` from upstream's own `docker/Dockerfile`, unchanged. The workflow runs on a push to a `naspolya/v*` branch; upstream's workflows push-trigger on `mealie-next` only, so neither set fires the other.
- **The workflow**: the fork's tests (the patch's own, the Alembic chain, every test that mentions foods), then the image build, then a smoke test (boot on an empty SQLite database, check the fork's migration applied, step it down and back up), then the push.

## Patches

### Patch 1: per-food FDC nutrition (PR branch `feat/fdc-nutrition`)

- **What**: foods get an FDC ID; saving one fetches the food's nutrients and portion weights from USDA FoodData Central. `POST /api/recipes/nutrition/calculate` sums the ingredients' nutrients per serving, lists the ingredients it skipped with the reason, and lists lines without an amount apart ("not counted"); the recipe editor's nutrition card has a "Calculate From Ingredients" button that fills the fields (they stay editable). Needs `FDC_API_KEY`; without it, the FDC fields don't show.
- **Portions and matching**: each food has a portion list (`1 cup = 160 g`), marked `fdc` or `user`. Data → Foods → edit → "Nutrition" shows the nutrients per 100 g and edits the portions (`GET /api/foods/{id}/nutrition`, `PUT /api/foods/{id}/portions`, which replaces the whole list). A new FDC ID replaces only the `fdc` portions. A line's unit matches a portion by its name, plural, abbreviation, or alias (user portions first); a line with no unit, or with a unit marked "Counts Pieces" (`counts_pieces`), uses the food's `piece` portion (then `each`, `whole`, `item`, `fruit`, `medium`, `large`, `small`); other units convert through their standard unit. The FDC parser names a portion after the food (Foundation's "Onion") `piece`, and volumes `cup` / `tbsp` / `tsp` / `fl oz`. A food marked "No Nutrition" (`no_nutrition`, for water) counts as zero.
- **Source**: cherry-picks of the PR commits (`f2588f2fe` and `798461b49` on `feat/fdc-nutrition`). Both applied cleanly to v3.33.0.
- **Schema**: two Alembic revisions. `8af0ab6c0156` (`add nutrition data to foods`): new tables `ingredient_food_nutrients` and `ingredient_food_portions`, new columns `ingredient_foods.fdc_id` and `ingredient_foods.nutrient_basis`; its `down_revision` is `a136609cde0f` (v3.33.0's head), the same as on `mealie-next` at the time. `3784ea578c51` on top: `ingredient_food_portions.source` (existing rows become `fdc`), `ingredient_foods.no_nutrition`, `ingredient_units.counts_pieces`.
- **Portions saved before `3784ea578c51`** keep the old parse (unit `onion`, `fruit`, `cup chopped`). The calculation still reads `fruit`, `each`, and `cup chopped`, but a food-named portion (`onion`, `egg`) only becomes `piece` after a re-fetch: clear the FDC ID, save, set it again, save.
- ⚠️ **The schema change is what makes this fork different from a plain image swap.** Stock Mealie refuses to start on a database stamped with a revision it doesn't know. To go back to the official image, step the revision down with the fork image first (infra doc → "The fork" → "Back to the official image").

## Port checklist (a new upstream release)

1. `git fetch upstream --tags`, then `git switch -c naspolya/v<new> v<new>` and cherry-pick every patch commit from the previous `naspolya/` branch (this doc's commit too).
2. **Alembic**: find upstream's head at `v<new>` (`grep -l "^down_revision" mealie/alembic/versions/*`, the one no other file names as its `down_revision`). Set the first fork migration's (`8af0ab6c0156`) `down_revision` to it; `3784ea578c51` stays on top of `8af0ab6c0156`. Keep the fork's revision ids: the live database is stamped with `3784ea578c51`. If upstream's new migrations come *before* ours in the chain, that's what a rebase does: our revision moves to the end, and the next start runs upstream's new ones and then sees ours already applied. Our migration touches only its own tables and columns, so the order doesn't matter to the data.
3. Check whether the PR merged upstream (below). If it did, drop the patch.
4. `uv sync --group dev`, run the tests the workflow runs, push the branch, and watch the workflow (`gh run watch -R vdavid/mealie`). Then bump the tag in the infra compose.

## When the PR merges upstream

- **Same revision ids** (`8af0ab6c0156` and `3784ea578c51`, merged as is): nothing to undo. Deploy the official release that contains it; the database is already at that revision and upstream's later migrations chain on top.
- **Different revision ids** (upstream re-generated or squashed the migrations): the official image won't know `3784ea578c51`. Step the database down with the fork image (infra doc → "Back to the official image"), which drops the fork's tables and columns, *and with them the FDC links and fetched nutrients*. So before that, export the foods' FDC IDs, `noNutrition` flags, and user portions (`GET /api/foods`, then `GET /api/foods/{id}/nutrition` for portions with `source: user`), and the units' `countsPieces`, and re-apply them through the official API afterwards; each save fetches the nutrients again. Recipe nutrition (the recipe's own nutrition fields) is stock Mealie data and survives.
- Either way, retire the `naspolya/` branch and point the compose back at `ghcr.io/mealie-recipes/mealie`.
