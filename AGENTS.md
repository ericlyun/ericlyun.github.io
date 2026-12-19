# Repository Guidelines

## Homepage News

The home page (`_pages/about.md`) must show exactly the 12 most recent entries from the full News list (`_pages/news.md`), in newest-first order. When updating the full list, update the home page to match and drop any entries that fall outside the latest 12.

## Updating from Word Documents

When the user provides Word documents (`.docx`) for homepage updates, complete the full workflow automatically (only pausing to confirm unhighlighted edits):

1. **Extract highlights accurately**: Parse `word/document.xml` (and `word/_rels/document.xml.rels` for hyperlinks) and inspect `<w:highlight>` (plus `<w:shd>` / track changes `<w:ins>`, `<w:del>`) on actual text runs (`<w:r>`, `<w:hyperlink>`). Ignore `<w:highlight>` that only appears in empty paragraph-mark properties (`<w:pPr><w:rPr>`).
2. **Apply highlighted changes directly**:
   - Follow existing Markdown formatting conventions in `_pages/about.md`, `_pages/news.md`, and `_pages/publications.md` (e.g., bold `**Yun Liang**` and venue acronyms, keep `[J#]`/`[C#]` table formatting, and renumber entries when inserting new papers).
   - Skip duplicates that already exist on the site (e.g., an award already listed in `_pages/about.md`).
   - Do **not** blindly copy hyperlinks from Word documents: skip private submission/review URLs (e.g., `hotcrp.com`) and accidental wrong/spam venue links (e.g., `waset.org`), and mention skipped links in the final summary.
   - Keep `_pages/about.md` News synced to exactly the 12 most recent entries from `_pages/news.md`.
3. **Confirm unhighlighted changes**: If any unhighlighted portions appear to need changes, do not modify them—ask the user for confirmation before applying them.
4. **Build and visually verify**: Before committing, build the site into a scratch directory and inspect headless Firefox screenshots of all modified pages (see **Local Preview & Visual Verification** below).
5. **Commit and push**: Once verified and no unhighlighted changes are pending confirmation, check `git status` and `git diff`, commit only the intended changes, and push to `origin master`. (If there are pending unhighlighted edits needing confirmation, pause and ask the user first.)

## Local Preview & Visual Verification

This Fedora environment runs Ruby `4.0.x`, while `Gemfile` pins `github-pages 223` (`jekyll 3.9.0`, `liquid 4.0.3`). Gems are installed under `/home/andy/.local/share/gem/ruby/gems/` (native extensions require `ruby-devel`).

- **Build command (without modifying `Gemfile`/`Gemfile.lock`)**:
  - `bundle exec jekyll` fails directly because no `jekyll` binstub is generated, Ruby 4.0 removed default stdlib gems (`csv`, `bigdecimal`, etc.), and Ruby 4.0 removed `Object#tainted?` / `untaint` / `taint`.
  - Write a temporary shim in a scratch directory:
    `class Object; def tainted?; false; end; def untaint; self; end; def taint; self; end; end`
  - Run `bundle exec ruby` with `-I` for `/usr/share/gems/gems/*/lib` and `/usr/lib64/gems/ruby/*`, `-r <scratch>/taint_shim.rb`, and execute `/home/andy/.local/share/gem/ruby/gems/jekyll-3.9.0/exe/jekyll build --config _config.yml,_config.dev.yml --destination <scratch>/_site`.
- **Serve on port `4000`**: `_config.dev.yml` sets `url: http://localhost:4000`, so the local preview HTTP server must listen on `127.0.0.1:4000` for CSS, fonts, and images to load.
- **Headless Firefox screenshots**:
  - Use `firefox --headless --no-remote --profile <fresh-temp-dir> --window-size=WxH --screenshot=<out.png> <url>`.
  - Use a **separate temporary profile directory for each page** to avoid lock conflicts with an already-running Firefox instance and avoid blank/cached captures.
  - Because Firefox `--screenshot` does not scroll to URL fragments (e.g., `#conference-papers` on `/publications/`), verify deep anchor sections using a temporary HTML copy inside `<scratch>/_site` and delete it afterward.
  - Visually inspect the captured screenshots with `read_file` before committing.
