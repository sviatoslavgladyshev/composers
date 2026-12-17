# Музыкальная география · Musical Geography

An educational website about classical composers. It covers 48 composers from the Baroque to the 20th century, from Bach and Handel to Prokofiev, Sviridov and Piazzolla, and lets students explore them alphabetically or by country.

The site is in Russian.

## What's inside

- **Home page with two views:** alphabetical, or grouped by country with flags, plus search
- **A page for each composer:** a biography as a timeline, portraits, best-known works and recordings to listen to (84 audio tracks across the site)
- **Plain HTML, CSS and JavaScript:** no framework and no build step, so it runs from any static host or straight from a folder

## Structure

```
index.html            Home page: alphabetical and by-country views
<composer>/index.html  One page per composer
<composer>/images/     Portraits and illustrations
<composer>/music/      Audio excerpts
```

## Running it

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```
