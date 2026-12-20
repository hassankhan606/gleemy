Gleam – Free AI Image Generator & Photo Studio

Gleam is a free, open-source, browser-based AI image generator and photo editing studio. Built as a lightweight Progressive Web App (PWA), it lets anyone generate images, edit photos, remove or blur backgrounds, and extract color palettes directly in the browser without requiring a backend server or mandatory sign-up.
🌐 Live Demo: https://gleemy.netlify.app
💻 Repository: https://github.com/hassankhan606/gleemy

✨ Features

• Free & Unlimited AI Image Generation: Generate images out of the box with no API key required, supporting custom aspect ratios (Square, Auto, and more).
• Bring Your Own Keys (BYOK): Optionally connect your own OpenAI-compatible or Hugging Face Inference API keys for faster speeds and higher-resolution models. Keys stay locally in your browser and are never stored on an external server.
• Built-in Photo Studio:
	• AI Background Tools: One-click background removal and AI background blur.
	• Scene Generation: Replace photo backgrounds with custom AI-generated scenes, transparent backgrounds, or your own uploaded images.
	• Shape & Look Controls: Adjust photo framing, visual styling, and export results as PNG, JPG, or copy directly to your clipboard.
• Built-in Image Search: Search stock photography directly inside the app, with optional support for free Pexels, Pixabay, and Unsplash API keys.
• Color Palette Extractor: Extract colors from any image and copy hex codes with a single tap.
• Progressive Web App (PWA): Includes a service worker (sw.js) and web manifest (manifest.webmanifest) so users can install Gleam on mobile or desktop for one-tap access.
• Instant Prompt Sharing: Generate shareable invite links pre-loaded with your prompt idea for WhatsApp, Telegram, X, or Email.

🛠️ Tech Stack

• Frontend: Vanilla HTML5, CSS3, JavaScript (Single-file architecture in index.html)
• PWA & Offline Support: Web App Manifest (manifest.webmanifest) & Service Worker (sw.js)
• AI & Media Integrations: Hugging Face Inference API, OpenAI-compatible image endpoints, Pexels, Pixabay, and Unsplash APIs
• Hosting: Netlify

📂 Project Structure

Show Code
Download diagram SVG

🚀 Running Locally

Because Gleam runs entirely on client-side web standards with zero build steps, you can run it locally in seconds:
1. Clone the repository:bash
git clone https://github.com/hassankhan606/gleemy.git
cd gleemy
Use code with caution.
2. Open the app:
	• Open index.html directly in any modern web browser, or
	• Serve it using a local static server (recommended for testing PWA features):bash
npx serve .
Use code with caution.

🤝 Contributing

Contributions, bug reports, and feature suggestions are welcome! Feel free to open an issue or submit a pull request on GitHub.

👤 Author

Hassan Khan
GitHub: @hassankhan606
