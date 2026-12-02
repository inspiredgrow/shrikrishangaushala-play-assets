# Shri Krishan Gaushala (श्री कृष्ण गौशाला): Google Play graphics

Store graphics for the Android app **Shri Krishan Gaushala** (package `in.inspiredgrow.shrikrishangaushala`).
They contain images only: no app code, keys or login details.

All screenshots come from the real app on the Android emulator. They show **demo data only**: made-up cows, and made-up staff with test numbers 90000000xx.

## Where each file goes in Play Console

Path: **Grow users → Store presence → Main store listing → Graphics**

| Play Console field | File(s) | Upload order |
|---|---|---|
| App icon | `icon-512.png` | |
| Feature graphic | `feature-graphic.png` | |
| Phone screenshots | `screenshots/phone/*.png` (8) | by file number, 1 to 8 |
| 7-inch tablet screenshots | `screenshots/tablet-7/*.png` (2) | home first |
| 10-inch tablet screenshots | `screenshots/tablet-10/*.png` (2) | home first |

## Phone screenshots

| # | File | Language | Screen | Caption |
|---|---|---|---|---|
| 1 | `1-home-hi.png` | Hindi | Home | आज का सारा काम, एक जगह (All of today's work in one place) |
| 2 | `2-cow-profile-hi.png` | Hindi | Cow profile | हर गाय का पूरा रिकॉर्ड (Every cow's full record) |
| 3 | `3-new-cow-photos-en.png` | English | New cow wizard, photo step | Add a cow with 4 photos |
| 4 | `4-photo-timeline-hi.png` | Hindi | Cow's photo timeline | हर फोटो पर समय, GPS और नाम (Every photo stamped with time, GPS and name) |
| 5 | `5-shed-scan-en.png` | English | Shed opened by QR scan | Scan a shed QR, see its cows |
| 6 | `6-health-vaccines-en.png` | English | Health tab: vaccines and treatments | Vaccines and treatments |
| 7 | `7-family-tree-hi.png` | Hindi | Family tree | माता-पिता और वंश वृक्ष (Parents and family tree) |
| 8 | `8-audit-en.png` | English | Shed audit | Shed audit with photo proof |

## Size check

| File                                          | Type                  | Width x height | Format            | Size   | Check |
|-----------------------------------------------|-----------------------|----------------|-------------------|--------|-------|
| icon-512.png                                  | App icon              | 512 x 512      | PNG 32-bit +alpha | 19 KB  | OK    |
| feature-graphic.png                           | Feature graphic       | 1024 x 500     | PNG 24-bit        | 269 KB | OK    |
| screenshots/phone/1-home-hi.png               | Phone screenshot      | 1080 x 1920    | PNG 24-bit        | 258 KB | OK    |
| screenshots/phone/2-cow-profile-hi.png        | Phone screenshot      | 1080 x 1920    | PNG 24-bit        | 381 KB | OK    |
| screenshots/phone/3-new-cow-photos-en.png     | Phone screenshot      | 1080 x 1920    | PNG 24-bit        | 338 KB | OK    |
| screenshots/phone/4-photo-timeline-hi.png     | Phone screenshot      | 1080 x 1920    | PNG 24-bit        | 477 KB | OK    |
| screenshots/phone/5-shed-scan-en.png          | Phone screenshot      | 1080 x 1920    | PNG 24-bit        | 516 KB | OK    |
| screenshots/phone/6-health-vaccines-en.png    | Phone screenshot      | 1080 x 1920    | PNG 24-bit        | 335 KB | OK    |
| screenshots/phone/7-family-tree-hi.png        | Phone screenshot      | 1080 x 1920    | PNG 24-bit        | 266 KB | OK    |
| screenshots/phone/8-audit-en.png              | Phone screenshot      | 1080 x 1920    | PNG 24-bit        | 298 KB | OK    |
| screenshots/tablet-7/1-home-hi.png            | 7" tablet screenshot  | 1200 x 1920    | PNG 24-bit        | 304 KB | OK    |
| screenshots/tablet-7/6-health-vaccines-en.png | 7" tablet screenshot  | 1200 x 1920    | PNG 24-bit        | 371 KB | OK    |
| screenshots/tablet-10/1-home-hi.png           | 10" tablet screenshot | 1600 x 2560    | PNG 24-bit        | 431 KB | OK    |
| screenshots/tablet-10/8-audit-en.png          | 10" tablet screenshot | 1600 x 2560    | PNG 24-bit        | 517 KB | OK    |

Play's rules:
- App icon: 512x512, 32-bit PNG, under 1 MB, square (Play adds the rounded corners and shadow).
- Feature graphic: 1024x500 PNG or JPEG, no transparency.
- Screenshots: PNG or JPEG, no alpha, under 8 MB each.
  - Phone: 2 to 8.
  - 7-inch tablet: 1200x1920.
  - 10-inch tablet: 1600x2560.
