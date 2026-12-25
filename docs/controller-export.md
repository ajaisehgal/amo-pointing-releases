# Controller export and direct write

Copyright (c) 2026 Ajai Sehgal. All rights reserved.

Fitted coefficients are mount-minus-solved residuals, in arcseconds. That is
the error. A correction that removes the residual has the opposite sign.
Every generic export says this in the file. The Astrometric Instruments ATCS Controller (ATCS) file says it too, and
then applies the mapping below, which already includes those signs.

## Plugins

`libapcore` has three export plugins:

| id | result |
| --- | --- |
| `text` | One term per line: name, value, sigma, and the word `error`. |
| `csv` | The same columns, with a comment that states the sign. |
| `atcs` | A northern-equatorial dynamic-correction file. |

```sh
amop-cli export sample.apdat --format text
amop-cli export sample.apdat --format csv --output terms.csv
amop-cli export sample.apdat --format atcs --output model.atcs
```

`atcs` requires a northern equatorial mount (fork or German equatorial,
latitude zero or north). A southern latitude or an alt-az mount is refused.
Pass `--latitude` when the file does not carry one. Terms the controller
cannot apply are listed as left out and are not written as settings.

## Northern equatorial mapping

The controller coefficients, in arcseconds except for the two harmonic
scales, are:

| fitted term | controller coefficient |
| --- | --- |
| IH | IX = +IH |
| ID | IY = -ID |
| NP | YX = +NP |
| CH | OY = +CH |
| DNP | YXD = -DNP |
| ME | SA = -ME |
| MA | SH = +MA |
| FO | FF = -FO |
| TF | FS = +TF |
| TX | FT = +TX |
| PHH | SX = -PHH × 2π |
| PDD | SY = -PDD × 2π |
| FL | FL as fitted |

IX and IY are the index terms. They must lie within +/-1800 arcsec, and the
endpoints are allowed. Every other coefficient in the table must lie within
+/-900 arcsec. A value outside its limit is not written. Hour-angle harmonics
(`XH`, plus `HCES` and `HCEC`) and declination harmonics (`YD`) become the four
channels X1, X2, Y1, and Y2. Each channel is written as a frequency from 1 to
20, a magnitude of zero or more, and a phase within +/-180 degrees. Magnitude
is at most 900 arcsec at frequency 1 and 200 arcsec at every other frequency.
Only the two largest pairs on each axis are kept. DAF, IHP, IDP, REF, and
the alt-az terms, including azimuth and elevation harmonics, are left out.
The controller also has U1 and V1 channels. A read collects them. An equatorial
fit does not fill them.

The file is the controller's pointing-parameter list. Each setting is a
four-character setter, the value, ` -- `, and the setting's name. Geometric
setters are signed with three decimals (`PSix+10.000`). A read of those is
`PG` plus the rest of the setter (`PGix`). Harmonic frequency is unsigned
with two decimals (`PX1f4.00`), magnitude is unsigned with one decimal
(`PX1m6.0`), and phase is signed with three decimals (`PX1p+90.000`). A
harmonic read lowercases the second letter (`Px1f`, `Px1m`, `Px1p`). The same
pattern covers X2, Y1, Y2, U1, and V1.
Lines that start with `##` are comments. The telescope section begins with
`-- Telescope --`. Loading the file also sends `PSde Yes`, which turns
dynamic correction on. A short example:

```text
PSix+10.000 -- SetDynaCorrIX
PSiy-4.000 -- SetDynaCorrIY
PSdeYes -- SetDynaCorrEnabled
```

## Direct write over ASCOM Alpaca

`--backend alpaca --profile atcs` reads and writes the same ATCS coefficient
names through `commandstring`. The form fields are `Command` and `Raw` (that
casing). The default server is `127.0.0.1:11111`, telescope device `0`. The
command text is the bare mnemonic: a read sends `PGix` or `Px1f`, and a write
sends the same setter the pointing file uses (`PSix+10.000`, `PX1f4.00`,
`PX1m6.0`, `PX1p+90.000`). `Raw` is `false`. The driver then frames the
mnemonic as `!` + command + `;`. `;` is ATCL_END. A reply must end with
ATCL_ACK (byte 0x8F) or ATCL_END; the driver removes that terminator before
the value is returned. `Raw=true` sends the mnemonic with no frame, so the
controller's reply is not terminated that way and CommandString fails with
`expected ATCL_ACK or ATCL_END terminated reply`. The client does not add `!`
or `;` itself, or the driver would frame the command twice. A setter that
returns only ATCL_ACK comes back as an empty string and is accepted.
`PSdeYes` turns dynamic correction on after a write. A driver that does not
implement one getter is skipped, including an ATCL reply that is not ACK or
END terminated. That skip does not abort the read of the coefficients the
driver did return. Preview, the backup read, and the read-back after a write
send getters only for the coefficients in that write. The backup and revert
restore that same set. Slewing, the range check, the backup, and the read-back
are otherwise the same as the INDI write.

`--profile generic` on Alpaca does not send those commands. Direct
CommandString writes are only for the atcs profile on a controller that
speaks them. INDI still writes a generic profile to `POINTING_COEFFICIENTS`
and an atcs profile to `ATCS_POINTING_TERMS`. Export to a file works for either
profile with no mount.

```sh
amop-cli write sample.apdat --profile atcs --backend alpaca \
    --alpaca-host 127.0.0.1 --alpaca-port 11111 --alpaca-telescope 0 --yes
amop-cli revert --profile atcs --backend alpaca \
    --alpaca-host 127.0.0.1 --alpaca-telescope 0 --yes
```

The Export And Write dialog uses the mount already connected on
Mount_Camera Setup. When that backend is ASCOM Alpaca, Preview, Write These
Coefficients, and Revert To Latest Backup go through the same commandstring
controller. Alpaca has no standard pointing-model call, so with any profile
other than `atcs` on an Alpaca mount, Preview stays offline (the fitted
coefficients against the limits, without reading the mount) and Write These
Coefficients stays disabled; Export writes the file for the mount's own
software.

## Direct write over INDI

`write` fits the file, reads the controller, and prints the current value
beside the new value. Nothing is sent until `--yes`. The GUI does the same
thing: Preview, then the button "Write These Coefficients", which asks
before it sends. The CLI `revert --yes` sends the latest backup. The GUI
button loads that backup into the preview and does not send it until
"Write These Coefficients" is clicked.

```sh
amop-cli write sample.apdat --profile atcs \
    --host stellarmate.tailnet --port 7624 --device "Astrometric ATCS"
amop-cli write sample.apdat --profile atcs \
    --host stellarmate.tailnet --device "Astrometric ATCS" --yes
amop-cli revert --profile atcs \
    --host stellarmate.tailnet --device "Astrometric ATCS" --yes
```

`--device` is the device name the INDI driver registers. For this driver
that name is `Astrometric ATCS`. `--profile generic`
writes the fitted term names, still in the error sense, to the number
property `POINTING_COEFFICIENTS`. Index terms IH, ID, IA, and IE use the
+/-1800 arcsec limit. Other generic terms use +/-900 arcsec as a safety
ceiling.

`--profile atcs` uses `ATCS_POINTING_TERMS` on the INDI ATCS driver in
[indilib/indi](https://github.com/indilib/indi)
(`drivers/telescope/atcl_setup.h`). That number property is writable and has
31 elements: IX, IY, SX, SY, YX, YXD, OY, FF, SA, SH, FL, FS, FT, and the
harmonic channels X1, X2, Y1, Y2, U1, and V1 (frequency, magnitude, and
phase on each). The driver's code is not part of this program.

| property | role |
| --- | --- |
| `ATCS_POINTING_TERMS` | Current coefficients. The 31 elements above. Writable on the upstream driver. |
| `ATCS_POINTING_FILE` | Text element `PATH`, the pointing file the driver can load. |
| `ATCS_POINTING_FILE_ACTION` | Switch element `LOAD`. |
| `EQUATORIAL_EOD_COORD` | State `Busy` means the mount is slewing. `HORIZONTAL_COORD` is treated the same way. |

A write reads `ATCS_POINTING_TERMS` for the backup. When that property is
writable, the same command sends the numbers directly. When it is read-only,
the write loads a pointing file: set `PATH`, then `LOAD`. The generic
profile always sends numbers. A loaded mount profile can name a different
INDI property, and that name is what is read and written. The file has to be
readable by the driver, so the INDI server and this program need to see the
same path. A remote server that cannot read the file is reported as a
failed write, and the backup is kept.

## Safeguards

In order:

1. Read the current coefficients.
2. If the mount is slewing, refuse. Nothing is backed up and nothing is sent.
3. If any coefficient is outside its limit, refuse. Nothing is sent.
4. Write every current coefficient to a new file under the backup directory,
   and point `latest.txt` at it.
5. Without confirmation, stop and show the old value beside the new value.
6. Send, then read the coefficients back. A difference larger than 0.05
   arcsec is a read-back mismatch. The backup is still the previous values.
   ATCS keeps standard coefficients, harmonic magnitude, and harmonic phase
   to 0.1 (`PG` returns one decimal). Harmonic frequency (`X1F`, `X2F`,
   `Y1F`, `Y2F`) is kept to 0.01. The atcs profile, and a mount profile on
   `ATCS_POINTING_TERMS`, round each value to its step before sending and accept
   a read-back up to 0.11 from a 0.1 step, or 0.011 from a 0.01 step. A
   firmware that truncates rather than rounds stays inside that. A rejected
   or changed term is still a mismatch.
7. `revert` sends that latest backup after the same slewing check and the
   same confirmation.

Backups and `writes.log` go to `--backup-dir`, or to the application data
directory's `controller-backups` folder (`QStandardPaths`). The log records
each refusal, each send, each mismatch, and each revert.

The GUI dialog is the Coefficients button on the main window. It reads and
writes through the mount socket already open on Mount_Camera Setup. It does
not open a second client, it does not substitute localhost, and it does not
ask for a host, port, or device. A read-only line shows the mount name, the
`host:port` endpoint, and whether that socket is connected. If that socket
is closed, Write and Revert stop with "Connect The Mount On
Mount_Camera Setup." Preview then works offline: it lists the fitted
coefficients with the profile's limits and says that reading the current
values, the comparison, and the backup were skipped. Export never needs the
mount. With the mount connected and a profile the mount can read, Preview
shows the old and new values and arms Write These Coefficients. If that read
fails, or the profile is generic on an Alpaca mount, Preview still lists the
fitted coefficients and says why the live diff and the direct write are not
available. Export still works. Write These
Coefficients asks, then sends. Revert To Latest Backup stays disabled until
a backup file exists for the active mount. It is checked when the dialog
opens, when it is shown again, when the profile or mount changes, and again
as soon as a write creates a backup. When it is enabled it asks, then loads
the latest backup into the preview. Nothing is sent until Write These
Coefficients is clicked. Load Profile… reads a CSV mount profile. Export
Profile Template… writes the built-in ATCS rows as a starter CSV. A loaded
profile supplies the term names, factors, limits, and INDI property used by
Preview, Export, and Write These Coefficients. The built-in entry is shown as ATCS and stored as `atcs`. It
stays the default and still uses the pointing-file loader when
`ATCS_POINTING_TERMS` is read-only. A loaded profile can name another INDI
property in the CSV. The CSV columns are
`fitted_term,mount_term,factor,limit_arcsec,indi_property,setter,setter_label`.
Lines starting with `#` are comments. `# name:` and `# indi_property:` set
metadata. A blank property name means `POINTING_COEFFICIENTS`.
