# 🎵 Greatest Hits Central

**A few legendary songs. A little music discovery. One place to explore.**

A responsive music website I built with **HTML, CSS and vanilla JavaScript**. Browse classic tracks, discover the artists behind them, and explore embedded playlists and performances.

**[Explore the live site](https://abijeason.github.io/greatest-hits-central/)** · [Meet the artists](https://abijeason.github.io/greatest-hits-central/artists.html)

[![Greatest Hits Central homepage](homepage.png)](https://abijeason.github.io/greatest-hits-central/)

## Take a look around

- **Timeless Tracks:** browse twelve classic songs in a horizontal carousel with album artwork and short descriptions.
- **Music Legends:** click an artist’s name to reveal their biography.
- **Listen and watch:** explore an embedded Spotify playlist and a YouTube performance compilation.
- **Contact demo:** try browser-side form validation and an on-page confirmation, alongside an embedded map.
- **Responsive layout:** explore the site across screen sizes, with smooth scrolling and a back-to-top button.

## What I built

I put together the page layouts, visual styling and JavaScript interactions, including the track carousel, expandable biographies and contact-form feedback. This project gave me practice with responsive CSS, DOM events and integrating third-party embeds.

**Stack:** HTML5 · CSS3 · JavaScript  
**Hosting:** GitHub Pages

## Run locally

Clone the repository and serve it with Python 3:

```sh
git clone https://github.com/Abijeason/greatest-hits-central.git
cd greatest-hits-central
python3 -m http.server 8000
```

Open **[localhost:8000](http://localhost:8000)** in your browser. No packages or build step are required.

<details>
<summary><strong>📂 Explore the files</strong></summary>

| Files | Purpose |
| --- | --- |
| `index.html`, `style.css` | Homepage, track carousel and playlist |
| `artists.html`, `artistpage.css` | Artist biographies and performance video |
| `contact.html`, `contactpage.css` | Contact-form demo and map |
| `images/` | Album artwork, artist images and SVG icons |

JavaScript is included within the HTML pages.

</details>

## Project notes

This is a student frontend project for a fictional music platform. The contact form displays a local confirmation; it does not send messages or store submissions. Spotify, YouTube and map embeds need an internet connection and may depend on the provider’s availability.

Music, artist imagery and third-party branding belong to their respective owners.

Built by **[Abhishek Yadav](https://github.com/Abijeason)**.

