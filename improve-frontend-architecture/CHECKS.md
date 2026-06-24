# Checks

The analysis dimensions. Each has **what to look for**, **how to detect**, and the **recommendation shape**. Run the ones the detected stack makes relevant. Apply the **rule of three** before proposing any extraction.

Use the [GLOSSARY.md](GLOSSARY.md) terms in every finding.

---

## 1. Repeating patterns → extract a primitive/component

**Look for** the same JSX shape + className cluster appearing three or more times: a card with the same border/padding/shadow, a labeled input group, a page header with title + actions, a stat tile.

**Detect**: scan for repeated className strings and repeated element trees. Search for copy-pasted blocks — identical or near-identical `div` wrappers with the same Tailwind classes. The third occurrence is the trigger.

**Recommend**: extract the shared shape into one primitive (if domain-agnostic → `ui/`) or component (if it carries domain knowledge). Name it for what it *is*, not where it first appeared. Parameterize only the parts that actually differ across the three sites — resist adding props for hypothetical futures. **When those differing parts are stylistic, they're a variant axis — express them through the variant library, not a hand-rolled `clsx` ladder or lookup object.** If no library is present, the recommendation includes adopting one (for Preact with nothing installed, `classname-variants/preact`); a new component is not an excuse to hand-roll, and a small project is the cheapest place to adopt. See [VARIANTS.md](VARIANTS.md).

> Only flag at **three or more**. Note the count in the finding ("repeated 5×"). Two occurrences: leave a `Speculative` note at most.

---

## 2. Underused primitives → hand-rolled duplicates

**Look for** code that re-derives a primitive that already exists in the project. A raw `<button className="px-4 py-2 rounded bg-blue-600 …">` three files away from the `Button` primitive. A bespoke flex wrapper next to the `Stack` primitive.

**Detect**: list what's in `ui/` (or the component library), then grep for raw elements (`<button`, `<input`, `<a class`) and className clusters that match a primitive's styles but bypass it.

**Recommend**: replace the hand-rolled instance with the existing primitive. If the primitive lacks a needed variation, add a **variant** to the primitive rather than forking. Quantify: "12 raw `<button>`s should be `<Button>`."

---

## 3. UI-library bypass → use the installed library

**Look for**, when a UI library is present (shadcn/ui, Radix, MUI, Mantine…), hand-rolled components that duplicate one the library already provides — a custom modal, dropdown, tooltip, tabs, accordion, toast.

**Detect**: enumerate the library's available components (for shadcn, what's in `components/ui/` plus what the registry offers; for Radix/MUI, the installed packages). Grep for hand-built equivalents: `role="dialog"`, custom `useState`-driven open/close overlays, hand-written focus traps, bespoke popover positioning.

**Recommend**: replace with the library component. Beyond dedup, the library version usually ships the accessibility behavior the hand-rolled one is missing (focus management, `aria-*`, keyboard nav, dismiss-on-escape). Call out any a11y gaps the swap closes.

### shadcn/ui specifics

shadcn/ui is *copied into the repo*, not installed as a package — which makes a few mistakes easy and worth checking for explicitly:

- **Install via the CLI, never from memory.** When a shadcn component is missing, add it with the shadcn CLI (`npx shadcn@latest add <component>`) so the repo gets the current, correct source for the project's configured registry. **Do not hand-write a "shadcn-style" component from the model's memory** — it will drift from the real registry output (wrong imports, stale API, missing parts) and silently diverge from the rest of `ui/`. If you catch a hand-authored component pretending to be shadcn, flag it: it should be re-added via the CLI.
- **Don't mix the Radix and Base UI flavors.** shadcn/ui components come in a Radix-primitives flavor and a Base UI flavor; a project should commit to one. Detect mixing by checking imports across `ui/` — `@radix-ui/*` alongside `@base-ui-components/*` (or `@base-ui/*`) is the smell. Recommend standardizing on whichever flavor the majority/`components.json` registry uses, and re-adding the odd ones out via the CLI from that registry.
- **Defer to dedicated shadcn/ui tooling if the harness has it.** If a dedicated **shadcn/ui skill** (or equivalent tooling integration) is available in the environment, use it — it tracks the registry, the CLI flow, and the flavor conventions better than ad-hoc edits. If none is present, fall back to the shadcn CLI directly, and recommend adding such tooling before doing shadcn work at scale. Either way, this skill defers component generation to that workflow rather than reproducing it.

---

## 4. Missing `ui/` layer → introduce primitives folder

**Look for** primitives scattered across feature folders, or domain components and universal building blocks living in the same undifferentiated `components/` directory.

**Detect**: is there a `ui/` (or equivalent) folder? Are Button/Input/Dialog-type things mixed with `OrderList`/`Dashboard`-type things?

**Recommend**: even with **no external library**, establish a `ui/` folder of universal, domain-agnostic primitives, separate from domain components. The rule: anything in `ui/` must be liftable into another project unchanged — no domain imports, no route knowledge. This gives the project a vocabulary and a single home for each primitive. Seed it with the primitives surfaced by checks 1–3.

### Documenting the `ui/` layer

Having the folder isn't enough. The knowledge of *when to reach for which primitive* lives nowhere in the code, and its absence is exactly what makes checks 2 and 3 fire — people hand-roll a modal because nothing told them `Dialog` exists. Sealing in a consolidation means documenting the layer so the next contributor (human or agent) reliably knows what's already there. Split the doc by what's derivable:

- **Guidance — hand-written, small, stable.** Intended use, when to pick which primitive, and the project's anti-patterns ("never hand-roll a modal, use `Dialog`"; "layout goes on a wrapper, not a `className` prop"). This is judgment the type system can't carry, and it's the high-value half. Homes: a per-project skill, a `ui/README.md`, or a UI section in `CLAUDE.md`/`AGENTS.md`.
- **Catalog — derived, never hand-maintained.** What exists and its variant axes. In a typed `cva`/`styled` codebase the props are *already* in TypeScript; re-typing them into a doc is one-decision-two-places and drifts the moment someone adds a `size` variant. Keep the catalog thin — one line of intent per primitive plus a pointer to its source file — or generate it. **A stale catalog is worse than none**: it sends agents to renamed or deleted primitives.

**Skip this on a small `ui/`** an agent can just read each session — there the doc is pure overhead and a staleness liability. **Recommend it** where the layer is large enough that nobody reliably knows the full vocabulary. This is the *preventive* complement to the diagnostic checks — it's what stops checks 2 and 4 from silently regrowing after you consolidate. Scored `Worth exploring`; effort `localized`. If a doc already exists, this skill consumes it as the canonical vocabulary (see [STACK-DETECTION.md](STACK-DETECTION.md)) and flags it as a finding only when it has drifted from the code.

---

## 5. Variant handling → align on / adopt a variant library

See **[VARIANTS.md](VARIANTS.md)** for the full guidance, library decision rule, and code.

**Look for** className built up by hand: ternaries, `clsx`/`classnames` objects, `if/else` or `switch` returning different class strings, **template-literal interpolation** (`` `px-4 ${active ? "bg-blue-600" : ""}` ``), **dynamically-constructed class names** (`` `text-${color}-500` ``), **modules that export bare className strings** (`export const cardClasses = "rounded border p-4 …"`) imported into components, and **hand-rolled variant maps** — a lookup object keyed by a prop (`intentClasses[intent]`, `{ sm: "px-3", lg: "px-5" }[size]`) doing a variant library's job by hand.

**Detect**: `rg "className=\{.*\?.*:.*\}"` (ternary), `rg "className=\{\`"` (template-literal className), `rg "clsx\(\{|classNames\(\{"` (object form), `rg "export const \w*[Cc]lass(es|Name|Names)?\s*="` (exported class strings), `rg "const \w*(Class(es)?|Styles|Variants|Map)\s*=\s*\{"` and `rg "\[(intent|variant|size|tone|color|kind|type|status|state)\]"` (prop-keyed class lookup — confirm by eye that the values are class strings); switch statements building className.

> **Two of these are worse than the rest.** (1) A *dynamically-assembled* class name like `` `text-${color}-500` `` doesn't just read badly — Tailwind's static extraction never sees a complete class string, so the utility may **not be generated at all** (it "works" only if something else emits the same class, or it's safelisted). That's a silent correctness bug, not a style nit. (2) A module of exported className strings is a **primitive that got stuck as a string** — untyped, non-composable, separated from the element it styles, and usually "varied" by exporting a second near-identical string (forking by copy — checks 1/6). Both resolve to the same place: a **variant map** keyed by the prop, holding *complete* static class strings — exactly what `cva`/`styled` give you. See [VARIANTS.md](VARIANTS.md).

> **One of these is the closest call: a hand-rolled variant map.** A lookup object from prop → complete class string is *the right shape* — it's what `cva`/`styled` produce. Hand-rolled, it just lacks typed union keys (nothing stops `intent="purple"`), `defaultVariants`/`compoundVariants`, DOM-prop stripping, and a *single* mechanism instead of a bespoke object re-declared per component. **Don't pass it over because it "already uses a map"** — it's the strongest signal to adopt (or, if a library is installed, align to) the variant library. Migrate the map in: its keys become the `variants`, its shared prefix becomes `base`. If a library already exists in the project, this is a `Strong` consistency finding, not optional.

**Recommend**:
- **If a variant library is already used** (`cva`, `classname-variants`, `tailwind-variants`): standardize on it. Flag every local component still hand-branching and migrate it into that library. Don't introduce a second one.
- **If none is present**: for React/Preact, recommend **`classname-variants`** and its **`styled` helper** (or `cva` if the project is shadcn-leaning, since shadcn ships `cva`). Convert hand-branched components into a single variant declaration. See [VARIANTS.md](VARIANTS.md).

---

## 6. Consolidation → one component with variants

See **[VARIANTS.md](VARIANTS.md)** for the consolidation patterns.

**Look for** two-to-several components that differ only in a handful of classes or one behavioral flag: `PrimaryButton`/`SecondaryButton`/`DangerButton`, `SmallCard`/`LargeCard`, `<Alert>` vs `<Warning>` vs `<ErrorBox>`.

**Detect**: components whose names differ by an adjective; components with near-identical bodies (diff them); families that would collapse to one name + one prop.

**Recommend**: collapse into a single primitive with a **variant axis** (`<Button intent="danger">`, `<Card size="lg">`, `<Alert tone="error">`). Migrate call sites, then delete the forks — duplicates are waste once the variant version exists.

---

## 7. One-off Tailwind values → tokens

See **[TOKENS.md](TOKENS.md)** for the full guidance per Tailwind version.

**Look for** arbitrary values and inline styles: `mt-[13px]`, `text-[#3b7af0]`, `w-[417px]`, `gap-[7px]`, `style={{ color: "#1e293b" }}`.

**Detect**: `rg "\-\[[0-9]"`, `rg "\[#[0-9a-fA-F]{3,8}\]"`, `rg "style=\{\{"`. The `style={{…}}` hits split two ways — keep only the **literals** (`style={{ marginTop: 13 }}`); drop **computed** values (`style={{ width: col.width }}`, anything referencing a variable/prop/expression) before they reach the report. The grep surfaces both; the runtime ones are data, not design decisions, and aren't token candidates. **Then cluster the collected literals by proximity, not exact match** — near-identical hexes (`#3b7af0` vs `#3b7bf1`), spacings within a pixel or two (`13px`/`14px`/`3.5`), near-equal radii/shadows are one drifted value spelled several ways, and the grep won't group them for you; normalize and bucket them yourself.

**Recommend**: promote literals that are part of the design *vocabulary* — a scale member, or a value shared across components that must change together — to named tokens, and reference them by name. **First collapse near-duplicate clusters into a single token** (four almost-equal blues → one `brand`), don't promote each spelling separately — see "Consolidating near-duplicate values" in [TOKENS.md](TOKENS.md); note this *shifts pixels/shades*, so it needs the visual baseline. **Leave inline** any value local to one component (a rail width, one panel's `min-h`): it's composition, not vocabulary, and wrapping it in a theme variable is the inverse smell. Runtime-computed values (`style={{ width: col.width }}`) aren't tokens at all. The question is *would a second component change with it?* — see the full triage in [TOKENS.md](TOKENS.md). Group genuine token findings by type so the theme additions are coherent.

---

## 8. Theme bloat → restrict to used tokens

See **[TOKENS.md](TOKENS.md)**.

**Look for** a project running Tailwind's full default theme while using a small subset — the design uses 6 colors but every `bg-{color}-{shade}` is available, inviting drift.

**Detect**: is the theme customized at all, or default? Cross-reference which color families / spacing steps the code actually uses against the full default palette.

**Recommend**: define the project's real palette and scales as tokens, and restrict the theme to them (in v3, override rather than extend; in v4, define the namespaces you want). This turns the design system into a *closed* vocabulary — using an off-palette color becomes a visible mistake rather than a silent option. Frame as `Worth exploring` unless drift is already visible.

---

## 9. Tailwind linting → set it up

**Look for** absence of Tailwind-aware lint/format tooling.

**Detect**: which toolchain the project is on (see [STACK-DETECTION.md](STACK-DETECTION.md)) — ESLint/Prettier, Biome, Oxlint/Vite+, or **none** — then whether Tailwind-aware rules are wired in. The named toolchains are **examples, not a whitelist**: if you find a linter/formatter you don't recognize, treat it as the established toolchain and **align to it** — don't fall through to "no linter" and bolt on a second one. If a toolchain exists, **match the recommendation to it; don't introduce a second one.** Only when there's **genuinely no linter or formatter at all** do you recommend establishing one (below).

**Recommend** — *ESLint/Prettier projects*:
- **`prettier-plugin-tailwindcss`** — auto-sorts class order; the single highest-value, zero-friction addition. Recommend first.
- **`eslint-plugin-tailwindcss`** — catches contradicting classes (`px-2 px-4`), enforces shorthand, and can flag unnecessary arbitrary values (reinforcing checks 7–8).
- Check version alignment: confirm the plugin supports the project's Tailwind major version before recommending (v4 support differs from v3). Note this in the finding rather than asserting blindly.

**Recommend** — *Biome projects*:
- Enable Biome's **`useSortedClasses`** rule (the `nursery` group, configured under `linter.rules` with the relevant `functions`/`attributes` so it also sorts classes inside `cva`/`styled` calls) — Biome's built-in equivalent of the Prettier class-sorter, no extra dependency. This is the right move for a Biome codebase; don't add Prettier/ESLint just for Tailwind.
- Biome doesn't yet cover the contradicting-class / arbitrary-value lints `eslint-plugin-tailwindcss` does. Note that gap rather than claiming parity; the token restriction (check 8) plus class sorting still covers most of the drift.

**Recommend** — *Oxlint / Vite+ projects*:
- Vite+ (`vp lint` / `vp check`) is built on **Oxlint** + **Oxfmt** — a valid, established toolchain. Align to it; **don't add ESLint/Prettier or Biome alongside it.**
- As of now it ships **no Tailwind class-sorting rule or Tailwind-aware lints** (no `prettier-plugin-tailwindcss` equivalent). Note that gap — same situation as Biome's missing contradicting-class lints — and lean on the token restriction (check 8) to constrain drift. Don't recommend a second formatter just to get sorted classes; a parallel toolchain costs more than the sorting is worth. This is fast-moving tooling: confirm a class-sort rule hasn't since landed before asserting the gap.

**Recommend** — *no linter or formatter at all*:
- There's nothing to align to, so this is the one place the skill suggests *establishing* a toolchain rather than conforming to one. Two viable routes:
  - **Biome** (`@biomejs/biome`) — one Rust-based tool for both lint and format, fast, no plugin juggling, and its `useSortedClasses` rule gives Tailwind class sorting out of the box. The lightest path from zero.
  - **ESLint + Prettier** with `prettier-plugin-tailwindcss` (and optionally `eslint-plugin-tailwindcss`) — more moving parts, but the default many teams and templates already expect.
- Recommend **Biome** as the lower-friction default when starting from scratch, but defer to team/ecosystem preference — the point is that *some* Tailwind-aware class sorting exists, not which tool delivers it. Frame as `Worth exploring`; effort `localized` (one dependency + config).
- Keep the recommendation scoped to getting class sorting (and, on the ESLint route, the arbitrary-value lints that reinforce checks 7–8) in place. Don't expand it into a full lint-rule audit — that's outside this skill's scope.

---

## 10. Backend access → one consistent seam

**Look for** mixed ways of reaching the server for the same kind of data: a server action here, a `fetch` in `useEffect` there, a TanStack Query hook elsewhere — for what is conceptually the same resource.

**Detect**: `rg "'use server'"`, `rg "useQuery|useMutation|useSWR"`, `rg "fetch\(|axios\."` inside components. Map which resources are reached by which mechanism. The flag is *the same concern reached two ways*, or no discernible convention at all.

**Recommend**: pick one seam per concern and apply it consistently. Common healthy shapes:
- **Next app router**: server-side reads in Server Components / route handlers; mutations via **server actions**; client-side cache via TanStack Query *over* those endpoints if needed — but don't also raw-`fetch` the same data.
- **SPA**: a typed client + **TanStack Query** (or SWR) hooks as the single read/write seam; no scattered `fetch`+`useEffect`.

Don't relitigate *which* is best in the abstract — the finding is about **consistency**. If the project already leans one way, converge there. Migrate one feature fully before the next.

---

# Further checks

Additive dimensions — include when the stack makes them relevant.

> **These are more opinionated than checks 1–10.** F3, F4, and F4a carry specific library preferences (signals, jotai, a form lib + schema validator). Treat them as *defaults to suggest*, scored `Worth exploring` at most, not consistency findings to enforce. If the project already made a choice, align on it (the "align before adopting" rule applies doubly here) and don't raise the finding at all.

### F1. Passthrough `className` props (and `!important` overrides)
Passing a `className`/`class` into a component or primitive is, by default, **bad practice** — not only for `ui/` primitives but for components generally. A component that accepts an arbitrary `className` and spreads it onto its root invites style conflicts: a `p-2` baked into the component and a passed `p-4` both land in the list, and which wins depends on CSS source order, not the string. **Prefer a design where no external `className` is passed in at all:**
- If the incoming class **modifies the component's appearance** (color, size, emphasis) → it's a **variant**. Add the variant axis instead of accepting a class.
- If the incoming class is **layout/positioning** (margin, grid placement, `w-full`, `overflow-hidden`) → it belongs on a **wrapper** the parent controls, not on the component. A component shouldn't own its external margin or clipping.
- If the incoming class is **interpolated/dynamic** (`class={`… ${dealIn}`}`, an animation or state class spliced in at the call site) → it's a **compounded** smell: a passthrough *and* a dynamic string Tailwind can't statically see. It still resolves to one of the two cases above — almost always layout/animation → a **wrapper**. The dynamic part never belongs spliced into a primitive's class.

**`!important` modifiers are the loudest form of this smell — and the most-misdiagnosed.** A `!` modifier on a call site (`!mt-0`, `!bg-transparent`, or `mt-0!` in v4) means a passed class is *losing the specificity/order battle and someone forced it to win*. That is conclusive proof a class the component bakes in is fighting an override. **The fix is to refactor the component, NOT to add `cn()`/`tailwind-merge`** — a merge helper only paves over the conflict (and adds per-render cost). Diagnose which case it is:
- The component **applies a default class that shouldn't be universal** (a margin, a color, a width baked into the base). Pull that class *out* of the component — push margin to a wrapper, lift the color/size into a **variant** with a sensible `defaultVariant` — so the call site no longer has to fight it.
- The component **lacks the variant** the call site actually wants. Add the variant axis; the `!important` override disappears because the right state is now selectable by prop.

Reaching for `cn()`/`tailwind-merge` when you see `!important` is exactly the wrong move: it treats the symptom (the unwinnable class war) instead of the cause (a component baking in a decision that should be a variant or live on a wrapper). Do not propose it as the remedy here.

**The fix has to be complete — stripping the `!` is only half of it.** A call site like `class="overflow-hidden !bg-primary-100 !text-primary-700 !ring-0 ${dealIn}"` has *two* problems: the `!important` soup (→ a variant) **and** the residual passthrough (`overflow-hidden`, `${dealIn}` → a wrapper). An AFTER that resolves the `!`-modifiers but still leaves **any** `class`/`className` on the primitive — `<Button intent="soft" class={`overflow-hidden ${dealIn}`}>` — has not fixed the finding; it's still a passthrough on a primitive, and the interpolated `${dealIn}` makes it the dynamic-class smell on top. **The target AFTER carries no `class`/`className` on the primitive at all** — appearance is a variant prop, layout/animation moved to a wrapper the parent owns:
```jsx
// the dealIn animation and the clipping are the parent's concern, not the Button's
<div class={`overflow-hidden ${dealIn}`}>
  <Button circle intent="soft">…</Button>
</div>
```
Before you present a before/after for this check, read your own AFTER against F1: if it still passes a class into the component, it *is* the smell the finding is about — keep going.

**The one valid exception — extending another component.** When you genuinely need a restyled or specialized version of an existing component, that is *not* a `className` passthrough — it's a new component built on the base. Prefer `styled(BaseComponent, { … })` (the `classname-variants` `styled` helper — see [VARIANTS.md](VARIANTS.md)) where that's the project's variant library, so the extension is a typed variant declaration, not a string override threaded through a prop. Only when the variant library is *not* `classname-variants` (e.g. plain `cva`, or none) does extension fall back to other mechanisms.

**Detect**: components/primitives that declare `className` in props and spread it onto the root; call sites passing `mt-*`/`w-*`/color classes into components; **interpolated passthrough** — a class *prop on a component* whose value is a template literal (`rg -- "class(Name)?=\{\`"` then keep the hits whose target is a capitalized component, not a DOM element); and especially the `!` modifier in any className — `rg "className=.*!"` catches v3-style `!mt-0`, and `rg -- "[a-z0-9]!(\s|[\"'\`])"` catches v4-style `mt-0!`. The grep is broad; confirm by eye that the `!` is a Tailwind important-modifier (not a JS negation or `!==`) and that it sits on a component override.
**Recommend**: convert appearance passthrough to variants; move layout/animation passthrough (including interpolated/dynamic classes) to a wrapper element the parent owns; for `!important` overrides, refactor the offending component (remove the baked-in default or add the missing variant) rather than merging. This removes the conflict class of bug at the source, so no merge helper is needed. **In every case the resulting call site has no `class`/`className` on the component** — if your proposed AFTER still does, the finding isn't fixed (see the complete-fix note above).
**On `tailwind-merge`/`cn`**: if the project **already** uses it, keep using it — don't fight the established pattern (it's idiomatic in shadcn/cva projects). But **don't introduce it** where it's absent — and never offer it as the fix for an `!important` conflict; reach for variant-or-wrapper-or-`styled`-extension instead.

### F2. Accessibility primitives
Hand-rolled interactive widgets (modal, menu, combobox, tabs, tooltip, switch) almost always miss focus management, keyboard interaction, and ARIA. **Detect**: custom overlays/menus built from `div` + `onClick` + `useState`, no `@radix-ui`/`react-aria`/`@ark-ui`. **Recommend**: build interactive primitives on a headless a11y library; keep your styling, inherit the behavior. Overlaps with check 3 when a library is already installed.

### F3. Forms
Ad-hoc form state — a `useState` per field, manual validation, hand-rolled error display — duplicated across forms. **Detect**: repeated controlled-input boilerplate; no `react-hook-form`/`@tanstack/form`; no schema validation (`zod`/`valibot`). **Recommend**: standardize on one form library + one schema validator, and a shared `Field`/`FormError` primitive. If a form lib is already present, flag forms that bypass it.

### F4. Data-fetching & state consistency
Beyond the backend seam (check 10): multiple client-state tools coexisting (`redux` + `zustand` + Context for similar concerns), or server state hand-managed in client-state stores instead of a query cache. **Detect**: enumerate state libs; look for fetched data stored in Redux/Zustand with manual loading flags. **Recommend**: server state → query cache; client state → one chosen store. Don't duplicate the cache in a store.

### F4a. Local & shared client state — framework idiom
The right primitive for component-level and shared state depends on the framework. Detect it first (see [STACK-DETECTION.md](STACK-DETECTION.md)).

- **Preact**: prefer **signals** (`@preact/signals`) over hooks for state.
  - If the project is still **early** and mostly on `useState`/`useReducer`, suggest switching to signals while the cost is low. *(Reading the intent as "switch toward signals," the framework's preferred model — not away from them.)*
  - If **signals are already in use**, treat `useState` as a **smell** — flag local hook state that should be a signal, so the project stays on one model instead of drifting between two.
- **React**: **state hooks are fine** — `useState`/`useReducer` for local state is the idiom; don't push signals here. No finding for hook usage itself.
- **Shared state emerges, no third-party store yet** (either framework): suggest **jotai**. It's atom-based, minimal, and composes with both React and Preact — a lighter first reach than Redux/Zustand when the need is "a few pieces of state shared across components." If a store is *already* present, align on it (F4) rather than introducing jotai.

### F5. Server/Client boundary (RSC)
In Next app router, `'use client'` at the top of large subtrees forces everything below onto the client; data-fetching pushed into client components that could be server components. **Detect**: `'use client'` count and placement; client components doing data fetching that could move server-side. **Recommend**: push `'use client'` to the leaves that actually need interactivity; keep data fetching in Server Components. Frame relative to the project's existing pattern.

### F6. Icon-set sprawl
Multiple icon libraries (`lucide-react` + `react-icons` + inline SVGs) or inconsistent sizing/coloring of icons. **Detect**: more than one icon package; raw `<svg>` next to icon-component usage. **Recommend**: one icon set, wrapped in an `Icon` primitive that standardizes size/color tokens.

### F7. Prop-API design
Boolean-prop explosion (`isPrimary`, `isLarge`, `isDanger` on one component) that should be variant *axes* with union types (`intent`, `size`, `tone`). Loosely-typed variant props (`string` instead of a union). **Detect**: components with several mutually-exclusive booleans; `variant?: string`. **Recommend**: model variants as typed unions (the variant library gives you this for free — see [VARIANTS.md](VARIANTS.md)); make impossible combinations unrepresentable.

### F8. Loading / error / empty states
Each screen hand-rolls its own spinner, error box, and empty state — inconsistent and often incomplete (loading handled, error forgotten). **Detect**: ad-hoc `if (loading)` / `if (error)` JSX varying per screen; missing empty states. **Recommend**: shared `Spinner`/`ErrorState`/`EmptyState` primitives and a consistent pattern (or a query-state wrapper) for the loading→error→empty→data progression.

### F9. Folder organization
Primitives mixed with features (covered by check 4), deep relative-import chains (`../../../`), barrel files (`index.ts`) that re-export everything and create import cycles or bloat. **Detect**: `../../../` import depth; `index.ts` re-export barrels; no path aliases. **Recommend**: feature-based colocation, a clear `ui/` vs feature split, path aliases over deep relatives. Flag barrels only when they cause cycles or pull in unused code.

### F10. Business logic inside components
Logic that can — and should — be unit-tested has no business living inside a component. Calculations, data transformation/normalization, validation rules, formatting/parsing, money or date math, sorting/filtering, state-machine transitions: when these sit inline in JSX, `useMemo`, `useEffect`, or event handlers, they can only be exercised by rendering the component, which makes them slow and awkward to test and couples the rule to the markup.

**Look for** components carrying substantial non-presentational logic — domain computation woven into render, fat handlers doing transformation before `setState`, reducers declared inline, derived domain values computed in `useMemo`.

**Detect**: components with a high ratio of logic to JSX; pure functions defined inside the component body that close over nothing render-specific; domain math/validation/formatting literals in handlers; the absence of any plain `.ts` module or `*.test.ts` beside logic-heavy components.

**Recommend**: extract the logic into a separate, framework-free file — a pure function or domain module (`lib/`, a feature's `*.ts`), or a custom hook when it genuinely needs React state/effects. The test is: *could this be unit-tested without rendering anything?* If yes, it belongs outside the component, imported in. The component keeps presentation and wiring; the logic becomes independently testable. This is the separation that makes a frontend testable — it is **not** about writing the tests here (that's out of scope), only about moving logic to where tests *can* reach it. Distinguish genuine domain logic (extract) from trivial view-local glue like a one-line className toggle (leave it).

### F11. Oversized, multi-responsibility components
A component that has grown into several unrelated jobs at once — fetching, transforming, orchestrating multiple independent pieces of state, *and* rendering several distinct UI regions. The instinct is to "break it up," but get the framing right:

**Size is not the trigger.** Line count is a bad signal. A long-but-flat component (a 30-field form, a settings panel) is fine; splitting it to hit a length target produces something *worse* — prop-drilling through fragments, related logic scattered, and a "where does this actually render?" hunt on every read. Decomposition that isn't earned by reuse or by separate responsibilities is net-negative.

**Look for** components doing genuinely separate jobs that change for different reasons, each owning distinct state — not merely components that are long.

**Detect**: multiple unrelated `useState`/`useEffect` clusters with no shared data; several visually distinct regions assembled inline; a component that would need several unrelated test setups to cover. Length alone does **not** qualify it.

**Recommend**, in this order — stop as soon as the component reads clearly:
1. **Extract logic first (F10).** Move domain computation/transformation out to a hook or module. This alone often shrinks the component enough that no UI split is needed.
2. **Extract repeated shapes (check 1).** The rule of three applies *inside* a file too.
3. **Only then split by responsibility.** If it's still doing multiple unrelated jobs, separate them along responsibility lines — not arbitrary length lines.

**Prefer in-file colocation over new files.** When a sub-part isn't reused or independently tested, a local sub-component in the same file gives the readability win without file sprawl or prop tunneling. Promote it to its own file only when it earns **reuse** (→ a primitive/component, checks 1–4) or **independent testability** (→ same litmus as F10). A single-use sub-component that exists only to shorten its parent usually adds navigation cost without benefit — leave it colocated.

---

## Scoring a finding

For each finding, set:
- **Recommendation strength** — `Strong` (clear duplication / inconsistency with low risk), `Worth exploring` (real but contextual), `Speculative` (depends on direction the team wants).
- **Effort** — `mechanical` (find/replace-ish, e.g. swap raw buttons for the primitive), `localized` (one component/feature), `cross-cutting` (touches many files, e.g. introducing a variant library or changing the backend seam).

Lead the report with `Strong` + `mechanical` wins, then the structural ones.
