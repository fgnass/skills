# Glossary

Shared vocabulary for every suggestion this skill makes. Use these terms exactly — consistent language is the whole point.

## Terms

**Primitive**
A universal, domain-agnostic UI building block: Button, Input, Dialog, Stack, Card, Badge. It knows nothing about your domain — it doesn't know what an Order or a User is. Primitives live together in a `ui/` folder (or come from a UI library). They are the alphabet the rest of the app is written in.
_Avoid_: widget, control, atom (unless the project already uses Atomic Design terms).

**Component**
Composes primitives — and other components — with domain knowledge. `OrderCard`, `CheckoutForm`, `UserMenu`. A component may know about your data and routes; a primitive may not. The line matters: domain logic creeping into `ui/` is a smell.
_Avoid_: using "component" loosely for both. When you mean the universal kind, say **primitive**.

**Variant**
A named modification of a primitive, selected by a prop: `size="sm"`, `intent="danger"`, `tone="subtle"`. Variants are data — a map from prop values to class strings — resolved by a **variant library**, not by `if/else` in JSX. A boolean prop that flips appearance (`isPrimary`) is usually a variant axis in disguise.

**Token**
A named design decision: a color, spacing step, radius, font size, shadow, z-index, breakpoint. Code references the *name* (`bg-surface`, `gap-4`, `rounded-card`), never the raw value (`#1e293b`, `13px`). Tokens live in the Tailwind theme (or CSS variables). One value, one name, one place to change it.
_Avoid_: "constant," "magic number" — those describe the problem, not the fix.

**One-off value**
A raw literal used inline where a token should be: `mt-[13px]`, `text-[#3b7af0]`, `w-[417px]`, `style={{ marginTop: 13 }}`. Each one is a design decision made in the dark, invisible to the theme and impossible to change globally.
_Not every inline literal qualifies._ A value local to one component (a rail width, one panel's `min-h`) is **composition, not vocabulary** — it belongs inline, and wrapping it in a theme variable to look tokenized is the inverse smell. The test is whether a *second* component would change with it. Runtime-computed values (`style={{ width: col.width }}`) aren't design decisions at all.

**Variant library**
The tool that turns variant props into class strings in one declaration: `cva` (class-variance-authority), `classname-variants`, `tailwind-variants`. It replaces hand-branched className logic with a typed, single-source-of-truth map. See [VARIANTS.md](VARIANTS.md).

**Hand-rolled**
Built in place when something equivalent already exists — or should. A bespoke dropdown next to the installed Radix one; a third `<button className="...">` that re-derives the Button primitive's styles; a custom modal that re-implements focus-trapping the UI library already ships.

**Backend seam**
The single, consistent way a concern reaches the server: a query hook layer, server actions, a typed RPC client. The smell is *mixing* — fetching the same resource via a server action in one component and a raw `fetch` in another. One seam per concern.

## Principles

- **Rule of three.** Two look-alikes is a coincidence; the third proves a primitive. Premature extraction couples things that only happened to look alike. Wait for three, then extract the shape they share — no more.
- **Branch in the variant map, not in JSX.** `className={primary ? "bg-blue-600 text-white" : danger ? "bg-red-600 text-white" : "bg-gray-100"}` is a variant table written by hand. Move it into the variant library and the branching becomes data.
- **One decision, one place.** Every color/spacing/radius is a token; every primitive has exactly one definition. If changing the brand color means editing more than one place, the decision wasn't tokenized.
- **`ui/` is domain-free.** Anything in the primitives layer must be liftable into another project unchanged. The moment it imports a domain type or a route, it's a component, not a primitive.
- **Consolidate to variants, don't fork.** Two components that differ only in a few classes are one component with a variant axis. Forking copies the bug surface.
- **No passthrough `className`.** Passing a `className`/`class` into a component or primitive is, by default, a smell — not just for `ui/` primitives but for components generally. An accepted-and-spread `className` invites style conflicts: a `p-2` baked into the component and a passed `p-4` both land in the list, and which wins depends on CSS source order, not the string. Appearance changes belong in a **variant**; layout/positioning belongs on a **wrapper** the parent owns. A passed class that has to fight to win — the loudest tell being an **`!important` modifier** (`!mt-0`, `mt-0!` in v4) on the call site — is *proof* of this conflict, and the fix is to refactor the **component**, never to reach for a merge helper. Keep a merge helper only where the project already uses one; don't introduce it. The one valid exception is **extending another component** — and even then, prefer `styled(BaseComponent, { … })` (the `classname-variants` `styled` helper, where it's the project's variant library) over a raw `className` prop, so the extension stays a typed variant declaration rather than a string override.
- **One backend seam per concern.** Pick server actions *or* a query/API layer for a given resource and stay with it. Mixed access patterns are the architectural smell, independent of which one is "better."
- **Align before adopting.** If the project already uses a tool (`cva`, shadcn/ui, TanStack Query), conform to it. Only recommend introducing a tool when none fills that role.
- **Components render; logic lives elsewhere.** Any business logic that could be unit-tested without rendering — calculation, transformation, validation, formatting, state-machine transitions — belongs in a separate, framework-free file (a pure function, domain module, or custom hook), imported into a thin component. The test is "could this be tested without a render?"; if yes, it shouldn't sit inside the component.

## Relationships

- A **Component** composes **Primitives**.
- A **Primitive** exposes **Variants**; a **Variant library** resolves them.
- A **Variant** and the styles behind it are expressed in **Tokens**.
- A **One-off value** is a **Token** that was never named.
- **Hand-rolled** things are **Primitives**/**Components** that duplicate an existing one.
- A **Backend seam** is where **Components** reach the server.

## Rejected framings

- **"Extract everything that repeats twice"**: rewards premature abstraction. Use the **rule of three**.
- **"Atomic Design as law"** (atoms/molecules/organisms): a fine vocabulary if the project already uses it, but don't impose the taxonomy. **Primitive** vs **component** is enough.
- **"The prettiest variant library wins"**: align on what's installed first. Migration cost is real; consistency beats marginal API preference.
