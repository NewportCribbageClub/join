# Newport Cribbage Club (Club 127) email sign-up page

The page at https://newportcribbageclub.github.io/join/ lets people register for Crib Notes, ask for past editions and club
documents, and change what they get; `?for=administrators` is the Administrators email's version.
It writes the request as an email, from the person's own email app, to the club's address; the club's records
handle it from there (NewportCribbageClub/club-127-records, `code/signups.py`). Nothing is stored here, and no
form service is involved.

- `?for=administrators` opens the Administrators version. The members' version never mentions it or links to it (Bob, Dec 22, 2026);
  Administrators get its address in their own emails.
- `?do=NAME` opens with that choice picked: join, editions, documents, weekly, birthday, change or unregister (on the
  Administrators version: join, summaries, documents, change or leave).
- **Registering** (Dec 22, 2026) is separate from the weekly emails: "Register for Crib Notes" asks whether to get them, and
  writes "Club 127 Crib Notes: Register" with a "Weekly emails: yes" or "no" line. "Stop or restart the weekly emails"
  (`?do=weekly`; `?do=leave`, in older emails, opens it too, and `?do=start` opens it on Start) writes "Stop weekly emails" or
  "Start weekly emails"; the person stays registered and can still ask for past editions and documents.
- **Birthday** (optional, Dec 22, 2026): on Register, and as its own choice to add, change or take it off (`?do=birthday`,
  "Club 127 Crib Notes: Birthday"). Month and day only, in a "Birthday: March 14" (or "remove") line. The words under it say how
  it's used; keep them true to what Crib Notes does.
- **Unregister** (`?do=unregister`) shows what it means and what it doesn't, offers stopping the weekly emails instead, and
  needs a tick before it writes "Club 127 Crib Notes: Unregister". The reply (`code/confirm.py`, "unregistered") makes the same
  points; change both together.
- "Send me past Crib Notes" (`?do=editions`) shows a checklist of every edition (between `<!-- editions:start -->`
  and `editions:end`, written by `signups.py page`) and writes "Club 127 Crib Notes: Past editions" with Name and
  Editions lines; the reply goes only to a registered address. Only dates are on the page, never headlines or names.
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
