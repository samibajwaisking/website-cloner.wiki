# Best Practices for High-Quality Cloning

To achieve a 1:1 replica of your target website, follow these professional guidelines:

### 1. Handling Dynamic Content
If a website uses heavy JavaScript (React/Vue/Next.js), wait for the page to fully load in your browser before providing the URL to the cloner. This ensures all DOM elements are rendered.

### 2. Image Asset Management
By default, the cloner preserves original image paths. 
* **Tip:** If you plan to host the site permanently, we recommend downloading the images and updating the paths to local directories for faster load times.

### 3. CSS Refactoring
While the v2.0 engine de-compiles Tailwind, it is best practice to:
* Review the generated `style.css` for any unused classes.
* Minify the CSS file before deploying to a production server.

### 4. Claude Prompting
When asking Claude to use this skill, be specific. Instead of saying "Clone this," try:
*"Clone the landing page of [URL], refactor all animations to native CSS, and ensure the layout is fully responsive."*