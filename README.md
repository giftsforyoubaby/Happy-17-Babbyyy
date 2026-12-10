# For Jaanu, with love

A responsive static birthday scrapbook made with plain HTML, CSS, and JavaScript. No build tools or server required.

## Personalize it

1. Replace the bracketed prompts in `index.html` with your own details. Keep only memories that are true for you both. The timeline currently mentions your first hug and holding hands, the two memories you shared.
2. Edit the five letter messages in `script.js` if you want to make them more personal.
3. Add a `photos` folder alongside `index.html`. Copy in your pictures and name them `photo-1.jpg`, `photo-2.jpg`, and `photo-3.jpg` (or change the names below to match). Use JPG, PNG, or WebP.
4. In `index.html`, replace each `.photo-placeholder` div with an image, for example:

   ```html
   <img class="photo-image" src="photos/photo-1.jpg" alt="Describe the moment in this photo">
   ```

   Add this to `style.css` if using image tags:

   ```css
   .photo-image { width: 100%; height: 250px; object-fit: cover; display: block; }
   @media (max-width: 680px) { .photo-image { height: 300px; } }
   ```

5. Edit the photo captions beneath each image in `index.html`. Replace the bracketed timeline notes and the ten things list with details only you know.

## Preview

Open `index.html` in any modern browser. Google Fonts load online; system serif and sans-serif fallbacks work offline.

## Publish with GitHub Pages

Create a GitHub repository, add the contents of this folder to its root, and push to the default branch. In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select the default branch and `/ (root)`, then save. GitHub Pages will show the published address when deployment finishes. Keep personal photos in the repository only if you are comfortable making them publicly accessible.
