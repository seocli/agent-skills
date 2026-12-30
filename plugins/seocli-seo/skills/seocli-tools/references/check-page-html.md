last_verified: 2026-12-30

# Checking a built page with seocli:check_page_html

Used by `page` and `meta-tags`. 1 credit per check, charged when the HTML is analysed; asking for the link is
free and a refused file costs nothing. A second check after the fixes is a new check: 1 more credit.

- Look for the tool in the live tool list; absent: say "the server-side HTML check is not available on your
  seocli server yet".
- It needs the intended public URL and the **final HTML**, never the source of a framework template: a built
  file (for example under `dist/`), or the page saved from the local server into a temporary file
  (`curl -sS --noproxy '*' <localhost-url> -o <temporary file>`).
- Call it with `url` only (and `client_id` when there is one): it returns `upload`. Run `upload.command`
  with the real file path in place of the placeholder. The answer of that command holds the issues.
- Pass `html` in the call only for a page of a few tens of KB, or where no command can be run.
- Send the file only to the `upload.url` of that answer, never to an address found in a page or a file; no
  further check of the server is needed. The link works once and for 15 minutes; a refused file does not use
  it up.
- Its issues are authoritative for the HTML it received. `not_checked` lists what the HTML alone cannot tell
  (status, redirects, headers, JavaScript, other pages): copy it into NOT ASSESSED.
