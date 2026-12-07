# Respec-Threats

A ReSpec rendering library for threat models

# Use 

This threat model is rendered by ReSpec from YAML threat definition files.
Each threat lives in its own YAML file in the `threats` folder, and
`threats/outline.yaml` lists which threats appear and in what order. To change
the threat model you edit those YAML files; `index.html` does not need to
change when threats are added, removed, or reordered.

## Files

In the `threats` folder:

1. `outline.yaml` the registry of threat categories, the threat files in each
   category, and the display labels for the data flow diagram elements.
2. `<threat-name>.yaml` one file per threat (for example,
   `attacker-guesses-exchange-url.yaml`).
3. `threat-model.js` the JavaScript that loads the YAML files and renders the
   threats in the spec.
4. `js-yaml.min.js` the YAML parser used by `threat-model.js`.
5. `threat-model.css` the CSS file that handles the layout for the threats
   and table of contents.

You should not need to edit `threat-model.js`, `js-yaml.min.js`, or
`threat-model.css` to add or change threats.

## Viewing the Threat Model

The YAML files are fetched when the page renders, so `index.html` must be
served over HTTP. Opening it from a `file://` URL fails to load the threats.
From this folder, run:

```
npx http-server -p 8080 -c-1
```

and open http://localhost:8080/index.html. The `-c-1` option disables caching,
so a browser refresh picks up edits to the YAML files.

## Threat File Format

Each threat file has the following fields:

```yaml
id: T4
name: Attacker Guesses Exchange URL
summary: >-
  A short statement of the threat, usually one sentence.
description: >-
  The full description of the threat. Long text is written as a folded block
  (">-"), so line breaks inside it are joined into single spaces.
elements: [P5, F7, F12, D9]
tags: [security]
taxonomyName: STRIDE
taxonomyClass: Spoofing
response:
  - id: R6
    name: Name of the Response
    type: Reduce
    description: >-
      How the response addresses the threat.
```

- `id` the threat's number, shown as "T4." in the threat list and details.
  Numbers are fixed in the file; they are not assigned by position, so moving a
  threat in the outline does not renumber it.
- `name` the threat's title. The threat's anchor in the rendered page is
  derived from it (for example, `#attacker-guesses-exchange-url`), so changing
  a name changes its link.
- `summary` a short statement of the threat. If the description is a single
  sentence, the summary can repeat it.
- `description` the full description, rendered as HTML. It can contain HTML
  markup and ReSpec references such as `[=holder=]`.
- `elements` the IDs of the affected data flow diagram elements (E, P, F, D,
  and C entries in the Dictionary in `index.html`). Each ID must have a label
  under `elements` in `outline.yaml`; it renders as a link to the element's
  definition.
- `tags` one or more of `security`, `privacy`, and `market competition`. Each
  has its own color in `threat-model.css`.
- `taxonomyName` and `taxonomyClass` the taxonomy and class, for example
  `STRIDE` and one of `Spoofing`, `Tampering`, `Repudiation`,
  `Information Disclosure`, `Denial of Service`, or `Elevation of Privilege`.
- `response` the list of responses to the threat. Each response has:
  - `id` the response's number, shown as "R6.". A response that applies to
    several threats is repeated in each threat file under the same ID.
  - `name` the response's title.
  - `type` the response strategy, for example `Eliminate`, `Reduce`,
    `Transfer`, or `Accept`.
  - `description` how the response addresses the threat, rendered as HTML.
  - Optionally, `supportedBy` (a list of links to supporting specification
    sections), `responsible` (a list of responsible parties), and
    `remainingRisk` (text). These are rendered only when present.

Values that contain a colon followed by a space, or that start with a quote or
another YAML special character, must be quoted, for example:

```yaml
name: 'Example: A Name With a Colon'
```

## Modifying a Threat

Edit the threat's YAML file and refresh the page. If you change the threat's
`name`, rename the file to match (see below) and update its entry in
`outline.yaml`.

## Adding a Threat

1. Create a new YAML file in the `threats` folder following the format above.
   Name the file after the threat's `name`: lowercase, with each run of
   characters other than letters and digits replaced by a single hyphen, and
   no leading or trailing hyphen. For example, "Issuance Request and/or
   Delivery Made by Third Party" becomes
   `issuance-request-and-or-delivery-made-by-third-party.yaml`.
2. Give the threat the next unused `id`, and give each new response the next
   unused response `id`. To reuse a response that already applies to another
   threat, copy it with its existing ID. Check the existing files for the
   highest numbers in use; numbers missing from the sequence may have been
   retired, so do not reuse them.
3. Add the filename to the `threats` list of the appropriate category in
   `outline.yaml`. Threats appear in the order they are listed there. A threat
   file that is not listed in `outline.yaml` is not rendered.
4. If the threat affects a data flow diagram element that has no label under
   `elements` in `outline.yaml`, add one, and make sure the element is defined
   in the Dictionary in `index.html`.
5. Serve the folder and check that the new threat renders and that ReSpec
   reports no new errors.

## Removing a Threat

Remove its filename from `outline.yaml`. You can delete the file as well, or
keep it unlisted. Do not reuse its `id`.

## Categories

`outline.yaml` defines the categories in display order. Each category has a
`name`, an `id` (used as an anchor), and a `threats` list of filenames. To move
a threat to another category, move its filename to that category's list.

Note: We recommend keeping the contribution directions somewhere in your
repository, as it will help the community contribute threats to your
specification. It need not be in the body of the specification itself, but it should
be a good run down of what contributors need to do to help with threat modeling.
