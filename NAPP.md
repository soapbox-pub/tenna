# What Tenna gives an nsite

Three things a site cannot get from a plain browser tab: notifications while
it is closed, a place in the operating system's share menu, and an HTTP request
that CORS does not stand in front of.
Each is declared the way the web already declares them where the web has a way
— a site written for Tenna is a site that still works anywhere else.

All three are on both platforms. What differs per platform is set out under
[On iOS](#on-ios); the short version is that a site writes the same code.

Tenna also speaks the parts of Din's runtime that a
site can use on a phone, under the same names, so a site written for one
runs on the other: a `window.nostr` that lets a client
[hold several accounts](#windownostr--the-accounts-a-site-holds),
[`self.nostr`](#selfnostr--signing-in-the-service-worker) in the site's
service worker on Android, and [running tasks](#running-a-task--ongoing-notifications)
that go on with the site's window closed, on Android.

## `window.napp` — notifications

Tenna injects `window.napp` into an nsite when it can deliver notifications
for it: the Android app and the iOS app. On the web the object is absent, so
feature-detect it:

```ts
if (window.napp?.push) {
  await window.napp.push.set([...]);
}
```

There is nothing new on the Nostr wire. A subscription is an ordinary `REQ` —
one Tenna keeps open on the site's behalf on Android, and one it hands to a
push service on iOS, where nothing may hold a socket open in the background.
See [On iOS](#on-ios).

### `window.napp.push`

```ts
import type { NostrFilter } from '@nostrify/nostrify';

declare global {
  interface Window {
    readonly napp?: {
      readonly push?: NappPush;
    };
  }
}

interface NappPush {
  /** Replace the site's subscriptions. An empty array clears them. */
  set(subscriptions: NappSubscription[]): Promise<void>;
  /** The subscriptions as stored, after normalization. */
  get(): Promise<NappSubscription[]>;
}

interface NappSubscription {
  filters: NostrFilter[];
  relays: string[];
}
```

`window.napp` is defined before any of the site's own scripts run. Both methods are asynchronous and reject
with an `Error` whose message says why.

#### Consent

The first non-empty `set()` shows the user a prompt, "Send notifications",
alongside the prompts for signing. If they decline, `set()` rejects with
`User rejected`. If they allow, Tenna also asks the OS for its notification
permission; `set()` rejects if that is refused. Clearing with `set([])` needs
no permission.

The user can revoke the permission from the shield menu over the site. Doing
so clears the site's subscriptions; the next `set()` prompts again.

#### What a subscription may contain

Limits, all enforced on both sides of the bridge:

| What                          | Limit |
| ----------------------------- | ----- |
| subscriptions per site        | 10    |
| filters per subscription      | 10    |
| relays per subscription       | 10    |
| entries in one filter list    | 500   |

Filters keep only the keys a relay indexes: `ids`, `authors`, `kinds`,
`since`, `until`, `search`, and single-letter tag keys such as `#p` or `#t`.
Any other key is refused. `limit` is dropped. A filter must name at least one
of `ids`, `authors`, `kinds`, a tag, or `search`; a filter that would match
every event is refused.

Relays must be `wss://` or `ws://` URLs. Trailing slashes are stripped and
duplicates removed.

#### What Tenna does with them

On Android, where the app may hold sockets open:

- Every relay named by any site gets one connection, held open by a
  foreground service with a standing "Background listener" notification.
- Each subscription becomes one `REQ` on each of its relays. Relays do the
  matching.
- `since` on every filter is raised to the moment `set()` was called, and
  afterwards to the newest event delivered, so a reconnection does not replay
  history. A filter's own `since` is honoured if it is later.
- Events are deduplicated by id per site.
- The service reconnects with backoff and again as soon as the network
  returns, and restarts after a reboot while any site has subscriptions.

On iOS none of that is possible and the arrangement is
[a different one](#on-ios): the filters go to a push service, which watches its
own relays and wakes the phone through APNs.

Tenna does not verify event signatures before delivery. Verify in the worker
if it matters to what you show.

### Delivery: the service worker

Events are delivered to the site's **service worker**, as a `push` event. A
site with no registered worker, or whose worker has no `push` listener, gets
nothing. That is the same as the web, on purpose.

Android's WebView has neither the Push API nor Web Notifications. Tenna stands
in for both by appending a small shim to every worker script it serves, so
that the usual code works unchanged:

```js
self.addEventListener('push', (event) => {
  const { event: nostrEvent } = event.data.json();

  event.waitUntil(
    self.registration.showNotification('New reply', {
      body: nostrEvent.content.slice(0, 120),
      tag: nostrEvent.id,
    }),
  );
});
```

#### The payload

`event.data.json()` returns:

```ts
interface NappPushPayload {
  /** Discriminator. Always this string. */
  $type: 'napp.push.payload';
  /** The event's id. Always present, whether or not the event itself is. */
  event_id: string;
  /** The Nostr event, as the relay sent it — see below. */
  event?: NostrEvent;
  /** Where the event came from, or where to look for it. */
  relays: string[];
}
```

`$type` is there for a worker that answers more than one push service: a site
with an ordinary web push subscription of its own gets both kinds of payload
through the same listener, and this is what tells them apart. A site that has
only this one can ignore it.

**`event` may be absent.** On Android it never is. A push, though, is a
message on somebody else's transport, and iOS gives the whole of one four
kilobytes — so an event longer than that arrives as `event_id` and `relays`,
which is what a worker fetches it with:

```js
const payload = event.data.json();

if (!payload.event) {
  // ask payload.relays for { ids: [payload.event_id] }
}
```

A worker that only ever reads `payload.event` is a worker that shows nothing
for a long note. Whether that is worth handling is the site's call, and the
fallback is cheap: the id is enough for a `tag`, and a vaguer notification is
better than none.

`relays` names the relay the event arrived from, or, where Tenna did not see
it arrive, the relays it is expected to be on. It is never empty on Android.

`event.data.text()`, `.arrayBuffer()` and `.blob()` are also provided.
`event.waitUntil()` works; Tenna waits for the promises before moving on to
the next event for the site, with a timeout of five minutes on Android and
twenty seconds on iOS — see [The delivery deadline](#the-delivery-deadline).

#### The delivery deadline

`event.waitUntil()` inside a `push`, `notificationclick` or
`notificationclose` handler is waited on for a bounded time, after which Tenna
moves on to the next event for the site. **How long depends on the platform,
and there is no way to ask:**

| Platform | Deadline   | Set by                                           |
| -------- | ---------- | ------------------------------------------------ |
| Android  | 5 minutes  | Chromium, as it is for any service worker event  |
| iOS      | 20 seconds | the system, near enough                          |

They differ because they are not the same kind of number. On Android delivery
runs inside a foreground service that Android puts no clock on, so the only
limit is Chromium's own: `waitUntil` keeps the worker alive exactly as it would
on the web, and Chromium stops a worker whose event has run for five minutes.
Tenna waits as long as that and no longer. A site's hung worker holds up its
own next event for that long, and no other site's. On iOS a worker runs
inside a `UNNotificationServiceExtension`, which the system kills at around
thirty seconds; twenty leaves room to hand over a fallback notification
deliberately rather than be cut off mid-sentence.

**Write for twenty and you are correct everywhere.** A handler that needs
longer will work on Android and lose its tail on iOS, which for a notification
means the difference between the real message and "New message".

#### Showing nothing: `registration.pushManager`

A push the worker decides is not news — the reader's own message from another
device, an edit, something muted — may or may not be allowed to show nothing,
and **that depends on the platform, which says so.** The worker reads it off
the subscription, where the Push API puts it:

```js
const sub = await self.registration.pushManager.getSubscription();
const mustShow = !sub || sub.options.userVisibleOnly !== false;
```

| Platform | `userVisibleOnly` | A push that shows nothing                                      |
| -------- | ----------------- | -------------------------------------------------------------- |
| Android  | `false`           | Shows nothing. Nothing is counted against the site.            |
| iOS      | `true`            | Shows the push server's placeholder, under the site's name, with whatever sound the server gave it. |

iOS is `true` because the push reaches the phone as an alert the server has
already written, and iOS shows whatever the extension hands back; hiding it
takes an entitlement Tenna does not hold. A worker there that has nothing to
say does better to say something quiet — the same `tag` each time, with
`silent: true`, which on iOS lands in Notification Center without a banner —
than to leave "New notification" on the lock screen.

`getSubscription()` resolves to the subscription while the site holds a
non-empty list from `napp.push.set()`, and to `null` otherwise. Only these
parts of a `PushSubscription` mean anything:

- `options.userVisibleOnly`, as above. `options.applicationServerKey` is
  `null`: there is no VAPID key, because there is no Web Push.
- `endpoint` is `napp:push`, which is no push service's URL, so it cannot be
  handed to a Web Push gateway by mistake. `getKey()` is `null`.
- `unsubscribe()` clears the site's list, as `napp.push.set([])` does, except
  that it leaves the site's notifications in the tray, as a browser's does. On
  iOS the push service hears of it the next time Tenna is opened; until then
  the site's pushes still arrive, run no worker, and show the placeholder.

`subscribe()` rejects with `NotSupportedError`. A site subscribes from its
window, with `napp.push.set()`, where the user can be asked.
`permissionState()` is `granted` while there is a subscription and `prompt`
otherwise.

This is the worker's only. A site's window has no `pushManager` from Tenna, and
on the web — where `window.napp` is not there either — the browser's own is
`true` everywhere and is not worth reading: every browser refuses a
subscription without it.

#### `showNotification(title, options)`

Every option the Notifications API defines, honoured as far as Android takes
it:

| Option        | Effect                                                                 |
| ------------- | ---------------------------------------------------------------------- |
| `body`        | The notification text. Expands when the notification does; newlines are kept. |
| `tag`         | A later notification with the same tag replaces this one.              |
| `icon`        | The picture beside it. See [Pictures](#pictures).                      |
| `badge`       | The site's mark in the status bar. See [The badge](#the-badge).        |
| `image`       | A photograph, drawn as a thumbnail above the words when the notification is expanded. |
| `actions`     | Buttons. See [Tapping, buttons and replies](#tapping-buttons-and-replies). |
| `data`        | Anything the site wants back on `notificationclick`.                   |
| `silent`      | Post without sound or vibration. On iOS also without a banner or a lit screen: it goes straight to Notification Center. |
| `renotify`    | Alert again when it replaces. Off by default, so an update is quiet.   |
| `timestamp`   | The time shown on it, in milliseconds. Defaults to when it was posted. |
| `vibrate`     | The vibration pattern — below Android 8. Above it a pattern belongs to the channel and a per-notification one is ignored, which is the platform's answer rather than Tenna's. |

`dir` and `lang` have no Android counterpart. `requireInteraction` is accepted
and ignored, as it is by Chrome on Android: the nearest the platform has is a
notification that cannot be dismissed, and that is not a power to hand a site
for saying one word.

**There is nothing Tenna-specific and nothing to opt into.** A site written for
the web is written for this. An earlier version accepted an `options.data.napp`
member carrying conversations, faces, bundles, progress bars and channels of
the site's own; it has been removed. It was reached for before the ordinary
thing worked — `badge` was being thrown away while a bespoke object was being
parsed — and a site should not have to know Tenna exists to get the whole of
what a browser gives it.

`registration.getNotifications()` and `Notification.close()` are real: the
first returns the site's own live notifications, filtered by `tag` if asked,
and the second takes one down. `Notification.permission` in the worker reads
`granted`.

The same three are available **from the site's window**, and reach the same
tray; see [Notifications from the page](#notifications-from-the-page).

From the page, the whole payload — title and options together — is capped at
**64 KiB** of JSON. That is a great deal of words and not very much inlined
artwork; see [Pictures](#pictures).

A worked example, and the whole of what there is to know:

```js
await registration.showNotification('Alice', {
  body: 'see you there',
  tag: `dm:${peer}`,
  renotify: true,
  icon: profile.picture,
  badge: '/mark.svg',
  data: { url: `/dm/${npub}` },
  actions: [{ action: 'reply', type: 'text', title: 'Reply', placeholder: 'Message' }],
});
```

#### One site, one app

Each site is its own app as far as the shade is concerned, and none of it is
declared:

- **One row in the shade, led by the site's own icon.** Everything the site has
  out gathers into a single *conversation* headed by the site — its icon large
  on the left, its name at the head of the row, Tenna's own mark badged small
  into the corner — with each notification listed inside it as its own line.
  See [The conversation](#the-conversation).
- **The status-bar icon is the site's**, out of its `badge` or its manifest.
  See [The badge](#the-badge).
- **The colour** is the site's own — the same one its tile is drawn on, on
  Tenna's channel wall.
- **A channel group of its own** in the system's notification settings, named
  after the site, so a user can mute one site without muting the rest. It is
  the nearest Android has to a per-origin notification permission. Sites do not
  name channels inside it: that arrived with `data.napp` and left with it,
  since a channel a site names is a settings entry the user cannot be rid of
  short of reinstalling.
- **Nothing else.** There is no second row and no header above one. Whatever
  the site sends, however many times, it has the one row — which is also why
  Android files it in the conversation section at the top of the shade rather
  than in the pile it makes of an app with several notifications out.

##### The conversation

Since Android 12 a plain notification is drawn with the **app's** icon in the
circle on the left and whatever the app passed as its large icon shrunk into
the far corner. For an nsite that is backwards twice over: the row leads with
Tenna's mark, and the picture the notification is actually about lands in the
smallest slot in it. No amount of `badge` fixes this; the badge is the status
bar's, and the shade does not consult it.

The one layout Android has that does the right thing is the conversation, and
it is what every messaging app on the platform uses. So **a site is a
conversation**, and its notifications are the lines in it:

| What Android draws            | What it is                                     |
| ----------------------------- | ---------------------------------------------- |
| the icon on the left          | the site's own, with Tenna's badged into its corner |
| the name at the head of the row | the site's                                    |
| each line inside it           | one of the site's notifications                |
| a line's name                 | that notification's `title`                    |
| a line's face                 | that notification's `icon`, cut to a circle    |
| a line's text                 | that notification's `body`                     |
| a line's picture              | that notification's `image`, as a thumbnail above its words |

A notification with no `body` has only its title to give, so the line is spoken
by the site itself and the title is the words. Collapsed, the row shows the
newest line; expanded, it shows them all. Nothing is declared and nothing can
ask for it: a site written for a browser already sends the parts.

The row is rebuilt from what the site has out, so a notification the site
closed, or the user swiped, or replaced by `tag`, leaves it. Swiping the row
away closes all of them at once and raises `notificationclose` for each; the
next push starts a fresh conversation rather than resurrecting what was
dismissed.

The buttons under the row are the **newest** notification's — one row of
buttons cannot answer four different things.

An `image` is a line of its own, above the words, because Android draws a
message carrying a picture *as* the picture and anything written on it is lost.
It is drawn small — about two lines of text tall. The shade gives a
conversation a fixed height and draws a picture at whatever size it arrives
at, so a photograph handed over whole takes the row and the notifications above
it are hidden to make space, which is the opposite of the point. A thumbnail
costs about one line instead. Tapping it opens the site, where the picture is
full size.

Only the newest photograph in the row is drawn, for the same reason: a second
is one the shade has no space for. A notification whose photograph is not shown
still shows everything it said.

##### The badge

`badge` is the standard's name for the image that stands for a notification
"when there is not enough space to display the notification itself, such as a
device's notification bar". That is Android's small icon exactly, so that is
what it becomes — which since Android 12 means **the status bar and nowhere
else**. What the shade shows is [the conversation](#the-conversation).

Three answers, in order:

1. **The notification's own `badge`**, in any of the shapes under
   [Pictures](#pictures). The status bar has one icon per row, so for a site's
   conversation it is the newest notification's badge that shows.
2. **The site's monochrome web app manifest icon** — an entry declaring
   `"purpose": "monochrome"`. Read when the site is opened from the channel
   wall, and kept, so it is there for a notification that arrives with the site
   closed.
3. **Tenna's own sun**, for a site that publishes neither.

```json
{
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/mark.svg", "sizes": "any", "type": "image/svg+xml", "purpose": "monochrome" }
  ]
}
```

Whatever the source, only its shape survives: it is painted white over its own
alpha, because a small icon is a silhouette and the colour belongs to the
system. Full-colour artwork in that slot comes out a smudge, which is why the
site's tile is never used here. A monochrome icon may be drawn in any colour on
any padding — both are measured off and normalised — but it ends up 24dp
across, so one flat shape reads and a detailed one does not.

#### Pictures

`icon`, `badge`, `image` and an action's `icon` all take the same three
shapes:

| Shape                    | What happens                                                     |
| ------------------------ | ---------------------------------------------------------------- |
| `/logo-192.png`          | One of the site's own files, resolved against its NIP-5A manifest and served from the content-addressed blob cache. Free after the first time, works offline, reaches no network. **Prefer this.** |
| `https://…`              | Fetched by Tenna with no cookies, no redirects, an image content type, a size ceiling and a short timeout. Unavoidable for a user's avatar — but it does tell that host the device is here. |
| `data:image/…;base64,…`  | Inlined. On Android one longer than 64 KiB is dropped and the notification is drawn without it. From the page it is also spent out of the same 64 KiB the words come from. Keep it to a thumbnail: 256 pixels is plenty. |

On Android a path or an `https` URL longer than 4 KiB is dropped too.

A `blob:` URL from the **page** is read there, redrawn as a small `data:` URL
and sent as that, since the bytes it names exist only in the page. One that
cannot be read is dropped. A worker on Android cannot make one, and one from
a worker on iOS is not supported; send a `data:` URL.

**A picture holds a notification up for two seconds and no longer.** Android
binds a line's face the first time it draws that line and never goes back for
it, so a face that arrives after the notification does is a face nobody sees —
which is why the deadline exists at all. It is shared across every picture on
one notification, so a burst from four strangers waits once. Whatever misses it
is posted without and arrives on a silent repost, which the status bar and a
photograph will still pick up even though a face will not.

The face on a line is that notification's `icon`, cut to a circle because that
is the shape of the slot. A line with no `icon` gets the system's own lettered
circle rather than the site's mark repeated down the row.

An `image` is scaled to a thumbnail, written to Tenna's cache and handed to the
shade as a file, since that is what a message carrying a picture takes. A
handful are kept and the oldest go; a photograph the site sent last week is not
one anybody is looking at.

#### Tapping, buttons and replies

**Tapping the body** opens the site's window at `data.url`, falling back to the
site's front page. It happens immediately, without waiting for anything: a tap
has to land at once, and the worker that would have routed it may not be
running. A tap on the conversation goes where its **newest** line pointed —
that is the one the row is showing and the one the user is answering.

`data.url` is a convention rather than anything the standard says — but it is
what every push service worker on Nostr already writes, and it is the only
thing that can route a tap with no worker alive to route it. So it is read.

`notificationclick` is then raised in the worker anyway, so a site that does
its routing there, as a site written for a browser does, still gets its say:

```js
self.addEventListener('notificationclick', (event) => {
  event.notification.close();
  event.waitUntil(clients.openWindow(event.notification.data.url));
});
```

`clients.openWindow()` and `WindowClient.focus()` both work, and both move the
window Tenna has already opened rather than making a second one. Neither is a
thing a WebView can do on its own, so both come back out to Tenna — and both
are refused unless the user has acted on one of the site's notifications in
the last minute. A worker that puts its site on screen off the back of a relay
event is not answering anybody.

Because the window is opened first and the event raised second, a site that
declares `url` **and** navigates somewhere else in `notificationclick` will
visibly go to one and then the other. Declare `url` and let it route, or
declare neither and route in the worker; doing both is doing it twice.

**Buttons** are the standard `options.actions`: `action`, `title` and `icon`,
the last drawn as a stencil the way the badge is. Three are shown. Pressing one
raises `notificationclick` with `event.action` set; it does not open a window,
so a reply typed into the shade is answered without leaving the shade.

`type: 'text'` and `placeholder` give the button a reply box, and what was
typed arrives as `event.reply`. Those two are Chromium's addition rather than
the standard's, and they are honoured for the same reason `data.url` is: it is
the spelling that already exists, and there is nothing better to invent.

```js
self.addEventListener('notificationclick', (event) => {
  if (event.action !== 'reply') return;
  event.waitUntil(send(event.notification.data.url, event.reply));
});
```

**Swiping one away** raises `notificationclose`.

`event.waitUntil()` works on all of these. Tenna waits for the promises before
moving on to the next event for the site, with a timeout of five minutes on
Android and twenty seconds on iOS — see [The delivery deadline](#the-delivery-deadline).

#### What is not there yet

- **Anything past the standard**, beyond Din's `ongoing` and `progress` for
  [running a task](#running-a-task--ongoing-notifications). There is no
  naming of threads, no bundle key of its own, no channel of its own. There briefly was, in `options.data.napp`, and it was
  withdrawn. Some of it is worth having, but not in a shape settled in the
  abstract, and anything that comes back will come back as the standard
  spelling of it wherever one exists.
- **More than one conversation per site.** Everything a site sends shares one
  row. A site with several threads going has no way to say so — `tag` names a
  notification, not a conversation, and giving each tag a row of its own would
  spend a rate-limited, evictable resource on a guess.
- **Calls.** No `CallStyle`, no full-screen intent, no ringtone channel.
- **NIP-42.** The service holds no keys, so it cannot answer an `AUTH`
  challenge. A relay that requires authentication to serve a filter, as many
  do for gift wraps addressed to a user, will not deliver it.
- **Web push on the web.** The iframe path used on the web does not define
  `window.napp`.

### Notifications from the page

A site does not have to be asleep to notify. Everything above is available
from the site's own window, under the names the web gives it:

```js
const registration = await navigator.serviceWorker.ready;

if (Notification.permission !== 'granted') {
  await Notification.requestPermission();
}

await registration.showNotification('Alice', { body: 'sent a message', tag: 'dm-1' });
```

`showNotification`, `getNotifications` and `close` behave exactly as they do in
the worker, take the same options, and work on the **same tray** — a
notification posted from the page is closed by the worker, replaced by a push
with the same `tag`, and listed by either. There is one row for the site and
one set of rules for what goes in it, whoever put it there.

`Notification.permission` is real in the page, where the worker's always reads
`granted`. It is `denied` when the site has been refused, when the user has
muted it, or when Tenna's own notifications are off in system settings — all
three being things a prompt cannot fix. `Notification.requestPermission()`
asks, and resolves with the answer; the legacy callback form works too.

#### `new Notification()` throws

As it does in every browser on Android:

```
TypeError: Failed to construct 'Notification': Illegal constructor.
Use ServiceWorkerRegistration.showNotification() instead.
```

This is not Tenna being different. The Notifications API has two kinds of
notification — a *non-persistent* one from the constructor, whose click fires
on the object in the page, and a *persistent* one from `showNotification()`,
whose click fires as `notificationclick` in the service worker — and Chrome
and Firefox for Android both implement only the second. Tenna throws the same
`TypeError` with the same message.

So **a site needs a service worker to notify from its window**, and its click
handling lives in that worker, exactly as it would in a mobile browser:

```js
self.addEventListener('notificationclick', (event) => {
  event.notification.close();
  event.waitUntil(clients.openWindow(event.notification.data.url));
});
```

The permission is the same one `napp.push.set` asks for. A site granted one
has been granted the other; there is no second question, because to the person
answering it there is no second thing being asked. It is a decision about this
site on this phone, so it survives signing out, and — unlike anything that
needs the key — a site can notify a reader who is not signed in at all.

## `napp.fetch` — a request without CORS

A native app can call any HTTP API it likes. A page cannot, because the
browser will not let it read a cross-origin response the far end has not
consented to — and an nsite is a page. So a site that wants to read an API
with no `Access-Control-Allow-Origin` on it, or a Blossom server that never
thought about browsers, has to route it through somebody's proxy.

`napp.fetch` is that proxy, provided by the host. It is **not a better
`fetch`**, and a site should not use it for requests that `fetch` can already
make. It is for the one case that needs it: a known host that does not send
CORS headers — an OAuth token endpoint, say.

```ts
declare global {
  interface Window {
    readonly napp?: {
      readonly push?: NappPush;
      /** `fetch`'s signature, for requests CORS would otherwise block. */
      readonly fetch?: typeof fetch;
    };
  }
}
```

It takes what `fetch` takes and returns what `fetch` returns — a real
`Response`, with a streaming body and real headers, not an imitation of one.
Where it is absent, what takes its place is the proxy a site would have used
anyway, not `fetch`: plain `fetch` to such a host fails. So wrap it once, and
call the wrapper only where CORS is in the way:

```js
/** For hosts that send no CORS headers. Everything else uses `fetch`. */
function corsFetch(url, init) {
  if (window.napp?.fetch) return window.napp.fetch(url, init);
  return fetch(`https://proxy.shakespeare.diy/?url=${encodeURIComponent(url)}`, init);
}

const res = await corsFetch('https://oauth.example.com/token', {
  method: 'POST',
  body: new URLSearchParams({ grant_type: 'authorization_code', code }),
});
const data = await res.json();
```

On the web `window.napp` is absent, so the request goes through the proxy. On
Android and iOS it leaves the phone directly. A
third-party proxy sees the whole request, `Authorization` header included;
Tenna's `napp.fetch` involves no third party.

**Do not assume it is direct.** What `napp.fetch` promises is the signature
and the lifting of CORS, not how the request gets there. Another host — a web
shim, say — could provide it through a remote proxy of its own, which can be
slow, rate-limited or down. That is the reason to use it only where it is
needed. What follows describes Tenna's implementation.

**Not a patched `window.fetch`, and not an option on one.** A site's own code
is not the only code on its page, and an ambient `fetch` that is quietly more
powerful than the web's is one every analytics script and transitive
dependency inherits without anyone writing it down. It is also, less loftily,
a great deal of `Response` semantics to reimplement correctly for callers who
never opted in. Every runtime that has faced this has landed in the same
place: Tauri's http plugin exports a drop-in `fetch` you import, Electron has
`net.fetch`, and Chrome extensions *removed* the content script's privileged
fetch in MV3 and moved cross-origin requests onto a message channel. The one
mainstream counter-example replaces the global, and is known for it.

### There is no permission

Nothing is asked and nothing is stored. A site that cannot reach the network
is not a site, so a prompt here would be a question with one sane answer,
asked at the worst possible moment, teaching people to press Allow. There is
no entry in the shield menu because there is no decision to revoke.

What that costs is worth saying plainly: **any site you open can reach any
https host, and tell it your IP address.** That is also true of every native
app on the phone and of every web page in a browser tab; the difference is
only that a browser would not let the page *read* the answer. What follows is
what is done instead of asking.

### The request is anonymous

**No cookies, ever.** Nothing is stored and nothing is sent, and a site cannot
set `Cookie` by hand to put them back. This is the reason lifting CORS is
defensible at all: the rule exists to stop a page reading what the user's
ambient credentials unlocked, and there are no ambient credentials here. A
site that wants to authenticate sets its own `Authorization` header —
including a NIP-98 one it signed with `window.nostr`.

`Origin`, `Referer`, `Cookie`, `Host`, `Accept-Encoding`, `X-Forwarded-*`,
`Sec-*`, `Proxy-*` and the connection headers cannot be set. `Set-Cookie` is
stripped from the response before the site sees it. Most of these the
`Headers` constructor would have refused anyway; they are refused again on the
other side of the bridge, because the browser's list is not Tenna's to depend
on.

### Where it cannot go

**`https` only.** Not `http`, not `file:`, not `data:`, not `content:`. The
only plaintext hosts a phone can usefully reach are the ones on its own
network, and those are refused for a better reason:

**Nothing on the local network.** Loopback, `10.x`, `172.16–31.x`,
`192.168.x`, link-local, carrier-grade NAT, IPv6 unique local, and the various
reserved ranges are all refused — as is `*.localhost`, which is where every
nsite lives. A phone sits inside a house, and a page that could fetch without
CORS could otherwise read the router's admin page, another app's local server,
or a printer, none of which it could reach from a browser.

This is enforced on **the address actually connected to**, and again on every
redirect hop. Refusing hostnames alone would stop nothing: any name under the
site's own control can be given an `A` record of `127.0.0.1`, which is an
ordinary DNS record and exactly how a page reaches something it should not
see.

Credentials in the URL (`https://user:pass@host/`) are refused.
`CONNECT`, `TRACE` and `TRACK` are refused, as they are by `fetch`.

### Ceilings

| What                        | Limit                        |
| --------------------------- | ---------------------------- |
| request body                | 16 MB, from a window or a worker alike |
| response                    | 64 MB                        |
| requests in flight per site | 8                            |
| redirects followed          | 5                            |
| wait for response headers   | 30 seconds                   |

A failure that a browser would report by rejecting — a refused address, a host
that does not answer, a timeout — rejects here too, with a `TypeError`, as it
would anywhere else. A server that answers with a 500 is an answer, and
resolves.

### What it cannot make true

- **`response.url`** names an internal path rather than where the bytes came
  from, because `Response.url` cannot be set from script. The real one, after
  redirects, is in the **`X-Napp-Final-Url`** header.
- **`response.type`** reads `basic`.
- **`redirect: 'manual'`** behaves as `'follow'`. `'error'` works.
- **No streaming request bodies**, in the sense the API means: the body is
  something with a known size, not a `ReadableStream` produced as it goes, and
  there is no upload progress. What crosses to the host *is* streamed, which is
  where the 16 MB stops being a memory cost, but a site cannot see that.
- **A large body cannot survive a 307 or a 308.** Those ask for the same body a
  second time, and a body handed over in chunks and written to the socket as it
  arrives has no second time — the request fails rather than being replayed. A
  301, 302 or 303 is fine: the standard turns those into a bodiless GET anyway.

### In the service worker

`self.napp.fetch` is the same function with the same signature. A worker woken
by a push is often the only thing running, and what it needs to say may be
behind an API call.

```js
function corsFetch(url, init) {
  if (self.napp?.fetch) return self.napp.fetch(url, init);
  return fetch(`https://proxy.shakespeare.diy/?url=${encodeURIComponent(url)}`, init);
}

self.addEventListener('push', (event) => {
  event.waitUntil((async () => {
    const res = await corsFetch(url);
    // ...
  })());
});
```

**It has the same 16 MB ceiling a window has**, and now reaches it much the
same way: one message describing the request, the body after it in chunks, and
the response coming back the same way — headers first, then bytes, so the site
reads them as they arrive rather than when they are all in.

That channel is a `MessagePort` the host hands the worker, and it is worth
knowing about for one reason only: **it arrives with the event.** A worker is
handed a port by whatever document started it — the page Tenna opens to
deliver a push, or the site's own window — so by the time a `push` handler
runs there is already somewhere to ask. A worker that starts with no port asks
for one and waits, which costs a few milliseconds the first time and is
invisible after that.

For a site the shape of it does not show. `self.napp.fetch(url, { method:
'POST', body })` is the same call whatever the body's size, and a `Blob` is
still the best thing to hand it — Tenna slices what it needs without the rest
being in memory, and neither side ever holds more than about a megabyte of a
body however large it is. Measured on a Pixel 10a: 1.5 MB up and 9 MB back, in
one request, in under two seconds, with no window open at all.

One consequence does leak out:

- **A 307 or 308 redirect will fail** on a large body. See
  [What it cannot make true](#what-it-cannot-make-true).

There is still a clock. A worker woken by a push has five minutes on Android
and twenty seconds on iOS — see [The delivery deadline](#the-delivery-deadline).

Everything else is identical, including feature detection: `self.napp` is
absent on the web. On iOS the worker a push wakes runs inside a notification
extension with sixty-five megabytes for everything, so there a request body is
capped at **4 MB** and a response at **8 MB**; a worker run by the app, for a
tap or a periodic sync, has the window's ceilings. On Android it arrives in the shim Tenna appends
when the worker's script is **fetched**, and the browser keeps that script for
the life of the registration — so a worker installed before an older Tenna had
it gets it the next time Chromium re-checks the script, on the next navigation
to the site or within a day. Nothing the site can do hurries it, and nothing
breaks in the meantime; the feature detection simply says no.

### Elsewhere

Not on the web, where there is no host around the page to make the request.
`window.napp.fetch` and `self.napp.fetch` are both simply absent there, and a
site falls back to its own proxy.

**On iOS** the same wire carries it: the request is staged over the site's
message handler, and `/.napp/fetch` is a path on the site's own scheme, which
Tenna's scheme handler answers by streaming the response. The request is made
with an HTTP/1.1 client of Tenna's over `Network.framework` rather than with
`URLSession`, because `URLSession` has nowhere to check the address it
connects to: the name is resolved first, every address it has is checked, and
the connection is made to that address with the name given to TLS. The body
crosses as base64, so what a window can send is bounded by the 16 MB either
way, and a response is asked for uncompressed.

## `registration.periodicSync` — waking up on a schedule

A site can ask to be woken every so often while it is closed, to fetch what is
new, using the standard
[Periodic Background Sync](https://developer.mozilla.org/en-US/docs/Web/API/Web_Periodic_Background_Synchronization_API)
API. There is nothing Tenna-specific to call:

```js
const registration = await navigator.serviceWorker.ready;
await registration.periodicSync.register('inbox', { minInterval: 60 * 60 * 1000 });

// sw.js
self.addEventListener('periodicsync', (event) => {
  if (event.tag === 'inbox') event.waitUntil(checkInbox());
});
```

`getTags()` and `unregister(tag)` work too, from the page and from the worker.
Neither WebView has this API, so Tenna provides it, and it differs from Chrome
in three ways.

### Permission

Chrome only lets an installed web app register, and never asks. Tenna asks. The
first `register()` shows a **Refresh in the background** prompt, and a refusal
rejects with the `NotAllowedError` Chrome would give.
`navigator.permissions.query({ name: 'periodic-background-sync' })` reports
`granted`, `denied` or `prompt`. Taking the permission back in the site's info
screen cancels every tag the site has.

A worker registering from inside its own `periodicsync` handler asks nobody,
because there is nobody to ask, so it only works for a tag the site already
holds — re-registering one, or changing its interval. A new tag from the
worker rejects. Register from the page.

### Notifications

A worker woken by a periodic sync may call `showNotification` only if the site
also holds the **Send notifications** permission, and the user has not muted
it. Being woken on a schedule is not the same as being allowed to speak.

### When it runs

`minInterval` is rounded up to **fifteen minutes**. It is a minimum: a run never
comes sooner, but it can come later. The first run is one interval after the
tag was registered. Registering a tag again keeps its place in the schedule, so
it is fine to call `register()` on every page load.

- **Android** runs each site's tags from a WorkManager job, and only when the
  phone has a network. Runs happen within minutes of when they are due, keep
  going after a reboot, and have Chromium's five minutes of `waitUntil`, the
  same as a push.
- **iOS** runs every site's tags from one background refresh task, and **iOS
  decides when that runs**. It depends on how often the user opens Tenna, the
  battery, and the time of day, so it can be hours late. It never runs after the
  user swipes Tenna away in the app switcher, or with Background App Refresh
  turned off. A run gets about 25 seconds for all sites together, one after
  another, oldest registration first.

Treat it as a way to be fresher when the user comes back, not as a clock.

## `window.nostr` — the accounts a site holds

A site's `window.nostr` is NIP-07, and acts as whoever is signed in to Tenna,
as NIP-07 always has. A client that keeps several accounts of its own — one
that lets its user add a second account and switch between them, say — can
keep acting as each of them whichever account Tenna is on. Tenna has the
additions Din gives websites, under the same names (NIP-46's `connect`), so
the same code holds accounts in both:

```ts
interface NostrProvider extends NostrSigner {
  // NIP-07, as Tenna's account
  getPublicKey(): Promise<string>
  signEvent(event): Promise<NostrEvent>
  nip04: { encrypt(pubkey, plaintext); decrypt(pubkey, ciphertext) }
  nip44: { encrypt(pubkey, plaintext); decrypt(pubkey, ciphertext) }

  // Din's additions
  connect(): Promise<NostrSigner>                 // always asks
  getSigner(pubkey: string): Promise<NostrSigner> // never asks
  disconnect(pubkey: string): Promise<void>       // never asks
}
```

```ts
if ('connect' in window.nostr) {
  const signer = await window.nostr.connect()             // "Add account"
  save(await signer.getPublicKey())                       // answers at once
  const again = await window.nostr.getSigner(savedPubkey) // on every later load
  await window.nostr.disconnect(savedPubkey)              // "Sign out"
}
```

- A site **holds** an account once it has been told it: by being opened while
  that account was Tenna's, or by `connect()`.
- **A signer**, from `connect()` or `getSigner(pubkey)`, always acts as its
  account, whatever Tenna switches to. Its `getPublicKey()` answers at once,
  without asking, even after the site has let the account go; its other
  methods then reject with `NotFoundError`.
- **`connect()`** always asks: a sheet over the site lists the accounts
  signed in to Tenna, the one it is on picked to begin with, and it resolves
  with a signer for the one chosen. Choosing one the site already holds is not
  an error.
- **`getSigner(pubkey)`** never asks. It resolves with a signer for `pubkey`
  — or rejects with `NotFoundError` if the site does not hold it. A client
  keeps the keys it was given and calls this for each one on load.
- **`disconnect(pubkey)`** never asks. The site stops holding the account,
  and what it was allowed to do as it is forgotten, as when the user revokes
  it in Settings → Apps. It resolves whether the site held it or not. Tenna's
  own account is held again the next time the site is opened as it.
- What a site may do without asking is remembered per site **and per
  account**, as it always was, and asked about in the same sheet, which says
  whose key it would be.
- Revoking a site for an account in Settings → Apps takes that account away
  from it too. Signing the account out of Tenna takes it away from every site.
- An event whose `pubkey` is set to anybody but the signer's account is
  refused, rather than signed with an id the site did not ask for.

Refusals are `DOMException`s, as in Din, so a client can tell them apart by
`name`:

| `name` | Means | The client should |
| --- | --- | --- |
| `NotFoundError` | The site does not hold that account: never given it, revoked, or signed out of Tenna | Drop the account |
| `NotAllowedError` | The user, or what they remembered, said no; or nobody is signed in | Keep the account; only this failed |
| `TypeError` | A malformed call: a bad key, an event whose `pubkey` is not the signer's | Fix the call |

A refusal's `message` is what it was before, `User rejected` for a no, so code
that matched on it still does.

On Android, iOS and the web alike: this is the page's provider, and the host
behind it is the same on all three.

## `self.nostr` — signing in the service worker

On Android a site's service worker has `self.nostr`, the same provider its
window has, `getSigner` included. A worker woken by a push is often the only
thing running, and a push about a message is not much of a notification until
something decrypts it:

```js
self.addEventListener('push', (event) => {
  event.waitUntil((async () => {
    const { event: wrap } = event.data.json();
    const signer = await self.nostr.getSigner(me); // the account this device reads as
    const seal = JSON.parse(await signer.nip44.decrypt(wrap.pubkey, wrap.content));
    // ...
  })());
});
```

- **The same grants as the window.** A site allowed to decrypt in its window
  is allowed to in its worker, and one switch in Settings → Apps turns off
  both. They are kept natively for exactly this reason: a worker has no window
  and none of the web layer's storage.
- **It acts as its window does.** Its own methods act as Tenna's account, but
  only once the site has been opened as it — a worker is not how a site learns
  about an account its window was never shown — and reject with
  `NotAllowedError` otherwise. `getSigner(pubkey)` works for any account the
  site holds, and `disconnect(pubkey)` as it does in the window.
- **It cannot be given an account.** `connect()` needs an account
  picker on screen, and a worker has no screen, so it rejects with
  `NotAllowedError`. Ask from the window; what the window was given, the
  worker holds.
- **A question nobody has answered is a notification.** It names the site and
  what it wants, never what is in it, and opens the same sheet an app on the
  phone gets. The call waits for the answer, for up to two and a half
  minutes, after which it is refused and the notification goes. Dismissing it
  is a no. Hand the wait to `waitUntil`, and remember the worker woken by a
  push has [five minutes](#the-delivery-deadline) for everything.
- **One call at a time**, as in the window, so a worker looping over a
  conversation puts one question in front of the user, not one per message.

Not on iOS, where a push runs the worker inside a notification extension that
has nobody to ask and no key to ask with; `self.nostr` is absent there.
Feature-detect it.

## Running a task — `ongoing` notifications

A site can keep working with its window closed while a notification says so,
which is Android's foreground service in the web's own terms and Din's
`ongoing` option under its own name. Work the user starts and then walks away
from — an upload, a sync, an assistant writing code — goes on in the site's
service worker for as long as it takes.

```js
// The page, when the user asks for it:
navigator.serviceWorker.controller?.postMessage({ type: 'sync' });

// sw.js
let stop = new AbortController();

self.addEventListener('message', (event) => {
  if (event.data?.type !== 'sync') return;
  stop = new AbortController();
  event.waitUntil(sync(stop.signal));
});

async function sync(signal) {
  const show = (body, progress) =>
    self.registration.showNotification('Syncing notes', { tag: 'sync', body, progress, ongoing: true, silent: true });
  await show('Starting…', 0);
  for (const [i, batch] of batches.entries()) {
    if (signal.aborted) return;
    await upload(batch, { signal });
    await show(`${i + 1} of ${batches.length}`, (i + 1) / batches.length);
  }
  // The same tag without `ongoing`: the task is over, and this is news.
  await self.registration.showNotification('Notes synced', { tag: 'sync' });
}

// Its Stop: the notification is gone, and the worker has ten seconds.
self.addEventListener('notificationclose', (event) => {
  if (event.notification.tag === 'sync') stop.abort();
});
```

- **While it shows, the worker keeps running**, past Chromium's thirty
  seconds of idling, and the app with it, with the notification as Tenna's
  foreground service. Chromium still stops a worker whose one event waits past
  five minutes, so once a task is granted, and each time it is updated, what
  the worker's events handed `waitUntil()` counts as done to Chromium, and the
  work goes on. Hand it over as usual.
- **Who may:** a site allowed to notify, within a minute of the user touching
  its window or acting on one of its notifications (`notificationclick` may
  start one), or to update a task of its own that is running (the same tag).
  Anything else asking for `ongoing` is shown as an ordinary notification.
  From the window or the worker alike.
- **Telling:** `'ongoing' in Notification.prototype` says it is here, in the
  window and in the worker; a notification's `ongoing`, from
  `getNotifications({ tag })`, says whether it got it. Elsewhere the same code
  runs under the usual limits.
- **What it looks like:** a notification of its own, apart from the site's
  conversation, with the site's name and colour, the title and body, a bar
  where `progress` (0 to 1) is given, up to two of the site's own `actions`,
  and **Stop**. Showing the same tag updates it in place, silently.
- **Ending it:** close it (`notification.close()`), quietly; or show its tag
  without `ongoing`, which takes it out of the way and pops up in the site's
  conversation as news.
- **Stop**, or swiping it away where Android allows that, closes it, raises
  `notificationclose`, and lets the worker go ten seconds later. Tapping it
  opens the site and raises `notificationclick`, and leaves it up.
- **If the worker stops** anyway — it crashed, or an update replaced it — its
  tasks go with it. So do they if Tenna is closed from the system's settings
  or the phone restarts: a task is a worker doing something, and nothing is
  kept to bring it back.

Android only. On iOS a site's worker runs for the moment a push or a tap
lasts and never otherwise, so `ongoing` is not offered: the notification is an
ordinary one and `'ongoing' in Notification.prototype` is false.

## `share_target` — a place in the OS share menu

An nsite the user has put on their home screen can appear in Android's share
sheet, under its own name and icon, alongside the installed apps. There is
nothing to call and nothing new to declare: it is the standard web app
manifest `share_target` member, exactly as an installed PWA declares it.

```json
{
  "name": "Scrapbook",
  "share_target": {
    "action": "/share",
    "method": "POST",
    "enctype": "multipart/form-data",
    "params": {
      "title": "title",
      "text": "text",
      "url": "url",
      "files": [{ "name": "media", "accept": ["image/*", "video/*"] }]
    }
  }
}
```

Tenna reads the member when it draws the site's tile, and acts on it once the
site is **pinned to the home screen**. A site that is merely open, or merely
on the channel wall, is not offered to the share sheet — the sheet is the
user's, and putting a site in it is the user's decision, made by pinning.

### `method: "GET"`

The site is navigated to its `action` with the params in the query string,
which is all a GET target ever is. Nothing else is involved.

```
/share?title=Hello&url=https%3A%2F%2Fexample.com
```

### `method: "POST"` — needs a service worker

**A POST share is delivered to the site's service worker, and to nothing
else.** A site without one, or whose worker does not answer the navigation,
gets a page saying so, and the share is dropped.

This is not really Tenna's rule. A POST target is delivered as a form
navigation to the action, and answering one takes a server; an nsite is static
content-addressed blobs with no server behind it, so its worker is the only
thing that can. The same is true of any PWA hosted on static files, which is
why the pattern below is the one the spec's own examples use.

```js
self.addEventListener('fetch', (event) => {
  const url = new URL(event.request.url);
  if (event.request.method !== 'POST' || url.pathname !== '/share') return;

  event.respondWith((async () => {
    const form = await event.request.formData();
    await stash({
      title: form.get('title'),
      text: form.get('text'),
      files: form.getAll('media'),
    });
    // Redirect so the share URL isn't left in history, as on the web.
    return Response.redirect('/?shared', 303);
  })());
});
```

Register the worker at a scope that covers the action. A worker that is not
yet installed the first time a share arrives will not see it.

### What arrives

Android has one text extra where the manifest has three fields, so the split
is a judgement, made the way Chrome makes it:

| Field   | Filled from                                                        |
| ------- | ------------------------------------------------------------------ |
| `title` | `Intent.EXTRA_SUBJECT` — often absent.                             |
| `url`   | The shared text, when it is nothing but a link and `url` is declared. |
| `text`  | The shared text otherwise. Stands in for `url` if only `url` exists. |
| files   | Each shared stream, routed to the first field whose `accept` matches its MIME type. |

Files arrive as ordinary `File` objects with the name and type the sender gave
them. Ten files per share, 256 MB each, are the ceilings.

### What the share sheet actually shows

Two ways in, because only one of them is reliable:

- **The site itself**, as a sharing shortcut with its own icon. Whether these
  surface is Android's ranking to decide, not Tenna's — on a share the system
  chooses to render as a flat list of apps, they are simply absent.
- **Tenna**, always. Picking it asks which app to share to, listing every
  pinned site that can take what was shared.

`accept` is honoured exactly when the share is routed, but only approximately
when the sheet is built: the sheet matches on `text/*`, `image/*`, `video/*`,
`audio/*` and `*/*`, with no finer grain available per shortcut. A site that
takes only PNGs will be offered any image and can refuse the rest. This is the
same bargain a PWA makes.

### On iOS

iOS gives an app one entry in the share sheet, not one per site, so **Tenna**
is the entry. Picking it opens Tenna, which asks which app to share to, listing
every site on the wall that can take what was shared — the second of the two
ways in above, and the only one. The fields are filled as on Android: the
subject, when the sending app gave one, is `title`, and a lone link goes to
`url`.

A GET target is opened at its URL, as on Android. A POST one has no service
worker to claim it, since a site on iOS has none (see [On iOS](#on-ios)), so
Tenna runs the site's worker the way a push runs it and dispatches the form to
it as a **`fetch` event**: `event.request` is the POST, `formData()` works,
and `respondWith()` is how it answers. The code above works unchanged. What it
answers with is put in the site's window — a redirect is followed, anything
else is shown at the action. Two things differ:

- The worker is the push one, so `clients.matchAll()` finds no window, a
  message posted to one reaches nobody, and the Cache API it writes to is not
  the page's. **Keep the share in IndexedDB**, which the page and the worker
  share, and read it when the redirect lands.
- It has twenty seconds, as a push does.

Ten files and 100 MB per share are the ceilings.

### Elsewhere

Not on the web, which offers no page a way into the OS share menu, so the
member is read and ignored there.

## `window.ENV` — configuration without a rebuild

The user can set variables on a site under **App info → Environment**, and its
pages read them as `window.ENV`, defined before any of the site's own scripts
run. It is the same object npanel serves a site from a
host's settings, so a site that reads `window.ENV.API_URL` can be pointed
somewhere else on either without a new deploy:

```js
const api = window.ENV?.API_URL ?? 'https://api.example.com';
```

- **Undefined until a variable is set.** A site with none sees no `ENV` at all,
  as it would in any browser, so read it with a fallback.
- Every value is a **string**. Names are letters, digits and `_`, not starting
  with a digit; up to 100 variables, 4096 characters a value.
- It is read **when the site opens**. A change takes effect the next time it
  does.
- It is in **every frame of the site's own origin**, not in a third-party
  iframe it embeds, and not in its service worker.
- It is **this device's**, set by the person using it. Nothing is published.

On all three runtimes: the web, Android and iOS.

## On iOS

Everything under [`window.napp` — notifications](#windownapp--notifications)
works here, and a site writes the same code for it. What is different is
underneath, and two of the differences reach the site.

**A site's service worker is not a service worker.** WebKit exposes
`navigator.serviceWorker` only to documents whose scheme is literally http or
https, and a `WKWebView` reserves both and will not let an app answer for
either — so an nsite, served from a scheme of Tenna's, has none. Tenna stands
one in:

```js
const registration = await navigator.serviceWorker.register('/sw.js');
```

That call is the point. It is the only place the path of the site's worker is
ever said, and Tenna writes it down: when a push arrives, **that file is
fetched out of the site's own manifest and run**, with `registration`,
`clients` and the push events shimmed around it, exactly as the same file runs
on Android. A site that never calls `register()` gets nothing, which is what
happens in a browser too.

It runs at the path it was registered at, so `importScripts`, `import` and
`self.location` resolve as they would in a browser, and as what it was
registered as: `register('/sw.js', { type: 'module' })` starts it as a module,
with its static imports, `import.meta` and top-level `await`. Its `fetch` of
its own site's files is answered out of the manifest, as the page's is, and a
file the site never published is a 404 rather than a network error.

What the stand-in registration is honest about: `showNotification` and
`getNotifications` are real and reach the same tray as everything else, and
`active` reports a worker, because one will run. Inside the worker,
`getNotifications()` lists what is in the shade — including what earlier pushes
put there — `notification.close()` takes one down, `periodicSync` changes the
site's tags as on Android, `clients.openWindow()` moves the window a tap
opened, and `pushManager.getSubscription()` reports `userVisibleOnly: true`
(see [Showing nothing](#showing-nothing-registrationpushmanager)). Everything to do with *talking* to the worker from the page is not
there — no `postMessage`, no `controller`, no `message` event — because the
worker does not exist until a push arrives and the page is long gone by then.
`update()` and `unregister()` resolve without doing anything.

**Tenna does not hold the relays.** iOS will not let an app keep a socket open
in the background, so the subscriptions a site sets are handed to a **push
service**, which watches relays of its own and wakes the phone through APNs
when something matches. Three things follow from that:

- **`search` is ignored.** The service has no index for it. A filter carrying
  one registers as far as the site can tell and will never fire.
- **`relays` is recorded and not honoured.** The service matches against its
  own relays. Name yours anyway — it is what a worker fetches a large event
  with, and what a later service could use.
- **The service sees the filters.** It is told what this device wants to hear
  about; it is not told whose device it is. Requests are signed with a key
  generated once per install and never with the reader's own.

### IndexedDB

On iOS a site's IndexedDB is Tenna's rather than WebKit's, and it is **one
IndexedDB**: the page, its same-origin frames, the workers it starts, and the
service worker the notification extension runs all open the same databases.
WebKit's could not give them that — the extension is another process, with a
store of its own — and it is what lets a worker read what the page wrote: who
the reader is, whom they mute, what has already been shown. It is also what
Lockdown Mode leaves alone; WebKit's IndexedDB is one of the things it takes
away.

It is the standard API and a site uses it unchanged: it passes the
web-platform-tests IndexedDB suite, run inside Tenna on an iPhone, all but one
test that needs the suite's own server and the Proxy below. Keep in mind:

- **A `CryptoKey` is stored as WebKit stores one**, non-extractable keys
  included, and comes back still non-extractable. Tenna makes every key a
  site asks for in a worker of its own, which no site code runs in, keeps a
  copy sealed with AES-GCM under a key held in the Keychain on this device,
  and stores only that copy; the page never holds the key's material. A copy
  that has been altered does not open, and neither does one moved to another
  site. The one key it cannot store is a non-extractable one made in another
  page or worker and passed in by `postMessage`, which it never saw made:
  store keys in the realm that made them.
- **A Proxy of an Array is accepted as a key.** Browsers refuse one; script
  cannot tell it from the array it proxies.
- **An upgrade in another process does not wait.** The extension's worker
  opening a newer version than the page has open finishes its upgrade at once,
  and the page's connection gets `versionchange` and then, if it has not
  closed itself, `close`. Close on `versionchange`, as on the web, and reopen.
- **`durability` is honoured.** A commit always survives the app crashing;
  `'strict'` also waits for it to be on disk, so it survives the phone losing
  power, at the cost of a sync. `'default'` and `'relaxed'` do not wait.
- **A `SharedWorker` has WebKit's IndexedDB**, not the site's.
- **Transactions are best few and full.** Each one costs a round trip to the
  store, about 0.16 ms on an iPhone 15 against WebKit's 0.08, while requests
  inside one stream: ten thousand puts in a transaction take 105 ms here and
  229 in Safari.
- **A transaction its page stops talking to does not hold on.** A readonly
  one idle for two seconds gives back its connection, and is begun again
  where it began if its page carries on — unless its database was upgraded
  or deleted meanwhile, which aborts it. A readwrite one idle for thirty
  seconds is aborted: its page is gone, or frozen, and its database's one
  writer is wanted elsewhere, the notification extension included.

Removing a site from the wall forgets its IndexedDB, with its cookies,
local storage, subscriptions and notifications, as it does on Android.

### The Cache API

WebKit's, and it keeps a site's own URLs: `cache.put('/app.js', response)`,
`cache.add`, `addAll` and the rest take and give back `nsite://` URLs as they
would the site's `https://` ones in a browser. WebKit refuses to key anything
but http and https, so Tenna keeps a site's own URL under a stand-in of the
same host and turns it back on the way out; everybody else's URL is left alone.

Unlike IndexedDB it is **not shared with the notification extension**. The
page and its workers see one cache; the service worker a push wakes has an
empty one of its own that lasts as long as that push. Keep what a push handler
needs in IndexedDB.

### What is smaller here

| | Android | iOS |
| --- | --- | --- |
| deadline for `waitUntil` | 5 minutes | 20 seconds |
| payload | the whole event, always | about 4 KB; a long event arrives as `event_id` and `relays` |
| notifications per push | as many as the worker asks for | as many as the worker asks for, within the twenty seconds |
| an event two sites asked for | each site's worker runs | each site's worker runs, one after the other, within the twenty seconds |
| `notificationclick`, `notificationclose` | raised in the worker | raised in the worker, run by the app; see [Taps](#taps) |
| `icon` | drawn | drawn, as the face beside the notification |
| `image` | drawn | attached, and drawn when the notification is expanded |
| `actions` | drawn, with their `icon` | drawn, without their `icon` |
| `badge`, `vibrate` | drawn / honoured | accepted and ignored |
| the row | a conversation, led by the site's icon | a thread; each notification led by its `icon`, or the site's icon, with Tenna's badged into its corner |
| `self.napp.fetch` | in the worker | in the worker; 4 MB up and 8 MB down in the notification extension |
| IndexedDB | Chromium's, the site's profile, shared by page and worker | Tenna's, shared by the page, its workers and the extension's worker — see [IndexedDB](#indexeddb) |
| Cache API | shared by page and worker | shared by the page and its workers, not the extension's worker — see [The Cache API](#the-cache-api) |
| `napp.fetch` | yes | yes |
| `share_target` | a sharing shortcut per site, and Tenna | Tenna, which asks which site; a POST is a `fetch` event in the push worker |
| `window.nostr`'s `connect`, `getSigner` and `disconnect` | yes | yes |
| `self.nostr` | in the worker | absent: the notification extension cannot put a question to anybody |
| `ongoing` notifications | a [running task](#running-a-task--ongoing-notifications) | an ordinary notification; `'ongoing' in Notification.prototype` is false |

A button's `icon` has nowhere to go: iOS draws an action's icon only from an SF
Symbol or a picture in the app's own bundle. `badge` is the status bar's mark,
and iOS has no status-bar mark per notification.

Two of those are worth writing for rather than around:

**Write for twenty seconds.** A handler that needs longer works on Android and
loses its tail here, which for a notification is the difference between the
real message and "New message". See
[The delivery deadline](#the-delivery-deadline).

**Handle a missing `event`.** A push is four kilobytes and a long note does not
fit, so `payload.event` may be absent and `payload.event_id` and
`payload.relays` are what to fetch it with. See [The payload](#the-payload).

And one to know about rather than handle: everything a push asks for shares the
push's twenty seconds. A worker that shows several notifications, or an event
several sites subscribed to, runs one worker after another inside that budget,
oldest site first; a site whose turn does not come in time hears nothing about
that event.

### Taps

A tap reaches the app rather than the notification extension — iOS starts one
of those only to change a push on its way in. So the app runs the site's
worker itself, the same way, and raises `notificationclick` in it, with
`event.action` and `event.reply` for a button or a reply box, and
`notificationclose` when the notification is swiped away. The worker gets the
twenty seconds a push gets.

A tap on the body opens the site at `data.url` first, as on Android, and the
worker may then move it with `clients.openWindow()` for a minute afterwards:

```js
await registration.showNotification('Alice', {
  body: 'see you there',
  data: { url: `/dm/${npub}` },
});
```

A button or a reply does not bring Tenna to the front: iOS starts it in the
background, the worker answers, and anything it shows is posted. So
`openWindow()` from a button press resolves `null`.

## How a site is served on Android

A site is the top-level document of a WebView of its own, at
`https://<subdomain>.nsite.localhost`. Nothing resolves that name; Chromium
treats any `*.localhost` origin as potentially trustworthy, so the site is a
secure context — `crypto.subtle`, service workers, the lot — and every request
it makes to its own origin is answered from the manifest inside the app.

That WebView is on a **storage profile of its own**, one per site, so a site's
cookies, storage, cache and service workers are its own and nobody else's —
including Tenna's, which keeps the default profile. Without it there is one
store for the whole app, and since `nsite.localhost` is not a public suffix,
any site could write a cookie scoped to it that every sibling would then send
and read. A profile is not a sandbox: every WebView in the app shares one
renderer process whatever profile it is on. See `NsiteProfiles`.

Answering a site's requests takes two clients, because a service worker's
fetches do not belong to any one WebView:

- The site's own WebView client serves the document and everything the
  document asks for.
- A `ServiceWorkerClient` on the site's profile serves everything a worker asks
  for, including the fetch of the worker's own script. That is where the shim
  is appended, and it works with no window open at all — which is what lets a
  notification arrive for a site the user closed.

**What a worker asks Tenna for does not go through either.** It goes over a
`MessagePort`, handed to the worker by whichever document started it and kept
for as long as that worker instance lives. Interception was the only road
before, and it is a poor one: `shouldInterceptRequest` is never given a request
body — the body is not in the data structure Chromium builds, so there is
nothing to reach for — which meant everything a worker wanted to *say* had to
be written out as base64 in a query string, inside Chromium's two-megabyte URL
ceiling, and a large one cut into as many URLs as it took. It is also one-way,
so a signature waiting on a person could not be waited for, and it runs on a
thread every worker in the process shares, so nothing on it could block. A port
carries bytes, speaks in both directions, and lands on a thread of Tenna's own.
See `NappPort`.

A port has to arrive by way of a document, because nothing native can reach
into a worker and only a frame can transfer one. So the wake page sends it with
the push event, a site's own window carries one over at document start, and a
worker that finds itself without one asks for it over the single reserved path
that is left — a bodiless GET, which is the one thing interception is good at.

**If you are working on this app:** that client is a single slot per profile,
and Capacitor claims the default profile's from `Bridge` unless
`android.resolveServiceWorkerRequests` is `false` in `capacitor.config.ts`.
Capacitor's client answers only for `localhost` and returns nothing for
anything else, so with it in place no nsite on the default profile can register
a worker and every notification silently goes nowhere. Leave that flag off:
it is what a WebView too old for profiles — before 114 — still depends on.

A wake page loads on its site's profile, which is where the site's window
registered the worker. A site that subscribed before profiles existed has its
worker in the shared store instead, so a wake page that finds nothing in the
profile rebuilds itself on the default one and delivers there, once, rather
than dropping the event.
