# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single Bash script, `lsusb`, that emulates Linux `lsusb` on macOS by parsing the text output of `system_profiler`. There is no build step, no dependency manager, no test suite and no lint config in the repo. The other tracked files are `man/lsusb.8` (man page), `README.md` and `LICENSE.txt`. It is also distributed through the `jlhonora/lsusb` Homebrew tap (see README).

## Running and checking

```
./lsusb                 # default listing
./lsusb -t              # tree view
./lsusb -d 05ac:        # filter by VID[:PID] (hex)
./lsusb -s 1:2          # filter by [bus:]dev (decimal)
./lsusb -p              # manufacturer in parentheses
./lsusb -v              # raw system_profiler output (the parser's input)
man man/lsusb.8         # view the man page from the repo
```

Exit code is 0 only if at least one device matched (`exitcode` starts at 1 in `setup`, set to 0 by a successful `parse`).

There are no automated tests. To check a change, run the script on real hardware and compare against `./lsusb -v`. Output depends on the macOS release and attached devices, so a change verified on one macOS version is not verified on the other format (see below). `shellcheck` is not installed by default; if used, run `shellcheck lsusb`.

## Architecture

Pipeline, all in `lsusb`:

1. `data_type` picks the `system_profiler` data type from `sw_vers -productVersion`: major < 16 -> `SPUSBDataType`, otherwise `SPUSBHostDataType` (macOS 26 "Tahoe" and later; there is no macOS 16-25, numbering jumped from 15 to 26).
2. `setup` caches the whole `system_profiler` output in `$rawlog` once and sets `IFS="#"`. `cleanup` restores IFS and calls `exit $exitcode`, so it always terminates the script.
3. Record splitting: `get_devices` uses `sed` to insert a `#` line before every line ending in `:` (each device header); `get_buses` uses `awk` to extract the `... Bus:` blocks separated by `#`. The unquoted `for device in $(get_devices)` loops (with `set -f`) then iterate per record because IFS is `#`; quoting them makes each loop run once over the whole log (the upstream b2544b7 bug). `get_devices` keeps only entries with a `Product ID:`. Anything that changes IFS, or a field value containing `#`, will break record splitting.
4. `parse` runs once per record using the global `$device` and fills globals (`name`, `VID`, `PID`, `speed`, `manufacturer`, `location`, `bus_num`, `device_num`, `locationID`, `serial_str`), then applies the `-d` / `-s` filters by returning 1. Filters are skipped when `treeflag=yes`. Records with no Product ID are treated as root hubs/buses and get faked Linux-style values (VID 05ac, device 001, PID 8005/8006/8007 from the OHCI/EHCI/XHCI driver name).
5. Default mode prints one `Bus NNN Device NNN: ID vid:pid ...` line per record. Tree mode (`-t`) builds lines prefixed with the Location ID, sorts them, then strips the first 11 characters (`0xbbdddddd` plus one char) for display; indentation is derived from the nonzero nibbles of the Location ID.

### Two input formats

`parse` uses loose `egrep` patterns so the same code handles both formats; keep that in mind before tightening any regex:

- Pre-Tahoe: `Product ID:`, `Vendor ID: 0x05ac  (Apple Inc.)`, `Speed: Up to 480 Mb/sec`, `Location ID: 0x06100000 / 2`.
- Tahoe+: `USB Product ID:`, `USB Vendor ID:`, `Link Speed: 480 Mb/s`, `Location ID: 0x01100000` with no `/ N` suffix, so the device number is looked up as `USB Address` in `ioreg -p IOUSB -l` by matching `locationID` (built once in `setup` as `$usb_addr_map`; falls back to `000` if not found). Tests can inject that output with the `ioreglog` env var, the same way as `rawlog`. Bus entries have no `Bus Number:` line, so the bus number comes from the Location ID.

To test without hardware, set `rawlog` in the environment: `setup` only calls `system_profiler` when `$rawlog` is empty, e.g. `rawlog="$(cat capture.txt)" ./lsusb -t`.

Sample records for both formats are in the comment block above the main loop near the end of `lsusb`.

Bus number comes from the 2 hex digits after `0x` in the Location ID and is converted to decimal; device number comes from after the `/` (already decimal).

## Conventions

- Script style is legacy Bash: backtick substitutions, `egrep`, tab indentation, pipelines of `echo | egrep | awk | sed` per field. Match the surrounding style in small fixes.
- If options or behavior change, update all three places that document usage: the `help` function in `lsusb`, `README.md` "Usage", and `man/lsusb.8`.
