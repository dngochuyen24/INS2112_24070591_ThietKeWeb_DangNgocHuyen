# Midterm Review

## Mistake 1: Relative file paths for images and CSS
- **My answer:** Used absolute paths like `/css/style.css` or forgot the folder name in `src="image.jpg"`.
- **Correct answer:** Use relative paths from the current HTML file, such as `href="css/style.css"` and `src="clb-pickleball.jpg"`.
- **Why:** Leading slashes or wrong folder levels break links when opened locally or hosted in a subdirectory on GitHub Pages.
- **Where to review:** ebook/03-links-images.md, section Relative Paths

## Mistake 2: Using `<div>` instead of semantic HTML5 elements
- **My answer:** Wrapped header, navigation, main content, and footer inside generic `<div class="...">` tags.
- **Correct answer:** Use semantic elements (`<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`).
- **Why:** Semantic tags give structure and meaning to the document for screen readers and search engines.
- **Where to review:** ebook/05-semantic-html.md, section Semantic Layout

## Mistake 3: Forgetting fallback fonts in CSS
- **My answer:** Wrote `font-family: 'Poppins';` without quotes or a fallback list.
- **Correct answer:** Write `font-family: 'Poppins', Arial, sans-serif;`.
- **Why:** If the web font fails to load or the browser is offline, the fallback ensures readable typography.
- **Where to review:** ebook/07-typography.md, section Font Stacks