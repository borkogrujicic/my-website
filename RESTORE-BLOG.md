# Restore Blog

The blog is hidden from navigation but all files are intact. To restore:

1. **Header** (`src/components/Header.astro`): Add to `navItems` array:
   ```js
   { href: "/blog", label: "Blog" },
   ```

2. **Footer** (`src/components/Footer.astro`): Add to `pages` array in `footerLinks`:
   ```js
   { href: "/blog", label: "Blog" },
   ```

Blog pages, content, and RSS feed at `/rss.xml` remain unchanged.
