# Spotify Clone

A responsive web-based UI clone of the Spotify desktop player built with semantic HTML5 and vanilla CSS3, replicating the dark-theme sidebar navigation, recommendation card grids, sticky header controls, and persistent bottom music playback bar.

- **Live Deployment**: [https://itsdewendra.github.io/Spotify-Clone/](https://itsdewendra.github.io/Spotify-Clone/)
- **Repository**: [https://github.com/itsdewendra/Spotify-Clone](https://github.com/itsdewendra/Spotify-Clone)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Screenshots](#screenshots)
- [Local Preview](#local-preview)

## Overview

This static frontend project focuses on layout fidelity and CSS responsiveness, organizing the viewport into a fixed navigation sidebar, scrollable content shelf, and pinned playback bar that adapt smoothly across desktop and smaller viewports using media queries.

## Features

- **Navigation Sidebar**: Home, Search, and Your Library controls paired with playlist and podcast discovery callouts.
- **Sticky Top Action Bar**: Navigation history arrows, Explore Premium / Install App controls, and profile avatar.
- **Categorized Card Shelves**: Sections for Recently Played, Trending Now, and Popular Artists using local artwork stored under `Assets/`.
- **Bottom Music Player**: Track metadata, playback control buttons, progress slider styling, and volume controls.
- **Responsive Breakpoints**: CSS media queries in `styles.css` adapt card visibility and header actions across viewport widths.

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Markup | HTML5 (`index.html`) |
| Styling | Vanilla CSS3 (`styles.css`, Flexbox, Grid, Media Queries) |
| Fonts and Icons | Google Fonts (`Montserrat`), Material Symbols Rounded, Font Awesome (`v6.4.0`) |

## Project Structure

```text
Spotify-Clone/
|-- index.html                          # Application layout and card shelves
|-- styles.css                          # Dark theme styling and responsive rules
|-- Assets/                             # Album covers, UI icons, and logo assets
|-- Screenshot 2023-10-14 111426.png    # Overview screenshot
`-- Screenshot 2023-10-14 111451.png    # Music player bar screenshot
```

## Screenshots

### Desktop Overview

![Spotify Clone Overview](<./Screenshot 2023-10-14 111426.png>)

### Music Player and Controls

![Spotify Clone Music Player](<./Screenshot 2023-10-14 111451.png>)

## Local Preview

```bash
git clone https://github.com/itsdewendra/Spotify-Clone.git
cd Spotify-Clone
npx serve .
```
