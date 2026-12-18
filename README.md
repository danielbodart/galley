<p align="center"><img src="logo.png" alt="galley" width="600"></p>

# galley

A zenity drop-in whose dialogs stack. Each call puts its question in one
shared window instead of opening a modal of its own: the waiting questions on
the left, the selected one on the right, and the keys to answer it. The
command line, the exit codes and what is printed are zenity's, so anything
that calls zenity can call galley instead, unchanged.

> A *galley* is the tray where set type stacks up, line after line, waiting
> to be proofed. Like [flong](https://github.com/danielbodart/flong) and
> [frisket](https://github.com/danielbodart/frisket), it is a printing word.

Written for the questions an agent sandbox asks a person -- frisket's
Allow / Ask / Refuse for a request, sudo's password, chase's approval of a
changed grant -- which arrive in bursts, from several sessions at once, and
used to arrive as a pile of windows each taking the keyboard from whatever
was being typed.

<p align="center"><img src="docs/screenshots/queue.png" alt="galley's window: the waiting questions on the left, grouped by title -- two requests, a command, two recorded connections, a change to approve and sudo's password -- and the first request, with Refuse and Allow, on the right" width="900"></p>

## What it looks like

The window as `examples/stack.sh` fills it: the questions galley's own
callers ask -- frisket's asker for two requests, an SSH command and two
connections it is recording, chase's approver with a changed grant, and
sudo's askpass -- and below them one of each of zenity's other dialogs, out
of sight further down the queue. Each is a row on the left, under its
`--title`, with its icon and how long it has waited; the selected one is the
page on the right.

| | |
|:---:|:---:|
| <img src="docs/screenshots/asker.png" alt="A recorded connection: Connect to this name? with Refuse, Allow and Ask" width="440"><br>frisket's asker, recording: `--question --extra-button=Ask --icon=media-tape` | <img src="docs/screenshots/approver.png" alt="chase's approver: a unified diff of the grant, its added and removed lines coloured" width="440"><br>chase's approver: `--text-info` holding a unified diff |
| <img src="docs/screenshots/askpass.png" alt="sudo's askpass: Authentication Required, with a password being typed" width="440"><br>sudo's askpass: `--entry --hide-text` | <img src="docs/screenshots/approver-dark.png" alt="The same diff in the dark style" width="440"><br>the same, in the dark style |

<p align="center"><img src="docs/screenshots/queue-dark.png" alt="The queue in libadwaita's dark style" width="900"><br>The desktop's dark style, followed as it changes.</p>

One of each of the other dialogs, as the page on the right shows it:

| | | |
|:---:|:---:|:---:|
| <img src="docs/screenshots/entry.png" alt="--entry" width="280"><br>`--entry` | <img src="docs/screenshots/password.png" alt="--password --username" width="280"><br>`--password --username` | <img src="docs/screenshots/list.png" alt="--list" width="280"><br>`--list` |
| <img src="docs/screenshots/checklist.png" alt="--list --checklist" width="280"><br>`--list --checklist` | <img src="docs/screenshots/forms.png" alt="--forms" width="280"><br>`--forms` | <img src="docs/screenshots/calendar.png" alt="--calendar" width="280"><br>`--calendar` |
| <img src="docs/screenshots/scale.png" alt="--scale" width="280"><br>`--scale` | <img src="docs/screenshots/color-selection.png" alt="--color-selection" width="280"><br>`--color-selection` | <img src="docs/screenshots/progress.png" alt="--progress" width="280"><br>`--progress` |
| <img src="docs/screenshots/file-selection.png" alt="--file-selection --save" width="280"><br>`--file-selection --save` | <img src="docs/screenshots/warning.png" alt="--warning" width="280"><br>`--warning` | <img src="docs/screenshots/error.png" alt="--error" width="280"><br>`--error` |

A file chooser's page says what it asks for, and its button opens GTK's own
chooser; `--info` is laid out as `--warning` is, under an icon of its own.

## Channels

- **Tarball + systemd**: `galley-linux-x86_64.tar.gz` and
  `galley-linux-aarch64.tar.gz` on each GitHub release, each the client, the
  window, its systemd user units (`galley.socket`, `galley.service`), its
  desktop file, README, LICENSE and `install.sh`: unpack and run
  `./galley-*/install.sh` (below, *Without Nix*). Built by mise with the Go
  `mise.toml` pins (`mise run dist`), signed by cosign keyless (a
  `.sigstore.json` bundle beside each) and listed in `SHA256SUMS`.
- **Nix**: flake input `github:danielbodart/galley/v<version>` with
  `inputs.nixpkgs.follows = "nixpkgs"`; `packages.default`, and
  `homeModules.default` (`services.galley`, a home-manager module: the window
  is a user service). The package is that release's own tarball, fetched by
  the hash in the tag's `nix/release.json`, its client byte for byte the
  one `SHA256SUMS` lists and its window run by nixpkgs' gjs, GTK 4 and
  libadwaita; nothing is built from source (below, *With Nix*).
- Not shipped: Docker - galley is a window on the user's desktop session,
  which a container has no part in.
- Not shipped: loose per-architecture binaries - the client alone is useless
  without the window it asks, which the tarball and its installer bring.

Updated weekly (Sunday 21:23 UTC): the flake's inputs, mise's tools to the
latest patch of their minor and any Go requirements, committed to `trunk`
once every check passes. A release is cut when the Go source, the window, the
units, the desktop file, the installer, `scripts/dist.sh`, `go.mod`,
`mise.toml`, `VERSION`, `flake.nix` or the home-manager module changed since
the last release (`RELEASE_PATHS` in `mise.toml`), never for flake.lock
alone.

## Install

### With Nix

Add the flake as an input, pinned to a release tag:

```nix
{
  inputs.galley = {
    url = "github:danielbodart/galley/v0.N.M";
    inputs.nixpkgs.follows = "nixpkgs";
  };
}
```

Pin a tag, always: `trunk` has no package. A release's tag is a commit of
its own, a child of the released `trunk` commit, that adds
`nix/release.json`, the release's version and each tarball's URL and hash,
and the package is that tarball fetched and installed, not a build from
source.

With home-manager, the module installs galley and the socket that starts
its window on the first question:

```nix
{
  imports = [ inputs.galley.homeModules.default ];
  services.galley.enable = true;
}
```

Without it, take the package -- `galley.packages.${system}.default`, in
`home.packages` or `environment.systemPackages` -- and enable the user units
it carries in `share/systemd/user`. Or try it once, starting the window by
hand:

```console
$ nix shell github:danielbodart/galley/v0.N.M
$ galley-daemon &
$ galley --info --text="Hello"
```

A green build of `trunk` that changes what a release is made of is a
release, tagged `v0.N.M`, and the package's version is the release's.

### Without Nix

Each release carries a tarball for x86_64 and aarch64 with an installer:

```console
$ curl -fsSL https://github.com/danielbodart/galley/releases/latest/download/galley-linux-$(uname -m).tar.gz | tar -xz
$ ./galley-*/install.sh
```

To check a tarball came from this repository's CI:

```console
$ cosign verify-blob galley-linux-x86_64.tar.gz \
    --bundle galley-linux-x86_64.tar.gz.sigstore.json \
    --certificate-identity-regexp '^https://github.com/danielbodart/galley/' \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

It installs into `~/.local` (`--prefix=/usr/local`, as root, for everyone),
enables the window's socket with `systemctl --user`, and takes itself away
again with `--uninstall`. Before it copies anything it checks for what the
window needs:

- **gjs** 1.70 or later
- **GTK 4.12** or later
- **libadwaita 1.4** or later
- their GObject introspection data, the typelibs gjs loads them by
- a **systemd** user session and a session **D-Bus**, to start the window
  by its socket; `galley-daemon` can be run by hand without them

The client, `galley`, is a static binary and needs nothing. On GNOME the
tray icon shows with the AppIndicator extension.

## Example

Anywhere zenity was called:

```console
$ galley --question --title="Allow this request?" --no-markup \
    --ok-label=Allow --cancel-label=Refuse --extra-button=Ask \
    --text="POST api.github.com/repos/x/issues"
Ask
$ echo $?
1
```

- **sudo's graphical askpass.** `SUDO_ASKPASS` names a script that runs
  `galley --entry --hide-text --title=… --text=…` and passes its stdout on;
  the password reaches sudo and nothing else.
- **frisket's asker.** Its `--question` with `--ok-label=Allow
  --cancel-label=Refuse --extra-button=Ask` exits 0, 1, or 1 with `Ask` on
  stdout, exactly as under zenity.
  Where frisket offers to write the rule into the project's policy file,
  it adds galley's own `--diff-path=NAME --diff-old=FILE --diff-new=FILE`
  (no `--diff-old` for a new file), or `--diff=FILE` holding the question's
  `{"path", "old", "new"}` as JSON (`-` for stdin, which a question reads
  for nothing else), and `--always`: the window shows the
  change as a unified diff, worked out from the two files, and its own
  Always button, never the default, which prints `always` and exits 0.
  These are galley's alone, and only on a `--question`; zenity has none
  of them.
- **chase's approver.** `--text-info --filename=… --ok-label=Approve
  --cancel-label=Refuse` exits 0 to approve. Its text holds a unified
  diff, which galley colours as one -- any `--text-info` that is not
  `--editable` does, when it holds `---`, `+++` and `@@` headers one after
  another -- with nothing asked of the caller, and nothing changed in the
  text or what is printed.
- **mosey's window grant.** moseygui, before a host it connects to with
  `MoseyForwardUI ask` shows its first window, asks "blade wants to show
  a window." under the title "Show a window?". It sends the question that
  `galley --question --no-markup --ok-label=Allow --cancel-label=Refuse`
  would, in `wire` itself rather than by running `galley`, on the same
  socket and with the client's own checks of it. Allow lets that one connection
  show windows; Refuse, or the window going with no answer, does not.
  Where galley cannot be reached, or refuses moseygui's protocol version,
  moseygui asks in a window of its own, so a change to `wire.Version`
  sends mosey's question there until mosey speaks the new one.

galley is installed only as `galley`, never under zenity's name: a caller
is pointed at it, `lib.getExe galley` where it named `lib.getExe pkgs.zenity`,
and its command line stays as it was.

## The window

It never takes focus on its own. A question arriving adds a row and, when
the window is not the one in front, a notification says something is
waiting; the window is not raised for it. (A progress bar says nothing, and a
notification says itself; see below.) A dialog that appears under the
cursor is answered by whatever key was on its way -- the Enter that ends a
command in a terminal -- and these questions exist for the presses that are
meant. The notification is urgent, so GNOME shows it under Do Not Disturb
too and keeps it until it is dismissed or the window comes forward. Bring
it forward with the notification, with `galley --show` on a keyboard
shortcut (GNOME: *Settings → Keyboard → Custom Shortcuts*), or from the tray.
Under Wayland a window may only take focus with an activation token; `--show`
passes on the one it was started with (`XDG_ACTIVATION_TOKEN`), and without
one GNOME may say the window is ready rather than raise it.

From its start, which is the first question's arrival, the window has an icon
in the tray with how many questions are waiting beside it. Its menu has *Open
galley*, and a double click opens it too, the tray handing on a token so
that it takes focus. There is no Quit, since services that ask through
galley expect it to be there. The
icon is a StatusNotifierItem: GNOME shows it with the AppIndicator extension,
and without one there is simply no icon.

| key | |
|---|---|
| `j` / `k`, `↓` / `↑` | move through the queue |
| `Alt` + `↓` / `↑` | the same, from a list, a calendar or a scale, which have the arrows while they have the focus |
| `Enter` | the default button: OK, Yes or Allow, or Cancel with `--default-cancel`; or the focused button, once `Tab` has reached one; a new line in a field of several lines; the end of an edit in a list's cell |
| a button's letter | that button: the label's mnemonic (`_Allow` is `a`), else its first letter no other button has; underlined on the button |
| `Alt` + letter | the same, while typing in a field |
| `Space` | tick or untick the selected row of a `--checklist`, or choose it in a `--radiolist` |
| `/` | the search of the selected list |
| `Page Up` / `Page Down` | scroll the selected question |
| `Escape` | hide the window; nothing is answered |

Keys answer at once: there is no delay before they count and no second
confirmation. What is selected is what they act on, so only you move the
selection. Nothing arriving moves it, and nothing going does either: when
the selected question is withdrawn -- its asker killed, timed out or tired of
waiting -- nothing is selected until you pick again with `j`, `k`, an arrow
or a click (`↓` is the question that took its place), so an Enter or the
rest of a password on its way lands nowhere rather than on the question
beside it. A key held down answers one question, not one per repeat. `j` and
`k` are never a button's.

What is selected takes the focus that suits it: an entry, a password or a
form's first field to be typed into, a list, a calendar or a scale to move
through with the arrows; anything else leaves it on the queue, where letters
are the buttons'. A row of a list is chosen with a click, a double click
answers OK, and a click ticks a check or radio list's row.

Questions are grouped by `--title` -- frisket's are all "Allow this
request?", sudo's "Authentication Required" -- newest at the bottom, each
showing how long it has waited. A client that is killed, or whose caller
stops waiting, takes its question with it.

The same question asked again while it is still waiting adds no row: it
joins the one already there, which shows how many are asking in a small
number at the foot of its icon, and one answer answers them all -- a burst
of the same request is one press, not many. One asker leaving or timing out
takes only itself, and the row goes with the last. A question that streams
never joins one: a `--progress`, a `--text-info` or `--list` read from stdin,
`--scale --print-partial`, `--notification --listen`. Nothing is remembered
once a question is answered: asked again, it is a new row.

Every one of zenity's dialogs is an item in the queue, the ones that ask
nothing too, so that whatever arrives is worked through in the order it came:

- **A progress bar** is a live item, fed from its stdin as zenity reads it --
  a number sets the percentage, a `#` line the text, `pulsate:true` or
  `pulsate:false` the bar's moving on its own -- with its bar in its row too.
  Its OK is there to press once it reaches 100% or its stdin ends; with
  `--auto-close` it goes by itself, and with `--auto-kill` its Cancel hangs
  up on its caller (SIGHUP), as zenity's does.
- **A file chooser** is an item saying what it asks for -- a file to open,
  where to save, a folder; one or several; where it starts and with which
  filters -- whose button opens GTK's own file chooser (`Gtk.FileDialog`,
  through the desktop's portal on GNOME). What is chosen there answers it; a
  chooser closed without choosing leaves it waiting.
- **A notification** is an entry with its text and icon, there until you
  dismiss it with its button. `galley --notification` returns at once, as
  zenity does, and the entry outlives it -- asking nothing once it has,
  so the same one sent again is an entry of its own; with `--listen`
  it reads zenity's commands from stdin -- `message:` and `tooltip:`
  set the entry's text, a new entry once the last is dismissed, `icon:`
  the icon of what follows, `visible:` nothing, as in zenity 4.2 -- and
  returns when stdin ends. When the window is not in front, a notification
  also goes to the desktop, with its own text, at normal priority, and is
  withdrawn when the entry is dismissed or the window comes forward.

It looks as the desktop does: libadwaita's dark or light style, GNOME's
accent colour and high contrast, followed as they change while the window is
open. They reach it as they reach any libadwaita application, through the
settings portal on the session bus, which the units leave as the session
set it; galley forces no colour scheme. Its one colour of its own is each
question's icon: the same icon in the queue and over the question, its
symbolic form tinted from libadwaita's palette by the icon's name, a shade
for the dark style and one for the light, so `--icon` tells kinds of
question apart at a glance. Every password prompt shows a key: `--password`,
`--entry --hide-text`, a `--forms` with an `--add-password`.

## Compatibility

All of zenity 4.2.2's command line but `--html` and `--url`, as zenity reads
it: GOption's syntax, `--GROUP-OPTION` for an option of a group (zenity's own
way to `--forms-date-format`), the same checks after parsing in the same
order, the same warnings and the same words for each mistake -- compared
with zenity's own over thousands of command lines.

| | |
|---|---|
| **Dialogs** | `--question` (with `--switch`), `--info`, `--warning`, `--error`, `--entry` (a combo when given values after its options), `--password`, `--text-info` (with `--editable`), `--list` (`--checklist`, `--radiolist`, `--imagelist`), `--forms`, `--calendar`, `--scale`, `--color-selection`, `--file-selection`, `--progress`, `--notification` (with `--listen`), `--about` |
| **Options** | every one each dialog takes in zenity: `--title`, `--text`, `--ok-label`, `--cancel-label`, `--extra-button`, `--timeout`, `--width`, `--height`, `--icon` (and its deprecated `--window-icon` and `--icon-name`, with zenity's warnings), `--no-markup`, `--no-wrap`, `--ellipsize`, `--default-cancel`, `--entry-text`, `--hide-text`, `--filename` (else stdin, read as it arrives), `--checkbox`, `--auto-scroll`, `--username`; a list's `--column`, `--separator`, `--multiple`, `--editable`, `--print-column`, `--hide-column`, `--hide-header` and rows after the options or on stdin; a form's `--add-entry`, `--add-password`, `--add-multiline-entry`, `--add-calendar`, `--add-list`, `--list-values`, `--column-values`, `--show-header`, `--add-combo`, `--combo-values`, `--forms-date-format`, and galley's `--value TEXT` straight after an `--add-entry` or `--add-multiline-entry`, its starting text; `--day`, `--month`, `--year`, `--date-format`; `--value`, `--min-value`, `--max-value`, `--step`, `--print-partial`, `--hide-value`; `--color`, `--show-palette`; `--save`, `--directory`, `--file-filter`; `--percentage`, `--pulsate`, `--auto-close`, `--auto-kill`, `--no-cancel`, `--time-remaining`; and galley's own on a `--question`, `--diff-path`, `--diff-old` and `--diff-new`, or `--diff` (a file's change, read by the client, each side UTF-8 and at most 256 KiB, else exit 255) and `--always` (prints `always`, exit 0) |
| **Output** | zenity's, dialog by dialog: a list's printed columns joined by the separator (its escapes undone), nothing when nothing is chosen; a form's fields joined by its separator, a list's cells each with a comma unless it is last; a date by `--date-format` (GLib's), else the locale's `%x`, in the caller's `LC_TIME`; a scale's value, and each as it moves with `--print-partial`; `user\|password`; `rgb(…)` or `rgba(…)`; the chosen paths joined by the separator; an editable text as it ends, with no newline added. On a timeout, what zenity prints then: an entry's, a list's, a form's, a calendar's, a scale's and an editable text's values; nothing for the rest |
| **Exits** | 0 OK, 1 Cancel, 1 and the label on stdout for an extra button, 5 timed out, 255 a command-line error; `ZENITY_OK` / `DIALOG_OK` and the rest override each, as in zenity. What zenity refuses once its dialog has started is said as it says it and exits as it does: 0 for a list with no `--column`, a check or radio list with fewer than two, two list types, or a scale out of its range (zenity sets an error code and never reads it); 255 for `--auto-close --percentage=100`; 1 for a `--notification` with no text |
| **Text** | As zenity 4.2 treats it: a message's `--text` has GLib's escapes undone (`\n`, `\t`, octal) and is markup, unless `--no-markup`, when it is taken as it is; a list's, a form's, a calendar's, a scale's and a progress bar's `--text` and `#` lines likewise, always as markup; an entry's `--text` has its escapes undone and is a mnemonic label (`__` is `_`); a notification's has its escapes undone and is plain, its first line the title; cells, labels and paths are plain |
| **Fitted** | what zenity takes and the window holds less of: a `--width` or `--height` beyond -1 to 100000 is that end of it; a `--title` or `--checkbox` over 1024 characters, or a button's label over 256, is cut short with an ellipsis (an extra button still prints its label whole); a list holds at most 100000 rows |
| **Refused** | `--html` and `--url`, which need WebKit, by name, and more than 16 buttons; each says so and exits 255 |
| **No window** | when the window cannot be reached, galley exits 1 having said why, as zenity does when GTK has no display |

`galley --version` prints galley's own version, `MAJOR.COMMITS.BUILD`, and
`--about` is galley's.

Where galley does otherwise, it is on purpose:

- **A notification outlives its client**, as zenity's does in the desktop's
  tray, and so is not withdrawn when its client is killed: it is the
  person's to dismiss. `--notification --listen` returns when its stdin
  ends, where zenity listens on, holding nothing, until it is killed.
- **A progress bar, a file chooser and a notification are items**, so their
  windows are galley's: the file chooser opens only when you ask for it,
  rather than under the cursor, and the colour chooser is the same widget as
  zenity's in the item's page.
- **`--font` is ignored**, as it was before: a text in a size of the
  caller's choosing could be made unreadable.
- **A form's lists each take the `--column-values` of their own place**, or
  the first. zenity reads the second list's from `--list-values` by mistake,
  and crashes when there are none.
- **A `--radiolist` with more than one TRUE** starts on the last of them, as
  GTK's group makes it for the rows zenity draws at the start; the rows it
  has not drawn are left unticked there whatever they say.
- **Dates use the window's GLib**, switched to the caller's `LC_TIME` for
  the moment of writing one when the window's system has that locale; the
  calendar's own month and day names are the window's.

## How it works

`galley` is a thin client, a static Go binary that starts in about a
millisecond. It reads the command line, connects to
`$XDG_RUNTIME_DIR/galley/sock`, sends the question as one line of JSON, and
blocks until the answer comes back on the same connection. The connection is
the question: when the client exits, the kernel closes it and the window
drops the row. Strictly, each connection is an asker, and closing it
withdraws that asker; identical questions share a row until the last of
theirs goes.

The window is one long-running GJS process, GTK 4 and libadwaita, started by
systemd the first time something connects (a socket-activated user service;
the units are in the home-manager module, and in the package under
`share/systemd/user`). The first question takes about 90 ms while it
starts (measured on GTK's broadway backend); after that a round trip is
about 3 ms. It can also be run by hand, `galley-daemon`, when it binds the
socket itself.

Everything the window renders arrives in its final form: zenity's escapes
and mnemonics are undone in the client, where they are tested, and the
window only draws. What the window answers is what was chosen -- rows, a
form's values, a date, paths -- and the client prints it as zenity would.

The protocol (`wire`) carries a version, and the window takes only its
own: a client of any other is refused rather than guessed at, so a window
started before an upgrade refuses the new client until it is restarted.

## Security

- **The socket is private.** It lives in `$XDG_RUNTIME_DIR/galley/`, a 0700
  directory. The client refuses a directory anyone else can open and a window
  running as anyone else (`SO_PEERCRED`), and the window checks its peers the
  same way: a password goes down this socket.
- **Answers are not on D-Bus.** galley is a GApplication, and a
  GApplication's actions are exported on the session bus, so buttons answer
  through their own signal handlers and no action answers anything. The one
  action is `show`, and the tray icon's menu, also on the bus, only shows
  the window. GTK's accessibility bus could press a button too, so
  the window turns it off (`GTK_A11Y=none`) before it makes a widget,
  unless its settings set `accessibility`; a window with no settings file
  has it off too.
- **Caller text is text.** Titles, bodies, labels, a list's cells, a form's
  labels and files are set as plain text. Where zenity reads `--text` as
  markup, galley parses it with Pango and keeps only emphasis -- bold,
  italic, underline, strikethrough, monospace; colours, sizes, fonts and
  links never reach the screen, so a question cannot hide part of itself.
  Markup that does not parse is shown as written. An `--imagelist`'s first
  column is a path the window loads as an image, as zenity's does, and a
  notification's text is also the desktop notification's.
- **A password is not kept.** A hidden entry's text, a `--password` item's
  and a form's password go from the field to the client's stdout and nowhere
  else: never logged, never in the window's state, never written to disk.
  Every field an item has is cleared the moment it is answered or withdrawn,
  and a file chooser still open is closed. A password typed into a prompt
  that several clients are asking the same goes to each of them, and a
  question they share takes no lines after it is queued, so none of them
  can change what the others are waiting on.
- **A sandbox cannot ask.** A session sandboxed without
  `$XDG_RUNTIME_DIR` -- flong's, a container's -- cannot reach the socket,
  and that is the design: questions come from the host's own programs, such
  as frisket and sudo, about what a sandbox does. Give a sandbox the socket
  and it can put any question it likes in front of you.
- **Everything else in the session can.** Any process running as you can
  connect, as it could run zenity. And GTK's accessibility bus, where it is
  on, lets such a process press buttons in any window; galley's is off it
  unless asked for, the rest of the desktop's is the desktop's boundary.
- **Services post on their own socket.** With `services.galley.services`
  set, the window starts at login and binds `/run/galley-ask/<user>.sock`
  itself, open to every user, so that a service finds the window, not
  systemd, at the other end. It serves only the uids of the users named
  there, resolved from `/etc/passwd` at start; anyone else is hung up on.
  A service's item is shown under its label, never as markup, with
  galley's icon for its `level` -- normal, warning or danger, which also
  has a banner -- is never shared with another row, and goes when its
  service hangs up, a notification included. An item may carry a
  read-only `table`, shown under its text -- frisket
  puts the process chain there, a process a row -- which takes the height
  left over and scrolls, so the fields and buttons below it stay in sight;
  its `summary` is what the item's row in the queue shows under its title.
  An item may also carry a `diff` -- a file's `path`, its `old`
  text and its `new`, each at most 256 KiB -- which the window works out
  and shows as a unified diff itself, coloured and scrolling as the table
  does, so what is shown as changing is the change, whatever the text
  says; and `always`, which adds the window's own button labelled Always
  after the item's, never the default and pressed by Enter only once Tab
  has reached it, answered `always`. frisket's signer offers these to sign
  a rule into a project's policy file.
  A Go service asks through the package `services`
  (`github.com/danielbodart/galley/services`), which finds the user's
  socket, trusts an answer only from a process of theirs in their
  `galley.service`, checked by the peer's pidfd before anything is sent,
  and holds a question, or a notification, until it is answered.
  An item a client sends with a `caller` is refused. Settings that cannot
  be read are logged and the defaults used -- no service admitted, the
  accessibility bus off -- and a services socket that cannot be set up is
  logged; either way the window serves its user as before.
- **The test control is not shipped.** The end-to-end check presses keys
  through `daemon/test-control.js`; the package leaves that file out.

## Settings

The window reads its settings once, at start, from
`$XDG_CONFIG_HOME/galley/config.json` (`~/.config/galley/config.json`), or
from the file `galley-daemon -config FILE` names. No file at the default
path is the defaults. The keys are the home-manager module's option names,
and the module writes the file from them:

```json
{
  "accessibility": false,
  "services": { "ssh-signer": "SSH signer", "sudo-gate": "sudo" }
}
```

It is read strictly: an unknown or misspelt key, a value of the wrong type,
a `null` or a second JSON value is an error, since each would be a setting
that silently does not apply. `galley check FILE` reads a file as the
window would and says what is wrong with it, exiting 1; the module runs it
when the configuration is built. `galley schema` prints the file's JSON
Schema (draft 2020-12). The client itself reads no settings.

## Options

| option | default | |
|---|---|---|
| `services.galley.enable` | `false` | The socket, and the window it starts. |
| `services.galley.package` | this flake's `galley` | The client and the window. |
| `services.galley.accessibility` | `false` | Leave GTK's accessibility bus on for the window, as a screen reader needs. |
| `services.galley.services` | `{ }` | System users whose services may post, by name, to the label shown for each, e.g. `{ ssh-signer = "SSH signer"; }`. Non-empty, the window starts at login and binds `/run/galley-ask/<user>.sock`; the system makes that directory, 0755 and owned by the user. |

Package: `galley` (`bin/galley`, `bin/galley-daemon`). `$GALLEY_SOCKET`
overrides the socket's path for the client and the window, for tests, and
`$GALLEY_SERVICES_SOCKET` the services' socket's for the window.
`$GALLEY_SOCKET` does not make a second window: the window is one application on the session bus, and a
second `galley-daemon` in the same session says so and exits 1 rather than
leave its socket unserved.

## Development

```console
$ mise run check       # gofmt, vet, the client's tests, shellcheck
$ mise run build       # the client, into dist/
$ nix develop          # gjs, gtk4, libadwaita, for the window's tests
$ gjs -m tests/units.js
$ gjs -m tests/appearance.js   # the window following the desktop's style
$ GALLEY_E2E_DAEMON="gjs -m $PWD/daemon/main.js" \
  GALLEY_E2E_BROADWAYD=$(command -v gtk4-broadwayd) go test -v ./tests/
$ scripts/version.sh   # MAJOR (./VERSION) . commit count . CI run number
$ mise run dist        # the release tarballs and SHA256SUMS, into dist/
$ mise run dist-check  # this machine's installed, verified and uninstalled
                       # (needs gjs, GTK 4.12 and libadwaita 1.4)
$ nix flake check      # the window's units, the appearance test, shellcheck
$ mise run nix-check   # all that, and on tarballs built here as the
                       # flake's release: the package, its wrapper, the
                       # end-to-end test on GTK's broadway backend and the
                       # home-manager module's units
$ mise run nix-build   # the package, from tarballs built here, as ./result
```

The flake does not build galley: its package is a release's tarball. On
`trunk` it has none, so `mise run nix-check` and `nix-build` make the
tarballs `mise run dist` builds the flake's release for the one command
(`scripts/nix-local-release.sh`, as CI's nix job does with its own run's),
then take the staged `nix/release.json` out again.

The end-to-end and appearance tests run the real window on broadway, which
needs no display, and never touch the desktop they run on: they drop
`WAYLAND_DISPLAY`, `DISPLAY` and the session bus first. The appearance test
runs its own session bus, with a stand-in for the settings portal, and keeps
its GSettings in a keyfile of its own. The end-to-end test's keys reach the
window's own handler through the test control; what GTK does with a key the
window leaves -- Enter on a focused button, a character in a field -- the
control imitates rather than tests, since GTK 4 has no way to synthesise a
key event. What a person does to a list, a form, a calendar, a scale or a
colour -- picking rows, typing in fields -- the control does to the widgets
as they would; and it stands in for the file chooser, which on broadway has
no portal to open.

## Licence

MIT.
