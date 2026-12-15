# Shopkeep Employment Agreement: signing page

`index.html` is the whole app: one file. There's no server, database, account or build step, and it costs nothing to run. A manager opens it, fills in their details, signs with a finger or mouse, and downloads a signed PDF. Then they email that PDF to Sovereign.

The PDF library (jsPDF 2.5.1, MIT license) is built into the file. So once the page has loaded, it works offline, even when it's opened straight from an email attachment.

## Before you send it out

Open `index.html` in a text editor. The settings are the first lines of code, inside the `SETTINGS` box:

| Setting | What it does |
|---|---|
| `RATE_BAR`, `RATE_SIDE` | Pay rates printed in Section IV. Change these for new signers. |
| `EMPLOYER_EMAIL` | Set to `howdy@sovereigncoffee.shop`. It's printed in Section XIV for formal notices and is the "To" address of the email button. |
| `ER_SIG`, `ER_NAME`, `ER_TITLE`, `ER_DATE` | Employer signature block that's pre-filled in every PDF. Update `ER_DATE` when you re-issue the agreement. |

The agreement text is in the `B = [ ... ]` list right below the jsPDF library. Each `{h:'heading', t:[...]}` entry is one paragraph. `F('name')`, `F('shop')` and the like are the blanks the manager fills in.

## Getting it to managers (free)

This repository is published with **GitHub Pages**:

**https://angelomodesto-sov.github.io/employment-agreement-signing-app/**

To turn Pages on (one time): go to the repository's **Settings → Pages**, set Source to **Deploy from a branch**, pick **main** and **/ (root)**, then click **Save**. The link works a minute or two later.

To change the page (new rates, a new date), edit `index.html` on GitHub with the pencil icon and commit. The live page updates within a minute or two.

The link is public. Anyone with it can see the agreement text and the pay rates. Nothing anyone types is sent anywhere.

You can also email `index.html` as an attachment. Some phone mail apps show attachments in a preview that won't run scripts. If that happens, the manager should open the file in Safari or Chrome, or on a computer.

## Manager flow

1. Fill in name, email, mailing address, shop location, full-time or part-time, and effective date (today by default). The agreement on the page fills in as they type. Blanks show as underscores.
2. Read the agreement.
3. Draw a signature and tick the electronic-signature consent box.
4. **Sign and download** creates and downloads `Shopkeep Agreement - <Name>.pdf`.
5. **Email it to Sovereign** opens their email app with the subject and message filled in. **They must attach the PDF themselves**, because email links cannot attach files. The page tells them this.

## Limits

- **There is no tamper-proof signing record.** The page keeps nothing. The emailed PDF is the only record, and it's an ordinary PDF that someone could edit. There's no audit trail, IP address or identity check beyond the name the person typed. If you need that later, an e-signature service (for example Dropbox Sign, DocuSign or Adobe Acrobat Sign) provides it.
- **Have an employment attorney confirm** that electronic signatures collected this way are acceptable for this agreement under Texas and federal law. Texas has adopted UETA, but that doesn't replace legal advice for your situation.
- Fields are locked into the PDF at the moment of signing. If a manager made a mistake, they fix the fields, sign again and send the new PDF.
- The date and time in the footer come from the manager's device clock.

## Tested

Tested in headless Chromium at phone size, with the network off. All fields were filled in, including a name with accented letters, and the signature was drawn and consented to. Results:

- The PDF downloads as `Shopkeep Agreement - Maria Jose Test-Long Name.pdf`.
- The PDF is 4 Letter-size pages in Times, with a bold title, bold section lead-ins and page numbers.
- The filled-in values appear in the agreement text.
- The closing paragraph stays on the same page as both signature blocks.
- The Employer block shows "KSA", Kenneth Saul Atkinson, Owner and the date. The drawn signature sits on the Employee line, followed by the "Electronically signed by ..." line.
- The validation messages, the email button and "Download again" work, with no console errors.
- Accents show correctly inside the PDF. The filename drops them ("Maria Jose") so it works on every system.
