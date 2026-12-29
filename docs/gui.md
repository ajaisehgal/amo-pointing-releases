# Session window

Copyright (c) 2026 Ajai Sehgal. All rights reserved.

`amop` is the Qt 6 window. On a Mac build it is
`./build/amop`. On StellarMate it is the
`amop` symlink in `~/.local/bin`.

## Sessions

A session is one pointing file. New starts an empty session from the site
and mount geometry saved on Mount_Camera Setup, writes
`~/Documents/amo-pointing/<Mount>_Pointing_MM-dd-yyyy.dat` (the next
free `_2`, `_3`, … name when that file already exists), clears the points
table, fit summary, residual plots, and polar reticle, and switches to
Capture Points. Each point captured there is appended to that session and
written to the same file as soon as it is solved. Open and Save As start in
that directory and list `*.dat` as well as `*.apdat`. Save writes the
samples, including which points are masked. Simulate builds a generic Mount
run with 2 arcsec of
Gaussian noise and a few gross outliers, then fits it. The default site name
is blank. Several sessions can
be open; the combo box switches the current one. Close removes the
current session. Closing the last one clears the points table, the term
list, Fitted Terms, the fit summary, the RMS and LOOCV readout, the residual
and sky plots, and the polar reticle, so that fit is not left for Export
And Write.

## Points, terms, and the fit

The point table lists each sample. The Use checkbox masks a point or puts
it back. Use all and Mask all apply to the whole session. Masking is stored
in the file.

The term list shows every geometric term for the session's mount, plus
harmonic orders 1 and 2. Hover a term to see its description and the ATCS
coefficient it maps to, including the sign and scale, or that it is not
exported to ATCS. The same note is on each Fitted Terms row. The default
set for that mount starts checked.
Select All checks every term in the list and fits again. A harmonic above
order 2 appears when All Helpful Terms, a saved selection, or the current fit
names it. Fit runs the least-squares model on the checked terms and the
points that are still in use. The summary is the same report as the CLI:
points used, masked, and rejected, degrees of freedom, RMS before and after,
leave-one-out RMS, BIC, and each term with its value, sigma, and usefulness.
The centered readout above Fitted Terms shows RMS and LOOCV. Fitted Terms
lists Helpful, Marginal, and Not Helpful. Terms that fight each other share
a collinear-group color and a G1 or G2 label. Hover a colored term to see
its partner and correlation. Independent terms stay uncolored. Drop
Unhelpful Terms removes one Not Helpful term at a time and fits again, so a
crowded collinear set is not erased in one step. When the term count
approaches the number of observations, the status line above the points list
reads WARNING: Standard Errors Are Inflated. All Helpful Terms adds an optional geometric term or a
harmonic only when that term lowers BIC by at least 4, lowers the
leave-one-out RMS, and leaves the design well-conditioned. At most two
frequencies are kept on each axis.

## Plots

The plot follows the current session.

The window stays in dark mode. Plots, the reticle, the sky chart, and the
image viewer use the same near-black background.

- vs HA, vs Dec, vs Az, and vs Alt are residual scatter plots. A legend
  strip under the title draws each mark: an open blue circle for HA Before
  (Az Before on an alt-az mount), an open gold square for Dec Before (El
  Before on alt-az), and the same shapes filled for HA After and Dec After.
  A gray cross is Masked, an orange ring is Clipped, and a dashed line is
  Zero when that residual is on the scale.
- Sky map is a circular all-sky chart. The zenith is the center, the horizon
  is the outer circle, and altitude circles sit at 30° and 60°. North is at
  the top, south at the bottom, east on the left, and west on the right.
  Each point is drawn at its azimuth and altitude, with a residual arrow.
  The legend under the chart shows a cyan dot for Used Point, an orange dot
  for Clipped, a gray cross for Masked, a light arrow for Before Fit, and a
  green arrow for After Fit. The note above the chart that describes the sky
  map and its arrows appears only while Sky Map is selected; with the other
  charts it is hidden and the chart moves up into its space.
- Before and After Fit selects the raw mount-minus-solved residual, the residual
  after the fitted model is subtracted, or both. The menu items are Before Fit,
  After Fit, and Before and After Fit. A masked point is drawn as a small
  cross and has no arrow.

## Polar alignment

The tabs run left to right: Pointing Model, Capture Points, Polar Alignment,
then Mount_Camera Setup. Pointing Model is the tab that opens. Polar alignment
keeps the reticle on the left and the report on the right. The chart is
centered on the true north celestial pole. North and up are at the top,
east is to the right, as seen looking north at the pole. Ring radii are
round intervals such as 15″, 30″, 45″, 1′. The radius labels sit on the
northeast diagonal so they do not cover N / Up. The legend under the
reticle uses the same marks as the chart: a white dot for the true pole, a
blue dot for the mount pole, and a green arrow for the adjustment.
The text on the right is the northern-hemisphere report from MA and ME,
including the formal 1σ uncertainties when the fit has them. A southern
site still shows MA and ME and says the east/west and up/down sentences
are for the Northern Hemisphere.

## Export, direct write, and live capture

Export and write opens the coefficient dialog on the session that is already
open, including a simulated session that has not been saved. The Data field
is only for loading a different file. Preview shows the current controller
values beside the new ones and sends nothing. Without a connected mount,
Preview still lists the fitted coefficients against the profile's limits and
says that reading the controller, the comparison, and the backup were
skipped; Export works offline too. Only Write These Coefficients needs the
mount. Connect, Disconnect, and
Refresh fill the device list from the INDI host and port, which start as the
Mount_Camera Setup tab's mount server. Write These Coefficients stays
disabled until a Preview with the mount connected succeeds (or a backup is
loaded); its tooltip gives the reason, either Preview The Change With A
Connected Mount First or the refusal from that Preview, such as Cannot
Write: SY is outside +/-900 arcsec; nothing was written. It asks for confirmation, and
the write backs up, checks the range, refuses a slew, and reads the values
back. With the ATCS profile, standard coefficients, harmonic magnitude, and
harmonic phase are rounded to the 0.1 ATCS keeps before they are sent, and
harmonic frequency is rounded to 0.01. The read-back may differ by up to
that step (0.11 or 0.011), so a write such as YX 12.4516177 (sent as 12.5)
is not a mismatch. Those calls run off the window thread. Revert To Latest
Backup stays disabled until a backup file is on disk, and turns on as soon
as a write creates one. The details are in `docs/controller-export.md`.

Mount_Camera Setup holds the shared observatory setup. Backend is
Simulator, INDI, or ASCOM Alpaca on macOS and Linux. Windows offers Simulator
and ASCOM Alpaca. Choosing ASCOM Alpaca retitles the three boxes Mount ASCOM
Alpaca, Dome ASCOM Alpaca, and Camera ASCOM Alpaca, the same layout as
Windows: Host, Port, Discover on the mount, Connect, Disconnect, Refresh,
and the device list in each box. There is no separate ASCOM Alpaca box.
Choosing INDI again restores Mount INDI, Dome INDI, and Camera INDI, and
each backend keeps its own host, port, and device. Observatory Camera, a compact list under Backend, picks
the view on the Observatory Camera tab: Ring Camera or Web Camera. Mount INDI and Camera INDI are separate: each has a
host, a port, Connect, Disconnect, Refresh, a status line, and a device
list filled from that server. The device lists are wide enough for a full
INDI device name. Same server as mount keeps the camera on the mount host
and port until you clear it. One Park button sits beside Stop. It shows Park
and sends `TELESCOPE_PARK` / `PARK` while the mount is unparked, and Unpark
with `UNPARK` while it is parked. Stop sends `TELESCOPE_ABORT_MOTION`. Colored
pills next to the mount and camera groups, and the same pills in the window
status bar, show connection, Parked, Tracking, or Slewing, and cooler on or
off with the sensor temperature. The status bar labels those groups `Mount:`
and `Camera:`, inset by about ten characters from the left edge. Those labels use the chosen text color; the pills keep their
own colors. The readout shows Parked, Tracking, or Slewing
with the current RA, Dec, Alt, Az, and pier side when the mount reports one.
The camera group shows the sensor temperature from `CCD_TEMPERATURE`, a
target temperature, a cooler toggle for `CCD_COOLER`, the exposure used by a
live capture, and the binning sent as `CCD_BINNING`. Cooler On sends
`COOLER_ON` and the target on `CCD_TEMPERATURE`. Cooler Off sends only
`COOLER_OFF`. The status pill reads `Cooler On: 42% -10.0 °C` (the percent is
left out when the driver has no `CCD_COOLER_POWER`) or `Cooler Off: -10.0 °C`.
A reachable server whose device `CONNECTION` switch is off or Alert shows
Device Disconnected until that switch is On, and so does a device the server
no longer lists. Each INDI watcher checks its server link before every poll
(about once a second). When the server closes the connection (indiserver
stopped or crashed), or when a second connection to its port fails twice
after ten quiet seconds (a host switched off leaves the socket half-open),
that side disconnects on the GUI thread: the pill and the status bar read
Disconnected, the status reads Disconnected: Server Lost with the reason in
its tooltip, the Dome lights go blank, the log names the server, and the
readers refuse to report from the dead connection's cache. Connect then
opens a fresh link. The self-test drops a live server under all three
watchers and checks this. Geometry stays a manual
choice. A connected mount that publishes GEOGRAPHIC_COORD fills Latitude,
Longitude, and Elevation; all three stay editable. Longitude from INDI
(0..360, east positive) is stored as -180..+180. Capture Points and Export
and write use this same host, port, device, site, and geometry. The last
geometry, site, mount endpoint, camera endpoint, backend, exposure, binning,
cooler target, solver, and run defaults are restored the next time the
program starts.

A dome is optional. The Dome box sits between Mount and Camera, and the
three boxes share the width equally. On macOS and Linux it follows the
backend: Dome INDI lists every device with `DOME_INTERFACE` or a dome
property (`ABS_DOME_POSITION`, `DOME_MOTION`, `DOME_SHUTTER`, `DOME_PARK`),
and Same Server As Mount keeps it on the mount host and port. With Alpaca,
and always on Windows, the box is titled Dome ASCOM Alpaca and the dome comes from the Alpaca server's Dome list. Same Server As Mount, Host, and Port stay in the box.
Five pills on one line show the link, Idle or Slewing, Parked or Unparked,
the shutter (Open, Closed, Opening, Closing, Error), and Slaved or Unslaved;
each names what it shows in its tooltip. They are a little smaller than the
Mount and Camera pills so the Dome box needs no more width than those boxes,
and a rare long link state such as Device Disconnected is clipped in a
narrow window rather than widening the box. The self-test checks the five
share one line, that connected states fit unclipped, and that the three
boxes keep the same width. Open Shutter and Close Shutter send `DOME_SHUTTER` or
`openshutter` / `closeshutter`. Park reads Unpark while the dome is parked.
An Alpaca dome has no Unpark, so Unpark sends `findhome` when `CanFindHome`
is true. Enable Slaving and Disable Slaving send `DOME_AUTOSYNC` or
`slaved`. Park turns slaving off first when the dome is slaved, and the
park is not sent if that fails. While the dome is parked, Enable Slaving is
disabled with the tooltip "Unpark dome before enabling slaving"; a dome that
still reports Slaved while parked shows Disable Slaving. Stop sends `DOME_ABORT_MOTION` or `abortslew`. When a dome is
connected, Capture Points waits after every slew, and after the sync slew,
until the dome reports no rotation and no shutter motion, then settles and
exposes. The wait gives up after 120 s and fails the run. Only Disconnect
sends `Connected=false` to an Alpaca dome.

An INDI camera left on `UPLOAD_LOCAL` is switched to `UPLOAD_CLIENT` before
each exposure, so the image is sent to AMO Pointing. The download wait is
the exposure plus 180 s and is extended while `CCD_EXPOSURE` stays Busy.
An exposure fails at once when the camera reports Alert or the INDI server
disconnects. `TELESCOPE_PARK` reads Parked only after the driver reports the
park finished and the mount is no longer slewing.

Capture Points is the run panel. Points, altitude limits, settle, plate solver,
and Start, Pause, Resume, Skip, and Abort sit in a compact bar. There is no
output field on this tab; New chooses the file. The hardware
log is on Mount_Camera Setup. Live Sky sits above the image frame in a
vertical splitter, because a camera frame is wider than it is tall. The
image frame is sized to that picture, with Expose directly under it, so the
viewer does not leave a wide empty margin beside the frame. The frame, Expose,
and the capture log are placed top to bottom and never overlap: when the
window is short, the log shrinks first (to about three lines), then the
frame. The window fits a 720 px tall screen, and the self-test checks the
frame's bottom edge sits above Expose at 720, 800, and 900 px. The frame's
1 px border is painted inside the viewer with a 3 px gap above the
statistics line, whose opaque background used to cover the middle of the
bottom edge; the self-test renders the viewer with that line at device pixel
ratios 1 and 2 and checks all four edges are unbroken from corner to corner. The
splitter sizes are restored from `ui/captureSplit`. Expose takes one exposure at the current time and binning and shows that
FITS in the viewer. It does not slew and it does not start a pointing run,
and it stays disabled while a test exposure or a capture is running. A solved
frame replaces the viewer as soon as it arrives. The sky legend is a row of
marks: planned, active, solved, failed,
and a cyan crosshair labeled Mount. The simulator noise and outlier fraction
are hidden when INDI is selected. Simulator noise defaults to 2 arcsec. The
outlier fraction defaults to 0. The command line still accepts `--backend mock`
and `--solver mock` as aliases of `simulator`. Export and write stays on
Pointing Model.

## Observatory Camera

The Observatory Camera tab shows a camera inside the observatory, so the
telescope and the dome slit can be watched while the mount and dome move.
The Observatory Camera list on Mount_Camera Setup chooses Ring Camera or Web
Camera, and the tab swaps to that view at once (the two views sit in one
stacked widget; the hidden one is stopped as if its tab were left). The
choice is kept in `camera/observatorySource`. With no choice saved, a user
whose `ring-camera.json` already holds Ring credentials starts on Ring
Camera, and everyone else on Web Camera. Neither view draws text over the
picture.

### Ring Camera

The Ring Camera view calls the Ring Partner API directly; no bridge or other
service is needed.

Ring Account (collapsible) holds the Client ID, Client Secret, HMAC Signature
Key, and Refresh Token from the Ring developer portal and the account-linking
flow. All four fields are masked. How To Get Token explains where each comes
from. Connect / Load Cameras refreshes the access token at
`POST https://oauth.ring.com/oauth/token`, lists `GET /v1/devices` on
`https://api.amazonvision.com`, fills the Camera list (name and the last six
characters of the device ID; each lens of a multi-lens camera is its own
entry; chimes and other devices without video are left out), and collapses
the account bar. Every Ring request carries a `User-Agent` of
`AMOPointing/<version>` and a `Hardware_Id` UUID generated once and kept. The
access token is refreshed before it expires and after a 401. When Ring
rotates the refresh token, the new one replaces the old one in the field and
on disk. The last camera chosen is selected again on the next connect.

Snapshot posts `/v1/devices/{id}/media/image/download` for the latest JPEG,
asking for 1920 × 1080 fitted to the camera's `video.ratio` (1440 × 1080 for
4:3, 1920 × 1080 when the ratio is unknown), and follows the 303 to the
pre-signed URL, which is fetched without Ring credentials. The log records
the received pixel size and notes when Ring sent less than was asked. Ring
burns its own watermark into every snapshot and it cannot be turned off;
asking for the full size keeps it as small as possible. Ring keeps images only from motion events and live sessions, so
the status line gives the capture time and its age. When Ring has no recent
image, a short Live View records one. Auto-Refresh repeats the snapshot every
5 to 60 s (10 s by default).

Live View plays `rtsps://video.rtsp.amazonvision.com:322/v1/devices/{id}/stream`
through Qt Multimedia's FFmpeg backend, with the access token in `?token=`
(the form Ring documents for FFmpeg) over interleaved TCP, at the camera's
native size, which the log records once the video starts. Subtitle tracks
are turned off. A build without Qt Multimedia offers Snapshot only.
`amop --check-live-view` prints whether Qt Multimedia's media plugin loads
(for example `Live View: Ready (Qt 6.12.1 Multimedia, ffmpeg Backend, …)`)
and exits 1 when it does not; CI and the packaging scripts run it. When the
stream drops or fails (Ring ends each live session after a while, 30 s on
battery cameras), Auto-Reconnect, on by default, opens the next session at
once and gives up after four sessions in a row fail to show video. The
spin box beside it (30 to 3600 s, 540 s by default) also replaces a session
that has run that long with a fresh one, ahead of the drop Ring makes after
about ten minutes; the status line counts down to it. A session timer set
to the spin box value does that, and changing the spin box saves the value
and reschedules the running timer at once, counting from the start of the
current session; nothing else times a reconnect. Each reconnect logs its
cause, either `Auto-Reconnect: Timer Elapsed (540 s), Reconnecting…` or
`Auto-Reconnect: Stream Ended By Ring Or The Player After 61 s,
Reconnecting…`, so a reconnect every minute or so is Ring ending the session,
not the timer. The interval is saved with the other Ring settings. Max Live View (10 min by default, 0 is Never) stops Live View after
that long, and Stop When Leaving Tab (on by default) stops Live View and
Auto-Refresh when another tab is chosen, so a camera is not streamed all
night. Auto-Refresh resumes on return.

The pill reads Disconnected, Connecting, Live, Snapshot, or Error. The status
line stays one line and the full text is in its tooltip. The viewport draws
only the picture, with no text over it: hints, errors, times, and sizes are
in the status line and the log, and the self-test checks that. The picture
keeps its aspect ratio and is drawn at the screen's full device-pixel
resolution with smooth scaling, never reduced to the window's logical
size first. The log below it is read-only and keeps 400 lines.

The account and camera settings are kept in `ring-camera.json` in the
settings folder, written with owner-only permissions (0600) on macOS and
Linux. The log, the status line, and error text never show the Client
Secret, the HMAC key, the refresh or access token, the token in a stream URL,
or a pre-signed URL's query string.

### Web Camera

The Web Camera view reaches an IP camera, or a bridge, by URL. Snapshot URL
is an `http://` or `https://` address that returns one JPEG or PNG (the
first part of a multipart reply is used); Snapshot fetches it and the log
records the received size, and Auto-Refresh repeats it every 2 to 60 s.
Live View URL is `rtsp://`, `rtsps://`, or an `.m3u8` address, played
through Qt Multimedia, or any other `http(s)://` address, read directly as an
MJPEG stream.

Username and Password are optional. They are stored in `web-camera.json`
(owner-only, 0600, on macOS and Linux) and the saved Snapshot and Live View
URLs keep any placeholders. The password is not written into those URLs.
The log, status line, and errors never show the password, a password or
token inside a URL, or a token-like query value.

`{user}` and `{password}` in either URL are filled from those fields when
the request is made, percent-encoded for the component they land in. `{pwd}`
and `{pass}` are aliases of `{password}`. The match ignores case. Use the
placeholders when the camera reads the name and password from the URL. Leave
them out when the camera uses HTTP authentication: the fields are then sent
as Basic, and as Digest when the camera challenges and Qt can answer.
A URL that contains a placeholder is not also sent with an Authorization
header unless the camera challenges for one. An `rtsp://` address with no
user of its own receives the username and password in the URL.

Worked examples:

- Older Foscam MJPEG: `http://CAMERA_IP/videostream.cgi?user={user}&pwd={password}`
- Axis, HTTP auth, no placeholders: `http://CAMERA_IP/axis-cgi/mjpg/video.cgi`
- RTSP, credentials from the fields: `rtsp://CAMERA:554/stream1`
- RTSP, placeholders kept in the saved URL: `rtsp://{user}:{password}@CAMERA:554/stream1`

`Host requires authentication` means the camera wants credentials in the URL
(use the placeholders) or different HTTP credentials.

Auto-Reconnect, Max Live View, and Stop When Leaving Tab work as
on Ring Camera, with the same 30 to 3600 s interval (540 s by default), the
same immediate rescheduling, and the same cause in the log. Its
pill reads Idle, Connecting, Live, Snapshot, or Error. A build without
Qt Multimedia still offers Snapshot and MJPEG Live View.

`tools/ring_bridge/` is still available for a site that must keep the Ring
credentials on a separate Linux box and serve plain HTTP from there.

## Text color

Setup → Text Color… keeps the dark background and changes the text. Default
(Soft White), Night Red, Amber, and Green apply immediately. Custom… opens a
color dialog. The choice is stored in `QSettings` and restored the next time
the program starts.

## About

Help → About AMO Pointing… shows AMO Pointing 1.5.10, the copyright
`Copyright © 2026 Ajai Sehgal. All rights reserved.`, a Use at your own risk
notice that the program drives the mount, camera, and dome, and a License &
Third-Party Notices section. The notices name ASTAP (MPL-2.0, Han Kleijn) and
Solve-Field (Astrometry.net, GPLv3 or later and a 3-clause BSD license) as
separate programs invoked on the command line, and Qt 6, libindiclient, and
Eigen under their own licenses. The dialog uses the same dark background and
the text color chosen under Setup → Text Color…. On macOS that command is also
the Application menu About item.

## Plate solvers

The mount list reads German Eq., Equatorial, and Alt-Az. Saved values of
`fork` and `EquatorialFork` still load as Equatorial. Park On Completion parks
only after a capture run finishes. Abort and a failed run leave the mount
tracking. Sync Once Before Run slews, plate-solves, and syncs the mount once
before the grid. That calibration point is not added to the pointing dataset.
The requested grid then runs with no further syncs. The RMS readout sits centered above Live Sky. The plate-solver list
stays as wide as its labels.

The Capture Points solver list labels the two external solvers **ASTAP** and
**Solve-Field**. When the selected program and its star database or index
files are present, the install button reads Installed and is disabled.
Closing Plate Solvers… refreshes the Capture Points readiness line, as does
showing that tab. Setup → Plate Solvers… uses the same names on the two
groups. It looks for the ASTAP program (including the macOS app, PATH, and
the user install directory) and for the Solve-Field program, and reports
whether the selected star database (D80, D50, or W08, including `.1476` and
`.290` files) or index set is present. Each path has its own Browse… button
on the same row. Browse… opens in that field's directory, or in the app data
`solvers/astap` or `solvers/astrometry` folder when the field is empty. Optics
& Field Of View takes focal length, pixel size, sensor size, and binning,
shows plate scale and field of view, and reads those values from the connected
mount and camera when the dialog opens. A camera sensor is kept when the mount
does not publish focal length. Capture Points will not start ASTAP or
Solve-Field until that program and its database or index files are present. The narrowest side picks a star
database: D80 below 0.6°, D50 from 0.6° through 10°, and W08 above 10°. The
same field picks the Astrometry.net index scales to download, from the 5200
series through 4107–4119, instead of a fixed wide-field set. Install ASTAP
and the chosen database downloads the official command-line program and that
database into the user data directory, on a background transfer with a
progress bar and Cancel, then runs the program. It does not use sudo, a
package manager, or a StellarMate system update. On macOS the normal
setup is **Install Solve-Field** in that dialog: it installs the program
and downloads the index files for the entered field into the user directory.
Homebrew is not part of that setup. If the program is already present the
button reads **Download Index Files** and only fetches indexes. If the
in-app install does not finish, `brew install astrometry-net` is an optional
fallback; **Detect** then finds it and **Download Index Files** fetches the
indexes. On Linux, when Solve-Field
is absent, the dialog says so and points at the ASTAP installer instead of
changing system packages. A saved solver path is kept; an empty path is
filled from the usual install locations, including the app data download
folder and `/opt/homebrew/bin/solve-field`. When the optics are valid, a
capture passes the field height to ASTAP and a width range to Solve-Field.
The command line still accepts `--solver astap` and `--solver solve-field`.
