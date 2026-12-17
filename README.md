# Tides' Season

A simple blog. No build step: just HTML, CSS and Markdown posts.

## Add a new post (2 steps)

1. **Copy** `posts/_template.md` → rename it, e.g. `posts/day-7-pointers-finally-clicked.md`
   (lowercase letters, numbers and dashes only) and write your post in Markdown.
2. **Add one entry** to the top of `posts/posts.json`:

```json
{
  "slug": "day-7-pointers-finally-clicked",
  "title": "Day 7: Pointers finally clicked",
  "date": "2026-12-07",
  "tags": ["Study", "C"],
  "summary": "One line that shows on the home page."
}
```

The `slug` must match the file name (without `.md`). Watch your commas in the JSON.
Add `"draft": true` to hide a post from the home page while you're still writing it.

Then commit and push — Vercel redeploys automatically in about 30 seconds.

## Images

Put images in `posts/img/` and use `![description](/posts/img/your-image.png)` in your post.

## Edit the About page

`posts/about.md`.

## Safety reminder

Never post student IDs, addresses, flags/answers from live CTFs, or screenshots with private info.
