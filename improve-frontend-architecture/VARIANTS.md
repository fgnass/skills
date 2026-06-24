# Variants

How to handle components that vary by prop. The goal: **branch in a variant map, not in JSX**, with one typed declaration per primitive. Assumes the [GLOSSARY.md](GLOSSARY.md) terms — **primitive**, **variant**, **token**.

## The smell

```tsx
// Hand-branched: the variant table is written by hand, untyped, and duplicated.
function Button({ primary, danger, large, className, ...props }) {
  return (
    <button
      className={clsx(
        "inline-flex items-center rounded font-medium",
        primary && "bg-blue-600 text-white hover:bg-blue-700",
        danger && "bg-red-600 text-white hover:bg-red-700",
        !primary && !danger && "bg-gray-100 text-gray-900",
        large ? "px-5 py-2.5 text-base" : "px-3 py-1.5 text-sm",
        className,
      )}
      {...props}
    />
  );
}
```

Problems: booleans encode a single `intent` axis (`primary`/`danger` are mutually exclusive but representable together); no types stop `<Button primary danger>`; the same pattern is re-hand-rolled in every styled component.

## The same smell in other disguises

Hand-branching isn't always a `clsx` call or a ternary. These all resolve to the same fix — a typed variant map of *complete* class strings:

**Template-literal interpolation.** The variant table, just stringly-typed.

```tsx
className={`inline-flex rounded ${primary ? "bg-blue-600 text-white" : "bg-gray-100"} ${large ? "px-5 py-2.5" : "px-3 py-1.5"}`}
```

**Dynamically-constructed class names.** Worse than ugly — it can silently emit no CSS.

```tsx
className={`text-${color}-500 grid-cols-${cols}`}   // ⚠️ may generate nothing
```

Tailwind extracts classes by scanning source for *complete* strings, so `text-${color}-500` is never generated unless something else happens to include that exact class, or it's safelisted. **Never interpolate into the middle of a Tailwind class.** The fix is a map from the prop value to a complete class — `{ red: "text-red-500", blue: "text-blue-500" }` — i.e. a variant.

**A module of exported className strings.** A primitive that got stuck as a string.

```tsx
// styles.ts — untyped, separated from the markup, "varied" by copy
export const cardClasses = "rounded-lg border p-4 shadow-sm";
export const cardClassesLarge = "rounded-lg border p-6 shadow-md";
```

Promote it: the shared part becomes `base`, the differences become a variant axis, and the element it styles comes along into a real **primitive**.

```tsx
const Card = styled("div", {
  base: "rounded-lg border shadow-sm",
  variants: { size: { md: "p-4", lg: "p-6 shadow-md" } },
  defaultVariants: { size: "md" },
});
```

**A hand-rolled variant map.** The right shape, missing the library.

```tsx
const intentClasses = {
  primary: "bg-blue-600 text-white",
  danger: "bg-red-600 text-white",
  neutral: "bg-gray-100 text-gray-900",
};
function Button({ intent = "neutral", ...props }) {
  return <button className={`inline-flex rounded ${intentClasses[intent]}`} {...props} />;
}
```

This is genuinely close — a map from prop to complete class strings is exactly what a variant library builds, so don't dismiss it as branching. What it's missing is everything the library adds for free: typed union keys (nothing here stops `intent="purple"`), `defaultVariants` and `compoundVariants`, automatic stripping of variant props off the DOM element, and a *single* mechanism instead of a bespoke lookup object re-declared in every component. Don't leave it because it "already uses a map" — it's the strongest signal to adopt (or align to) the library. The map's keys become the `variants`, its shared prefix becomes `base`:

```tsx
const Button = styled("button", {
  base: "inline-flex rounded",
  variants: {
    intent: {
      primary: "bg-blue-600 text-white",
      danger: "bg-red-600 text-white",
      neutral: "bg-gray-100 text-gray-900",
    },
  },
  defaultVariants: { intent: "neutral" },
});
```

## Library decision rule

1. **A variant library is already in use** → align on it. Don't add a second. Migrate hand-branched components into the existing one.
   - shadcn/ui projects ship **`cva`** — use `cva`.
   - already on **`tailwind-variants`** or **`classname-variants`** → stay there.
2. **None present** → recommend one:
   - **`classname-variants`** for React/Preact — its **`styled` helper** removes the most boilerplate (declare the variants *and* get a component in one step). Good default when the project is not already shadcn-shaped. For Preact, import from **`classname-variants/preact`**.
   - **`cva`** if the project is shadcn-leaning or you want the same tool the ecosystem's copy-paste components assume.

Both are tiny, typed, Tailwind-agnostic (they just build class strings). The migration is the cost — so consistency with what's installed wins over API taste.

> **A small project, or a brand-new component, is not a reason to hand-roll.** When no library is present and you're proposing a variant-bearing primitive — whether migrating an existing one or **introducing the first one from scratch** — the recommendation is to *add the library*, not to write a `clsx` ladder or a lookup object "because it's just one component" or "because the project is small." The library is a single tiny, zero-runtime dependency, and a small/greenfield project is exactly where adopting it early is cheapest and sets the pattern for every component after. **Never present a hand-rolled variant implementation as the target/after state** — that target *is* the smell this skill exists to remove (checks 5–6). The after-code for any component with a variant axis uses `styled`/`cva`; if that means adding `classname-variants/preact` to a Preact project that had nothing, say so as part of the finding.

## `cva` (class-variance-authority)

```tsx
import { cva, type VariantProps } from "class-variance-authority";

const button = cva("inline-flex items-center rounded font-medium", {
  variants: {
    intent: {
      primary: "bg-blue-600 text-white hover:bg-blue-700",
      danger: "bg-red-600 text-white hover:bg-red-700",
      neutral: "bg-gray-100 text-gray-900",
    },
    size: {
      sm: "px-3 py-1.5 text-sm",
      lg: "px-5 py-2.5 text-base",
    },
  },
  compoundVariants: [{ intent: "primary", size: "lg", className: "shadow-sm" }],
  defaultVariants: { intent: "neutral", size: "sm" },
});

type ButtonProps = React.ComponentProps<"button"> & VariantProps<typeof button>;

export function Button({ intent, size, ...props }: ButtonProps) {
  return <button className={button({ intent, size })} {...props} />;
}
```

`VariantProps<typeof button>` gives you the typed union props for free. Note there's **no `className` passthrough here** — appearance changes go through `intent`/`size`, layout goes on a wrapper (see [GLOSSARY.md](GLOSSARY.md) "no passthrough className"). If the project already wraps `cva` output in a `cn()` to allow overrides (the shadcn convention), keep that pattern — but don't add `tailwind-merge` where it isn't already.

## `classname-variants` — the `styled` helper

Use the **`styled` helper** — it declares the variants *and* produces a typed component in one step. Don't reach for the low-level `variants()` function; `styled` is the ergonomic surface and the one to standardize on.

```tsx
import { styled } from "classname-variants/react"; // or classname-variants/preact

const Button = styled("button", {
  base: "inline-flex items-center rounded font-medium",
  variants: {
    intent: {
      primary: "bg-blue-600 text-white hover:bg-blue-700",
      danger: "bg-red-600 text-white hover:bg-red-700",
      neutral: "bg-gray-100 text-gray-900",
    },
    size: { sm: "px-3 py-1.5 text-sm", lg: "px-5 py-2.5 text-base" },
  },
  defaultVariants: { intent: "neutral", size: "sm" },
});

// Variant props are typed and stripped from the DOM element automatically:
<Button intent="danger" size="lg" onClick={…}>Delete</Button>;
```

Use `classname-variants/preact` for Preact projects. When recommending for the first time, point the user at the package's own README for `as`/polymorphism and advanced options rather than reproducing the full API here.

### Extending an existing component

`styled` doesn't only wrap intrinsic elements like `"button"` — it wraps **another component** too. This is the sanctioned way to make a restyled or specialized variant of something that already exists, and the *one valid alternative* to the otherwise-discouraged `className` passthrough (see [CHECKS.md](CHECKS.md) F1). Instead of threading a `className` (or worse, an `!important` override) into the base to bend it, declare a new component on top of it:

```tsx
// Don't: pass a class in to fight the base component's own styles.
<Button className="!bg-transparent !text-blue-600 underline" />

// Do: extend the base into a real, typed component.
const LinkButton = styled(Button, {
  base: "bg-transparent text-blue-600 underline hover:bg-blue-50",
});
```

The extension inherits the base's variants and props, stays typed, and lives as a named component rather than an ad-hoc string at the call site. **This pattern is specific to `classname-variants`' `styled` helper** — it's why, when recommending a variant library for a project that does much component-extension, `classname-variants` is the better fit than plain `cva` (which builds class strings but doesn't produce an extendable component). If the project is on `cva` or has no variant library, this exception doesn't apply; fall back to adding a variant on the base or composing a wrapper.

## Consolidation (check 6)

When several components differ only by a few classes or one flag, collapse them into one primitive with a variant axis:

```tsx
// Before: three forks, three files, three places a bug can live.
<PrimaryButton/>  <SecondaryButton/>  <DangerButton/>

// After: one primitive, one variant axis.
<Button intent="primary"/>  <Button intent="neutral"/>  <Button intent="danger"/>
```

Procedure:
1. Diff the forks; the differing classes become the variant map, the shared classes become `base`.
2. Build the single variant-driven primitive.
3. Migrate every call site (a codemod or find/replace usually covers it).
4. **Delete the forks.** Leaving them beside the new primitive defeats the consolidation.

Watch for axes hiding as separate components: `SmallCard`/`LargeCard` → `size`; `Alert`/`Warning`/`ErrorBox` → `tone`. If two "axes" are truly independent (size *and* intent), they're two `variants` keys, not a combinatorial set of components.

## Tokens, not literals, inside variant maps

The class strings in a variant map should still reference **tokens** (`bg-brand`, `text-danger-fg`), not one-off values (`bg-[#3b7af0]`). The variant library centralizes *which* classes apply; [TOKENS.md](TOKENS.md) centralizes *what those classes mean*. Both are needed — a tidy variant map full of arbitrary hex values has only solved half the problem.

## First-adoption procedure

When introducing a variant library where none existed:
1. Add the dependency (`classname-variants`, importing `styled` from `/react` or `/preact`). Don't add `tailwind-merge`/`cn` — design primitives without `className` passthrough instead (see [GLOSSARY.md](GLOSSARY.md)).
2. Convert **one** primitive (usually `Button`) end-to-end, including its call sites. Confirm it builds and renders.
3. Only then migrate the rest, one primitive at a time.

Don't convert the whole codebase in one pass — land the pattern on one primitive, let the user confirm the shape fits, then scale.
