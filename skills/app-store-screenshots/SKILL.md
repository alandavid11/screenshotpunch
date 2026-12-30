---
name: app-store-screenshots
description: Makes finished App Store screenshots for an iOS, iPadOS or watchOS app with ScreenshotPunch. Also makes the product page header, the search results image and In-App Event images. Use when the user wants to create, redesign, translate or change any of them, or is preparing a release that needs them.
---

# App Store screenshots

ScreenshotPunch creates the final images. Your part is what it cannot see from outside: the real app, what matters in it, and what the user wants.

If its tools are missing or ask for a sign in, have the user connect and authorize `screenshotpunch`. In Claude Code that is `/mcp`.

If they already have a set for this app, find it with `list_projects` and go on from there. To add a language, reorder or remove captures, use `update_project`; only what is new is charged.

## 1. Learn the app

Read what the project already says: the README, `fastlane/metadata/<locale>/`, the App Store copy, the localized strings, the accent color in the asset catalog. Pass it to `create_project` as `description`, `features`, `audience`, `accent_color` and `context`. Only include features that exist. Leave out secrets, keys and customer data.

Put what the user asked for in `instructions`, in their own words. It outranks the style. If they asked for nothing specific, leave it out.

## 2. Capture 3 to 10 real screens

The first three matter most, because search results show them. Choose the screen that proves the main promise, then one screen per benefit. Skip sign in, settings and empty states.

Fill the app with believable content. Use the sample data in the project if there is any. Then clean the status bar and capture:

```sh
xcrun simctl status_bar booted override --time 9:41 --batteryState charged --batteryLevel 100 --wifiBars 3 --cellularBars 4
xcrun simctl io booted screenshot 01.png
xcrun simctl status_bar booted clear
```

Look at every capture before you upload it. Take it again if there is a keyboard, a spinner, a debug banner or cut text.

If the app is translated and the user wants several languages, capture the same screens in each one, so every poster shows the app its readers will use:

```sh
xcrun simctl launch --terminate-running-process booted <bundle id> -AppleLanguages "(es-MX)" -AppleLocale es_MX
```

Send those with `language_captures.upload_command`, each with the number of the screenshot it matches. A language without its own captures shows the main ones. A set takes any of the 50 App Store languages, with the codes App Store Connect uses, such as `de-DE`, `ja` or `pt-BR`.

One project is one device, and the first capture decides which. Make another project for each extra device.

If you cannot run the app, ask the user for their captures and attach them with `add_screenshots`. If they have none and the app is already published, use `redesign_from_app_store_link` instead. Confirm first that the app is theirs.

## 3. Agree on style and price

Offer two or three styles from `list_styles` that fit the app, with their example links, and say which one you would choose. Then tell the user `price_credits` and wait for a yes. Never call `generate_screenshots` without it.

If the project says `free_first_screenshot`, the user can see the first one before paying: offer it, and call `generate_screenshots` with `free_first_screenshot: true` and `price_credits: 0`. It comes back as a small preview with a watermark, once per person and app. The paid set continues from it.

## 4. Deliver

Call `get_screenshots` until the status is `done`, usually 3 to 10 minutes, or longer with many languages: about half a minute per image. In a set with many languages, pass `locale` to get the files of one at a time. Tell the user how many are ready as it goes. Save every file to `fastlane/screenshots/<locale>/` if the project uses fastlane, adding the size to the file name. Otherwise use `app-store-screenshots/<locale>/<size>/`.

Compare each poster with its capture. Tell the user about anything listed in `problems` and anything you see yourself, and offer `change_screenshot` with its price. Finish with where the files are and the link to the project.

## 5. The rest of the page

When the set is done, `create_store_art` makes the other images of the same App Store page to match it. Offer it once, with the price in `store_art`, and wait for a yes:

- `page`: the product page header and the search results image, for iOS 27 and later.
- `event`: the card and the details page of an In-App Event. Ask what the event is and pass it in `instructions`.

They arrive in `get_screenshots` with their own name as size. Change one with `change_store_art`.
