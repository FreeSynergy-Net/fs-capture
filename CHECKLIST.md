# Checklist fs-capture

The program is a description over `fs-module-capture` (rule 12: no code here). Open items of THIS repo.

- [ ] MB-3 follow-up (cut media-broadcast-messages): once `fs-module-capture` writes a `Picture` with its capture claim (module `fs-module-picture`, on main), add the module `picture` to `scaffold.toml` with its capability keys (`picture.list`, `picture.get`) and a second page in `forms/` that opens the picture of a capture (form `single-record` of the picture module: name, image, licence name). Until the capture module says it writes pictures, this program shows only captures, as today.
- [ ] A capture's licence is "own work" unless the person states otherwise (cut test T2): shown on the picture page, never decided here.
- [ ] Until the files adapter of the picture module exists (`FilesNotConnected`), a picture shows without its image: say so on the page (empty-state text), do not draw a placeholder as if it were the image.
- [ ] Check the forms against the real block catalog (blocks of `forms/captures.toml`; the module capture is "not in the block catalog yet", scaffold.toml comment) and run `fs-starter --sample-data --picture` (owner: forms)
- [ ] Windows: the release caller builds the x86_64 MSI (data kind); confirm the smoke test starts it there
- [ ] Nothing is ever sent for the person (help topic `started-by-person`): when the share step of the chain (broadcast, messages) exists, it asks the person each time and checks the licence at share (cut MB-10).

- [ ] Audit capture for the design rules (19.12.2026): every user-visible string a text object with all languages inside (7a.8, 7a.12), logic inside the object (tell, do not ask; 7a.3), actions as workflows. Released 0.0.5 as "working version, not tried"; nothing audited yet. Also re-check 0.0.5 against starter 0.13.0 by hand.
