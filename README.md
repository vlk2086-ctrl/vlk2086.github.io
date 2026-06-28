# Valarie Kite — Research Portfolio

A static portfolio site. The home page (`index.html`) introduces the work and
links to five self contained case study pages, each in its own folder.

## Structure

```
/
  index.html                         landing / about page
  .nojekyll                          serve files as is on GitHub Pages
  general-education-renaissance/     01  mixed methods doctoral study
  critical-thinking-study/           02  qualitative interview study
  student-health-wellness/           03  focus group study
  curriculum-process-improvement/    04  systems and process design
  cas-process-improvement/           05  UX research and process improvement
```

Each case study page is fully self contained: slides and images are embedded,
and source documents live in that folder's `downloads/` (or `source-collateral/`
for the career services study). The General Education Renaissance page cross
links to the Critical Thinking study; both must stay siblings at the root.

## Publishing on GitHub Pages

1. Create a repo. For a root domain, name it `yourusername.github.io`.
2. Commit everything in this folder, preserving the structure above.
3. Settings → Pages → source: `main` branch, root folder.
4. The site goes live at `https://yourusername.github.io/`.

## Before publishing

- Replace `REPLACE_WITH_EMAIL` and `REPLACE_WITH_LINKEDIN_URL` in `index.html`.
- Confidentiality: `critical-thinking-study/downloads/Critical_Thinking_Interview_Protocol.docx`
  names the interview participant, while the page itself keeps them anonymous.
  Decide whether to ship that file as is, replace it with a redacted version,
  or remove it from downloads before this goes public.
