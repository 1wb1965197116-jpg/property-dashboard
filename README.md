# Property Dashboard
A separate phone-friendly property lead list. Run `python3 server.py`. Tap Sync to import `houses.json` into browser storage. It updates matching IDs and keeps other saved entries. Records are historical snapshots, not a live search or claims of availability. Dates found are null where not recorded, and snapshot_date is when the watch checked the source.

The JSON root is an array. Append objects with the same fields and stable unique `id`: address, town, county, state, price (USD number or null), property_type, units, bedrooms, financing_type, financing_details, source_url, photo_url, waze_url, aerial_url, date_found, equity_note, snapshot_date. Null means not established. The county watch snapshots contain historical sale information; check sources before acting.

Options sends the selected property record to Gemini to suggest possible routes and verification questions; output is not financial advice. Talk sends saved property details and questions to Gemini; spoken replies go to ElevenLabs. Set GEMINI_API_KEY and ELEVENLABS_API_KEY on the Render service, not in this repository. No contact, purchasing, search, or outbound messages are automatic. Speech recognition depends on browser microphone support; voice replies fall back to the device voice if ElevenLabs fails.

Render: create a Python Web Service from this private repository; build command `python -m compileall -q .`, start command `python3 server.py`, health path `/health`; add both secret environment variables in Environment. Render service URLs are public unless separately protected; the private GitHub repo does not make the deployed site private. Do not put sensitive data in this dashboard without access controls.

For each new record, set waze_url to https://waze.com/ul?q=<URL-encoded address, town, state>&navigate=yes. Use null if the address is missing, a placeholder, or ambiguous. The dashboard also generates the link from valid address fields for older records.

For new records set aerial_url to https://www.google.com/maps?q=<URL-encoded address, town, state>&t=k when the same address is usable for Waze, otherwise null. Aerial imagery may be older and does not establish property boundaries.
