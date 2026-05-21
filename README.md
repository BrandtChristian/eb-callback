# eb-callback

Single-page OAuth-style redirect target for [Enable Banking](https://enablebanking.com).

Used by the personal banking sync project in my homelab. The page parses `?code=`
and `?state=` from the URL and displays the code for copy-paste into the CLI that
exchanges it for a session.

No backend, no analytics, no data leaves the browser.
