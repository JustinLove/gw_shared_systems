# Shared Systems for galactic war

## 1.3.0

- Remove Shared Systems; servers are no longer available.
- Switch from premade to default systems files. (Thanks Quitch)
- Add timeouts to ajax calls. (Thanks Quitch for the report)

## 1.2.5

- Rework system loading to better support map packs with asynchronous loading of system lists

## 1.2.4

- Add "Water World" to the list of broken systems

## 1.2.3

- Partial support for fromRandomList, as used in Galactic War AI Overhaul

## 1.2.2

- Handle explicit planets included in system templates, which may occur due to other mods, e.g. Galactic War AI Overhaul.

## 1.2.1

- Return a unique object from premade systems to prevent overwrite from the system being selected mutliple times.

## 1.2.0

- Remember selected system groups
- Deselect a server if system fetch fails, to prevent Go to War from getting left disabled
- Tooltips for remote icon and progress to explain multiplanet

## 1.1.0

- Add a loading indicator to system groups to better indicate why Go To War is disabled
- Add an icon to remote systems that may take a bit to download
- Added count of multiplanet systems in parenthesis

## 1.0.3

- Update title and tags

## 1.0.2

- Add a system to the naughty list

## 1.0.1

- If a mappack load fails, retry with lowercased filename
- Other improved error handling
