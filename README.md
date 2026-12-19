# Windeye

**Your own web page, as an app on your iPhone.**

Windeye is an iPhone app that shows one web page that you host yourself, and lets that page use the parts of the phone a web page cannot reach alone. You build the page with ordinary HTML and JavaScript on your own server; Windeye is the window to it.

Website: https://windeye.frydstad.com · [Privacy](https://windeye.frydstad.com/privacy/) · [Support](https://windeye.frydstad.com/support/)

## Who it is for

People who run something of their own at home or on a server and want it to feel like a real app on the phone, without writing an iOS app and without an Apple developer account:

- a home dashboard (for example for Home Assistant or your own home lab)
- a to-do list, a family planner, a shopping list
- a small tool you have built for yourself or your family

If you have asked “how do I make my self-hosted web page into an iPhone app with widgets and notifications?”, this is meant for you.

## What your page can ask the phone for

- **Widgets** on the Home Screen and Lock Screen, filled by your own server
- **Notifications** for reminders, and calendar events, planned on the phone itself
- **Speech to text** and **document scanning**, done on the phone
- **QR codes, NFC tags and Bluetooth devices** the user chooses
- **Steps and Health data**, read only, and only the kinds the user ticks
- **Arriving at and leaving places**, without the phone's position ever being sent
- **Sharing** from other apps straight to your page
- A microphone permission that is remembered, so the page does not ask every time

Each of these is something the page asks for, and the user says yes or no to.

## What it does not do

- **Notifications, but not sent from a server.** Your page gives the phone a list of reminders, and the phone shows them itself at the right time, also when the app is closed. What is missing is “push”: a server cannot make the phone show something new this instant, because that would need a server run by the maker of the app.
- **No account, no cloud, no tracking.** The app talks to the one address the user typed in, and nowhere else. The maker runs no server and sees nothing.
- **Not a browser.** It shows one page: yours.

The app keeps a list of everything it has sent to your server on its own; hold a finger on the app icon to see it. Exactly what is sent, and when, is described in the [privacy text](https://windeye.frydstad.com/privacy/).

## Reaching your page safely

Your page should not be open to the whole internet. A private network such as Tailscale, or a login in front of the page such as Cloudflare Access, are the two ways the privacy text recommends.

## Status

Windeye is in testing on TestFlight and is not yet in the App Store. It needs an iPhone with iOS 26 or later. The app has an example page built in (“Try an example”) that shows every call a page can make. The full description for developers will be published with the first public version.

Questions: windeye@frydstad.com

## About this repository

This repository holds only the website above: plain HTML and CSS, no scripts, no tracking, published with GitHub Pages. The app itself is not here.
