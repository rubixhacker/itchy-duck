# TurboWarp extension palette patterns

**Question:** What do other TurboWarp extensions do to organize simple versus advanced blocks?

**Research snapshot:** 2026-09-04. Primary sources only: the official `TurboWarp/extensions` repository at commit [`6aa9ab98c47bcdfb716dc6f08dc43c43c951c100`](https://github.com/TurboWarp/extensions/tree/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100) and official `TurboWarp/docs` at commit [`3c3cc2b4b787abd6bba97e9de132f0c2b10f11d7`](https://github.com/TurboWarp/docs/tree/3c3cc2b4b787abd6bba97e9de132f0c2b10f11d7).

## Bottom line

Shipped TurboWarp extensions normally expose **one category, ordered from common or orienting blocks toward narrower capabilities**, using visible `LABEL` headings and `"---"` spacing when density demands it. A few extensions explicitly label a later section **Advanced**; others put a simpler and fuller form of the same operation next to each other. Hiding blocks behind a button exists, but the recurring use is for deprecated, compatibility-only, or exceptional “extra” blocks—not as the normal Core/Advanced information architecture.

For Itchy Duck, the closest shipped precedent is therefore a **single Itchy Duck category with capability sections, Core first and visible Advanced subsections where needed**. That most directly supports variant B's information architecture, but only after translating its six mock sidebar categories into headings within one real TurboWarp flyout. Variant A can use the same primitives, but creates a larger Core/Advanced context switch. Variant C is straightforward but inherits the long, weakly indexed flyouts that large shipped extensions address with more specific capability labels.

This is a recommendation for the next prototype, not a product decision.

## Sample

Counts below are palette entries implied by each pinned `blocks` list, including labels/buttons and helper-generated labels. They are useful for comparing density, not as a quality score.

| Shipped extension | Scale | Observed organization | Relevance |
|---|---:|---|---|
| [NFCWarp](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/Alestore/nfcwarp.js#L19-L45) | Small device-oriented: 3 entries | A platform warning `LABEL` comes first, followed by a support check, then the single read operation. | Small hardware extensions lead with context/safety and do not manufacture subcategories. |
| [Temporary Variables](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/Lily/TempVariables2.js#L36-L129) | Medium: 15 entries | “Thread Variables” comes first; separators divide write, read/test, and iteration/list operations; “Runtime Variables” starts the second capability family. | Labels name capabilities; separators create local rhythm inside each family. |
| [JSON](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/Skyhigh173/json.js#L24-L139) | Medium/dense: 37 entries | General utilities precede JSON strings and arrays. Inside Array, common operations precede an explicit visible [“Advanced” section](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/Skyhigh173/json.js#L280-L370), followed later by Scratch-list interop. | The clearest precedent for Core-first ordering plus visible Advanced blocks within a capability—no mode toggle. |
| [HTTP](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/godslayerakp/http.js#L244-L337) | Medium/dense: 31 entries | Response blocks precede Request blocks, with separators between related shapes. Four low-level request-option blocks are behind mutually exclusive [Show Extra / Hide Extra buttons](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/godslayerakp/http.js#L441-L523); the button refreshes the flyout after changing state ([implementation](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/godslayerakp/http.js#L734-L744)). | A real hidden-extra design exists, but it is an exception around four escape-hatch-like blocks rather than a general audience split. |
| [GameJolt](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/gamejolt.js#L1405-L1486) | Large: 69 entries | Eight capability labels (session, user, trophy, score, data storage, time, batch, debug) index one long category. In Score, simple and fuller forms are adjacent—simple first—for both normal and guest fetches ([pairs](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/gamejolt.js#L1715-L1882)). A superseded time block remains implemented but hidden ([lines 2140–2162](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/gamejolt.js#L2140-L2162)). | Demonstrates visible simple/full pairs without separating audiences, plus compatibility hiding rather than deletion. |
| [Simple 3D](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/Xeltalliv/simple3D.js#L1988-L2033) | Very large/dense: 106 entries | Resource/sample buttons come first, then ten capability headings such as Clearing, Meshes, Textures, transformations, rendering, fog, and presentation ([representative later headings](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/Xeltalliv/simple3D.js#L4074-L4156)). Two blocks are hidden only when their required external capability is unavailable ([lines 5440–5447](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/Xeltalliv/simple3D.js#L5440-L5447)). | At high density, shipped practice remains one category with capability wayfinding, not Core/Advanced modes or multiple IDs. |

## Common practice versus technical capability

| Mechanism | Status in the pinned primary sources |
|---|---|
| Ordered blocks, dropdown menus, `"---"`, `hideFromPalette` | Publicly documented and routinely used. |
| Visible `LABEL` section headings | Widely used in shipped gallery code, including literal Advanced sections, though not covered in the basic documented block-type table. |
| `BUTTON` rows | Used by eight shipped files for actions or a few dynamic show/hide controls; not a general subcategory mechanism. |
| Raw `XML` rows | Used by six shipped files for custom labels, spacing, blocks, and shadows; not documented as a stable palette-layout API. |
| Multiple categories from one extension source | Not a supported public contract: one `getInfo()` describes one ID/name/block list and the docs require exactly one registration. Separate extensions with separate IDs are possible, but constitute a package split. |

## Recurring patterns

### 1. Order is the first layer of progressive disclosure

The small NFC extension puts its environmental warning before any executable block. JSON puts general and ordinary manipulation before Advanced array operations. GameJolt puts each shorter score-fetch form immediately before its more parameterized counterpart. This lets a beginner stop scanning early while keeping advanced operations discoverable.

There is no consistent universal sequence by block shape (command/reporter/event). Authors instead order around a task or capability flow: HTTP groups response inspection, completion/events, request construction, and send; GameJolt groups API domains.

### 2. `LABEL` means “named section”; `"---"` means “breathing room”

The official docs explicitly recommend inserting `"---"` when an extension has many blocks and needs space between groups ([Separators](https://github.com/TurboWarp/docs/blob/3c3cc2b4b787abd6bba97e9de132f0c2b10f11d7/docs/development/extensions/assorted-apis.md#L81-L85)). Shipped extensions additionally use `BlockType.LABEL` for meaningful headings. Temporary Variables uses both: labels for Thread/Runtime families and separators for operations within them. Large extensions use labels as a table of contents down the flyout.

An explicit “Advanced” label is established shipped practice, not merely theoretical: JSON puts it inside Array, and Pen+ similarly introduces a visible Advanced boundary before Custom Shaders ([Pen+](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/obviousAlexC/penPlus.js#L1885-L1917)). Neither hides those advanced blocks.

### 3. Menus compress variants; adjacent blocks preserve meaningful simplicity

The documented menu API turns an argument into a static dropdown and recommends `acceptReporters: true` for most menus ([official menu guidance](https://github.com/TurboWarp/docs/blob/3c3cc2b4b787abd6bba97e9de132f0c2b10f11d7/docs/development/extensions/inputs.md#L66-L93)). Shipped extensions use menus to collapse direction/type/scope choices into one block. They still use two visible blocks when the fuller operation adds a materially heavier parameter set, as GameJolt's simple/full score fetch pairs show.

For Itchy Duck, this supports a direction/action menu and an Advanced named-duck menu, while retaining separate Core and Advanced blocks where explicit targeting or error behavior changes the conceptual contract. It does not support creating superficially duplicated blocks whose only difference is a label.

### 4. Hiding is primarily lifecycle or availability machinery

Official guidance describes `hideFromPalette` as a way to preserve an old block in existing projects while removing it from the flyout ([API behavior](https://github.com/TurboWarp/docs/blob/3c3cc2b4b787abd6bba97e9de132f0c2b10f11d7/docs/development/extensions/assorted-apis.md#L39-L51)). Compatibility guidance is stronger: never remove existing blocks; create a replacement and hide the old one ([compatibility](https://github.com/TurboWarp/docs/blob/3c3cc2b4b787abd6bba97e9de132f0c2b10f11d7/docs/development/extensions/compatibility.md#L25-L69)). It also warns that changing an existing block's arguments is unsafe; add a new block and optionally hide the old one instead ([lines 96–135](https://github.com/TurboWarp/docs/blob/3c3cc2b4b787abd6bba97e9de132f0c2b10f11d7/docs/development/extensions/compatibility.md#L96-L135)).

The gallery does contain toggles: HTTP toggles “Extra”; Text enables non-Scratch-Lab features ([Text](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/lab/text.js#L725-L869)); CloudLink toggles deprecated blocks ([CloudLink](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/cloudlink.js#L1581-L1597)). These are exceptions for compatibility or unusual features. A repository scan found no shipped extension that presents “beginner/Core mode” versus “advanced mode” as its main palette model.

### 5. Raw XML is a low-level escape hatch, not a subcategory API

Shipped extensions can place a `BlockType.XML` descriptor in the block list. Video uses it for precisely spaced explanatory labels ([Video](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/Lily/Video.js#L185-L209)); More Events uses it to emit custom block/shadow XML and gaps while keeping the underlying descriptors hidden ([More Events](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/extensions/Lily/MoreEvents.js#L395-L475)). This mechanism is absent from the public extension tutorials' documented block-type table, which notes that other block types are not covered because they do not work well ([documented block types](https://github.com/TurboWarp/docs/blob/3c3cc2b4b787abd6bba97e9de132f0c2b10f11d7/docs/development/extensions/hello-world.md#L69-L88)).

At the pinned revision, no shipped extension XML contains a `<category>` or `<button>` element. The evidence supports raw XML for custom flyout rows—not for creating extra sidebar category buttons.

### 6. One source file registers one extension category

The documented contract says `getInfo()` supplies one extension `id`, one toolbox `name`, and one `blocks` list ([metadata](https://github.com/TurboWarp/docs/blob/3c3cc2b4b787abd6bba97e9de132f0c2b10f11d7/docs/development/extensions/hello-world.md#L43-L75)). It also says to call `Scratch.extensions.register()` exactly once; multiple calls have undefined behavior ([lines 35–41](https://github.com/TurboWarp/docs/blob/3c3cc2b4b787abd6bba97e9de132f0c2b10f11d7/docs/development/extensions/hello-world.md#L35-L41)). All 135 shipped JavaScript extension files at the sampled commit contain exactly one registration call.

Therefore, a standard Itchy Duck custom extension should be designed as one sidebar category and one flyout. Multiple separately loaded extensions/IDs could produce multiple categories, and TurboWarp's gallery policy even asks authors to split broad unrelated “Utilities” collections ([acceptance criteria](https://github.com/TurboWarp/extensions/blob/6aa9ab98c47bcdfb716dc6f08dc43c43c951c100/CONTRIBUTING.md#L22-L32)), but that is a product/package split—not an in-extension palette organization API. It would also conflict with the current goal of one cohesive Core-and-Advanced extension unless deliberately chosen later.

## Comparison with the Itchy Duck prototypes

The current HTML mockup shows multiple sidebar categories in every variant. Under the standard extension contract, treat those category names as candidate **flyout headings** unless the project intentionally splits into multiple independently loaded extensions.

| Variant | Match to shipped patterns | Main implication in a real extension |
|---|---|---|
| **A — layered task categories**: Core Move/Behave/Sound/Sense/Events, then Advanced Ducks/Actions/Telemetry/Errors | **Moderate.** Capability/task labels are common and Core-first order is good. The one large “Advanced” transition also resembles a visible Advanced label. | As one flyout, the user must leave the movement/behavior context and scan to a second taxonomy for targeting, telemetry, and errors. This is more wayfinding than C, but less adjacency than JSON's or GameJolt's relevant simple/full blocks. |
| **B — capability categories with Core then Advanced together**: Movement/Behavior/Sound/Sensors/Events/Duck status | **Strongest.** It directly resembles JSON's capability section containing ordinary then Advanced blocks and GameJolt's adjacent simple/full pairs. | Translate each mock category to a `LABEL`; list Core blocks first, add spacing, then an `Advanced · named duck` label only where that capability has advanced blocks. Beginners can stop at the boundary; advanced authors find the paired concept locally. Density must be checked in the real flyout. |
| **C — two visible shelves**: Core and Advanced, plus Events/Stop | **Technically simple but weakest precedent at this size.** Explicit Core/Advanced labels are possible and visible, but large shipped extensions do not usually flatten unrelated capabilities into two long groups. | Produces the fewest headings and clearest audience boundary, but weakens task lookup and forces the longest scans. Events/Stop as extra shelves also dilutes the promised two-shelf model. |

## Recommendation for the next prototype

Prototype **B as one actual TurboWarp category/flyout**, using only standard descriptors first:

1. Put an always-visible connection/safety status label first, following the small device-extension precedent.
2. Use capability `LABEL`s in a stable task order: Movement, Behavior, Sound, Sensors, Events, Duck status/errors.
3. Within each capability, list Core selected-duck blocks first; add a separator and a visible `Advanced · named duck` label only when needed.
4. Prefer menus for true parameter variants. Keep a distinct Core/Advanced block pair only when targeting, waiting, return/error semantics, or argument burden materially differs.
5. Keep stop blocks visible near the actions they interrupt; do not hide safety or Advanced access behind a mode toggle.
6. Reserve `hideFromPalette` for future compatibility/deprecation or unavailable capabilities. Avoid raw XML until a standard label/separator cannot express a verified need.

Then render the same representative beginner, multi-duck, telemetry, and error journeys in A and C using the **single-category constraint**. That comparison will test information architecture rather than a sidebar mechanism the public extension contract does not provide.

## Reproduction commands

```bash
git clone --depth 1 https://github.com/TurboWarp/extensions.git /tmp/turbowarp-extensions
git clone --depth 1 https://github.com/TurboWarp/docs.git /tmp/turbowarp-docs
git -C /tmp/turbowarp-extensions rev-parse HEAD
git -C /tmp/turbowarp-docs rev-parse HEAD

rg -l 'BlockType\.LABEL' /tmp/turbowarp-extensions/extensions
rg -n 'BlockType\.(BUTTON|XML)|hideFromPalette|"---"' /tmp/turbowarp-extensions/extensions
rg -n '<category|<button' /tmp/turbowarp-extensions/extensions --glob '*.js'

while IFS= read -r file; do
  rg -c 'Scratch\.extensions\.register' "$file"
done < <(rg --files /tmp/turbowarp-extensions/extensions --glob '*.js')
```

The working clone used for this report produced extension SHA `6aa9ab98c47bcdfb716dc6f08dc43c43c951c100`, docs SHA `3c3cc2b4b787abd6bba97e9de132f0c2b10f11d7`, 135 shipped JavaScript files with one registration each, 20 files using `LABEL`, eight using `BUTTON`, and six using `XML`.
