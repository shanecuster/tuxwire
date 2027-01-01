# Changelog

Notable changes to tuxwire, in the same voice as the project's own commit
messages — what changed and why, not just what.

## Unreleased

### Changed

- **The banner is bold.** The `tuxwire` wordmark at the top is now drawn in
  bold, in the same color as before, so it stands out more without changing
  its shape. It matches the bold logo in the Android app.
- **A blank line separates the articles.** Every article in the list (topic,
  Saved, History and search views) now ends in an empty spacer line, like the
  feed list, so neighbouring entries are easier to tell apart. An article takes
  three lines (four in Saved when it has a note), so fewer fit on screen and
  the list scrolls a little sooner. The selection highlight stops before the
  gap.
- **The sidebar is a flat feed list, like the Android app.** Every feed is
  listed A-Z (ignoring case) as its name, `N unread`, and its `[category]`, with
  an **All feeds** row on top. A feed with unread articles is drawn in the unread
  color, a fully read one in the read color. `Tab` / `Shift+Tab` filter the list
  to one category (the top row becomes **All [category]**) and cycle back to all
  feeds. This replaces the expandable category tree, so `Left`/`Right`/`h`/`l`
  no longer expand or collapse anything. The permanent Keys box is gone, so the
  list gets the whole left column (30% wide, up from 25%) above the Colors
  legend. Every configured feed is listed, even one that has never fetched an
  article, and a feed or category added with `a` appears straight away (no
  restart). `sources.toml` keeps its own order.
- **`r` refreshes what is selected.** On a feed row it refreshes just that feed
  (handy for one that fails and needs another try), on **All [category]** the
  whole category, and on **All feeds** everything, like `N`.
- **New articles are blue.** A new color slot, `accent_new` (a blue for each
  built-in theme, optional in `theme.toml`), colors the titles of articles a
  refresh just found, until they are read, and the `✦` marker. The shared
  `tuxwire-core` palette gains this slot, so the Android glue needs one matching
  line when it updates core.
- **Two-line footer.** The upper line lists the everyday keys (`? help` and `q quit` first),
  the lower line keeps the refresh/notice message and the feed list path. A
  notice no longer replaces the hints.

### Added

- **`?` opens a Help popup listing every key**, grouped (moving around,
  articles, views, feeds, look and files), including the ones that left the
  front screen such as `i` (icon mode) and `t` (theme). `j`/`k` scroll it in a
  short terminal; `Esc`, `q` or `?` closes it.

### Fixed

- **HTML codes in Atom titles.** An Atom title that says `type="html"` (WordPress
  News, for one) showed codes such as `&#8220;Vince&#8221;` instead of the quote
  marks. Such titles are now cleaned the same way summaries already were: codes
  become characters and any tags are dropped. Titles that say they are plain
  text, and all RSS titles, are left as written.
- **Accented letters written as names.** Text that spells them as names
  (`D&eacute;j&agrave; vu`, `M&uuml;nchen`, `Espa&ntilde;a`) showed the names.
  The reader now knows the whole HTML 4 Latin-1 list (about 100 letters and
  symbols such as `&euro;`), so French, German and Spanish feeds read as words.
  A name it still doesn't know is left as written.
- **Articles whose address was corrected no longer appear twice.** After the
  link fixes below, a feed that had been stored with a wrong address (Blogger's
  raw-XML link, or a relative link) would have listed each of its articles a
  second time. A refresh now gives the old copy its corrected address instead,
  keeping its read state, when exactly one article from the same feed has the
  same title and date and the feed no longer lists the old address. Saved and
  noted articles are left as they are, because sync identifies them by address,
  so those keep their old address and the corrected copy is added beside them.
  Feeds with no dates aren't matched.
- **"Open in browser" works for Blogger and similar feeds.** An article's
  address is now the entry's real page (its `alternate` link) instead of the
  first link listed, which on Blogger was the raw Atom XML. Articles from such
  feeds get their correct address the next time the feed refreshes.
- **Relative article links work.** A feed that writes `/post5.html` instead of a
  full address now gets it joined onto the feed's own address, so it opens, and
  two sites with the same relative path are no longer mixed up.

- **Renaming a feed no longer hides its older articles.** A feed row in the
  sidebar is now found by the feed's address, not its name, so changing
  `name = ...` (or the topic) in `sources.toml` keeps every article that feed
  ever fetched in its own row. Articles stored before addresses were recorded
  still match by name. The topic row is unchanged: it filters by topic, as
  before. Core gains `Storage::articles_by_feed_or_name`. Android already
  worked this way.

### Added

- **`N` refreshes every feed at once** (terminal). `r` still refreshes only the
  selected topic; `N` fetches every feed in the active list, all topics, like the
  Android app's "refresh all". Downloads run a few at a time (the shared
  `fetch_all`), new articles and feeds get their markers, and the footer reports
  failures as with `r`. The footer says "Refreshing N feed(s)..." while it works and
  "Refreshed N feed(s) · M new article(s)" (or "nothing new") when it is done.
- **A 403 now says what to try.** When a site answers HTTP 403 (it turns away
  programs but lets a browser in), the message adds: "the feed link is not working
  for apps like tuxwire. Try saving the feed from your browser and adding it as a
  file instead". Other errors (404, 500, ...) are unchanged. Both apps get it, since
  the text comes from the shared core.
- **Stats screen** (`g` in the terminal). Cards for Read, Unread, Feeds (all
  lists added up), Notes, Saved and the reading streak, a chart of reads per
  week (12 weeks), and the topics and sources you have read the most. All the
  numbers come from the shared core (`tuxwire_core::stats::compute_stats`), so
  the Android app can show the same figures. The chart and streak start from
  the day real read times began being recorded; older reads still count in the
  Read total. Reads recorded on another device (read marks) count in the total
  and chart but not in the top lists, since the article is not on this device.
- **A marker beside feeds that got new articles** (terminal sidebar). After a
  refresh, each feed with new articles shows the same new-article icon as the
  article list (`Icon::New`), and so does its topic, so you can see at a glance
  which of a long feed list has something new. The marker clears when you act
  in that feed's article list (`j`, `k` or `Enter`), whether or not you read
  anything; moving the cursor past a feed does not clear it, so you can scroll
  the list looking for markers. With a topic selected, acting clears all of its
  feeds. It lives in memory only, so a restart starts clean. Core gains
  `Storage::article_origins` (new article IDs to their topic, source and feed
  address) for the Android app to use too.

- **Import a feed from the bytes of a file** (shared core, for the Android app's
  "Import from file"). `import_feed_bytes` parses the file, stores the feed
  under a stable key such as `import:overtake`, and stores its articles. A
  second import of a newer copy updates the same feed and adds only what is
  new. Imported feeds are skipped by refresh (nothing to download) and, like
  file sources, are left out of OPML export and feed-list sync.

- **Feeds from a file (`type = "file"`)**, for sites that block programs but
  serve the feed to a browser (OverTake.gg answers 403 to tuxwire and curl).
  Save the feed from your browser, then press `a` and type its path
  (`~/Downloads/index.rss`), or add the source to `sources.toml` by hand. The
  file is read on every refresh. Terminal only: left out of OPML export and
  feed-list sync. The parsing now lives in shared core as bytes-in functions
  (`parse_feed_bytes`, `articles_from_feed`) so Android can reuse it later.

### Fixed

- **A newly added feed showed no articles until the next refresh**, which made
  the app look broken. Adding a source (terminal `a`, Android "save") now
  fetches that one feed straight away. If the download fails the feed is still
  saved, and the message says why.

- **Feeds that sent an empty page to tuxwire** (System76's blog, for one)
  failed with "unable to parse feed: no root element". Requests now send a
  `User-Agent: tuxwire/<version>` header, which such sites expect. Failures are
  also reported honestly: "answered HTTP 403" or "sent an empty reply" instead
  of an XML parse error. Applies to the terminal app and the Android app alike.
- **Feeds in older encodings** (declared as ISO-8859-1 in the feed's XML line)
  keep their accents: the parser now gets the raw bytes. Downloads also have
  size limits (20 MiB per feed, 2 MiB of a page searched for feed links).

### Changed

- **Deleting or replacing anything now asks first.** Emptying the note box on an
  article that has a note asks "Delete note?" before deleting it, and `E` asks
  "Replace export?" when the export file already exists (the file is rewritten
  from scratch, so hand edits would be lost). A plain `y` confirms; any other
  key cancels.
- **Pressing `s` on an article that is already saved no longer moves its save
  date forward.**
- **`E` now tells you when you are in the wrong view.** Export only works from
  the Saved view (`S`); pressing `E` anywhere else used to do nothing, which
  looked like a broken key. It now shows "Export works from the Saved view:
  press S, then E". The sidebar legend reads "export (S view)".
- **The saved-articles export (`E`) now has two sections**: saved articles
  without a note, as a short list, then the notes in full, newest first, with
  counts. A new `include_unnoted` setting in `export.toml` (default on) leaves
  the first section out when you only want your notes. The text is now built by
  the shared core crate, ready for the Android app to write the same file.

### Added

- **Read marks sync (optional, off by default).** Which articles you have opened
  can now be shared between your devices, so one you read on your phone shows as
  read in the terminal app and the other way round. It has its own switch
  (`read_marks = true` in `sync.toml`) because it records what you read, and it
  only works while sync itself is on. Only articles opened in the last 90 days
  are sent, nothing is deleted from your server, and an article can be opened
  but never marked unread. If another device read an article this one has not
  downloaded yet, it is marked read when it arrives. Adds a column and a small
  table (migration 011): back up `~/.local/share/tuxwire/` first.

- **Read Later.** A list of links to come back to, kept apart from Saved (which
  is a permanent archive with notes). Press `L` to open it, `R` on any article
  to put it there, and `p` to paste any web address: tuxwire fetches the page's
  title and asks every time whether to **read it later**, **save it**, or do
  neither. In the list, `Enter` opens a link and marks it read (it stays, in the
  usual read colour), `s` saves it permanently, and `x` asks before discarding.
  The list syncs with your CouchDB on the same switch as saved articles, so it
  is the same on every device; saving a link syncs as an ordinary saved
  article. Only web addresses (`http://`, `https://`) are accepted. Adds
  migration 010 (back up your database first); builds that do not know the list
  ignore its documents.

- **`tuxwire sync --reset`.** When you point sync at a different server or
  database, run this once first. It asks `[y/N]`, then forgets what sync already
  sent and received so the next sync starts fresh. Saved articles, notes and
  feeds are not touched, and the server is not contacted. (The Android app does
  this by itself when you change the address or database.)

- **Optional feed-list sync in the terminal app.** With `feeds = true` in
  `sync.toml` (off by default, separate from saved-article sync), `tuxwire sync`
  adds the feeds your other devices added to your feed list, and asks `[y/N]`
  about each feed another device removed. A yes does not delete: the feed's
  block in the list file becomes `#` comments, with a note on how to undo it.
  From something that is not a terminal it only lists the removals. `c` in the
  reader says how many feeds were added (restart to load them) and how many
  removals are waiting. `feed_list = "main"` picks which list is mirrored
  (default: the first). Renames, topic changes and Reddit sources are not synced.

- **Groundwork for optional feed-list sync (core only, nothing to see yet).**
  The shared core can now mirror your feed list between devices through the
  same CouchDB server, so a feed you add on your phone can appear in the
  terminal app and the other way round. It has its own switch, off by default,
  apart from saved-article sync, because a feed list shows what you read. Feeds
  another device added are offered to the app to add; a feed another device
  *removed* is only listed, for the app to ask you about: nothing is ever
  removed by sync on its own. Not synced: renames, topic changes, Reddit
  sources. Migration 009 adds one small bookkeeping table; back up your
  database before first running a build that contains it. The terminal app and
  Android parts follow.

- **Optional CouchDB sync in the terminal app.** `tuxwire sync` copies saved
  articles and notes to and from a CouchDB server you run; `tuxwire sync --test`
  only checks the connection; `c` in the reader runs one sync and refreshes the
  list. Set it up in `~/.config/tuxwire/sync.toml` (see `tui/sync.toml.example`).
  It is off by default, never runs by itself, and the password stays out of
  `sync.toml`: it comes from `TUXWIRE_SYNC_PASSWORD` or a `password_file` that
  only you can read (anything more open is refused).

- **Groundwork for optional CouchDB sync (core only, nothing to see yet).** The
  shared core can now share saved articles and notes between devices through a
  CouchDB server you run yourself. It is off by default and has no screen yet, so
  nothing changes for you until the Android and terminal parts land. It insists
  on `https://` (plain `http://` only to this computer), keeps the password out
  of the database, logs and error messages, and does nothing at all while turned
  off. Migration 008 adds a change stamp to articles and a small bookkeeping
  table; back up your database before first running a build that contains it.
- **Un-save (`u`), always with a "are you sure?" first.** Saved something by
  mistake? `u` asks "Un-save?" and only a `y` does it. A note and a save are
  locked together: an article with a note shows a stronger warning (un-saving
  also deletes the note), and answering no tells you the note keeps it saved.
  Writing a note now saves the article too, so a note can never be hidden from
  the Saved view and the export. Core gains `Storage::unsave_article`.
- **`tuxwire import-opml FILE` and `tuxwire export-opml FILE`.** Bring a feed
  list in from another reader, or save yours, from the terminal. `--list NAME`
  picks one of your feed lists; otherwise the list you used last. Import adds
  only feeds you do not have yet and keeps the comments in `sources.toml`;
  export never overwrites an existing file (`-` prints to the screen). Nothing
  is downloaded: the new feeds' articles arrive the next time you open tuxwire.
- **Android: importing an OPML file now downloads the new feeds' articles** once
  at the end, so imported feeds do not look empty.

- **Paste a web page, get its feed.** Adding a source (`a` in the terminal app)
  now accepts a blog's address, not only its feed address. tuxwire reads the
  feed link the page advertises, or, if there is none, tries the usual
  addresses (`/feed`, `/rss.xml`, `/index.xml` and so on, at most 12 guesses).
  Comment feeds are skipped, and the confirm screen shows which address was
  found and how. Lives in `tuxwire-core` (`discover_feed`), so the Android
  app gets it too.

- **Faster refresh, and a time limit per feed.** Refreshing now downloads up to
  six feeds at the same time instead of one after another (results are still
  stored in order), and each feed has a 30-second limit, so a server that goes
  silent fails that one feed instead of stalling the whole refresh. Applies to
  the terminal app and the Android app alike.
- **OPML reader and writer in core** (`core/src/opml.rs`, used by the Android
  app's import/export; the terminal commands come later). Folders become
  topics, loose feeds go under "Uncategorized", Reddit sources export as their
  `.rss` address. Files are treated as untrusted: 2 MiB, 5000 feeds, 32 folder
  levels, `http`/`https` addresses only. No new dependency.
- **Multiple feed lists.** An optional `~/.config/tuxwire/lists.toml`
  defines named lists (e.g. "main" and "casual"), each a file in the
  `sources.toml` format. `f` opens a picker showing each list's name,
  file, and unread count, and switches instantly. Only the active list is
  fetched, at startup and on `r`, and `a` adds sources to it. The choice
  is remembered across restarts. A missing or broken list file is a footer
  message, and tuxwire falls back to another list instead of failing.
  Read, saved, and note state are shared across lists, and Saved, History,
  search, and export cover all of them. With no `lists.toml` (or one list)
  nothing changes.
- **Feed list path in the footer.** "Feed List: ~/.config/tuxwire/…" on the
  right of the footer (the file icon in Nerd mode), cut from the left to
  keep the file name visible, and hidden when there's no room or the
  terminal is under 60 columns. Key hints and notices keep priority.

- **Theme picker with eight built-in themes.** Press `t` to choose between
  Everforest (the new default), Dracula, Gruvbox, Catppuccin Mocha, Nord,
  Solarized Dark, Tokyo Night, and Catppuccin Macchiato (the original
  palette), listed alphabetically in the picker; the default doesn't
  depend on that order. The whole screen previews each one live, `Enter` keeps it,
  `Esc` cancels. The choice is saved as `base = "..."` in `theme.toml` and
  restored on startup. Colors in `theme.toml`'s `[theme]` table now act as
  overrides on top of the chosen theme, so existing full `theme.toml` files
  keep working unchanged. Every built-in is tested for readable text
  contrast and clearly distinct article-state colors.
- **Nerd Font icons, with Unicode and ASCII fallbacks.** Article rows get
  a state icon (unread, new this session, read, saved, skipped), sidebar
  topics get a category icon (built-ins for linux, rust, security, news,
  sports, and more; a folder for anything else), and `r`/startup report
  new articles, failed sources, and offline status in the footer. `i`
  cycles Nerd → Unicode → ASCII live and saves the choice to a new
  `~/.config/tuxwire/icons.toml`, which also takes custom per-topic icons
  under `[categories]`. The first launch asks "Do you see an icon here?"
  and falls back to Unicode if not. Only single-cell (Nerd Font *Mono*)
  glyphs are used, so borders and columns stay aligned.

### Changed

- **Database migration 007** adds a `summary` column to articles: a short plain-text
  summary taken from each feed entry (HTML removed, cut at the end of a sentence).
  Older articles get theirs the next time their feed is fetched. The terminal app
  stores it but does not show it yet; the Android app's article screen does.
- **One shared fetch step.** The startup fetch and the `r` refresh used to each
  handle fetch results themselves. Both now use `fetchers::fetch_one` and
  `FetchReport::record_outcome` from `tuxwire-core`, which the Android app uses
  too. Nothing changes for users: same messages, same counts.
- **Database migration 006** adds two new tables, `feeds` and `settings`, for
  the Android app (the terminal app doesn't read them). Nothing existing changes.
- **The repository is now a two-crate Cargo workspace.** The shared, terminal-free
  logic (articles, SQLite storage and migrations, fetching, the fetch report, the
  icon table, and the eight built-in theme palettes) moved into `core/`
  (`tuxwire-core`); the terminal program stays in `tui/`. This is groundwork for a
  native Android app that reuses `core/`. Nothing changes for users: same
  commands (`cargo build`, `cargo run`), same config files, same database, same
  UI. Under the hood, `Storage::open()` became `Storage::open_at(path)` (the
  terminal app works out the XDG path itself) and theme palettes are plain RGB in
  `core/`, converted to ratatui colors in `tui/`.

- **Database migration 005** adds a `feed_url` column to articles (which
  feed each came from), filled in for older articles where possible.
  Nothing else in the database changes.
- **Default theme is now Everforest** (was Catppuccin Macchiato) when no
  `theme.toml` exists. Users with their own `theme.toml` see no change, and
  Macchiato is still one keypress away in the picker.

### Fixed

- A `theme.toml` hex color containing non-ASCII characters (e.g. `"€€"`)
  crashed tuxwire at startup. It now gives a clear error instead.
