# Checklist fs-capture

The program is a description over `fs-module-capture` (rule 12: no code here). Open items of THIS repo only; cards that change the module, the tool or the picture module live in their own CHECKLISTs.

- [ ] Wire the empty-view reasons to their cause when the form language can select a text by cause: `forms/captures.toml` has one `empty-state` place (reason "none yet", keys `capture-empty-title`/`-text`); the keys of the other reasons (`capture-empty-none-yet`, `-folder-missing`, `-module-not-connected`, `-files-not-connected`, each `-title`/`-text`) exist in `texts/en.mf2` and `texts/de.mf2` but no place shows them yet.
- [ ] Until the files adapter of the picture module exists (`FilesNotConnected`), a picture shows without its image: say so in the empty-state text, never draw a placeholder as if it were the image.
- [ ] Check the forms against the real block catalog (the blocks of `forms/captures.toml`; the module capture is "not in the block catalog yet", see the comment in `scaffold.toml`) and run `fs-starter --sample-data --picture`.
- [ ] Program forms for the capture fill: list, detail, take, edit; sample pictures only of our own programs; whether two modules can share one fill is unknown.
- [ ] The blueprint check of this description reports errors in warn mode only; bring it to green in error mode.
- [ ] Sample data: the capture sample source `capture.sample` is checked by the probe; the probe found no sample by name (the folder holds catalog and forms only): make the sample reachable by name and switch the description to the fixed source.
- [ ] Finish and release: fix the two lines of the contract range, pin the launcher like the tasks program, check the capture data against the current starter and the module's purpose pin, tag, install.
- [ ] Real window data needs the module service (`capture.list`); the host path is not proven: evidence run with a set-up person (plan item CP-3).
- [ ] German pictures of the program are not made.
- [ ] Build the program with zero own code on the manager template: list, take and edit scopes, manifest, texts, icon and its own sample pictures (plan item CP-12).
- [ ] Naming: the program stays `fs-capture` and the module is `fs-module-capture`; a rename of the program (an earlier proposal was `fs-modules-capture`) waits for the user's answer to that naming question. Until then no rename.
- [ ] The program steps (standards, data model, interface, dossier, frontend round, review of the head) were not run for this description; run them when the description is rebuilt on the manager template (see the card above).
- [ ] The drift check of the blueprint (`fs-blueprint check --repo . --drift`) reports two `generated-changed` errors, on `.github/workflows/check.yml` and `.github/workflows/windows.yml`: the generated caller files are older than the blueprint they come from. Regenerate them with the blueprint tool at the next pin round and commit the result (never edit them by hand).
