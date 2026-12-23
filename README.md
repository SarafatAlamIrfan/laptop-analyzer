# Laptop Analyzer

A diagnostic tool for checking second-hand laptops before you buy. It reads the hardware details, looks for signs of a replaced motherboard, and lets you test the keyboard and screen.

## Features

- **Browser scan:** detects CPU cores, approximate RAM, graphics card, display resolution, operating system and battery level when the page loads. Some details depend on what the browser allows.
- **Deep hardware scan (Windows):** copies a PowerShell command that sends motherboard, BIOS, processor and system details to the app.
- **Integrity flags:** warns when the motherboard doesn't match the laptop model or Secure Boot is reported as off, and gives a health score out of 100.
- **Keyboard test:** highlights each letter key as you press it.
- **Dead pixel test:** fills the screen with solid colours so you can spot dead pixels and backlight bleed.

The motherboard check compares model names, so treat a warning as a reason to look closer, not as proof.

## Getting started

You need [Node.js](https://nodejs.org/) and npm.

```bash
git clone https://github.com/SarafatAlamIrfan/laptop-analyzer.git
cd laptop-analyzer
npm install
npm run dev
```

Open http://localhost:5173 on the laptop you want to check.

### Run the deep scan

1. Click **Copy Auto-Sync Command** in the app.
2. Open PowerShell on the same laptop, paste the command and press Enter.
3. The results appear under **Detected Hardware**.

The deep scan only works with `npm run dev`, because the development server receives the data. It isn't available in a production build. The details go only to the server running on your own computer.

## Built with

React 19, Vite and Tailwind CSS 4.

## Author

**Md. Sarafat Alam Mozumder** · [@SarafatAlamIrfan](https://github.com/SarafatAlamIrfan)
