# Examples

Use these patterns as defaults when implementing UI with this skill.

## 1) Tailwind v4 + semantic token mapping

```css
@import "tailwindcss";

:root {
  --background: oklch(0.985 0.002 240);
  --foreground: oklch(0.22 0.02 255);
  --card: oklch(0.995 0.001 240);
  --card-foreground: oklch(0.24 0.02 255);
  --primary: oklch(0.62 0.18 260);
  --primary-foreground: oklch(0.98 0.01 255);
  --muted: oklch(0.94 0.01 250);
  --muted-foreground: oklch(0.5 0.03 255);
  --border: oklch(0.88 0.01 250);
  --ring: oklch(0.67 0.14 260);
  --radius: 0.75rem;
}

.dark {
  --background: oklch(0.17 0.02 255);
  --foreground: oklch(0.95 0.01 250);
  --card: oklch(0.21 0.02 255);
  --card-foreground: oklch(0.94 0.01 250);
  --primary: oklch(0.74 0.13 260);
  --primary-foreground: oklch(0.2 0.02 255);
  --muted: oklch(0.28 0.02 255);
  --muted-foreground: oklch(0.78 0.02 250);
  --border: oklch(0.34 0.02 255);
  --ring: oklch(0.78 0.11 260);
}

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-border: var(--border);
  --color-ring: var(--ring);
  --radius-sm: calc(var(--radius) - 4px);
  --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--radius);
}
```

## 2) CVA variants with semantic classes

```tsx
import { cva, type VariantProps } from "class-variance-authority"

export const badgeVariants = cva(
  "inline-flex items-center rounded-md border px-2.5 py-0.5 text-xs font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2",
  {
    variants: {
      intent: {
        neutral: "border-border bg-card text-card-foreground",
        primary: "border-transparent bg-primary text-primary-foreground",
        muted: "border-border bg-muted text-muted-foreground",
      },
      size: {
        sm: "h-5 px-2 text-xs",
        md: "h-6 px-2.5 text-xs",
      },
    },
    defaultVariants: {
      intent: "neutral",
      size: "md",
    },
  }
)

export type BadgeVariants = VariantProps<typeof badgeVariants>
```

## 3) Use `size-*` for square controls

```tsx
<button
  type="button"
  className="inline-flex size-9 items-center justify-center rounded-md border border-border bg-card text-card-foreground hover:bg-muted focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring"
  aria-label="Open command menu"
>
  <CommandIcon className="size-4" aria-hidden="true" />
</button>
```

## 4) React 19 ref as prop (new code)

```tsx
type InputProps = React.ComponentProps<"input"> & {
  ref?: React.Ref<HTMLInputElement>
}

export function TextInput({ ref, className, ...props }: InputProps) {
  return (
    <input
      ref={ref}
      className={cn(
        "h-10 w-full rounded-md border border-border bg-background px-3 text-foreground placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring",
        className
      )}
      {...props}
    />
  )
}
```
