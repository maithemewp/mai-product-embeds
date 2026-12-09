# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

0.1.5 is released (PUC 6.0). `develop` carries the fleet "current and consistent" pass: PHPStan at level 5 with a day-one baseline (5 errors), `config.platform.php` pinned to `Requires PHP` 8.1, a prod-only `vendor/composer/installed.json`, the fleet exclusion list in `.distignore` and `.gitattributes`, and `mai-sites.json` gitignored.

## Next

- Patch re-release with the new exclusions (fleet plan decision 4B), when Mike approves it.
- Real bug in the baseline: `render_block()` in `blocks/product-embed/block.php` reads `$post->post_content` on sites without Mai Theme v2, but `$post` is never set there. It should read the content of the embed post `$id`. Not fixed in the fleet pass.

## Blocked / waiting on

Nothing.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-product-embeds` prints only the plugin name.
- `composer install && composer stan` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.
- No test suite. No Herd site symlinks this plugin.

## Gotchas

- The block is an ACF block, so `get_field()` is unknown to PHPStan. It is in the baseline.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
- `.distignore` and `.gitattributes` must stay byte-identical to mai-accordion's (the fleet source).
