# Nauti Time — Combined Yachting Monthly Inspection V4.3

## Mobile PDF fix
The Generate PDF action now uses the same direct native browser Print flow as the successful V3 reference. On Android Chrome or iPhone Safari, tap Generate PDF then choose **Save as PDF** (or **Print** then Save to Files, depending on device/browser).

## Deploy
Replace only `index.html` in the root of the `nauti-time-inspection` repository. Commit and push to `main`. No Firebase; inspection data is stored locally in the browser; export JSON regularly. No real inspection data should be committed to the public repository.
