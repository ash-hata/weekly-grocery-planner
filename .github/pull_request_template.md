## Release

- Version: <!-- e.g. 1.6.0 (production is on the previous one) -->
- What's in it: <!-- short list, or "see patch notes in RELEASES" -->

## Before merging (merging publishes to the live app)

**Ready**
- [ ] `APP_VERSION` raised (patch = fixes, minor = features, major = big or data-format changes)
- [ ] Patch notes added at the top of `RELEASES`
- [ ] The DEV tab on the dev site shows this version and these changes

**Tested on the dev site, computer**
- [ ] New changes work
- [ ] Meal plan, Recipes, Shopping, Recipe library, Import, Settings all open and work
- [ ] Plan my week / Shuffle / Set plan / Mark cooked still work
- [ ] Backup: Export, then Import, then Undo restore
- [ ] Light and dark mode

**Tested on the dev site, phone**
- [ ] Same sections, bottom navigation, top budget bar, no sideways scrolling
- [ ] Welcome popup and tutorial video play

**Saved data**
- [ ] Release check passed (bottom of this page)
- [ ] Sample backup imported on the previous dev build was still there after the update

**After merging**
- [ ] Live app shows the new version (ⓘ → Updates & dev notes)
- [ ] Optional: tag the release (Releases → Draft a new release → `vX.Y.Z` on `main`)
- [ ] Merge `main` back into `dev` if `notices.json` was edited on `main`

Rollback: open this pull request after merging and tap **Revert**, then merge the revert. See RELEASING.md.
