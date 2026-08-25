# Runtime output directory

The skill writes `daily-content-[YYYY-MM-DD].md` here during a run. This folder is created
by the workflow; it is safe to keep empty in the repo — the agent populates it on first use.
Do not commit drafts that contain private data; the skill blurs PII before anything is written.
