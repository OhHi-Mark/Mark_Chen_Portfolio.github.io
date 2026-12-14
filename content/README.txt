HOW TO EDIT YOUR PORTFOLIO
==========================
You never need to touch index.html or project.html. Everything lives in this
"content" folder. Pictures must be .jpg or .png (videos: .mp4).

1. YOUR DETAILS (home page)  ->  content/site.json
   name, tagline, projectsHeading, aboutTitle, about (a list of paragraphs),
   skills (list), languages (list), interests (list), email, phone, linkedin, github.
   experienceHeading + experience = the cards above the projects. Each entry:
      name, dates (small line above the name), role (one line under it),
      image (a .jpg/.png in content/experience/), url (optional, adds a "Learn more" link).
   Leave a value as "" (or delete it) to hide it.

2. EDIT A PROJECT  ->  content/projects/<project-name>/project.json
      title, tagline     : name and one short line (shown on the card)
      status             : "Complete" or "In progress"
      tags               : list of technologies
      demo / repo        : links ("" hides them)
      image              : the cover picture (file in the same folder)
      description        : list of paragraphs for the Overview
      blocks             : the sections of the project page (see below)

3. BLOCKS (the sections on a project page). Each block can use any of these:
      "title"   : section heading
      "text"    : a paragraph, or a list of paragraphs
      "list"    : bullet points, e.g. ["First", "Second"]
      "links"   : [{ "text": "Read more", "url": "https://..." }]
      "columns" : cards side by side, e.g. [{ "title": "Role", "list": ["a", "b"] }]
      "image"   : ONE picture shown beside the text (alternates left/right)
      "images"  : several pictures/clips as a swipeable strip under the text.
                  Each entry is a file name, or { "src": "file.jpg", "caption": "..." }
                  Click a picture to view it large. .mp4 files play as silent loops.
   Leave out what you don't need. A block with only "images" is a picture strip.

4. ADD A PROJECT: copy a folder in content/projects/, rename it (no spaces),
   edit its project.json and swap the pictures, then add the folder name to the
   "projects" list in site.json. The order of that list is the order on the page.
5. REMOVE A PROJECT: delete its name from that list (and the folder).

Tips
- JSON is picky: keep the quotes and commas, and no comma after the last item.
- Big photos slow the site down. Resize to ~1600px on the long edge first.
- The page loads these files with fetch(), so it works on GitHub Pages but not
  when you double-click index.html. To preview locally, run
  "python3 -m http.server" in this folder and open http://localhost:8000
