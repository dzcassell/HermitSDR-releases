# Companion Apps

A short list of the applications you run beside HermitSDR, such as a
digital-mode program or a logger, so they can be opened from the **Station**
menu or when HermitSDR starts.

## Adding an application

Open **Station → Companion Apps → Manage Companion Apps…** and press
**Add Application…**. Pick the application in the panel. Adding it does not
open it. Up to 24 applications can be kept.

The list is empty until you add something, and nothing is ever opened that is
not on it.

## Opening

- **Station → Companion Apps** lists the applications in your order. Choose
  one to open it, or to bring it forward if it is already running.
- **Open** on a row in the window does the same.
- Tick **Open when HermitSDR starts** on a row to have the application opened
  each time you start HermitSDR. These open in list order and in the
  background, so HermitSDR keeps the keyboard.

The arrows move a row up or down. The minus button takes it off the list; the
application itself is not touched.

## A missing application

HermitSDR remembers each application by a file bookmark, so one that is moved
or renamed on the same disk is still found. One that has been deleted, or
that is on a disk that is not connected, is marked **missing**: its menu item
is disabled, it is not opened at start, and the row shows where it was last
seen. Remove it and add it again from its new place.

## What HermitSDR does and does not do

- It asks macOS to open the application, exactly as a double-click in Finder
  would. It passes no arguments, no documents and no settings.
- It never runs a shell command and stores no command text.
- It does not close the applications when HermitSDR quits.
- It does not configure them. Audio routing and CAT settings in the other
  program are still yours to set.

## When opening at start is skipped

- For a missing application.
- When HermitSDR restarts itself after installing an update. The companions
  are normally still running.
- In Dev builds, and whenever HermitSDR is started by a test or a script
  rather than by you.

## Not included

A workspace cannot open a companion application yet. Receive workspaces
restore the dial, the mode and windows; tying an application to one is left
for a later change.

## Where it is kept

The list is saved with the station's settings, so each station instance has
its own.

## What was checked

Adding, ordering, the missing mark, the refusal to open a missing entry and
the rules for opening at start are covered by automated tests that use a
stand-in launcher. No real application was opened during development, and the
window and menu have not been looked at on screen.
