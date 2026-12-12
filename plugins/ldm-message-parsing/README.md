# LDM Message Parsing

Field-observed knowledge for parsing the **Load Distribution Message (LDM)**, the IATA Type B
message that tells a downstream station what is physically on board an aircraft: passengers,
baggage, cargo and mail, broken down by destination.

The LDM format is specified. What carriers actually send is not. This plugin gives Claude the
knowledge that decides whether an LDM parser survives contact with live traffic.

## What Claude learns

- The flight record, and the version field that may hold a seat map, an aircraft type or a
  carrier-internal code
- Per-destination load blocks, and passenger elements with three values on some flights, four on
  others, and sometimes four separators around three values
- **The infant rule**: an infant does not occupy a seat. Seated passengers are adults plus
  children. Getting this wrong produces a plausible number that inflates load factor and anything
  billed per passenger
- Compartment designators joined with full stops or slashes, and weight breakdowns that look
  exactly like compartments
- PAX and PAD class arrays, cargo-only flights, and the Supplementary Information section
- Lines hard-wrapped at column 64 in the middle of an element
- Cross-field checks that catch a silently wrong parse: compartments against total deadload,
  class array against passenger counts, SI breakdown against the total

## Install

In Claude Code:

```
/plugin install ldm-message-parsing --marketplace aslanmehmet306/ldm
```

## When it activates

Ask Claude to parse, generate or validate an LDM, paste raw Type B text that begins with `LDM`,
debug an LDM ingestion pipeline, or design one. The skill is `ldm-message-parsing`.

## What this plugin runs

Nothing. It contains one skill (`SKILL.md`) and one reference file of worked examples, both plain
Markdown. It has no hooks, no MCP servers, no scripts, makes no network requests and sends no
data anywhere.

## Scope

These are independent implementation notes, not a specification, and they are **not affiliated
with or endorsed by IATA**. They contain no element tables, format notation or examples from any
published standard. Every example message is synthetic and does not correspond to any real
flight, operator or registration. For authoritative definitions, consult the officially licensed
IATA publications; the LDM is defined in the Airport Handling Manual. IATA, AHM and related marks
are the property of the International Air Transport Association.

## More

A standalone browser parser built on the same rules, a test suite and an accuracy benchmark live
in the source repository: https://github.com/aslanmehmet306/ldm

Try the parser in your browser: https://aslanmehmet306.github.io/ldm/

## Licence

Skill and documentation files: Creative Commons Attribution 4.0 International (CC BY 4.0).
See `LICENSE`.
