# Data Communication Assignment

This repository contains a single-page HTML presentation for a Data Communication
IA summary. The page is built in `index.html` with embedded CSS, inline media,
and external learning links, so it can be opened directly in a browser without a
build step.

## Overview

`index.html` presents Archilles Kwame Amankwah Ahwireng's data communication
assignment as a polished responsive web page. It combines a student profile,
course topic summaries, an animated electric telegraph diagram, a video embed,
personal inspiration notes, and assignment resource links.

## How to View

Open `index.html` in any modern web browser.

No package installation, local server, or build tool is required. Internet access
is only needed for Google Fonts, the embedded YouTube video, and the external
resource links.

## Page Sections

The page is organized with sticky navigation links to these sections:

- `#hero` - Student profile, assignment title, student ID, short bio, and call to action.
- `#topics` - Six key data communication topics: signals, transmission media, encoding, error handling, network models, and multiplexing/switching.
- `#telegraph` - Animated SVG diagram explaining the electric telegraph as an early long-distance communication system.
- `#video` - Embedded YouTube overview of data communication and networking concepts.
- `#inspiration` - Personal motivation, career interests, and four inspiration pillars.
- `#resources` - Turnitin download, GitHub repository link, LinkedIn profile, and further reading links.

## Main Features

- Self-contained static HTML page with all styles inside `index.html`.
- Responsive layout with a mobile breakpoint at `768px`.
- Sticky top navigation with smooth in-page scrolling.
- Inline profile image and embedded Turnitin document download.
- Animated SVG telegraph illustration with signal pulse motion.
- External references to GitHub, LinkedIn, Forouzan, Cisco, Coursera, Google Fonts, and YouTube.

## File Structure

```text
.
|-- README.md
|-- index.html
```

The root `index.html` is the primary page documented here.

## Editing Notes

- Update student details in the `#hero` section.
- Replace the profile image by changing the `img src` inside `.profile-frame`.
- Edit topic summaries in the `#topics` cards.
- Update the video by replacing the YouTube embed URL in the `#video` iframe.
- Change resource links in the `#resources` section.
- Adjust colors in the CSS `:root` variables near the top of `index.html`.

## Deployment

Because the project is static, it can be deployed on Vercel without a build
step.

Recommended Vercel settings:

- Framework Preset: `Other`
- Root Directory: `.`
- Build Command: leave empty
- Output Directory: `.`

After importing the GitHub repository into Vercel, every push to `main` will
trigger a new deployment.
