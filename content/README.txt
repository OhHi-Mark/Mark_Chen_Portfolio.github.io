HOW TO EDIT YOUR PORTFOLIO
==========================
You never need to touch index.html. Everything lives in this "content" folder.

1. Your name, tagline, the heading above the project cards (projectsHeading), About text, email, phone, LinkedIn and GitHub link
   (these also fill the hover menus in the top bar; leave a value as "" to hide it)
   -> edit content/site.json

2. Edit a project
   -> open content/projects/<project-name>/project.json
      title    : project name
      tagline  : one short sentence
      tags     : list of technologies, e.g. ["Python", "Flask"]
      demo     : link to the live project ("" hides the link)
      repo     : link to the GitHub repo ("" hides the link)
      image    : file name of the picture in the SAME folder (e.g. "cover.jpg" or "cover.png")
      description : list of paragraphs for the project's own page
      blocks   : the picture + description sections on the project's page (see below)
   -> pictures should be .jpg or .png files (not .svg).
   -> to change the picture, drop a new image into that folder and
      put its file name in "image". (16:9 landscape works best.)

   PICTURE + DESCRIPTION BLOCKS (project page)
   -> "blocks" is a list. Each block has a "title", "text" and "image"
      (image file lives in the project's folder). Blocks alternate picture-left /
      picture-right automatically. Add a block by copying one {...} entry
      (and its comma). Leave out "image" for a text-only block, or leave out
      "title" and "text" for a picture-only block. "text" can also be a list of
      paragraphs: ["First paragraph", "Second paragraph"].

3. Add a project
   -> copy any folder inside content/projects/, rename it (no spaces),
      edit its project.json and swap the picture,
      then add the folder name to the "projects" list in content/site.json.
      The order in that list is the order on the page.

4. Remove a project
   -> delete its name from the "projects" list in site.json (and the folder).

Tip: JSON is picky. Keep the quotes and commas, and no comma after the last item.
Note: the page loads these files with fetch(), so it works on GitHub Pages
but not when you double-click index.html. To preview locally, run
"python3 -m http.server" in this folder and open http://localhost:8000
