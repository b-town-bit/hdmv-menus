# Changelog

## 0.1.8 (2026-12-17)

- A button's link says which Java (BD-J) title its programs go on to after the playlists it plays (`java`: its
  title and JAR), where before the run stopped there with nothing said. Serenity's language menu: each button
  plays a clip in its language, then jumps to that language's Java main menu (titles 25-32). `Machine::run_after`
  gives both what plays after and that title. Rust: `ButtonLink` has the new field `java`, so code that builds
  one by hand needs it too.

## 0.1.7 (2026-12-01)

- A jump within the playlist playing (`LinkMK`, `LinkPI`) says which playlist it moves in: the `link` outcome's
  new `playlist`, the one playing when the button is pressed (a pop-up's: the playlist it shows over), or none.
  The player's chapter or play item register follows it, as for a playlist started there.
- A crawl plan's `titles` scope keeps a menu whose buttons only move within the playlist playing, and its
  `titles` list those buttons under that playlist, from their mark or play item. Pushing Daisies' pop-up: its
  Episodes buttons move the Play All under it to each episode's first chapter; the menu was left out of the plan
  as playing nothing. `crawl::plays` says what any outcome plays.

## 0.1.6 (2026-11-30)

- Python: a `Disc` can be used from any thread, one call at a time (each waits for the one before, with Python's
  other threads running meanwhile). An app can open and unlock a disc once and keep it while the disc is in, its
  scan on one thread and a later step on another; before, a `Disc` used off the thread that opened it panicked
  ("unsendable"). Rust: `aacs::Decryptor` is `Send` (not `Sync`: one call at a time on its handle).

## 0.1.5 (2026-11-30)

- A menu stream that couldn't be decoded is kept by the disc, like one that could: asked for again (by
  `explore`, then `crawl`), the same error comes back, nothing read. Hitch's pop-up menu, in a clip on a
  damaged stretch of the disc: a CRC error after 82 s, then read again by each step; its menus took 125 s to
  work out, most of it waiting on the drive.
- A crawl plan lists those streams, `unreadable`: each one's clip, PID, kind (`read`: the disc gave an error;
  `format`; `decrypt`), the error and its system code (`os_error`). `Disc::unreadable` has them too.

## 0.1.4 (2026-11-20)

- A menu carried in a film's own clip (512 MB or more) is looked for at its chapters before the film is read from
  its start: a film sends its menu again where a viewer may jump in. The chapter marks of every playlist naming
  the stream, in time order; each one's entry point from the clip's entry-point map; from there, up to 16 MB read
  for a whole display set that starts the menu or repeats it; 8 chapters at most, then the read from the start as
  before. Order of the Phoenix's in-film menu, first sent 4 minutes into the film: a gigabyte read from the start,
  122 s cold, now 25 MB, 4.7 s; its menus worked out cold in 22 s, not 269. `navigation::playlist_marks`,
  `navigation::entry_points` and `stream::menu_segments_at` do the reading.

## 0.1.3 (2026-11-17)

- `links` presses each page's buttons from the state the player is in on arriving there: as the first button
  turning to it leaves the player, the auto-action buttons on the way pressed. A button reading a register an
  earlier press sets now calls the title it should (Chuck's special features: "Declassified Scenes" called the
  disc's intro, pressed as the menu first showed). A page no button is seen turning to opens as its own
  auto-action button leaves it, when that stays on the page and only selects.
- A turn to another page stays in the outcome when the auto-action buttons there only select (`Page { page:
  Some(..) }`): Chuck's pop-up bar's Special Features said "this page, button 6", not page 3, so the way to its
  pages couldn't be worked out.

## 0.1.2 (2026-11-11)

- `read_clip` (`Disc::read_clip`, `hdmv_disc_read_clip`): a stretch of a clip's file, decrypted as the disc
  was opened to, in whole aligned units. For decoding a frame of what plays under a menu with a decoder of
  the caller's own, without unlocking the disc again (opening it through another program each time took 13
  seconds a frame on a protected disc). The library still decodes no video.
- A page drawn over a picture: `Menu::draw_over`, `hdmv_menu_draw_over`, and in Python `draw`'s
  `background` taking a picture (a `Picture` or a Pillow image, scaled to the menu's size) as well as a
  colour. The menu as a player shows it, over a frame of its video.

## 0.1.1 (2026-11-09)

- A button's `then` (what plays after it) is followed only for a playlist it plays from its start, as a Play
  All does; a jump into one at a mark or a play item (a chapter) has none. Following it for each of a film's
  chapter buttons made reading a disc's menus take minutes (Order of the Phoenix: 4 min 40 s, now 7 s).

## 0.1.0 (2026-11-09)

First version.

- Reads a Blu-ray's navigation files: `index.bdmv`, `MovieObject.bdmv` (every command decoded) and the
  playlists' menu streams.
- Decodes an HDMV interactive-graphics menu: palettes, pictures, and the composition of pages, button
  groups and buttons (place, arrow-key neighbours, pictures for each state, commands).
- Draws any page, or any button in any state.
- A button that plays says what plays after it (`then`): each playlist the disc's programs go on to, let
  play to its end, until one comes round again (a Play All that plays the first episode's own playlist
  and goes on to the next, with no Play All playlist of its own).
- Runs the disc's programs (an HDMV interpreter) to say what every button does: which playlist it plays
  and through which title, which page it turns to, whether it closes the pop-up. A menu's buttons are
  pressed in the state the disc is in while it shows (a pop-up's: the first play run through its warnings
  until the film starts). `--trace` on the command line shows that run, event by event.
- Explores every menu the disc can get to (`explore`, `--explore`): the first play let play out, every menu
  on the way pressed button by button, whatever a press starts let play out in turn, in each register state
  a menu shows in (capped); each menu's state is the one it first showed in, and its path is kept. Only the
  player's language is read where a menu comes in several. A menu carried in a film's clip is read to its
  first whole menu, not the whole film.
- Follows auto-action buttons: a press that selects one goes on to press it (chapter thumbnails).
- Crawl plans (`crawl`, `--crawl`): for every title, the buttons that play it, best first, worked out from
  the programs alone; scopes `titles` (enough to answer every title), `language` (every menu reached in the
  player's language) and `all` (every menu, every language: `explore_all` presses each language's).
- Decoded menus are kept by the disc: one in a film's own clip is read once, not on every ask.
- Decrypts through a libaacs-compatible library the caller points to; ships none.
- Rust library and command-line tool; Python package (one wheel per platform for Python 3.9 and later);
  C library and header.
- The Python package lets Python's other threads run while it works (opening and unlocking a disc, the
  crawl plan, decoding and drawing menus): an app's window keeps answering.
