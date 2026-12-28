# Media Portfolio

A personal portfolio website for my photography and videos. Single HTML page with plain CSS and JavaScript: no frameworks, dependencies to install, or build step.

## Features

- **Two sections:** Videobook and Photobook (access from menu in top-right corner).
- **Lightbox:** click any photo or video to view it larger; press `Esc` or click the dark background to close.
- **Two types of video:** YouTube embeds and self-hosted MP4 files.
- **Lazy loading:** photos and videos load as you scroll to them.
- **Responsive layout:** the grids collapse to one column on phones.

## Project structure

```
.
├── index.html      # The whole site: markup, styles, and scripts
├── button.png      # Menu button icon
├── images/         # Photos (.jpg)
├── posters/        # Video thumbnails (.png)
└── videos/         # Self-hosted videos (.mp4)
```

## To Run

Run locally. From the repository folder, start a local server:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Add content

Items appear in the order they are listed in `index.html`.

### Photo

Put the file in `images/`, then add a line inside `<div class="gallery">`:

```html
<img src="images/my-photo.jpg" alt="Short description" loading="lazy">
```

### YouTube video

Put a thumbnail in `posters/`, then add this inside `<div class="video-gallery">`. The video ID is the part after `v=` in the YouTube link.

```html
<button type="button" class="video-card" data-youtube-id="VIDEO_ID">
    <img src="posters/my-video.png" alt="Video title" loading="lazy">
</button>
```

### Self-hosted video

Put the video in `videos/` and a thumbnail in `posters/`, then add this inside `<div class="video-gallery">`:

```html
<video
    data-src="videos/my-video.mp4"
    muted
    loop
    playsinline
    preload="none"
    poster="posters/my-video.png"
></video>
```

Use `data-src`, not `src`, so the video only loads when it is scrolled into view. GitHub blocks files over 100 MB, so upload longer videos to YouTube instead.

## Customize

| What | Where in `index.html` |
| --- | --- |
| Background color | `background-color` under `body` |
| Font | The Google Fonts `<link>` and each `font-family` rule |
| Section titles | The `<h1>` in `#page-home` (photos) and `#page-video` (videos) |
| Section shown first | Move the `active` class to the other `.page` element |

## Deploy

The site is fully static, so any static host will work, including GitHub Pages. Upload the files with the folder structure above and keep `index.html` at the top level.

## Credits

Photos and videos by SW. Typeface: [Twinkle Star](https://fonts.google.com/specimen/Twinkle+Star) from Google Fonts.
