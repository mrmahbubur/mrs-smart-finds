# Blogger connection setup — MRS Smart Finds

## Connected publication

This storefront's Blog & Guides page is configured to read public posts from:

- Blogger publication: https://mrxshahin.blogspot.com/
- Storefront blog page: https://YOUR-RENDER-SERVICE.onrender.com/blog.html

The Render address above is a placeholder. Replace it with the actual Render Web Service URL shown in the Render dashboard.

## What is already implemented in this repository

- Added `blog.html`, a responsive article listing that reads the public Blogger posts feed.
- Added a Blog & Guides navigation link to `index.html` and `search.html`.
- Added the Blogger integration details to `README.md`.
- Blogger articles are loaded from the public JSONP feed; no API key or paid Blogger plan is required.
- Product catalogue, product search and Node.js API routes remain on Render.

## Finish the Blogger-side link

Blogger account access is not connected to this coding workspace, so the Blogger layout itself has not been edited. In Blogger:

1. Open the blog at https://www.blogger.com/.
2. Choose the publication you want to use.
3. Go to **Layout**.
4. Add a **Link List** gadget in the header/menu area (or edit the existing Pages/Link List gadget).
5. Add a link named **MRS Smart Finds Store** with the actual Render storefront URL.
6. Add a second link named **Browse Products** pointing to the Render URL plus `/search.html`.
7. Save the layout and check the links on mobile.

Suggested short Blogger description:

> Practical buying guides, product explainers and useful shopping updates from MRS Smart Finds. Explore the full product catalogue and retailer links on our store.

## If you want to use another Blogspot publication

Edit the `BLOG_URL` constant near the top of the script in `blog.html` to the base URL of the other public Blogspot blog, for example:

```js
const BLOG_URL = 'https://your-blog-name.blogspot.com';
```

Keep the trailing slash off the URL. The blog must be public and its posts feed must be enabled.

## Deployment and verification

Render should redeploy automatically after GitHub receives these commits if auto-deploy is enabled for the connected `main` branch. Once deployment finishes:

- Open `/blog.html` on the Render domain.
- Confirm recent public Blogger posts appear.
- Open one article; it should lead to its Blogger permalink.
- Check the Store home and Product Search navigation for **Blog & Guides**.

If the feed is empty or blocked, confirm the Blogger blog is public and that **Settings → Site feed → Allow blog feed** is not set to None.
