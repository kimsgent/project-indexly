# Hugo, Docsy, and Dart Sass upgrade analysis

**Status:** Read-only investigation recorded for a future upgrade. No Hugo, Docsy,
Bootstrap, Sass, or `idxdocs` implementation changes are included in this branch.

## Executive summary

The docs build is compiling successfully, but its output exposes several separate
maintenance issues. Installing Dart Sass fixed the missing-transpiler failure;
the new warnings are emitted because the current Docsy and Bootstrap Sass sources
use syntax that modern Dart Sass has deprecated. The Sass package is functioning
as intended. Downgrading Sass or patching generated vendor files would hide or
duplicate the underlying maintenance work.

The recommended next step is a controlled Docsy upgrade to v0.18.1, with its
module-path migration and theme override changes reviewed as one unit. Then fix
the project-owned Hugo template warnings and decide whether the production JSON
home output is still required. Keep dependency versions reproducible and validate
the actual Hugo/Sass combination used in local and hosted builds.

## Observed baseline

The pasted build output reports Hugo `0.170.1+withdeploy` and numerous Dart Sass
deprecation warnings. The repository currently declares:

| Component | Repository declaration or observed version | Relevance |
| --- | --- | --- |
| Docsy | `github.com/google/docsy v0.14.3` in `docs/go.mod` | Its layouts trigger the deprecated Hugo language API warning; its Sass entry point imports legacy styles. |
| Bootstrap | `github.com/twbs/bootstrap v5.3.8+incompatible` in `docs/go.mod` | The reported `@import`, legacy `if()`, global built-ins, and color-function warnings point into Bootstrap Sass files. |
| Dart Sass | `1.108.2` from the WSL Homebrew install | The compiler runs and reports deprecations from inputs; its installation is not the failure. |
| Hugo | `0.170.1+withdeploy` in the captured output | Newer than Docsy 0.18.1's documented tested Hugo pin; validate this combination explicitly. |

The warnings are not evidence that yesterday's homepage HTML or image changes
introduced Sass behavior. Hugo compiles the shared theme stylesheet while
rendering the site, so the same dependency warnings can appear on unrelated page
kinds and while running either the server or a build.

## Warning-by-warning diagnosis

### Dart Sass deprecations

The reported Sass warnings come from `docs/_vendor/github.com/google/docsy` and
`docs/_vendor/github.com/twbs/bootstrap`. They cover deprecated Sass `@import`,
the legacy Sass `if()` function, global built-ins, and legacy color helpers.
Dart Sass prints representative warnings and then reports that 395 repetitive
warnings were omitted. This is noisy but non-fatal; these constructs still
compile in the captured run.

Docsy v0.17 migrated its own styles to Dart Sass and documented that it silences
deprecations originating in dependencies that had not yet completed their Sass
module migration. Docsy v0.18.1 is the current release identified during this
investigation. That is the clean upstream path for reducing third-party warning
noise; it does not mean every Bootstrap source file has itself been migrated.
Do not edit `docs/_vendor` directly. Any such edits are generated or vendored
state and can be overwritten by the next module refresh.

### Deprecated Hugo language property

The `.Language.LanguageDirection` warning comes from the current Docsy templates
in the vendored theme (and matching legacy theme files). Docsy's later release
work updated its templates for the newer Hugo language API. Treat this as part
of the Docsy upgrade, not as a Sass fix.

### Deprecated Hugo data property

The `.Site.Data` warning is separate from Docsy and Sass. Project-owned
shortcodes use the old data API via `site.Data`:

- `docs/layouts/shortcodes/faq.html`
- `docs/layouts/shortcodes/latest-download.html`

Hugo deprecates `Site.Data` in favor of `hugo.Data`. Update these two call sites
when implementing the follow-up so the warning does not remain after the theme
upgrade.

### JSON home output without a template

`docs/config/production/config.toml` enables `JSON` for the `home` page kind,
but there is no matching home JSON layout. Hugo warns that it cannot render that
output. Confirm whether the JSON endpoint is consumed: if it is, provide and
validate the intended `home.json` payload; if not, remove JSON from the home
outputs. This warning is independent of Sass and applies when the production
configuration is loaded.

## Stable upgrade recommendation

### Pin and validate a compatible toolchain

Use Docsy v0.18.1 as the proposed theme target, pinning it explicitly rather
than relying on an unconstrained module update. Docsy's v0.18.1 guide identifies
Hugo 0.166.0 as its tested pin and 0.160.1 as the unchanged minimum; the captured
Hugo 0.170.1 is newer than that tested pin. Do not infer support solely from
meeting the minimum. Run the upgrade against the actual 0.170.1 local binary and
the hosted-build Hugo version before adopting it.

Docsy's v0.18.1 guide lists Dart Sass 1.106.1 as its tested version. The current
1.108.2 installation is newer, so include it in compatibility validation. For
repeatable builds, document or pin the chosen Hugo and Sass versions across
`idxdocs`, Netlify/CI, and developer setup; avoid an uncontrolled `latest`
selection. Do not downgrade Sass merely to conceal warnings.

Bootstrap 5.3.x still contains the legacy Sass import stack. A standalone
Bootstrap patch bump is therefore not a complete warning fix. Let the updated
Docsy dependency-warning policy handle upstream dependency deprecations, and
revisit a direct Bootstrap Sass-module migration when upstream provides a
compatible release and Docsy adopts it.

### Upgrade sequence to follow when implementation is authorized

1. **Resolve the active theme source.** The repository contains both a vendored
   Hugo module under `docs/_vendor` and a tracked `docs/themes/docsy` tree.
   `docs/config/_default/config.toml` imports `github.com/google/docsy`, while
   the production config sets `theme = "docsy"`; `docs/.gitmodules` also names
   the old Google GitHub URL. Establish which source each `idxdocs` mode loads
   before updating or removing either copy.
2. **Update module identity and helper assumptions together.** Docsy moved to
   `github.com/docsy/docsy/theme` in v0.18. The `idxdocs` helper currently checks
   the module graph for `github.com/google/docsy` and its update command uses a
   broad `hugo mod get -u ./...`. Update that helper in its owning dotfiles
   repository as a coordinated follow-up; replace broad upgrades with an
   explicit Docsy target and reviewed dependency changes.
3. **Apply Docsy's module migration in its documented order.** Point the Hugo
   module import at `github.com/docsy/docsy/theme`, then from `docs/` request
   v0.18.1 explicitly:

   ```bash
   hugo mod get github.com/docsy/docsy/theme@v0.18.1
   # Change the module import path in config from google/docsy to docsy/docsy/theme.
   hugo mod tidy
   hugo mod vendor
   hugo mod npm pack
   npm install
   ```

   Review the resulting `docs/go.mod`, `docs/go.sum`, vendored tree, and npm
   lockfile together. Follow the release guide's npm steps where applicable to
   this project's Node-backed theme dependencies.
4. **Review local overrides against the new theme.** Compare the repository's
   `docs/layouts/partials/head.html`, `docs/layouts/partials/scripts.html`,
   `docs/layouts/_default/baseof.html`, navbar, footer, and docs layouts with
   v0.18.1. The release changes the module path,
   reorganizes `scripts.html` into plugin subpartials, removes jQuery, and moves
   optional scripts to configuration. Preserve local behavior intentionally;
   do not copy old theme files over new upstream files wholesale.
5. **Fix project-owned warnings and output contracts.** Replace the two
   `site.Data` references with `hugo.Data`, and either implement or remove the
   configured home JSON output based on its consumers.
6. **Validate the full build matrix.** Run `idxdocs verify`, `idxdocs build-local`,
   `idxdocs serve`, and the production build after updating. Confirm navigation,
   search/Pagefind assets, custom homepage sections, theme switching, scripts,
   and the JSON endpoint (if retained). Compare local and hosted Hugo/Sass
   versions and record the tested pair.

## Risks and acceptance criteria

This is not a safe one-line dependency bump. The Docsy module rename and v0.18
template/plugin changes can break module resolution or shadow local overrides.
The dual theme-source configuration and the helper's old module-name check make
that resolution the first investigation gate. Bootstrap deprecation warnings
may be intentionally suppressed by Docsy while remaining in upstream source;
that is distinct from eliminating deprecated syntax itself.

Consider the upgrade ready when all of the following hold:

- Local and hosted builds resolve the same pinned Docsy module and compatible
  Hugo/Sass versions.
- `idxdocs verify`, `build-local`, `serve`, and production build complete.
- The Docsy migration actions for local overrides and scripts are accounted for.
- No project-owned `.Site.Data` warning remains.
- The production home JSON warning is resolved by an intentional template or
  removal of the unused output.
- Sass warnings from third-party dependencies are handled by the chosen upstream
  policy, with no hand edits to vendored files.

## References

- [Docsy v0.17.0 upgrade report](https://www.docsy.dev/blog/2026/0.17.0/)
- [Docsy v0.18.1 upgrade report](https://www.docsy.dev/blog/2026/0.18.1/)
- [Docsy generic update guide](https://www.docsy.dev/docs/update/)
- [Hugo Sass function and deprecation options](https://gohugo.io/functions/css/sass/)
- [Hugo `Site.Data` deprecation](https://gohugo.io/methods/site/data/)
- [Hugo output configuration](https://gohugo.io/configuration/outputs/)
- [Sass `@import` and global built-in deprecations](https://sass-lang.com/documentation/breaking-changes/import/)
- [Bootstrap releases](https://github.com/twbs/bootstrap/releases)
