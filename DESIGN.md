---
name: INSUCO SO3
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#45464d'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#006398'
  on-secondary: '#ffffff'
  secondary-container: '#5bb8fe'
  on-secondary-container: '#00476e'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#002113'
  on-tertiary-container: '#009668'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#cce5ff'
  secondary-fixed-dim: '#93ccff'
  on-secondary-fixed: '#001d31'
  on-secondary-fixed-variant: '#004b73'
  tertiary-fixed: '#6ffbbe'
  tertiary-fixed-dim: '#4edea3'
  on-tertiary-fixed: '#002113'
  on-tertiary-fixed-variant: '#005236'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '800'
    lineHeight: 40px
    letterSpacing: -0.015em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.015em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  title-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
  title-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 26px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 22px
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 18px
  label-code:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
  label-badge:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.04em
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-mobile: 1rem
  margin: 2rem
  margin-mobile: 1rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system establishes an academic-technical interface tailored for INSUCO’s (Instituto Superior de Comercio) *Sistemas Operativos 3° Medio Programación* curriculum. It balances vocational discipline with forward-looking software engineering ergonomics. 

The aesthetic is **Modern Technical / Functionalist Workspace**: clean, crisp, information-dense, and highly legible. It bridges formal pedagogical assessment needs (such as Learning Objectives / OA and Evaluation Criteria / AE) with authentic command-line and systems programming tools. The interface evokes competence, precision, and intellectual clarity, removing cognitive friction so students can navigate complex operating system concepts—process management, thread synchronization, file architectures, and memory paging.

## Colors

The palette establishes an authoritative, high-clarity technical workspace with structured semantic roles:

- **Primary (`#0f172a`, `#1e293b`)**: Deep Slate/Navy anchors high-importance structural surfaces, sidebars, dense data table headers, and primary technical calls to action.
- **Secondary / Accent (`#0284c7`)**: Electric Terminal Cyan/Blue powers active states, focus indicators, technical links, and in-progress learning modules.
- **Tertiary / Success (`#10b981`)**: Emerald Green denotes verified criteria, compiled builds, passing OA evaluations, and active daemon statuses.
- **Warning / System Alert (`#f59e0b`)**: Energetic Amber highlights pending code submissions, kernel alerts, and evaluation rubrics requiring revision.
- **Neutral & Canvas (`#f8fafc` base, `#ffffff` card surface, `#64748b` muted slate)**: Crisp, high-contrast background surfaces ensure prolonged reading comfort during multi-hour lab sessions.

Dark mode counterparts invert the neutral slate tokens to deep `#0b0f17` surfaces while preserving luminous accent contrast ratios exceeding WCAG AAA standards.

## Typography

The typography couples the human-engineered clarity of **Inter** for core UI, body copy, and pedagogical hierarchies with **JetBrains Mono** for all code, shell commands, hardware registers, and formal curriculum identifiers (e.g., `OA-01`, `AE-03.1`).

- **Inter**: Neutral, tight geometry with tall x-height optimizes multi-column layout legibility across high-density desktop dashboards and mobile lab schedules.
- **JetBrains Mono**: Used intentionally for metadata badges, command snippets, syscall tags, and execution timestamps. Monospaced elements maintain strict visual parity with the terminal tools students use alongside this portal.

## Layout & Spacing

This design system uses a 12-column responsive fluid grid pinned to a maximum container width of `1440px` for desktop workstations, transitioning to an 8-column layout on tablet (`768px - 1023px`) and a 4-column layout on mobile (`<768px`).

- **Canvas & Gutters**: Outer margins default to `2rem` (`32px`) on desktop and collapse gracefully to `1rem` (`16px`) on mobile viewports. Column gutters are set to `1.5rem` (`24px`) to preserve breathing room between modular dashboard cards and curriculum units.
- **Structural Rhythm**: Fixed vertical elements (such as the 64px persistent top navigation bar and 260px collapsible sidebar) partition the screen into clearly delineated functional zones.
- **Vertical Metric**: Everything follows a strict 4px/8px incremental rhythm, standardizing vertical alignment between interactive control states, input fields, and metric tiles.

## Elevation & Depth

Visual hierarchy uses a refined combination of **low-contrast 1px technical borders** and **ambient multi-layered micro-shadows**. This avoids visual heaviness while keeping containers clearly separated on slate backgrounds.

- **Level 0 (Base Canvas)**: `#f8fafc`, completely flat.
- **Level 1 (Surface Cards & Standard Units)**: `#ffffff`, 1px solid border (`#e2e8f0`), paired with an ambient shadow: `0 1px 3px 0 rgba(15, 23, 42, 0.05), 0 1px 2px -1px rgba(15, 23, 42, 0.05)`.
- **Level 2 (Hovered Cards & Interactive Lab Elements)**: `#ffffff`, 1px border shifting to `#cbd5e1`, with elevated projection: `0 4px 6px -1px rgba(15, 23, 42, 0.07), 0 2px 4px -2px rgba(15, 23, 42, 0.05)`.
- **Level 3 (Fixed Navigation, Dropdowns & Command Overlays)**: `#ffffff` or dark `#0f172a` overlays with `0 10px 15px -3px rgba(15, 23, 42, 0.08), 0 4px 6px -4px rgba(15, 23, 42, 0.04)`.
- **Level 4 (Modals & Rubric Evaluators)**: Deep elevation with `0 20px 25px -5px rgba(15, 23, 42, 0.12), 0 8px 10px -6px rgba(15, 23, 42, 0.08)` and subtle backdrop blur (`backdrop-filter: blur(4px)`).

## Shapes

The design system implements a **Rounded (`2`)** geometry scale. This strikes an intentional midpoint between academic-technical rigor and approachable contemporary software tooling:

- **Base Components (`rounded`)**: 0.5rem (8px) for buttons, inputs, badge tags, and dropdown items.
- **Surface Containers (`rounded-lg`)**: 1.0rem (16px) for instructional cards, module overview blocks, and lab execution summaries.
- **Major Modals & Portals (`rounded-xl`)**: 1.5rem (24px) for full-screen dialogs and master evaluation rubrics.
- **Atomic Indicators**: Inline status dots and avatar badges retain full circular pill geometry (`9999px`).

## Components

### Buttons
- **Primary**: Solid `#0f172a` with white text, 8px radius, medium weight. Transitions to `#1e293b` on hover. Focus state shows a crisp `#0284c7` dual-ring outline.
- **Secondary / Action**: Solid `#0284c7` background, white text. Reserved for primary operational actions (e.g., "Iniciar Laboratorio", "Compilar").
- **Outline / Ghost**: 1px border `#e2e8f0`, background transparent, text `#0f172a`. Hover transitions to `#f1f5f9`.
- **Terminal Action**: Dark `#1e293b` with `#38bdf8` monospaced label for console interactions.

### Badges & Technical Indicators (OA / AE Tags)
- Structured pill/rectangular chips (`rounded-md`, 4px-6px vertical padding, 8px horizontal) utilizing `JetBrains Mono` at `11px`:
  - **Learning Objective (OA)**: Deep Navy border and text (`#0f172a`) on `#f1f5f9` surface.
  - **Evaluation Criteria (AE)**: Cyan-tinted badge (`#e0f2fe`) with `#0369a1` text.
  - **Status Badges**: Emerald tint (`#dcfce7` / `#15803d`) for "Aprobado / Completado"; Amber tint (`#fef3c7` / `#b45309`) for "En Revisión".

### Cards & Lab Modules
- White backgrounds framed with 1px `#e2e8f0` borders and 16px radius (`rounded-lg`).
- Header includes a top row splitting module numbers (e.g., `UNIDAD 1: GESTIÓN DE PROCESOS`) in monospaced caps and status pill indicators on the right.
- Card footers feature technical progress meters (2px or 4px bar with `#0284c7` progress fill).

### Tables (Academic Grades & System Telemetry)
- Flush container layout with alternating or clean divider lines (`#f1f5f9`).
- Headers: `#f8fafc` background, uppercase 11px `JetBrains Mono` muted labels (`#64748b`), 12px vertical padding.
- Data Rows: 14px `Inter` body text, hovering to `#f8fafc`. Monospaced tabular figures for all numeric scores, weighted percentages, and memory addresses.

### Inputs & Terminal Fields
- Form inputs feature crisp 1px `#cbd5e1` borders on `#ffffff`, shifting to a 2px `#0284c7` ring upon focus.
- Code/CLI input fields feature a dark `#0f172a` slate container, light cyan/green caret, and `JetBrains Mono` font for testing shell commands and syntax validation.

### Navigation Bar
- Fixed top navigation at 64px height with high-clarity background blur (`rgba(255, 255, 255, 0.9)`), 1px bottom border `#e2e8f0`.
- Houses INSUCO technical institutional seal, class cohort switcher (`3° Medio Prog - Grupo A`), and immediate student session status.