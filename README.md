
# Convy - The Bitcoin Currency Converter

A privacy-focused, open-source Bitcoin currency converter that works offline and respects your privacy.

## Features

- **Privacy First**: All calculations are performed locally in your browser. No tracking, no analytics, no data collection.
- **Price Tracking**: Enable automatic BTC price monitoring to always see the latest exchange rates when you open the app.
- **Offline Support**: Works without an internet connection after the first load, with cached exchange rates.
- **Auto Updates**: Automatically notifies users when a new version is available.
- **Multiple Currencies**: Convert between BTC, satoshis, and various fiat currencies (USD, EUR, GBP, etc.).
- **Customizable Currency Display**: Choose up to 6 currencies to display and reorder them as you prefer.
- **Real-time Rates**: Fetch the latest exchange rates from CoinGecko (when online).
- **Mobile Friendly**: Responsive design works great on all devices.
- **Dark Mode**: Easy on the eyes with a toggleable dark mode.
- **Open Source**: Free and open-source software (FOSS) you can verify and trust.
- **PWA Support**: Install as a Progressive Web App on your device with custom home screen icon.
- **Lightning Payments**: Support development via Lightning Network.

## How to Use

1. Enter an amount in the input field.
2. Select your base currency (BTC, sats, USD, EUR, etc.).
3. View the conversions to all other currencies instantly.
4. Tap any result to copy just the numeric value to your clipboard.
5. Rates auto-update every 60 seconds with user activity, and are cached for offline use.
6. Customize your currency display in the settings menu.

## Customizing Currency Display

1. Click the settings icon in the top-right corner.
2. Under "Display Currencies," switch on/off currencies you want to show (minimum 2, maximum 6).
3. Drag and drop to reorder the currencies.
4. Close the settings menu, and changes will be applied immediately.

## Installing as a PWA

### On iOS:
1. Open the app in Safari.
2. Tap the Share button.
3. Scroll down and tap "Add to Home Screen".
4. Tap "Add" to confirm.

### On Android:
1. Open the app in Chrome.
2. Tap the three-dot menu.
3. Tap "Add to Home Screen" or "Install App".
4. Follow the prompts to install.

## Offline Support

The app will work without an internet connection after the first load:
- All currency conversion calculations happen locally on your device
- Exchange rates are cached for offline use
- The app will use the most recently fetched rates when offline
- When you come back online, the app will automatically refresh rates

## Privacy

This app is designed with privacy in mind:

- No server-side tracking or analytics
- No cookies
- No user data collection
- All calculations are performed locally in your browser
- Exchange rates are fetched anonymously when online
- Works offline after initial load

## For Developers

This project is hosted at: https://github.com/neonostr/convy-the-bitcoin-currency-converter

This project is built with:

- React
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui components

### Running Locally

```sh
# Clone the repository
git clone https://github.com/neonostr/convy-the-bitcoin-currency-converter.git

# Navigate to the project directory
cd convy-the-bitcoin-currency-converter

# Install dependencies
npm install

# Start the development server
npm run dev
```

### Building for Production

```sh
npm run build
```

The built files will be in the `dist` folder and can be served by any static web server.

## Support This Project

If you find this tool useful, consider supporting further development:

<img src="public/donation-qr.png" alt="Bitcoin Lightning donation QR code for convy@tip.neo21.io" width="256" height="256" />

**Bitcoin Lightning address** — scan the QR code or copy the address into your Lightning wallet:

```text
convy@tip.neo21.io
```

## License

Licensed under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE).
