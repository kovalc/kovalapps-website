# kovalapps-website

Official website for Koval Apps and the Catholic Wallpaper Android application.

## Catholic Wallpaper

Catholic Wallpaper is an Android app with a daily Catholic Bible verse and sacred art, Saint of the Day, a step-by-step Rosary, novenas, prayers, and reminders for the Church year. Available in English and Spanish.

## Features

- Daily Catholic Bible verse wallpapers with devotional artwork
- Automatic wallpaper updates (Home Screen, Lock Screen, or both)
- Saint of the Day: life, path to sainthood, miracles, patronage, and prayer
- Search every saint in the calendar
- Step-by-step Rosary with today's mysteries
- Traditional prayers and novenas with daily reminders
- Reminders for Holy Days of Obligation, Ash Wednesday, Good Friday, and the Fridays of Lent
- Feast-day reminders for your favorite saints
- Liturgical season colors
- Home-screen widget
- Save and share wallpapers and saint cards; favorites and past verses
- Read aloud in English and Spanish
- One-time purchase, ad-free, privacy-focused

## Built With

- A single static `index.html` (HTML, CSS, a little vanilla JavaScript), no build step
- Google Fonts (Cormorant Garamond and Inter) and inline SVG icons
- Open Graph and Twitter preview image (`images/og-image.jpg`), JSON-LD structured data, `robots.txt`, `sitemap.xml`
- Accessibility: skip link, visible focus styles, alt text, and `prefers-reduced-motion` support
- Hosted on Cloudflare Pages, deployed from GitHub

## App Technology

- Kotlin, Android SDK, WorkManager, home-screen widgets
- Google Play Billing, Firebase Crashlytics
- AWS Lambda (Python), API Gateway, DynamoDB, Amazon S3, EventBridge
- OpenAI (artwork and saint content)
- Terraform, GitHub Actions CI/CD

## Google Play

https://play.google.com/store/apps/details?id=com.kovalapps.catholicbible

## Website

https://kovalapps.com

## Contact

support@kovalapps.com

## License

The website source code (HTML, CSS, JavaScript) is available under the MIT License.
The Koval Apps and Catholic Wallpaper names, logos, screenshots, artwork, and app descriptions
are not covered by that license and remain © 2026 Koval Apps, all rights reserved.
See [LICENSE](LICENSE) for details.
