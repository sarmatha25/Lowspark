# Lowspark

## Live app

Open [Lowspark on GitHub Pages](https://sarmatha25.github.io/Lowspark/).

## App details

- **App ID:** LOWSPARK-001
- **Name:** Lowspark — Senior Citizen Support
- **Purpose:** Provide older adults and caregivers with easy-to-use, low-salt Indian meal ideas and practical cooking and grocery tools.
- **Platform:** Web Mobile

## Main functionality

- Browse sample low-salt meals for breakfast, lunch and dinner, and filter by meal time.
- Save meals to favourites.
- Read tips for adding flavour while using less salt.
- Add grocery items and check them off while shopping.
- Install the website as a Progressive Web App (PWA) on supported devices.
- Reopen the app offline after the app has been loaded online and its service worker has cached the app files.

## How AI was used

Used GitHub Copilot for code generation, debugging and testing.

## Steps to run

1. Open PowerShell and navigate to the application folder:

   ```powershell
   cd "C:\Users\HP\OneDrive\Desktop\application"
   ```

2. Start a local web server:

   ```powershell
   python -m http.server 8000
   ```

3. Open [http://localhost:8000](http://localhost:8000) in a browser.

The service worker and installation features require a secure context: use `localhost` for local testing or host the app over HTTPS. On a supported mobile browser, use **Install app**; on iOS, use the browser's Share menu and choose **Add to Home Screen**.
