# The Windeye contract

Windeye opens a web page you choose, and lets it use the iPhone or iPad, with the user’s permission for each thing. The page owns all content and settings; the app adds what a web page cannot do by itself.

Making the page with an AI? Give it the address of this text as plain Markdown, `https://windeye.frydstad.com/contract.md`, and ask it to follow it.

This document is everything the page and the app need to agree on. **Contract version: 1.** Requires iOS 26 or iPadOS 26. “The phone” below means the iPhone or iPad the app runs on. An iPad has no Action button, NFC or step counter: `features` is the same on both, so ask `nfc` and `motion` for their `status`, which answers `unavailable` there.

| | What you get | What your page must do |
|---|---|---|
| [Frame](#frame) | Full screen, remembered microphone permission, error page | Nothing |
| [`app`](#app-what-can-this-app-do) | Ask which features the app has, and what the page may use | One call each |
| [`speech`](#speech-speech-to-text-on-the-phone) | Speech to text on the phone | Call it, listen for one event |
| [`scan`](#scan-paper-to-picture-and-text) | Document scanner, with the text read on the phone | One call |
| [`talk`](#talk-the-action-button) | Speak with the Action button, answer on the Lock Screen | Answer two addresses on your server |
| [Location](#location) | `navigator.geolocation` works | Nothing new |
| [Web functions](#works-as-on-the-web) | Files, pictures, downloads, printing, sharing and copying as in Safari | Nothing new |
| [`reminders`](#reminders-planned-on-the-phone) | Reminders that show up with the app closed, without a push server | Send the list. Answer one address to keep it fresh |
| [`calendar`](#calendar-add-an-event) | Add an event to the phone's calendar | One call |
| [`calendar-own`](#a-calendar-of-your-own) | A calendar of your own on the phone, kept the same as your list | Send the list. Answer one address to keep it fresh |
| [`calendar-read`](#calendars-the-user-chooses) | Read the calendars the user chooses on the phone | Three calls. Answer one address to keep your copy fresh |
| [`widgets`](#widgets-filled-by-your-server) | Widgets on the Home Screen and the Lock Screen | Answer two addresses on your server |
| [`actions`](#actions-shortcuts-and-siri) | Your own actions in Shortcuts, Siri and automations | List them, and answer one address |
| [`ask`](#ask-a-question-from-shortcuts) | “Ask the page” in Shortcuts and Siri | Nothing new, if you have `talk` |
| [`codes`](#codes-qr-and-bar-codes) | Read a QR or bar code with the camera | One call |
| [`contacts`](#contacts-pick-one) | The user picks one contact | One call |
| [`photos-add`](#photos-add-save-a-picture) | Save a picture to Photos | One call |
| [`haptics`](#haptics-and-awake) | A small tap the user can feel | One call |
| [`awake`](#haptics-and-awake) | Keep the screen on while a dashboard is shown | One call |
| [`lock`](#lock-face-id) | Lock the page with Face ID, or ask for proof before something sensitive | One call |
| [`zones`](#zones-arriving-and-leaving) | Know when the phone arrives at or leaves a place, with the app closed | One call. Answer one address on your server |
| [`nfc`](#nfc-read-a-tag) | Read an NFC tag, and its serial number | One call |
| [`motion`](#motion-steps-and-what-the-user-is-doing) | Steps today and whether the user walks, cycles or drives | One call |
| [`bluetooth`](#bluetooth-your-own-devices) | Read from and write to Bluetooth devices the user picks, or hear what they broadcast | A few calls, one event |
| [`share`](#share-from-other-apps) | Text, links, pictures and files shared from other apps | Answer one address on your server, or take them with [`local`](#talk-control-center-and-sharing-with-no-server) |
| [Places](#places-the-app-opens) | The app opens the right place on your page | Handle `#…` in the address |

A page that does none of this still works. A page that does all of it still works in an ordinary browser.
The app has a page for developers built in: tap “Try an example”, then More → “Everything the app can do”. It has a button for most calls, so you can try them on your own phone before you write any code.

## The promise

- Nothing described here changes meaning while `contract` is 1: a call does the same thing, and an answer keeps its fields. Otherwise the number goes up.
- A feature can be left out of a later version, for example if it does not work well enough. It is then missing from `features`, and its calls answer `unknown`. A page that checks `features` keeps working.
- New features get a new name in `features`. New fields may appear in answers at any time, so ignore fields you do not know.
- Check `features`, not the version number, to see whether something is available.

## Frame

- **Address:** set in the phone's Settings → Apps → Windeye, or on first start. Use `https`. Plain `http` is allowed for `localhost` and the local network only.
- **Microphone:** `getUserMedia({ audio: true })` works without the page asking every time. Only the top page at the chosen address gets it; frames and other addresses do not. Live camera (`video: true`) is refused; use [`scan`](#scan-paper-to-picture-and-text) or `<input type="file" accept="image/*">`, which also offers the camera.
- **Colour:** `<meta name="theme-color">` is used around the page and remembered for the next start.
- **Edges:** with `viewport-fit=cover` the page covers the whole screen; use `env(safe-area-inset-*)`. Without it, the page starts below the clock and the Dynamic Island.
- **Links:** your own address opens in the app; other addresses, `mailto:` and `tel:` open outside it.
- **Server errors:** a 5xx answer for the page itself is replaced by the app's own error page.
- **Not supported:** push notifications (including web push) and service workers. Downloads open the share sheet (see [Works as on the web](#works-as-on-the-web)). Push would need a server run by the maker of the app; Windeye only ever talks to yours.

## Permissions

There are two layers. **iOS** asks once for the whole app and remembers the answer. **The app** remembers a yes for each page, so a new page does not inherit what the last one was given.
The first time, the iOS question is enough. If the user later changes to another page, the app asks on behalf of that page: “example.com wants to use the microphone.”

| Permission | Asked when your page | What it is for | See the state with |
|---|---|---|---|
| `microphone` | calls `getUserMedia({ audio: true })` or `speech` `start` | Recording on the page, speech to text | `app` `permissions` |
| `camera` | calls `scan` `start` | The document scanner only. Never live video | `scan` `status`, `app` `permissions` |
| `location` | calls `navigator.geolocation` | Position while the page is in front | `app` `permissions` |
| `notifications` | calls `reminders` `allow` | Reminders planned on the phone | `reminders` `status`, `app` `permissions` |
| `calendar` | calls `calendar` `allow` | A calendar of your own. iOS only offers full access to the calendar | `calendar` `status`, `app` `permissions` |
| `photos-add` | calls `photos` `save` | Adding pictures to Photos. The app can never see the user's photos | `app` `permissions` |
| `zones` | calls `zones` `set` | Being told when the phone crosses the edge of a zone. iOS calls it location “Always”; the position itself is never sent | `zones` `status`, `app` `permissions` |
| `motion` | calls `motion` `steps` or `now` | Steps and activity the phone has counted | `motion` `status`, `app` `permissions` |
| `bluetooth` | calls `bluetooth` `pick`, `connect`, `read`, `write`, `notify` or `watch` | Connecting to the devices the user picks in the app's own list | `bluetooth` `status`, `app` `permissions` |
| `calendar-read` | calls `calendar` `choose` | Reading the calendars the user ticks. Same iOS question as above; the ticks are the yes for your page | `app` `permissions` |

- **Ask when the user taps something that needs it, not when the page loads.** Say on the page why you need it first; the text in the iOS question is the app's and is the same for every page.
- A no to the app's own question lasts until the app is restarted. A no to iOS lasts until the user changes it in Settings.
- Three things need no permission, because Apple's own sheet does the work and the page sees only the result: `calendar` `add`, `contacts` `pick` and choosing a photo with `<input type="file">`. (`calendar` `choose` does ask: see [Calendars the user chooses](#calendars-the-user-chooses).)
- `codes` uses the `camera` permission. `haptics`, `awake` and `lock` need none.
- iOS may also ask about the **local network**, the first time the address is on it. That is about reaching the page, not something the page can ask for.
- `talk` records from the Action button. It uses the microphone permission the app already has, and works only for the page that is chosen.

### All of them in one call

Feature `permissions`. `{ part: "app", do: "permissions" }` → `{ microphone: "ready", camera: "ask", location: "ask", notifications: "denied", calendar: "ask", "calendar-read": "ready" }`

| | Means |
|---|---|
| `ready` | Your page may use it now |
| `ask` | The user will get a question when you use it |
| `denied` | Turned off in Settings, or the user said no since the app started |

- **This call never shows a question.** Use it to explain what is on and to point the user to Settings; use the calls in the table above to ask.
- Check again when the page comes back to the front (`visibilitychange`); the user may have been in Settings.
- `calendar-read` is `ready` when the user has ticked at least one calendar for your page.
- New names may be added. Ignore names you do not know.

### What the user sees in Settings

Under Settings → Apps → Windeye, there are two kinds of rows. Your page cannot change any of them, and you do not need to build anything for them. Describe them to your users in your own help text.

**Rows iOS adds by itself**, each one only after the app has asked for it. They apply to the whole app, whichever page is chosen:
Microphone, Camera, Location, Calendars, Photos, Bluetooth, Motion & Fitness, Face ID, Local Network, Notifications, Live Activities, Background App Refresh, Mobile Data, Siri, Search and Language.

- Turning off **Background App Refresh** stops [fetching](#keeping-the-list-fresh); `status` then says `background: false`.
- Turning off **Live Activities** means [`talk`](#talk-the-action-button) cannot record with the app closed: the Action button opens the app at `/#talk` instead.
- **Language** changes the app's own texts (English and Norwegian). It does not change your page or the language for `speech`.

**Rows the app adds:**

| Row | What it does |
|---|---|
| Address | The page the app shows. This is the app's only setting |
| Showing | The host of the page that is chosen now, or “The example”. Read only |
| Allowed | Which permissions this page has a yes for. Read only |
| Reads calendars | How many calendars the user has ticked for this page, and that they are only read. Read only |
| Version | The version of the app, as in `app` `info`. Read only |
| Reset permissions | A switch. When the user turns it on and opens the app, the app asks first, and only then forgets every yes, the [token](#who-is-speaking), reminders, your calendar, the choice of calendars to read, zones, Bluetooth devices and what pages gave the widgets. Every page must ask again |

Everything else belongs on your page: language, sign-in, what is shown, which reminders are on. If you need a setting, build it there.

## Calling the app

```js
const bridge = window.webkit?.messageHandlers?.myframe;     // undefined in an ordinary browser
const answer = await bridge.postMessage({ part: "app", do: "info" });
```

Every call is `{ part, do, … }` and returns a promise. Only the top page at the chosen address may call.
The promise is **rejected** with `unknown` (no such call), `not allowed`, or `invalid` (from `widgets` `put` and `local` `put`). Expected problems, such as no microphone permission, are ordinary answers with `error`.

## `app`: what can this app do?

`{ part: "app", do: "info" }` → `{ contract: 1, version: "1.0", features: ["speech", "talk", "talk-token", "scan", "location", "reminders", "reminders-fetch", "calendar", "calendar-own", "calendar-read", "permissions", "widgets", "actions", "ask", "codes", "awake", "haptics", "contacts", "photos-add", "lock", "share", "widgets-items", "widgets-chart", "widgets-action", "controls", "zones", "nfc", "motion", "corner", "sent", "bluetooth", "zones-notify", "address", "widgets-local", "web-download", "web-print", "bluetooth-watch", "bluetooth-all", "share-files", "widget-large", "reminders-buttons", "reminders-badge", "calendar-repeat", "controls-toggle", "scan-pdf", "scan-text", "codes-multiple", "codes-image", "speech-pause", "contacts-more", "photos-video", "local"], corner: 62 }`

Older versions of the app have a shorter list. That is why you check `features` before using something.

With `corner` in the list, the answer also has `corner`: how round the corners of the screen are, in CSS pixels (for example `62`, or `0` on a screen with square corners). Something that sits `d` pixels in from two edges looks right with `border-radius: calc(corner - d)`; never go below your ordinary radius. A browser cannot tell you this.

`{ part: "app", do: "sent" }` → `{ ok: true }` (feature `sent`). Opens the app's own list of what it has sent and fetched on its own, and where. It also lists what your page got from the phone while open (what kind and how many, never the content) and when the app opened something outside itself, such as a link in Safari (only the site's name). The user also finds it by holding a finger on the app icon. Your page cannot read or change the list. Link to it from your settings; it is how the user checks that everything goes to your server and nowhere else. [The privacy page](https://windeye.frydstad.com/privacy/) says the same in the user's words.

`{ part: "app", do: "address" }` → `{ ok: true }` (feature `address`). Shows the app's screen for choosing which page to show, where the user can type another address or cancel. The page is not told what the user chose; if they change it, the page is simply replaced.

**The example inside the app.** The address screen has “Try an example”: a page the app serves to itself at `http://localhost:47113`, with no server behind it. `/` is a small everyday app that keeps everything on the phone and fills its widgets with `widgets` `put` (see “Widgets from the page”); `/tools` has a card for each part, with a button for most calls. Paths a server would answer give 404 there. That is how a page finds out what needs a server: ask for `/myframe.json`, and hide what cannot work.

`features` says what the app knows about, not whether it is ready on this phone. Use `status` in `speech`, `scan`, `codes` and `lock` for that.

## `speech`: speech to text on the phone

Apple's dictation runs on the phone. The sound is not sent anywhere. iOS asks for the microphone the first time.

Every call takes `lang`, for example `"en-US"` or `"nb-NO"`. The app remembers the last one and uses it for [`talk`](#talk-the-action-button) as well. Without it, the last one is used, or the phone's language.

| `do` | Answer |
|---|---|
| `status` | `{ status }`: `ready`, `missing` (can be downloaded), `downloading` or `unavailable` |
| `download` | `{ status }` when finished. Ask the user first; it can take a while |
| `start` | `{ ok: true }` or `{ error }`: `denied`, `missing`, `downloading`, `unavailable`, `cancelled`, `invalid` or `failed` |
| `stop` | One of `{ text }`, `{ silent: true }` (nothing was said) or `{ wav }` (see below) |
| `cancel` | `{ ok: true }`. Throws the recording away |

While recording, the whole text so far arrives each time it changes. Earlier words may change too, so replace the text instead of adding to it:

```js
window.addEventListener("myframe-speech", e => show(e.detail.text));
await bridge.postMessage({ part: "speech", do: "start", lang: "en-US" });
// later
const { text, silent, wav } = await bridge.postMessage({ part: "speech", do: "stop", lang: "en-US" });
```

- `wav` is the recording (base64, 16-bit mono WAV). You get it when the phone could not write it down, so that nothing said is lost.
- **Show that the microphone is on, and always offer a way to cancel.** Stop after at most 120 seconds; sound after 130 is not kept in `wav`.
- `start` cancels a recording that is already running. Loading a new page cancels too.
- With feature `speech-pause`: `start` with `pause: 2.5` (seconds, 1 to 10) stops by itself when nothing new has been said for that long, after the first words. The result then comes as the event `myframe-speech` with `done: true` and `text`, `silent` or `wav`, as from `stop`. Until something is said it waits, so keep a way to stop or cancel.
- The app stops the recording by itself when the user leaves the app, presses [Talk](#talk-the-action-button) again, and after 130 seconds. The result then comes as the event `myframe-speech` with `done: true`, as above, also when you did not use `pause`. A `stop` after that gives the same result, so a page that does not listen for `done` loses nothing.

## `scan`: paper to picture and text

Apple's document scanner finds the edges, straightens the sheet and takes several pages. The text is read on the phone. The app stores and sends nothing; your page gets the result.

| `do` | Answer |
|---|---|
| `status` | `{ status }`: `ready`, `denied` (turned off in Settings) or `unavailable` (no camera, such as the simulator) |
| `start` | `{ pages, dropped }` when the user is finished, or `{ error }`: `cancelled`, `denied`, `unavailable` or `failed` |
| `text` | Feature `scan-text`: the text in a picture or PDF your page already has. See below |

```js
const { pages, error } = await bridge.postMessage({ part: "scan", do: "start", lang: "en-US" });
if (pages) photo.src = "data:image/jpeg;base64," + pages[0].image;
```

- Each page is `{ image, width, height, text }`. `image` is a JPEG (base64), at most 6 megapixels, without location or camera details.
- `text` has one line per line on the paper, with things at the same height joined by a space. It is empty when nothing could be read. Expect mistakes, and let the user check anything important.
- `lang` works as in `speech`. At most 20 pages are returned; `dropped` is how many were left out.
- With feature `scan-pdf`: with `pdf: true` the answer also has `pdf`, all the pages as one PDF (base64), A4 wide. Good for archiving; the text is still in `pages`.
- Call `start` when the user taps something. It cancels a recording that is running. **Show the result before you send it anywhere.**

**Reading a picture or PDF you already have** (feature `scan-text`). No camera and no permission; the phone reads it and keeps nothing.

```js
const { text } = await bridge.postMessage({ part: "scan", do: "text", image: jpegBase64, lang: "en-US" });
const { pages, dropped } = await bridge.postMessage({ part: "scan", do: "text", pdf: pdfBase64 });
```

- Send either `image` (JPEG, PNG or HEIC, base64) or `pdf` (base64), under 22 MB. A picture gives `{ text }`; a PDF gives `{ pages: [{ text }], dropped }`, at most 20 pages.
- A PDF made on a computer has its text in the file, and you get that. A scanned page is read like a picture.
- `text` is laid out as with `start`. Errors: `invalid` (not a picture or PDF the phone can open) and `locked` (a PDF with a password).

## `talk`: the Action button

The user chooses “Talk” (“Snakk” on a Norwegian phone) under Settings → Action Button → Controls, or adds it to Control Center. They can then speak without opening the app.
The app writes down the words until the user presses again or taps Done (pauses do not stop it, so they can think while they talk; it stops by itself after about two minutes), sends the text to your server and shows the answer in the Dynamic Island and on the Lock Screen.

Your server answers two addresses, at the root of the chosen address:

**`POST /myframe/talk`** with `{ "text": "…", "key": "…" }` → `{ "id": "…", "path": "/#message-12" }`

- `key` is unique for each message. **If the same key arrives again, store nothing and give the same answer.** The app resends when it did not hear back.
- `id` may use letters, digits, `-` and `_`, or be a whole number. `path` is the place on your page that opens when the user taps the answer. It must start with `/`.
- Answer within 12 seconds. Do the slow work afterwards.

**`GET /myframe/talk/<id>`** → `{ "done": true, "error": false, "answer": "…", "proposals": ["New: milk"] }`

- Only `done` is required. Until it is true, the app asks again. Wait up to 20 seconds before answering `done: false`; otherwise the app asks again immediately.
- `answer` is plain text, at most 600 characters shown. `proposals` are short lines, at most 8, each cut at 120 characters. With proposals, the Lock Screen shows those instead of the answer, and a button that opens `path`.
- **The app never approves or changes anything.** The user approves on your page.

| Your server answers the `POST` with | The app |
|---|---|
| 200 | Waits for the answer |
| 404, 405, 501 | Says the page does not support this. The text is not kept |
| 401 | Asks the user to open the app and sign in. Keeps the text |
| Other 4xx | Says the message was refused. The text is not kept |
| 5xx, or no contact | Keeps the text on the phone and sends it the next time the app opens |

- iOS gives the app about 25 seconds after the microphone is off. A later answer is not shown, only a note that it is in the app. Make sure `path` shows it.
- On a locked phone the user must unlock to see the answer.
- If the app is already in front, Live Activities are turned off, or iOS refuses to record in the background, the app opens **`/#talk`**. Start a recording on the page there, visibly. When the user presses Talk again, the same button should stop it. If you record with [`speech`](#speech-speech-to-text-on-the-phone), the app stops that recording and gives you the result as the `myframe-speech` event with `done: true`. If you record yourself (`getUserMedia`), the app opens `/#talk` again: treat that as Done.
- **Signing in:** these two requests carry no cookies. Use a [token](#who-is-speaking), or keep the server on a private network such as Tailscale. Without either, anyone who can reach the addresses can use them. Use ids that cannot be guessed.

### Who is speaking?

The sign-in on your page does not follow `talk`, because the page is not open. Instead, give the app a token while the user is signed in (feature `talk-token`):

| `do` | Answer |
|---|---|
| `connect` with `token` | `{ ok: true }`, or `{ error: "invalid" }`: use 8 to 4096 visible ASCII characters, no spaces |
| `status` | `{ connected: true }` or `{ connected: false }` |
| `disconnect` | `{ ok: true }`. Also deletes messages that were not sent yet |

```js
await bridge.postMessage({ part: "talk", do: "connect", token });      // after signing in
await bridge.postMessage({ part: "talk", do: "disconnect" });          // when signing out
```

- **Where the token goes.** The app sends `Authorization: Bearer <token>` with every request it makes on its own to your page's address: `/myframe.json` and everything under `/myframe/` (talk, reminders, calendars, widgets, actions, switches, sharing, zones). Never with anything else, and never along with a redirect to another address. The token is kept in the phone's keychain.
- **Make a separate token for this**, long and random, that your server accepts only for `/myframe.json` and `/myframe/…`, and nothing else. Store it hashed, and delete it on the server when the user signs out.
- Answer **401** when the token is missing or no longer valid. The app keeps the text, tells the user to sign in, and sends it after the next `connect` or the next time it opens. When a session has run out, show your sign-in and call `connect` again; do not call `disconnect`, which deletes the waiting text.
- Check on the `GET` too that the message belongs to the one asking.

## Location

Use the ordinary web functions, `navigator.geolocation.getCurrentPosition` and `watchPosition`. The same code works in a browser.

- The user chooses once, while using the app, or never, and whether the position is exact. Always have a way to go on without it, such as choosing a city.
- It works only while the page is in front. The app does not follow anyone in the background. For a map of friends, store the last known position and show how old it is.
- On iOS 26, iOS asks a second time for the page itself, and may ask again later. From iOS 27 there is one question.
- On iOS 26 the app cannot see the second answer, so `app` `permissions` may say `location: "ask"` after the user said yes. Trust what `getCurrentPosition` answers.

## Works as on the web

Ordinary web functions that work in the app with no call to it. Use them; the same code works in Safari. “Everything the app can do” in the app's example has a button for each.

| You write | In the app |
|---|---|
| `<input type="file" accept="image/*">` | Apple's menu: photo library, take a photo, or a file. Add `capture` to go straight to the camera. No permission question for the library |
| `<input type="file">` | The same menu, with files from the Files app and iCloud Drive |
| `<a href download>`, a `blob:` link, or `Content-Disposition: attachment` | The share sheet, where the user can save the file in Files or send it on (feature `web-download`) |
| `window.print()` | With feature `web-print`: Apple's print sheet with the page as it is shown. Use print CSS as in a browser |
| `navigator.share({ title, text, url, files })` | Apple's share sheet |
| `navigator.clipboard.writeText()` | Copies. Reading the clipboard asks the user, as in Safari |
| `speechSynthesis.speak()` | Reads text aloud with the phone's voices |
| A link to another site | Opens in the browser (usually Safari). `mailto:`, `tel:`, `sms:`, `facetime:` and `maps:` open their apps |
| `localStorage`, `IndexedDB`, cookies | Kept by the app, per page, as in a browser |
| `navigator.wakeLock` | Works while the app is in front. [`awake`](#haptics-and-awake) does the same |
| `getUserMedia({ audio: true })` | The microphone, with the app's own question as for [`speech`](#speech-speech-to-text-on-the-phone) |

**Not in the app,** because WebKit does not give it to an app's web view, or because it would need a server run by the maker of the app. Use the call to the right instead:

| On the web | Here |
|---|---|
| Service workers, and the page working with no network | Not available. The page must be reachable to open; widgets and reminders work without it |
| Web notifications and push | [`reminders`](#reminders-planned-on-the-phone), and `notify` in [`zones`](#zones-arriving-and-leaving) |
| `navigator.setAppBadge()` | Not available |
| `navigator.vibrate()` | [`haptics`](#haptics-and-awake) |
| `getUserMedia({ video: true })` | Refused. Use `<input type="file" capture>`, [`codes`](#codes-qr-and-bar-codes) or [`scan`](#scan-paper-to-picture-and-text) |
| Web speech recognition | Use [`speech`](#speech-speech-to-text-on-the-phone), which runs on the phone and keeps the recording if the text fails |
| Web Bluetooth, Web NFC | [`bluetooth`](#bluetooth-your-own-devices), [`nfc`](#nfc-read-a-tag) |
| Installing the page as a web app | Not needed: the app is the installed page |

## `reminders`: planned on the phone

The phone shows them at the right time, also when the app is closed and without a network. For things nobody knows in advance, see [fetching](#keeping-the-list-fresh) below. It is not instant, so it does not suit chat.

| `do` | Answer |
|---|---|
| `status` | `{ status, background }`: `ready`, `ask` (not asked yet) or `denied`. With fetching also `fetched`, see below |
| `allow` | `{ status }` after asking the user. Call it when the user turns reminders on |
| `set` with `items`, and `fetch` if you want | `{ scheduled, dropped }`, or `{ error }`: `ask`, `denied` or `invalid` |
| `badge` with `count` (feature `reminders-badge`) | `{ ok: true, shown }`, or `{ error }`: `ask`, `denied` or `invalid`. `count` 0 removes the number on the app icon |

```js
await bridge.postMessage({ part: "reminders", do: "set", items: [
  { id: "meetup-12", title: "Dinner in one hour", body: "Casa Lola, 19:00", at: new Date(2026, 11, 20, 18).getTime(), path: "/meetups/12" }
] });
```

- **`set` replaces the whole list.** Send everything that is coming each time the page opens or something changes; send `[]` to remove all, for example when signing out.
- `id`, `title` and `at` (milliseconds, as from `getTime()`) are required, and each `id` only once in the list. `path` opens when the user taps it. At most 120 characters in `title` and 300 in `body` are shown.
- Times in the past are skipped. The 60 nearest are kept. `dropped` counts both. With `invalid`, nothing was changed.
- **Buttons** (feature `reminders-buttons`): `buttons: [{ id: "done", label: "Done" }]`, at most 2, and `snooze: 10` (minutes, 1 to 1440) on an item. They show when the user holds the notification. Snooze is handled on the phone, and nothing is sent. A button sends `POST /myframe/reminder` with `{ "key": "…", "id": "<the reminder's id>", "button": "done" }` right away, also when your page is closed; answer `200` (`key` is new for each tap, so the same tap arriving twice can be seen). The next time your page is in front, it also gets the event `myframe-reminder` with `detail: { id, button }`, so a page without a server, or one that missed the request, still learns of it. A `label` is at most 24 characters, an `id` at most 64.
- **The badge** is the number on the app icon. iOS asks for it together with notifications. It can be turned off in Settings → Notifications → Windeye. `shown` says whether it is visible. With fetching, add `"badge": 3` to the answer below to change it without opening the page.
- The text may show on a locked screen. Something changed on another device is not known here until the page opens or the app has fetched the list.

### Keeping the list fresh

Feature `reminders-fetch`. Add `fetch: true` to `set`, and the app asks your server for the list by itself, without opening the page. A `set` without it turns this off again.

**`GET /myframe/reminders`** → `{ "items": […], "news": [{ "id": "invite-7", "title": "New invitation", "body": "Dinner on Friday", "path": "/meetups/7" }] }`

- `items` is the same list as in `set`, with the same rules, and replaces everything. It is required; send `[]` when there is nothing.
- `badge` is optional: the number on the app icon, as `badge` above.
- `news` is optional: things that happened since last time. They are shown at once, at most five per fetch, and each `id` only once. Leave out what the user has already seen on your page.
- The app fetches a couple of seconds after the user leaves it, and whenever iOS wakes it. **iOS decides when that is.** It may be every half hour or once a day, hours apart is normal, and it may stop if the user swipes the app away. Never promise the user a time.
- It also fetches right after an [action or a switch](#controls-a-button-in-control-center) run from Control Center, a widget or Shortcuts is answered with `200`. Reminders no longer in the list are then removed at once, and the badge is set; new ones are planned the next time the app is opened or woken. So a switch that pauses your reminders stops them at once.
- No contact, or any answer but 200 with a valid list under 1 MB: what is already planned stays.
- The request carries no cookies, only the [token](#who-is-speaking) if you gave one. Answer **401** when it is missing or wrong. Answer within 15 seconds.
- `status` gives `background` (`false` when the user has turned off Background App Refresh), and with fetching also `fetched` (when iOS last woke the app and it worked, in milliseconds; missing until then).

## `calendar`: add an event

Opens Apple's own event sheet, already filled in. The user picks the calendar, changes what they like, and taps Add. No permission is needed, and neither the page nor the app can see the calendar.

| `do` | Answer |
|---|---|
| `add` | `{ added: true }`, or `{ error }`: `cancelled`, `invalid` or `failed` |

```js
const r = await bridge.postMessage({ part: "calendar", do: "add", title: "Dinner at Casa Lola",
  start: new Date(2026, 11, 20, 19).getTime(), place: "Calle Mayor 1", url: "https://example.com/meetups/12" });
if (r.added) button.textContent = "In your calendar";
```

- `title` and `start` (milliseconds) are required. `end` is one hour later if left out. With `allDay: true`, `start` and `end` are the first and last day, and `end` may be left out.
- `place`, `notes` and `url` (`https` or `http`) are optional.
- With feature `calendar-repeat`:
  - `alerts: [30, 1440]`: at most 2, in minutes before the start (0 is when it starts). For an all-day event they count from midnight at its start, so `-540` is 09:00 that day.
  - `repeat: { every: "week", interval: 2, count: 10 }`: `every` is `day`, `week`, `month` or `year`; `interval` 1 to 99 (default 1); end with `count` (1 to 999) or `until` (milliseconds), or neither to go on.
  - The user sees both in the sheet and can change them. An older app ignores the fields.
- **The event is a copy.** If something changes on your page afterwards, the user must change it in the calendar. The page cannot find, move or delete it later, and adding twice gives two events.
- Call it when the user taps something. It cancels a recording that is running. One event at a time; wait for the answer before the next.

### A calendar of your own

Feature `calendar-own`. The app makes one calendar for your page and keeps it the same as the list you send. Use it when events should move and disappear by themselves.

iOS has no permission for "only my own events", so the user must allow full access to the calendar. The app touches only what it put in this calendar itself, and tells your page nothing about the rest unless the user [chooses to](#calendars-the-user-chooses). Prefer `add` when a single event is enough.

| `do` | Answer |
|---|---|
| `status` | `{ status, background }`: `ready`, `ask` or `denied`. Also `fetched`, as for [reminders](#keeping-the-list-fresh) |
| `allow` | `{ status }` after asking the user. Call it when the user turns the calendar on |
| `set` with `events`, and `name`, `color`, `fetch` if you want | `{ events, dropped }`, or `{ error }`: `ask`, `denied`, `invalid` or `failed` |
| `remove` | `{ ok: true }` or `{ error: "failed" }`. Call it when the user turns the calendar off or signs out |

```js
await bridge.postMessage({ part: "calendar", do: "set", name: "Meetups", color: "#ff9500", events: [
  { title: "Dinner", start: new Date(2026, 11, 20, 19).getTime(), place: "Casa Lola", path: "/meetups/12" }
] });
```

- **`set` replaces the whole list**, at most 500 events (more gives `invalid`). Events that are unchanged are left alone. Send `[]` to empty the calendar, and `remove` to take it away.
- Each event has the same fields as in `add`, `alerts` included, but no `repeat` (send each time as its own event; a `repeat` gives `invalid`), and `path` instead of `url`: the place on your page it belongs to. It must start with `/`. The calendar shows it as a link, which opens in the browser.
- **One way only.** If the user changes one of your events in the calendar, the next `set` puts it back. Tell them to make changes on your page. Events the user adds to the calendar themselves are left alone, and then `remove` leaves the calendar too.
- `name` and `color` are used when the calendar is made. The user may change both afterwards. If the user deletes the calendar, the next `set` makes it again.
- It is kept in iCloud if the user has that, and then shows on their other devices and is stored by Apple. Otherwise it stays on the phone. Deleting Windeye does not delete it; `remove` (or the user turning it off on your page) does. It is never put in another account; without either, `set` answers `failed`.
- Events more than a year back or three years ahead are skipped and counted in `dropped`. The calendar alerts only for events you give `alerts`; for notifications with buttons, use [`reminders`](#reminders-planned-on-the-phone).
- If the user changes to another page, the calendar is removed.

**`GET /myframe/calendar`** → `{ "events": […] }`. Add `fetch: true` to `set`, and the app asks your server for the list by itself. When it does so, the token and what happens without contact are the same as for [reminders](#keeping-the-list-fresh). A `set` without it turns this off again.

### Calendars the user chooses

Feature `calendar-read`. Show the user's own calendars on your page, without asking for secret links. The user ticks them in Apple's list, inside the app. **Your page learns only about those**, not that others exist. Reading only: nothing in them can be changed.

| `do` | Answer |
|---|---|
| `choose` | `{ calendars }`, or `{ error }`: `cancelled`, `denied` or `failed`. An empty list means the user wants to share nothing |
| `read` with `back`, `ahead` and `send` if you want | `{ calendars, events, dropped, from, to, at }`, or `{ error }`: `ask` (nothing chosen yet), `denied`, `invalid` or `failed` |
| `forget` | `{ ok: true }`. Forgets the choice and stops sending. Call it when the user signs out |

```js
const { calendars } = await bridge.postMessage({ part: "calendar", do: "choose" });        // when the user taps something
const r = await bridge.postMessage({ part: "calendar", do: "read", back: 30, ahead: 90 });
if (!r.error) for (const e of r.events) show(e.title, new Date(e.start));
```

- `back` and `ahead` are days from today, 0 to 400. Without them, 30 and 90. At most 3000 events are returned, the earliest first; `dropped` is how many were left out.
- A calendar is `{ id, name, account, color }`. An event is `{ id, calendar, title, place, start, end, allDay }`, where `calendar` is the `id` of its calendar and times are milliseconds. Repeating events come once for each time.
- With `allDay: true` there is also `firstDay` and `lastDay` (`"2026-12-24"`). Use those rather than `start` and `end`, so the day is right in every time zone.
- Cancelled events and those the user has declined are left out. **Notes, guests and links are never included**, since they may hold meeting codes and other people's addresses.
- The calendar you made with `set` is left out, even if the user ticks it.
- **Calendars the user does not own** are in the list too: subscriptions, shared calendars, birthdays and holidays. The user adds a subscription in the Calendar app; after that it can be ticked like any other. The app cannot add one.
- iOS asks for full access to the calendar the first time, as for [a calendar of your own](#a-calendar-of-your-own). **Be honest about it:** iOS has no "read only", so the app really has full access. The app says so above the list and in Settings, together with what it uses the access for. Say the same on your page; do not call it read-only access. With `failed`, none of the chosen calendars were found. Keep what you had.
- `read` again when the page comes back to the front. It does not tell you about changes by itself.

**`POST /myframe/events`** with the same object as `read` answers → 200. Add `send: true` to `read`, and the app sends this to your server by itself, a couple of seconds after the user leaves it and whenever iOS wakes it. `send: false` turns it off; without `send`, nothing changes.

- The first copy you send yourself, from the page. The app only sends later ones.
- Each one **replaces everything** you had. Compare `at` (when it was read), and ignore one that is older than what you have.
- The size may be up to about 1 MB. The [token](#who-is-speaking) is as for reminders. If it does not arrive, the app does not repeat it until the next time, so show the user how old your copy is.
- **The copy on your server is yours to look after.** Say where it is kept, and delete it when `choose` gives an empty list, when `read` answers `ask`, and when the user signs out. If the user changes to another page, the app forgets the choice but cannot delete your copy.

## What your page offers outside the page

Widgets and Shortcuts work while your page is closed, so the app asks your server. One file says what there is:

**`GET /myframe.json`** → `{ "widgets": [{ "id": "today", "name": "Today" }], "actions": [{ "id": "lights-off", "name": "Lights off" }] }`

- Both lists are optional. Without the file, the app is only the frame.
- `id` may use letters, digits, `-` and `_`, at most 64. `name` is what the user sees when choosing; at most 60 characters are shown. At most 20 widgets and 50 actions are used.
- The list may differ from person to person. The request carries no cookies, only the [token](#who-is-speaking) if you gave one; answer **401** when it is missing or wrong.
- The app asks when the user chooses, and iOS may have it ask again when it shows the widget's or shortcut's settings. Answer quickly. Keep an `id` stable: the user's widget and shortcuts remember it.
- **The file can only fill what the app already draws.** It cannot add new kinds of widgets or new abilities to the app.

## `widgets`: filled by your server

A widget cannot show a web page; iOS requires the app to draw it. So the app draws a few fixed layouts, and your server fills them with a title, one large value and some lines.
The user adds the Windeye widget “From your page” and chooses which of yours it shows. Sizes: small, medium and (feature `widget-large`) large on the Home Screen, and the three on the Lock Screen.

**`GET /myframe/widget/<id>`** → `{ "title": "Today", "value": 3, "unit": "tasks", "lines": ["09:00 Dentist", "Buy milk"], "path": "/#today", "refresh": 30 }`

| Field | |
|---|---|
| `title` | Small heading. The `name` from the list is used without it. At most 40 characters |
| `value` | The large one: a number or a short text, at most 12 characters. Leave it out, and the lines get the room |
| `unit` | Small text after the value, at most 20 characters |
| `lines` | Up to 12 lines of at most 80 characters. How many are shown depends on the size: one to five, and up to twelve in the large one |
| `path` | The place on your page that opens when the user taps the widget. It must start with `/` |
| `refresh` | Minutes until you would like to be asked again, 15 to 1440. 30 without it |
| `private` | `true` hides the content while the phone is locked |

- Send at least one of `title`, `value`, `lines`, `items` and `chart`. Plain text only: no pictures, colours or markup. The background is your page's `theme-color`.
- **iOS decides when the widget is refreshed.** `refresh` is a wish. A widget that is looked at often gets more; expect anything from a quarter of an hour to several hours. Never show something as “now” without a time if it matters.
- When something has changed and your page is open, say so: `{ part: "widgets", do: "reload" }` → `{ ok: true }`. Usually the widgets are fetched again at once.
- 401: the widget asks the user to open the app and sign in. 404: it says the content is gone. No contact: it shows what it had, with the time it is from.
- Answer within 15 seconds. The widget's process is small and short-lived; do the slow work before you are asked.
- Everything in a widget can be read by anyone who sees the screen. Use `private` for anything you would not show on a locked phone.

### More layouts: `items`, `chart` and `action`

Three optional fields in the same answer. An older app ignores them, so keep sending `lines` as well if the widget should make sense there. `features` in [`app` `info`](#app-what-can-this-app-do) has `widgets-items`, `widgets-chart` and `widgets-action` when the app knows them.

```json
{ "title": "Today", "value": 2, "unit": "tasks",
  "items": [{ "id": "t1", "text": "09:00 Dentist", "done": false }, { "id": "t2", "text": "Buy milk", "done": true }, { "text": "Overdue: 1" }],
  "chart": { "values": [3, 5, 2, 8, 6, 4, 7], "kind": "bars" },
  "action": { "id": "lights-off", "label": "Lights off" } }
```

| Field | |
|---|---|
| `items` | Up to 12 of `{ id, text, done }`, shown **instead of** `lines`. `text` is at most 80 characters. An item with an `id` (at most 64 characters) gets a ring the user can tap on the Home Screen; one without is a plain line. `done` draws it ticked and struck through |
| `chart` | `{ values, kind }`: up to 60 numbers, oldest first, and `kind` `"line"` (default) or `"bars"`. Only the shape is drawn, with no axes or numbers, so say what it is in `title`, `value` and `unit`. Bars start at zero; a line is scaled between its lowest and highest value. In the small widget the chart takes the place of the lines. Not drawn on the Lock Screen |
| `action` | `{ id, label }`: a button on the Home Screen sizes that runs [`POST /myframe/action/<id>`](#actions-shortcuts-and-siri), exactly as the shortcut does, without `input`. `label` is at most 24 characters. The action need not be in your list |

**A tap on a ring** sends `POST /myframe/widget/<id>/item` with `{ "key": "…", "item": "t1", "done": true }`. `done` is the state the user wants. Do it and answer 200; what you answer is not read. The widget then fetches `GET /myframe/widget/<id>` again and draws what you say, so the ring changes only when your server has changed it.

- `key` is unique for each tap. The same tap may arrive twice; setting an item that is already `done` to `done` again must change nothing.
- Keep ticked items in the answer for a while (with `done: true`), so a tap by mistake can be undone the same way.
- A tap on a ring or on the button does not open the app. The rest of the widget still opens `path`.
- The answer to an `action` is not shown in a widget. Let the next `GET` show what happened.
- Rings and the button are on the Home Screen sizes only. The Lock Screen shows `items` as plain text.
- Anyone who can see the Home Screen of an unlocked phone can tap. Use this for things that are harmless to do twice or by mistake.

### Widgets from the page: no server needed

Feature `widgets-local`. A page that keeps its data on the phone, or has no server at all, can hand the widget content to the app while the page is open. The app keeps it on the phone and the widgets read it from there.

`{ part: "widgets", do: "put", list: [{ id: "today", name: "Today" }], content: { today: { title: "Today", items: [{ id: "t1", text: "09:00 Dentist", done: false }], path: "/" } } }` → `{ ok: true, count: 1 }`

- `list` is what the user chooses between, as `widgets` in `/myframe.json`. `content` has one entry per `id`, with the same fields as an answer from `GET /myframe/widget/<id>`, including `items` and `chart`.
- At most 20 widgets are kept; more are left out, and `count` says how many were taken. Each one's content may be at most 16 KB as JSON. A missing `name` or `content`, an invalid `id`, content that is too large, or content that is not plain JSON (a `Date`, `NaN` or `Infinity`) rejects the promise with `invalid`, and nothing is changed.
- Each `put` replaces everything the page gave before. Call it whenever what the widgets show has changed, and when the page opens.
- **From the first `put`, your server is no longer asked for widgets**: neither the `widgets` in `/myframe.json` nor `/myframe/widget/<id>`. `/myframe.json` is still asked for the `actions`, which controls use too. `{ part: "widgets", do: "clear" }` → `{ ok: true }` removes what the page gave and hands the widgets back to the server.
- The content cannot change while the page is closed, so do not put anything in it that goes stale within the day without saying when it is from.
- **Ticking in the widget.** A tap on a ring changes the copy on the phone at once, and is remembered. Fetch the taps when the page opens and when it becomes visible again: `{ part: "widgets", do: "taps" }` → `{ taps: [{ widget: "today", item: "t1", done: true, time: "2026-12-19T18:46:14Z" }] }`. They are handed over once, oldest first, and at most the 100 latest are kept. Apply them to your own data and call `put` again.
- `action` in a widget goes to your server (`POST /myframe/action/<id>`), or, on a page without one, to an action you gave with [`local`](#talk-control-center-and-sharing-with-no-server).
- Everything stays on the phone, per origin, and “Reset permissions” removes it.

The everyday app in “Try an example” is such a page.

### Talk, Control Center and sharing with no server

Feature `local`. The same idea as `widgets-local`, for the rest of what works while your page is closed: [`talk`](#talk-the-action-button) (the Action button and “Ask the Page”), [actions](#actions-shortcuts-and-siri) and [switches](#a-switch) in Control Center and Shortcuts, and [sharing](#share-from-other-apps) from other apps. The page tells the app what it offers while it is open. The app answers by itself, keeps what happened on the phone, and hands it to the page the next time it opens.

`{ part: "local", do: "put", actions: [{ id: "lights", name: "Hall light", toggle: true, on: false, icon: "light" }, { id: "inbox", name: "Add to Inbox", answer: "Added." }], talk: { answer: "Saved. Open the app to see it.", path: "/#inbox" }, share: { answer: "Saved." } }` → `{ ok: true }`

- `actions` are as in `/myframe.json`, at most 20. A switch (`toggle: true`) has its state in `on`; the app changes it when the user flips it, so `put` it again when it changes on the page. `answer` (at most 300 characters) is what Shortcuts and Siri say; without it, “Done.”
- A switch that pauses your reminders can say so with `pauses: "reminders"`. When the user turns it off from Control Center, a widget or Shortcuts, the app removes the reminders it has planned for your page at once, since it cannot ask a server for a new list. When it is turned on again, give the app your list the next time the page opens, as usual with [`reminders` `set`](#reminders-planned-on-the-phone).
- `talk` and `share` are optional: leave one out, and the app does not take it. `answer` is what the user sees on the Lock Screen or in the share sheet; `path` is where a tap on the answer opens the page.
- Each `put` replaces what the page gave before. **From then on, your server is not asked for what you gave**: with `actions`, not for the actions in `/myframe.json` or `/myframe/action/<id>`; with `talk`, not for `/myframe/talk`; with `share`, not for `share` in `/myframe.json` or `/myframe/share`. What you leave out is still asked of your server, if there is one. `{ part: "local", do: "clear" }` → `{ ok: true }` hands all of it back to the server.
- **What happened.** `{ part: "local", do: "take" }` → `{ events: [{ kind: "talk", text: "Buy milk", key: "…", time: "2026-12-20T09:14:02Z" }, { kind: "action", id: "lights", on: true, time: "…" }, { kind: "share", title: "…", text: "…", url: "https://…", time: "…" }] }`. An action run from Shortcuts with text has it in `input`. Events are handed over once, oldest first, and at most the 50 latest are kept. Call `take` when the page opens and when it becomes visible again; the app also sends the event `myframe-local` on `window` when something is waiting.
- “Talk” has no one to think about what was said: the text is kept as it is, and the answer is the one you gave. Sharing takes the title, text and link; pictures and files need a server, and the user is told so before sending.
- Everything stays on the phone, per origin, and “Reset permissions” removes it. Nothing is sent anywhere.

The everyday app in “Try an example” is such a page: what you say, flip or share ends up in its Inbox.

## `controls`: a button in Control Center

The app has a control called “Run Action” (“Kjør handling” on a Norwegian phone). The user adds it in Control Center, on the Lock Screen or on the Action button, and picks one of the [`actions`](#actions-shortcuts-and-siri) in your list. A tap sends `POST /myframe/action/<id>` with `{ "key": "…" }` and no `input`, without opening the app. The control shows the action's `name`; the answer is not shown.

There is nothing new for your server to do: if it has `actions`, they can be chosen here. `features` has `controls`. iOS asks the user to unlock the phone first when the control is used from the Lock Screen.

### A switch

Feature `controls-toggle`. For something that is on or off, such as a light or a holiday mode, mark the action with `"toggle": true` in `/myframe.json`: `{ "id": "porch", "name": "Porch light", "toggle": true }`. The app then has a second control, “Switch” (“Bryter”), where the user picks one of those.

- **`GET /myframe/action/<id>`** → `{ "on": true }`. iOS asks when the control is shown. Answer within 10 seconds; with no answer, the last known state is shown.
- **`POST /myframe/action/<id>`** with `{ "key": "…", "on": false }` → `{ "on": false }` when the user flips it. `on` in the answer is optional, and says what it became. Answer as for actions, with the same `key` rule.
- The state is your server's. If it changes elsewhere, call `{ part: "controls", do: "reload" }` from your page (→ `{ ok: true }`), and iOS asks again.
- The same action may still be run as a shortcut, with no `on`. An older app ignores `toggle` and shows it as a plain action.
- **The icon** (`"icon"` next to `"toggle"`): one of `light`, `plug`, `heat`, `fan`, `lock`, `door`, `blinds`, `alarm`, `bell`, `away`, `sleep`, `charge`, `water`, `sound` and `power`. Each has one picture for on and one for off: `lock` is locked when on, `door` is open when on, and `blinds` are drawn (closed) when on. `charge` and `power` are drawn in the app's square. With no icon or a name the app does not know, the control shows the app's square when on, and the same square with a pause sign where a notification count would be when off. The names are the app's, not Apple's symbol names, and none is ever removed; new ones may come. The app remembers the icons and looks at `/myframe.json` again at most once an hour, so a new icon can take that long to show.

## `actions`: Shortcuts and Siri

The app has a shortcut called “Run Action” (“Kjør handling” on a Norwegian phone). The user picks one of the actions you list in [`/myframe.json`](#what-your-page-offers-outside-the-page), and can then run it from the Shortcuts app, Siri, the Home Screen, or an automation such as “when I come home”.

**`POST /myframe/action/<id>`** with `{ "key": "…", "input": "…" }` → `{ "answer": "The lights are off." }`

- `key` is unique for each run. **If the same key arrives again, do nothing and give the same answer.**
- `input` is there only when the user's shortcut gives the action a text, at most 4000 characters.
- `answer` is optional plain text, at most 600 characters. It is shown or spoken, and handed on to the next step in the user's shortcut.
- Answer within 25 seconds. iOS stops a shortcut that takes longer.
- 401, 404 and other errors work as for [`talk`](#talk-the-action-button), but nothing is kept and sent later: the user sees that it failed.
- **Here your server may change things.** The user chose the action and ran it, which is the approval. Still, make each action do one clear thing that its `name` says, and keep anything that cannot be undone on your page.

## `ask`: a question from Shortcuts

The app has a second shortcut, “Ask the Page” (“Spør siden” on a Norwegian phone), which can also be started by asking Siri. It sends a text to [`POST /myframe/talk`](#talk-the-action-button) and waits for the answer from `GET /myframe/talk/<id>`, exactly as the Action button does. If your page answers those two, this works with nothing new.

- The answer comes back as text to the shortcut. With `proposals`, they are listed after the answer, with a note to approve them in the app. Nothing is approved from here.
- The app waits about 25 seconds. A later answer is on your page, at the `path` you gave.

## `codes`: QR and bar codes

The camera opens full screen and closes at the first code it reads. Nothing is stored; your page gets the text in the code.

| `do` | Answer |
|---|---|
| `status` | `{ status }`: `ready`, `denied` or `unavailable` (no camera, such as the simulator) |
| `scan` | `{ text, type }`, or `{ error }`: `cancelled`, `denied`, `unavailable` or `failed` |
| `scan` with `multiple: true` (feature `codes-multiple`) | `{ codes: [{ text, type }] }` when the user taps Done, or `{ error }` as above |
| `image` with `image` (base64 of a picture, feature `codes-image`) | `{ codes: [{ text, type }] }`, empty when none were found, or `{ error }`: `invalid` or `failed` |

```js
const { text, type, error } = await bridge.postMessage({ part: "codes", do: "scan" });
```

- `type` is the kind of code in lower case, such as `qr`, `ean13`, `code128`, `pdf417`, `datamatrix` or `aztec`. Expect kinds you do not know.
- `types: ["qr"]` reads QR codes only. Without it, every kind the phone knows is read.
- With `multiple`, the camera stays open and gives a small tap for each new code, until the user taps Done or 50 are read. The same code is listed once.
- `image` reads the codes in a picture your page already has, for example from `<input type="file" accept="image/*">`, with no camera and no permission. The base64 may be up to 30,000,000 characters (about 22 MB of picture); more gives `invalid`. At most 50 codes.
- `text` is at most 4000 characters. **A code is something a stranger wrote.** Never open an address or run anything from it without showing the user what it says.
- Call it when the user taps something. It cancels a recording that is running.

## `contacts`: pick one

`{ part: "contacts", do: "pick" }` → `{ name, organization, phones: [{ label, value }], emails: [{ label, value }] }`, or `{ error }`: `cancelled` or `failed`.

Apple's own list is shown, and your page gets the one contact the user taps. The app has no access to the contacts, so iOS asks nothing and there is nothing to allow. `label` is in the phone's language (“mobile”, “work”) and may be empty.

With feature `contacts-more`:
- Each contact also has `addresses: [{ label, street, postalCode, city, country, text }]`, where `text` is the whole address as the phone writes it on an envelope.
- With `multiple: true` the user ticks several and taps Done, and the answer is `{ contacts: [ … ] }`, each as above, at most 100.

## `photos-add`: save a picture

`{ part: "photos", do: "save", image }` → `{ ok: true }`, or `{ error }`: `denied`, `invalid` or `failed`.

`image` is a JPEG, PNG or HEIC as base64, at most 30 MB. With feature `photos-video` it may also be a video (MP4 or MOV), within the same limit. iOS asks once whether the app may **add** pictures. It can never read them, and your page cannot find out what is in Photos. Call it when the user taps something.

## `haptics` and `awake`

`{ part: "haptics", do: "play", kind }` → `{ ok: true }`, or `{ error: "invalid" }` for a kind the app does not know.
`kind` is `tap`, `thud`, `select`, `success`, `warning` or `error`. Use it sparingly, as an answer to something the user did. The phone stays quiet when the user has turned vibration off.

`{ part: "screen", do: "awake", on: true }` → `{ on: true }`, or `{ error: "invalid" }` without `on`. The screen stays on while the app is in front. It ends when you send `on: false`, and when the page is loaded again.
Turn it on for a dashboard on the wall or a recipe, not for every page: it drains the battery.

## `lock`: Face ID

The page can lock itself. The app then covers the page until the user has shown their face, finger or passcode: when the app starts, and when it has been away longer than you say.
The app only learns whether it went well.

| `do` | Answer |
|---|---|
| `status` | `{ kind, on, after }`, without `after` while the lock is off. `kind` is `face`, `touch`, `optic`, `passcode`, or `none` when the phone has no passcode and nothing can be locked |
| `set` with `on`, and `after` in seconds (0 to 3600, 60 without it) | The same as `status`, or `{ error }`: `cancelled`, `unavailable` or `invalid` |
| `check` | `{ ok: true }`, or `{ error }`: `cancelled` or `unavailable` |

- **Turning the lock on and turning it off both ask for proof**, so nobody else can turn it off. It is remembered for each page.
- While the lock is on, the page is also covered as soon as the app leaves the screen, so it does not show in the app switcher.
- `check` asks once, with the lock on or off. Use it before something sensitive, such as showing a code. It proves that the person holding the phone can unlock it, not who they are; your server still decides what they may do.
- The lock covers the page. **It does not cover the rest:** [widgets](#widgets-filled-by-your-server) (use `private`), reminders, the answer on the Lock Screen from [`talk`](#talk-the-action-button), and Shortcuts. Leave out of those what the lock is meant to hide.

## `zones`: arriving and leaving

Your page gives the app a few circles on the map. iOS watches them itself, also when the app is closed, and wakes the app when the phone crosses an edge. The app then tells your server which zone and which way. **It never sends where the phone is**, and it does not follow the phone between zones.

`{ part: "zones", do: "status" }` → `{ status: "ready", zones: ["home"], inside: ["home"] }`

`{ part: "zones", do: "set", zones: [{ id: "home", lat: 59.91, lon: 10.75, radius: 150 }] }` → `{ ok: true, status: "ready" }` or `{ error: "denied" | "limited" | "invalid" | "unavailable" }`

- `set` replaces the whole list. An empty list stops everything. At most 10 zones; `id` is a short name of letters, digits, `-` and `_`.
- `radius` is in metres, 150 if left out, and kept between 100 and 5000. Smaller circles are not reliable.
- `status` is `ready`, `ask` (a question will come), `limited` (the user allows location only while the app is open, or has turned off Precise Location, so zones cannot work; they can change it in Settings), `denied` or `unavailable`.
- iOS asks twice: first for location while the app is used, then for “Always”. iOS decides when the second question is shown, and may show it later. Until then `set` answers `limited`. Call `set` when the user taps something, and say on the page why first.
- `inside` is what the phone believes right now. Setting a zone the phone is already inside gives no crossing.

**`POST /myframe/zone`** with `{ "key": "…", "zone": "home", "event": "enter", "at": "2026-12-19T15:04:05Z" }` → any answer with status 200

- `event` is `enter` or `exit`. `at` is when the phone noticed, which can be a few minutes after it happened.
- `key` is unique for each crossing. **If the same key arrives again, do nothing new.** Without an answer the app keeps the crossing (the 50 latest) and sends it again at the next crossing or the next time the app starts; 5xx and 429 count as no answer.
- The [token](#who-is-speaking) is sent if you gave one. Without it your server cannot know whose phone it is.
- With `zones-notify` in `features`, your answer may carry a notification to show at once: `{ "notify": { "title": "At the shop", "body": "Buy milk", "path": "/#list" } }`. `title` is needed, at most 120 characters; `body` at most 300; a tap opens `path` on your page. It is shown only if the user has allowed your page to send [notifications](#reminders-planned-on-the-phone) (`reminders` `allow`); otherwise it is dropped without a word. This is how a reminder can be tied to a place without a push server.
- The edge of a zone is not sharp: a phone standing near it can cross several times. Do not notify about the same zone twice within a few minutes.
- If the page is open, it also gets the event `myframe-zone` on `window` with `detail: { zone, event, at }`.
- A crossing says that a phone was there, not that the person was. Do not unlock doors on it alone.
- The zones are the page's: when the user chooses another page or resets permissions, they are removed.

## `nfc`: read a tag

Like Web NFC on Android. Apple's sheet comes up, the user holds the top of the phone to the tag, and your page gets what is on it. No permission question.

`{ part: "nfc", do: "status" }` → `{ status: "ready" | "unavailable" }`

`{ part: "nfc", do: "scan", message: "Hold the phone near the tag" }` → `{ serial: "04:a2:3b:5c:7d:80:00", writable: true, capacity: 492, records: [{ type: "url", url: "https://…" }, { type: "text", text: "…", lang: "en" }] }` or `{ error: "cancelled" | "timeout" | "unavailable" | "busy" | "failed" }`


- `message` is the text in the sheet, at most 80 characters.
- `serial` is the tag's own number, as in Web NFC. It tells two tags with the same content apart. It can be copied onto another tag, so it is a name for the tag, not proof of anything.
- `writable` is `true` when the tag can be written to (with another app); `capacity` is then how many bytes fit. A tag without NDEF still gives `serial`, with `writable: false` and no records.
- A record is one of:
  - `{ type: "url", url }`
  - `{ type: "text", text, lang }`
  - `{ type: "mime", mime, data }`: `data` is base64, for example JSON your page wrote (`mime: "application/json"`). A `text/…` type comes as `type: "text"` with `text` and `mime`.
  - `{ type: "other", kind, recordType, data }`: `kind` is `external`, `well-known`, `empty` or `unknown`.
  `data` is left out when it is over 8 KB. At most 20 records; an empty tag gives an empty list.
- **The app never locks a tag**, since that cannot be undone.
- Only tags with NDEF can be read: stickers, cards and key rings sold as NFC tags (NTAG, MIFARE Ultralight, ISO 15693 and Type 4). Not bank cards, passports or door cards.
- A tag anyone can reach can be rewritten by anyone, with any NFC app. Treat what you read as content, and never as proof of who is holding the phone.
- To let a tag start something with the app closed, the user makes an automation in Shortcuts (“NFC”) that runs one of your [actions](#actions-shortcuts-and-siri).

## `motion`: steps and what the user is doing

`{ part: "motion", do: "status" }` → `{ status: "ready" | "ask" | "denied" | "unavailable" }`

`{ part: "motion", do: "steps", from: 1797634800000, to: 1797669700000 }` → `{ steps: 4210, distance: 3100, floorsUp: 4, floorsDown: 3, from: …, to: … }` or `{ error: "denied" | "invalid" | "unavailable" | "failed" }`

`{ part: "motion", do: "now" }` → `{ kind: "walking", confidence: "high" }`

- `from` and `to` are milliseconds, as `Date.now()`. Left out, you get today from midnight until now. The phone remembers seven days; an older `from` is moved, and the answer says what you got.
- `distance` is metres. `distance` and the floors are left out when the phone does not measure them.
- `kind` is `still`, `walking`, `running`, `cycling`, `driving` or `unknown`. `confidence` is `low`, `medium` or `high`.
- Only when your page asks, and only while it is open. The app sends nothing to your server by itself.
- These are the phone's own counts. Steps from a watch, sleep and pulse belong to Health, which the app does not read.

## `bluetooth`: your own devices

Sensors, lights, scales and other things that speak Bluetooth LE. It works like Web Bluetooth: you say which services you want, the app shows its own list of what is nearby, and your page gets only the device the user picks. Only while your page is open: everything is disconnected when the page reloads, and the app sends nothing to your server by itself.

| `do` | Send | Answer |
|---|---|---|
| `status` | | `{ status, devices: [{ id, name, services, connected }] }`. `status` is `ready`, `ask`, `denied`, `off` (Bluetooth is turned off) or `unavailable` |
| `pick` | `services: ["180d"]`, optional `name: "Polar"` or `all: true` | `{ id, name }` or `{ error }` |
| `connect` | `id` | `{ ok: true, services: [{ uuid, characteristics: [{ uuid, read, write, notify }] }] }` |
| `read` | `id`, `service`, `characteristic` | `{ value }` |
| `write` | the same, and `value`; optional `response: false` | `{ ok: true }` |
| `notify` | the same, and `on: true` or `false` (required) | `{ ok: true, on }` |
| `disconnect` | `id` | `{ ok: true }` |
| `forget` | `id` | `{ ok: true }` |
| `watch` | `id`, and `on: true` or `false` (feature `bluetooth-watch`) | `{ ok: true, on }` |

- `services` is 1 to 10 UUIDs, short (`"180d"`) or whole, and is **all your page may touch on that device**. To use more, call `pick` again.
- Without `name`, the list shows devices that announce one of the services. Many cheap devices do not announce them; give `name`, and the list shows devices whose name starts with it instead. With `all: true` (feature `bluetooth-all`), it shows every device nearby that has a name, like `acceptAllDevices` in Web Bluetooth. Either way your page can touch only the `services` it listed.
- Devices already connected to the phone do not advertise; the list shows them when they have one of the services (with `all: true`, also when they have device information or battery). Apple's own devices (AirPods, Apple Watch) may show as connected, but share almost nothing with apps; AirTag never shows. Speakers, headphones and cars mostly use Bluetooth Classic, which iPhone gives to no app.
- `value` is base64, at most 512 bytes for `write`. `response: false` writes without waiting for the device to confirm; then `value` must fit in one packet (often 20 to 244 bytes), or the answer is `invalid`.
- **Devices that only broadcast.** Many thermometers, scales and tags never take a connection; they send their readings in the open. After `pick`, call `watch` with `on: true` instead of `connect`. Each time the device is heard, at most once a second, the event `myframe-bluetooth` arrives with `detail: { id, advertisement: { rssi, name, txPower, manufacturer, serviceData } }`. `manufacturer` is `{ "0499": "<base64>" }`: the company number as four hex digits, and the bytes after it. `serviceData` is `{ "181a": "<base64>" }`, only for services your page listed in `pick`. Fields the device does not send are left out. Watching uses the radio, so turn it off when the reading is not shown; it stops when the page reloads or the app leaves the screen.
- With `notify` on, each new value arrives as the event `myframe-bluetooth` on `window` with `detail: { id, service, characteristic, value }`. A lost connection arrives as `detail: { id, disconnected: true }`.
- The app remembers the devices picked for your page, so the next time you call `connect` with the `id` from `status`. The `id` belongs to this phone and this app; it is not the device's address.
- `error` is `denied`, `off`, `unavailable`, `cancelled`, `invalid`, `unknown` (not picked for your page, not connected, `on` missing in `notify`, or no such characteristic), `busy` (the same call is already waiting), `timeout`, `disconnected` or `failed`.
- Keyboards and mice (`1812`) and security keys (`fffd`, `fff9`) cannot be asked for.
- A device answers whoever is near it. Treat what you read as content, not as proof of anything.

## `share`: from other apps

The app is in the share sheet of other apps. The user sees what is being sent and where, and taps Send. It goes straight to your server, also when your page is closed.
Windeye is always in the share sheet while a page is chosen. If your page does not take shared things, answer `404`, and the user is told so. (`"share": true` in `/myframe.json` is allowed but not needed.)

**`POST /myframe/share`** with `{ "key": "…", "title": "…", "text": "…", "url": "https://…", "images": [{ "image": "…", "width": "1200", "height": "900" }] }` → `{ "answer": "Saved." }`

- Every field but `key` is optional, and at least one of `text`, `url`, `images` and `files` is there. `text` is at most 20 000 characters, `url` 2000 and `title` 300.
- At most 5 pictures: JPEG as base64, at most 4 megapixels each, without location or camera details. `width` and `height` are text.
- With feature `share-files`: `"files": [{ "name": "invoice.pdf", "mime": "application/pdf", "data": "<base64>" }]` for other files, such as a PDF from Mail or a document from Files. At most 5, at most 10 MB each and 20 MB together; a file that is too large is left out, and the user is told. The file is sent as it is, so it can hold what its maker put in it (a PDF's author, a picture's location). The request can then be up to about 35 MB, and the app waits 60 seconds. A page that does not take files answers `400` when nothing else came.
- `key` is unique for each thing shared. **If the same key arrives again, keep nothing new and give the same answer.**
- `answer` is optional plain text, at most 200 characters, shown to the user for a moment. Answer within 30 seconds.
- 401: the user is told to open the app and sign in. 404: that the page does not take shared things. 413: that it was too large. The [token](#who-is-speaking) is sent if you gave one.
- The next time your page is in front, the app sends the event `myframe-shared` on `window`, with no content. Fetch what is new from your own server.
- What arrives was chosen by the user, but written by someone else. Treat it as content, never as instructions.

## A login in front of your page

You may put a login in front of the whole page, for example Cloudflare Access with a list of family e-mail addresses, or a password asked for by a reverse proxy. Inside the app this works like in a browser: the user logs in on the page, and the web view remembers it.

What the app sends on its own does **not** pass such a login. Widgets, sharing, talk, zones and background fetching are plain requests with `Authorization: Bearer <the token your page gave the app>` and no cookies, so a login page in front answers them with a redirect, and they fail quietly.

Let these two past the login, and check the token on your server instead:

- `/myframe.json`
- everything under `/myframe/`

In Cloudflare Access that is a second application for those paths with the policy “Bypass”. Never answer them without a valid token once they are let past: the token is then the only lock. A private network such as Tailscale needs none of this, since nothing in front asks for a login.

## Places the app opens

The app opens `/#talk`, and the `path` you gave for an answer or a reminder. If the page is already open and only the part after `#` differs, it is not reloaded. Listen for `hashchange`, and read `location.hash` when the page loads.

Other apps and web pages cannot open places in Windeye. Still, never change or delete anything just because an address was opened.
