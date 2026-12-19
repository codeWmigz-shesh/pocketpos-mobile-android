# PocketPOS User Guide

PocketPOS is an offline-first point-of-sale and inventory app for small retailers, neighborhood stores, mini-groceries, and cafés. Exact screens and options may vary by app version; use the release notes for version-specific changes.

## Getting started

1. Install PocketPOS using the steps in [Install PocketPOS](INSTALL.md).
2. Open the app and follow its first-run prompts.
3. Review any permissions it requests. Grant only permissions needed for a feature you intend to use.
4. Set up your store details and preferences if those options are available.
5. Add a few products and verify their names, prices, and stock before recording real sales.

## Set up your inventory

Add each item using the product fields available in your version, such as its name, selling price, and current stock quantity. If the app supports categories, units, or product codes, use consistent values to make items easier to find. Check quantities and prices carefully; incorrect starting stock or prices can affect later records.

After setup, review the product list and correct any duplicates or mistakes. When stock arrives or is adjusted, use the app's inventory workflow and enter the actual quantity. Keep a note of adjustments that need explanation in your business records.

## Record a sale

1. Start a new sale from the app's sales or checkout screen.
2. Find and add each product. Confirm the item and quantity before proceeding.
3. Review the sale total and any discount or payment fields shown in your version.
4. Complete the sale using the app's on-screen action, then confirm that it appears in the sales history if available.

If you enter a sale incorrectly, use the app's correction, cancellation, or return workflow if provided. Avoid editing stored application data directly. Keep separate records for any payment or refund that the app does not process.

## Work offline

PocketPOS is designed for offline-first use. If a feature depends on a connection or displays a sync or network status, follow the app's message and do not assume that an action requiring a server has completed while offline. Check the relevant sales or inventory screen after connectivity returns.

## Protect your records

Sales and inventory records can contain sensitive business information. Use your device's screen lock, keep Android and PocketPOS up to date, and do not share the device with people who should not see those records. Do not send customer or transaction information in public GitHub issues.

If PocketPOS offers an export or backup option, follow its in-app instructions and store exports somewhere access-controlled. Confirm that a backup is usable before relying on it. Do not uninstall the app or clear its storage unless you have verified that important records are backed up; these actions may erase local data.

## Get help

For a reproducible problem, file a [bug report](https://github.com/OWNER/pocketpos-android/issues/new?template=bug_report.md). To suggest a change, use the [feature request template](https://github.com/OWNER/pocketpos-android/issues/new?template=feature_request.md). Replace `OWNER` in these links before publishing the repository. Include the app version, Android version, and steps to reproduce, but remove personal and business-sensitive information.
