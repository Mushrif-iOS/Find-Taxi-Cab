# Push notifications that work even when the app isn't running — backend spec

This covers two things: the "another device logged in" signal, and a
broader fix to make *every* push actually reach the person when the app
has been force-quit, which today none of them do.

## Background: two different kinds of push

- **Alert push** — the payload includes `aps.alert.title`/`aps.alert.body`.
  iOS displays this *itself*, directly from the notification system,
  without running any app code. Works in every app state: running,
  backgrounded, or fully force-quit (swiped away in the app switcher).
- **Silent / data-only push** — `content_available` only, no `aps.alert`.
  Requires the app to wake up and run code to do anything with it. iOS
  will **not** wake a force-quit app for this kind, by deliberate design —
  not a bug, not something any backend or client change can work around.

**Every push sent by this backend today is the silent kind.** The apps
build their own local notification once they wake up and receive it. That
means right now, if someone force-quits the app, they don't just miss the
new "logged out elsewhere" signal below — **they miss new booking offers,
too**, since nothing ever runs to show them. That's a bigger problem than
the one that prompted this doc, and the fix is the same shape for both.

## Fix 1 (the important one): add a real alert to every status-driven push

For every push this backend already sends with a `status` field — new
booking, admin booking, booking cancelled, block account, chat message,
etc. — add the native alert block instead of (or alongside) the
data-only payload:

```json
{
  "aps": {
    "alert": {
      "title": "...",
      "body": "..."
    },
    "content-available": 1
  },
  "data": {
    "status": "booking",
    "booking_id": "1234"
    // whatever this push already carries
  }
}
```

This is a payload-shape change only — nothing about when these pushes are
sent, or to whom, changes. No client-side change is needed either: both
apps' `NotificationManager.presentLocalAlertIfNeeded` already checks
whether the system already displayed an alert (via `aps.alert`) and skips
building a duplicate local one when it did.

## Fix 2: the "signed in elsewhere" push

Separate from Fix 1 — this is a new case, needed in whichever endpoint
currently updates the stored push token for an account (driver app:
`update_drivertoken`; customer app: the equivalent).

```
On receiving a new token for an account:

  1. Read the token currently stored for this account — the OLD value,
     before overwriting it.

  2. If one exists AND it is different from the incoming token:
       → send one push to that OLD token, combining both halves —
         visible alert AND the actionable data in the same push:

         {
           "aps": {
             "alert": {
               "title": "Logged Out",
               "body": "This account was signed in on another device."
             }
           },
           "data": {
             "status": "force_logout"
           }
         }

  3. Overwrite the stored token with the new one, exactly as it does today.
```

Sending it as *both* alert and data matters here specifically: the alert
means the person on the old device sees what happened even if that device
is force-quit (iOS shows the banner regardless); the data payload is what
lets the app itself silently clear the stored login the moment it's
actually running and able to — whether that's right now (foregrounded or
backgrounded) or the next time it's opened via the notification itself
or any other means.

No new database columns, no new auth/session concept, no change to any
other endpoint's request or response shape for either fix.

## What the client side already does with this (both apps, already built)

- `status: "booking"`, `admin_booking`, etc. — unchanged; Fix 1 only
  changes whether iOS can show these without the app running. The app's
  own handling of them is untouched.
- `status: "force_logout"` — recognized at the very top of
  `NotificationManager.handle(userInfo:)`, before anything else runs.
  Silently clears the local session (no app-built banner — the system
  already showed one via Fix 2's `aps.alert`). The next time the login
  screen is visible, it shows "You were logged out because this account
  was signed in on another device."

## Known limitation (true regardless of either fix)

A force-quit app can still only *run code* — silently clearing a session,
building a local alert, anything — once it's actually open again. Fix 1
and Fix 2 both solve the half of this that matters most: the person
*sees* what happened immediately, in every app state, via the native
alert. The actual local cleanup for `force_logout` happens the moment the
app is next opened by any means, which in practice is right away, since
that's what the visible notification is prompting them to do. This is a
deliberate, unconditional Apple platform restriction — no backend or
client engineering can make code run inside an app the user has
explicitly force-quit.
