# Newport Cribbage Club (Club 127) email sign-up page

The page at https://newportcribbageclub.github.io/join/ lets people join or leave the club's email lists.
It writes the request as an email, from the person's own email app, to the club's address; the club's records
handle it from there (NewportCribbageClub/club-127-records, `code/signups.py`). Nothing is stored here, and no
form service is involved.

- `?for=administrators` opens the Administrators version.
- `?do=leave` or `?do=change` opens with that choice picked.
- "Send me past Crib Notes" (`?do=editions`) shows a checklist of every edition (between `<!-- editions:start -->`
  and `editions:end`, written by `signups.py page`) and writes "Club 127 Crib Notes: Past editions" with Name and
  Editions lines; the reply goes only to an address on a list. Only dates are on the page, never headlines or names.
- The Administrators version also has "Send me past Card Check Summaries" (`?for=administrators&do=summaries`): it
  shows a checklist of every Card Check Summary on file (between `<!-- summaries:start -->` and `summaries:end`,
  written by `signups.py page` in the club's records after each `summary.py recorded`) and writes "Club 127
  Administrators: Past summaries" with Name and Dates lines; the club's records reply only to an address on the
  Administrators list, up to 5 PDFs per email, in as many emails as it takes. Only dates are on the page, never the summaries.
- The home-club list comes from the club's records (`signups.py page`), towns and club numbers only.
- If the club's email address changes, change `CLUB_ADDRESS` near the end of `index.html`. The QR codes stay the same.
