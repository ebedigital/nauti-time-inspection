# Nauti Time — Combined Yachting Inspection (Review Edition)

This is the standalone **Nauti Time Monthly Inspection V3** application prepared for GitHub Pages.

## Publish as a separate GitHub Pages site

1. In GitHub, create a new **public** repository called `nauti-time-inspection` under the account `ebedigital`. Check with Combined Yachting before publishing the company-branded checklist publicly. GitHub Pages on a public repository makes the application source visible.
2. Upload `index.html` and `.nojekyll` from this package to the repository root on branch `main`, and commit.
3. Open repository **Settings → Pages → Build and deployment**. Choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. Once GitHub Pages indicates successful publishing, verify `https://ebedigital.github.io/nauti-time-inspection/` (the URL will exist only after enabling Pages and successful deployment).

## Inspection and management review (without Firebase)

- Technician completes the inspection in the site, selects **☰ → Save Draft** and **☰ → Download Backup JSON**. Keep the JSON backup private.
- Sheree opens the same site on her own device and uses **☰ → Import JSON / Edit Report** to load the technician's JSON; she can adjust checklist results, observations, priorities and recommendations and then **Save Draft**, export a **new JSON backup**, or **Preview / Print** an updated PDF.
- Importing a JSON overwrites the current browser draft; export any existing draft first.
- PDF-only files **cannot** be edited back into source data; retain the JSON to revise the report.
- Drafts live only in the current browser storage. **No Firebase, remote synchronization, admin-only permissions, or actual formal approval/sign-off is implemented.** GitHub Pages hosting alone does not add these capabilities.
- Do not enter sensitive client/owner information in sample or public GitHub commits. Inspection results saved only in the user's browser are not automatically uploaded to the repository, but company policies should be followed when handling backups and sharing links.

This is a **review edition**; confirm the outstanding handwritten annotations before field use.

## Capitalization update (Dec 11, 2026)

The inspection form and printable report display Title Case for checklist items and section headings. Technical abbreviations (e.g., HVAC, GPS, VHF, MFDs, STBD) remain correctly capitalized. User-entered inspection observations and recommendations are preserved verbatim. Underlying checklist keys are unchanged to protect draft/JSON compatibility.
