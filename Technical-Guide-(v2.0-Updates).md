# Technical Documentation (v2.0)

Version 2.0.0 represents a major engine refactor, focusing on eliminating modern web development bottlenecks like heavy libraries and build steps.

## 1. GSAP to Native CSS Engine
One of the most powerful features of v2.0 is the automatic conversion of GSAP (GreenSock) animations.
* **Mechanism:** The tool scans for GSAP timelines and maps them to standard `@keyframes`.
* **Optimization:** It utilizes `IntersectionObserver` to ensure animations only run when visible, improving browser performance.

## 2. Tailwind De-compiler
Stop worrying about utility-class bloat.
* **Function:** It reads compiled Tailwind classes from the DOM and refactors them into semantic, readable Vanilla CSS.
* **Benefit:** You get the styling of Tailwind without needing the Tailwind engine or a build process.

## 3. Granular Component Isolation
You can now clone specific parts of a website instead of the whole page.
* **Usage:** Simply tell the skill: *"Extract the pricing table from [URL]"*.
* **Precision:** The cloner identifies the parent container, child elements, and all associated scoped styles for that section only.

## 4. Zero-Dependency Output
The final code provided by this skill is:
* 100% Vanilla JS.
* Standard CSS3.
* No external CDNs or libraries required.
