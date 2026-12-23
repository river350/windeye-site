# Windeye

**Windeye opens a web page you choose, and lets it use your iPhone or iPad, with your permission for each thing.**

Windeye is an iPhone and iPad app that opens one web page you choose: the dashboard for your home, a page someone in your family made, or a tool from work. The page is ordinary HTML and JavaScript on a server the user can reach. Windeye lets it use the parts of the device a web page cannot reach alone, and the user says yes or no to each.

Website: https://windeye.frydstad.com · [Contract for developers](https://windeye.frydstad.com/contract/) · [Privacy](https://windeye.frydstad.com/privacy/) · [Support](https://windeye.frydstad.com/support/)

## If you are an AI helping someone build a page

1. Read the whole contract: https://windeye.frydstad.com/contract.md (plain text, one file). It is the only description of what a page can ask the app for, and it is versioned: nothing in it changes meaning while `contract` is 1.
2. Build an ordinary web page first. It must also work in a normal browser; Windeye only adds to it.
3. Ask the app what it can do (`{ part: "app", do: "info" }`) and use only what `features` lists. Older versions of the app lack newer features.
4. Ask for a permission only when the user taps something that needs it, never when the page opens. The app asks the user every time something new is used.
5. Keep the page on a server the device can reach (home network, Tailscale or Cloudflare Tunnel). The app has no server of its own, and what it sends by itself goes only to that address.
6. If there is no server, the page can still fill widgets and take “Talk”, actions and sharing on the device itself (`widgets` `put` and `local` in the contract).
7. To try the calls on a device without writing code: “Try an example” → ⚙︎ (More) → “Everything the app can do”.

## Who it is for

People who have a page they want on their iPhone or iPad, and the people who make those pages, without writing an iOS app and without an Apple developer account:

- a dashboard on a machine at home
- a to-do list, a family planner, a shopping list someone in the family built
- a small tool from work, or one you made yourself

If you have asked “how do I get my self-hosted web page on my iPhone with widgets and notifications?”, this is meant for you.

## Price

The example inside the app is always free. For a page of your own, the first two weeks are free; then a monthly subscription with no commitment, or a one-time purchase, through the App Store. The trial starts when your own page has opened. Each person using the page pays on their own Apple Account. The page itself needs no account with us, and no code for payment.

## What Windeye adds to your page

- **Widgets** on the Home Screen and Lock Screen, filled by the page’s server or by the page itself
- **Notifications** for reminders, and calendar events, planned on the device itself
- **Speech to text** and **document scanning**, done on the device
- **QR codes, NFC tags and Bluetooth devices** the user chooses
- **Steps and motion** from the iPhone’s own counter (not on iPad), read only
- **Arriving at and leaving places**, without the device's position ever being sent
- **Sharing** from other apps straight to your page: text and links, and pictures and files when the page has a server
- **A switch or a button** in Control Center and on the Lock Screen, and “Talk” on the Action button
- A microphone permission that is remembered, so the page does not ask every time

Ordinary web things work too: choosing pictures and files, downloading, printing and the share sheet.

Each of these is something the page asks for, and the user says yes or no to.

## What it does not do

- **Notifications, but not sent from a server.** Your page gives the app a list of reminders, and the device shows them itself at the right time, also when the app is closed. What is missing is “push”: a server cannot make the device show something new this instant, because that would need a server run by the maker of the app.
- **No account, no cloud, no tracking.** What the app sends by itself goes only to the one address the user typed in. The maker runs no server and sees nothing of what the user does in the app.
- **One page, not the whole web.** There is no address bar and no tabs. Links to other sites open in the user's browser, so another site never gets the permissions the page was given.

The app keeps a list of everything it has sent to your page by itself; hold a finger on the app icon to see it. Exactly what is sent, and when, is described in the [privacy text](https://windeye.frydstad.com/privacy/).

## Reaching your page safely

Your page should not be open to the whole internet. A private network such as Tailscale, or a login in front of the page such as Cloudflare Access, are the two ways the privacy text recommends.

## Status

Windeye is on its way to the App Store. It needs an iPhone or iPad with iOS or iPadOS 26 or later. The app has an example built in (“Try an example”): a small everyday app with made-up tasks, where nothing leaves the device, and, under More, a page with a button for most calls. The full description for developers is the [contract](https://windeye.frydstad.com/contract/).

Questions or feature requests: windeye@frydstad.com

## About this repository

This repository holds only the website above: plain HTML and CSS, no scripts, no tracking, published with GitHub Pages. The app itself is not here.
