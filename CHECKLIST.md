# Checklist fs-capture

The program is a description over `fs-module-capture` (rule 12: no code here). Open items of THIS repo.

- [ ] MB-3 DECIDED 22.12. (Advisor3): capture gets NO picture code and no module writes another module's record. "Capture to picture" is ONE workflow of data (CLAUDE.md 7a.15): step 1 `capture.take` (a person starts it, only our own window, nothing is sent: the floors of CUT-capture-photo-session), step 2 the host's create of a `Photograph` with the file as blob (invokeWithBlob), the capture claim (who started it, when, own program) as an owned part of the picture, licence "own work" unless the person states otherwise (T2). The capture claim (who started it, when, own program) is STAMPED by the host or a native from the door's stamp, never taken from the caller's arguments (Advisor3, picture M1). BLOCKED on the host's create with blob (C5 step 5) and the picture module served as a sheet; until then only this spec. Original line follows. MB-3 follow-up (cut media-broadcast-messages): once `fs-module-capture` writes a `Picture` with its capture claim (module `fs-module-picture`, on main), add the module `picture` to `scaffold.toml` with its capability keys (`picture.list`, `picture.get`) and a second page in `forms/` that opens the picture of a capture (form `single-record` of the picture module: name, image, licence name). Until the capture module says it writes pictures, this program shows only captures, as today.
- [ ] A capture's licence is "own work" unless the person states otherwise (cut test T2): shown on the picture page, never decided here.
- [ ] Until the files adapter of the picture module exists (`FilesNotConnected`), a picture shows without its image: say so on the page (empty-state text), do not draw a placeholder as if it were the image.
- [ ] Check the forms against the real block catalog (blocks of `forms/captures.toml`; the module capture is "not in the block catalog yet", scaffold.toml comment) and run `fs-starter --sample-data --picture` (owner: forms)
- [ ] Windows: the release caller builds the x86_64 MSI (data kind); confirm the smoke test starts it there
- [ ] Nothing is ever sent for the person (help topic `started-by-person`): when the share step of the chain (broadcast, messages) exists, it asks the person each time and checks the licence at share (cut MB-10).
- [ ] 21.12. "Programm angeben" button in capture · A button to name a program (a window or a web address), with a help text and a hint to create a new test user
- [ ] 21.12. Ask the person before every share · Nothing is ever sent for the person; when the share step exists it asks each time and checks the licence at share time
- [ ] 21.12. Browser build: xcap screen capture does not compile for wasm32 · Finding of the wasm32 probe
- [ ] 21.12. Capture and catalog usable branches held · branches Repository channel-usable-r1 and Catalog catalog-usable-r1 wait for capture to be out
- [ ] 21.12. Capture checklist text-object audit branch not landed · a design-rule audit branch (text objects, logic in object, workflows) for the capture checklist is pushed but not landed
- [ ] 21.12. Capture command for before-and-after pairs · Add a pair command to the capture tool (reference picture beside our picture), and a crop command for cutting out a picture section.
- [ ] 21.12. Capture command for one picture on Linux and Windows · One command should produce the picture for Linux and for the Windows latest runner.
- [ ] 21.12. capture cut · fs-capture is old stock with code and an empty replaced_by; extract into fs-module-capture through the library move workflow before the help portal; capability object CaptureGrant; audio through the sound cut (cpal), Wayland capture through a thin adapter; work packages K0 to K11; questions on marking, remembering the permission and the system sound
- [ ] 21.12. Capture description CI is green only in warn mode · the blueprint check reports 9 errors and 3 warnings in warn mode
- [ ] 21.12. Capture on every platform option · Every program in all options: Linux x86_64 and aarch64, Windows, WASM (browser); card in the release tool checklist
- [ ] 21.12. Capture program description, capture sample source · the capture sample source (capture.sample) is verified in the probe; the program description switch to that fixed source waits for the starter re-pin (started)
- [ ] 21.12. Capture program finish · Fix the two lines of the contract range, pin the launcher like the tasks program, tag, install; works already on the 0.6 line
- [ ] 21.12. Capture re-check on starter 0.11.0 · the capture data must be checked again on the new starter; capture module release also needs a purpose pin
- [ ] 21.12. Capture sample not found by probe · The capture probe found no sample by name; the folder holds catalog and forms only
- [ ] 21.12. Capture tool and library · Tool 0.0.4 and library 0.0.6; redaction, service tile and Wayland support still open (started)
- [ ] 21.12. Check capture forms against the block catalog · Compare the forms of the program with the real block catalog and run the starter with sample data and picture
- [ ] 21.12. Command file uses id instead of capability · The capture module's commands file uses the key "id" where all others use "capability"; the reader does not accept it as the same field
- [ ] 21.12. Continuous capture source (picture stream through the portal and PipeWire) next to the single screen capture; the right is granted through the screen permit · Needed for live capture.
- [ ] 21.12. Empty-state text while images are missing · Until the files adapter of the picture module exists, a picture shows without its image and the page says so; no placeholder may look like the image
- [ ] 21.12. Foreign programs are captured only when a person starts it · Foreign programs are never started automatically; only our own programs capture automatically, and the result is never sent automatically
- [ ] 21.12. German pictures for the capture program · not made
- [ ] 21.12. Licence "own work" by default · A capture's licence is "own work" unless the person states otherwise; shown on the picture page, never decided by the program
- [ ] 21.12. Local clones not checked for uncommitted work · git status of the local capture clones was not run; leftovers rule not closed
- [ ] 21.12. Password-protected export later · A password can protect the exported archive later; it must be easy for the sender; the password covers the archive as a whole, the default stays a plain ZIP
- [ ] 21.12. Picture page of a capture · Once the capture module writes pictures, add the picture module to the program manifest with its capability keys and a second page that opens the picture of a capture (name, image, licence)
- [ ] 21.12. Program description must say the module installs no command · Fix the manifest and the readme so the screenshot tool is a separate package
- [ ] 21.12. Program forms for the capture fill · List, detail, take, edit; sample pictures only of our own programs; whether two modules can share one fill is unknown
- [ ] 21.12. Program repo still holds Rust code · The program repo has 20 .rs files and 3 Cargo.toml files, against the rule that programs hold no code; it is not listed as a legacy to replace
- [ ] 21.12. Program steps P0 to P4 and checks not run · only the description was done; standards, data model, interface, dossier, frontend round and review were not run; no review of the head
- [ ] 21.12. Real window data needs the module service (capture.list); host path not proven
- [ ] 21.12. Rename fs-capture to fs-modules-capture · Rename the capture workflow and repo to the new module name, in the next wave (user question 18)
- [ ] 21.12. Windows smoke test for capture · Confirm the release caller builds the x86_64 installer and the smoke test starts it on Windows
- [ ] Websites as reference programs (user 21.12.2026; joint advisor answer 21.12.): capture also takes WEBSITES and records the NAVIGATION (the UX path), not only pictures. Work lands in `fs-module-capture` (kinds, commands) and `fs-tool-capture`, never here (rule 12). Decided:
  - Session: an EXTERNAL browser behind the trait `NavigationSource`; first kind = W3C WebDriver BiDi (navigation events, screenshots, input events) through an existing crate behind our trait (check which of chromiumoxide, fantoccini, thirtyfour speaks BiDi events); no browser extension of our own; an embedded engine may come later as a second kind.
  - Security must: a BiDi session controls the whole browser profile. Default is a THROWAWAY profile deleted at the end; the person's everyday profile only if the person picks it, with a plain warning that logged-in pages will be pictured; the channel is a pipe or a localhost port with a one-time token, closed at session end.
  - Start: a person starts every session (never an AI), visible recording state the person ends, a site scope per session (the sites the person names; pages outside it are not recorded). Two modes as for desktop programs (07.12., Q69): person-driven recording (observe only, the person clicks) and the sealed run (throwaway profile only; follows same-site navigation itself: links, menus, tabs, open dialogs left by cancel/close; never types, never submits, never leaves the site; only the sealed tool issues the Navigate right).
  - Output: path steps as AS2 records in the capture module (address, how reached, control label, time) plus pictures; ZIP export (pictures + steps as TOML); never sent automatically; the person reviews the pictures before any export; pictures of other programs stay local, never in a repo or the net.
  - Redaction: addresses keep scheme, host and path, query and fragment dropped by default (kept parameters = a data list per site); no cookies, no headers; typed text and form values never kept; control labels go through the same redactor as the accessibility tree.
  - Replay: yes, as workflow data (§7a.15): each step is a capture module command (open address, follow a link by label, open a menu); the path records are the source, the workflow a projection of them, no second copy; replay only in the sealed run and only navigation steps; a step needing typing or submitting stops and asks the person. Main use: replay the reference path against OUR rebuilt program as a comparison test.
- [ ] The program shows nothing today (21.12.2026): the host refuses the installed module (`module-too-old: no contract_version`, fs-module-capture catalog/commands.json lacks `contract_version`); fix in `fs-module-capture`, release, then check this program's window again (picture in `.scratch/c5/capture-look/`).

## Cards from the old central list (audit 23.12.2026; triage by the owner)

### Capture (08.12.)
- [ ] Retire the fs-capture folder path in favour of capture.shot, with no new features there; keep the photo session folder and ZIP export for the person built on it.

### Capture program track (23.12.)
- [ ] Build program fs-capture with zero own code: fill the manager template (list, take, edit scopes), manifest, texts, icon and own sample pictures.
