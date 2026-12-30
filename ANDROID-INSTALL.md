# Install Dual Hand Clash on Android

The game is now set up as an installable web app. To install it on Android:

1. Publish this folder to a web host that serves it over **HTTPS**. The HTML file, `manifest.webmanifest`, `service-worker.js`, and `icons` folder must stay together.
2. On the Android phone, open the hosted `hollow_purple.html` page in Chrome.
3. Open Chrome's menu and choose **Install app** or **Add to Home screen**.
4. Tap **Install**. The game will appear on the home screen and open without the usual browser controls.

The game loads Tailwind CSS, fonts, and camera tracking libraries from online CDNs, so those features need an internet connection. Webcam mode also needs the camera permission when prompted.

Opening the HTML file directly from Downloads does not install it as an app. Android Chrome requires the HTTPS hosted page for app installation.
