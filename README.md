# BeaconX Solutions - Malaysia e-Invoicing Web Platform

## [Live Project Link](https://nuramirahamzan95.github.io/beaconxweb/)

<a href="https://nuramirahamzan95.github.io/beaconxweb/" rel="BeaconX Solutions Landing Page">![BeaconX Solutions Preview](./images/beaconx.png)</a>

BeaconX Solutions is a premium corporate website and briefing platform for Malaysia's LHDN-compliant and Peppol-ready e-Invoicing applications. Built on top of the utility-first **Tailwind CSS** framework, this interface features a clean scroll-reveal animation structure, modular layouts (separated dynamic Navbar & Footer components), trusted client grids, strategic product cards, dual-workflow technical diagrams, and an enterprise consultation request portal.

The entire interface is highly optimized for fast loading and responsive mobile viewing.

## Live Preview
Check out the official live deployment on GitHub Pages here:  
🔗 [BeaconX Solutions Live Preview](https://nuramirahamzan95.github.io/beaconxweb/)

### Getting Started

To preview or run this project locally, follow these simple steps:

1. Clone this repository to your local machine.
2. Open the project folder using an editor like **VS Code**.
3. Launch the project using a local server utility (such as the **Live Server** extension in VS Code).

⚠️ **Important Development Notice (Asynchronous Component Fetching)**  
This website implements native JavaScript `fetch()` APIs to load `navbar.html` and `footer.html` component snippets dynamically. Double-clicking raw HTML files straight from your local file browser will cause web browser security systems to trigger a CORS Policy block. You **must** use a local server environment to preview the website correctly.

## Project Structure & Architecture
All hyper-navigation link rules across this ecosystem have been established via Relative Paths to guarantee absolute file path stability and completely bypass 404 routing errors on sub-folder environments like GitHub Pages:

index.html — Landing Page (Core Products & ERP Middleware Integration Showcase)

about.html — Corporate Milestone Timeline & BeaconX Business Profile (Expanded 7xl Width)

contact.html — Premium Inbound Form & Team Touchpoints (Expanded 7xl Width)

sandbox.html — Developer Sandbox Staging & Peppol PRSP Specifications (Expanded 7xl Width)

privacy-policy.html — Legal & PDPA 2010 Compliance Statement (Full-width Justified Layout)

navbar.html & footer.html — Modular structural elements loaded dynamically on initialization

favicons/ — Contains official brand shortcut icons and platform identity assets

## Built With
🔗 Tailwind CSS — Core modern UI styling layout engine

🔗 Vanilla JavaScript (Fetch API & Intersection Observer) — Modular components fetching and automated scroll tracking layout triggers

## About BeaconX
BeaconX (engineered by Beacon Systems Sdn Bhd) is an enterprise integration anchor in Malaysia, specializing in financial workflow orchestration, cloud application layers, Unattended Robotic Process Automation (RPA), and seamless e-Invoicing compliance middleware gateways.

## License

This project is open source under the MIT license.