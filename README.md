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
- "Send me club documents" (`?do=documents`, on both versions, Dec 4, 2026) shows a checklist of the club's documents
  (between `<!-- documents:start -->` and `documents:end`, written by `signups.py page` from data/documents.json in
  the club's records) and writes "Club 127 Crib Notes: Documents" (or "Club 127 Administrators: Documents") with Name
  and Documents lines. The Crib Notes version shows only the members' documents (From Scorecard Photo to Crib Notes);
  the rest are marked `data-for="administrators"` and shown only in the Administrators version. The records attach
  them to the reply, up to 5 per email: the members' ones to any address on a list, the rest only to an address on
  the Administrators list. Only titles are on the page, never the documents.
- First and last name are separate boxes at the top of the form, above the choices (Dec 4, 2026); the email still has one "Name: First Last" line, so the
  records read old and new requests the same way.
- The home-club list comes from the club's records (`signups.py page`), towns and club numbers only.
- If the club's email address changes, change `CLUB_ADDRESS` near the end of `index.html`. The QR codes stay the same.
