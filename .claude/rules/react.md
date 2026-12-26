---
paths:
  - "**/*.tsx"
  - "**/*.jsx"
---

# React and Next.js

For new code. Where a project already has its own way of doing something, follow the project.

- Named exports, one component per file, file named after the component. Next.js special files
  (page, layout, loading, error) keep their default export.
- In projects that use Tailwind: Tailwind classes only. No arbitrary values like `w-[327px]`: use the
  nearest step, or add the value to the `@theme` scale.
- Every page sets its own title and description (`metadata` or `generateMetadata`).
- Every async screen gets a loading and an error state (`loading.tsx` and `error.tsx` in the App Router).
- Every interactive element gets hover and focus-visible states.
- Shared hooks go in `src/hooks/`.
