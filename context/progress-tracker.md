# Progress Tracker

Update this file after every meaningful implementation
change.

## Current Phase

- In progress

## Current Goal

- Editor chrome shell (navbar + sidebar) is in place. Next: define the
  actual color tokens / typography in `context/ui-context.md` and
  continue building feature screens (dialogs, canvas) on top of it.

## Completed

- Editor chrome shell (`context/feature-specs/02-editor.md`):
  - `components/editor/editor-navbar.tsx` — fixed-height (`h-12`) top
    navbar with left/center/right sections. Left section holds the
    sidebar toggle button, swapping `PanelLeftOpen` /
    `PanelLeftClose` (lucide-react) based on `isSidebarOpen`. Center
    and right sections are empty placeholders for future chapters.
    Uses `bg-card` + `border-b border-border` for a dark surface with
    a subtle bottom border (layered over the `bg-background` canvas).
  - `components/editor/project-sidebar.tsx` — floating sidebar that is
    absolutely positioned (`absolute inset-y-0 left-0`) over the
    canvas area so opening it never pushes page content, and slides
    in/out via a `translate-x` transition based on the `isOpen` prop.
    Header has a "Projects" title + close button (`X` icon). Body uses
    shadcn `Tabs` with "My Projects" and "Shared" tabs, each showing
    an empty placeholder message. Footer has a full-width "New
    Project" button with a `Plus` icon (no click behavior yet — no
    dialog wired up, per spec).
  - `components/editor/editor-shell.tsx` — new client component
    (not explicitly named in the spec) that owns the
    `isSidebarOpen` state and composes the navbar + sidebar + page
    content, since the spec's two components need a shared state
    owner to be usable. Wired into `app/layout.tsx` (wrapping
    `{children}`) rather than `app/page.tsx`, so the chrome frames
    every screen/route, not just the home page — matching the
    spec's framing of these as "base chrome components that frame
    every editor screen". `app/page.tsx` now only renders its own
    page content.
  - Dialog pattern: no new component was created. Verified that the
    existing `components/ui/dialog.tsx` (from chapter 1) already
    satisfies the spec — `DialogTitle`, `DialogDescription`, and
    `DialogFooter` exist and are styled entirely from `globals.css`
    tokens (`bg-popover`, `text-popover-foreground`,
    `text-muted-foreground`, `border`, etc.). No actual dialog
    instances (e.g. "New Project") were built, per spec.
  - Verified: `npx tsc --noEmit`, `npx eslint`, and `npm run build`
    all pass with no errors.

- Design system setup (`context/feature-specs/01-design-system.md`):
  - Installed and configured `shadcn/ui` (Tailwind v4, CSS variables,
    `base-nova` preset).
  - Added components: Button, Card, Dialog, Input, Tabs, Textarea,
    ScrollArea (`components/ui/*`).
  - Installed `lucide-react` (bundled automatically via the shadcn
    preset).
  - Created `lib/utils.ts` with a `cn()` helper (clsx + tailwind-merge).
  - Forced dark mode by default (`dark` class on `<html>` in
    `app/layout.tsx`) so no light-theme styling appears, since no
    theme toggle exists yet.
  - Verified: `npm run build` and `tsc --noEmit` both pass; components
    import cleanly; rendered HTML confirms the `dark` class is active.

## In Progress

- None yet.

## Next Up

- Fill in the real color/typography tokens in
  `context/ui-context.md` (currently placeholder values) and apply
  them to `app/globals.css`.
- Build out the canvas area that the editor shell currently wraps
  (still a placeholder "Ghost AI" label in `app/page.tsx`).
- Wire an actual "New Project" dialog once dialog content/behavior
  is specified.

## Open Questions

- `ui-context.md`, `architecture.md`, `code-standards.md`,
  `ai-workflow-rules.md`, and `project-overview.md` are still
  template placeholders (no concrete color tokens, fonts, stack
  table, or product definition filled in). The design system and
  editor shell were implemented using shadcn's default `neutral`
  base-color theme (oklch tokens in `app/globals.css`) and
  reasonable layout defaults since no specific palette or layout
  spec was defined yet. This should be revisited once the real
  visual design is decided.
- `02-editor.md` names the sidebar header title "Pojects" (header
  with `Pojects` title + close button). Treated as a typo for
  "Projects" and implemented as "Projects", since the sidebar's own
  "My Projects" tab and file name (`project-sidebar.tsx`) are
  spelled correctly and a mismatched header would be inconsistent.
  Flagging here in case "Pojects" was intentional.
- `02-editor.md` does not name a component/owner for the shared
  `isSidebarOpen` state used by both the navbar and sidebar. Added
  `components/editor/editor-shell.tsx` to own that state and wired
  it into `app/layout.tsx` so the chrome frames every route; this
  can be renamed/relocated once a real editor route/layout exists.

## Architecture Decisions

- Used the shadcn CLI default component library (`base-nova` preset,
  backed by `@base-ui/react` instead of Radix) since the CLI's own
  recommended default was used and no library choice was specified
  in the spec.
- Theming uses CSS variables (oklch) written into `app/globals.css`
  by the shadcn CLI, with light (`:root`) and dark (`.dark`) blocks.
  Dark mode is forced via a `dark` class on `<html>` rather than
  `prefers-color-scheme`, since the product has no light mode.
- The `ProjectSidebar` overlays the canvas via `position: absolute`
  inside a `relative` wrapper (sized by the flex layout), rather than
  `position: fixed`, so it stays scoped to the editor's content area
  below the navbar instead of the whole viewport.

## Session Notes

- `components/ui/*` are generated files — do not hand-edit them;
  use `npx shadcn@latest add <component>` to add/update.
- Dev server running via `npm run dev` was already up during this
  change; no restart was required to pick up the new files.
- No dev server was running during the editor-shell change; verified
  the work via `npx tsc --noEmit`, `npx eslint`, and `npm run build`
  instead of a live visual check.
