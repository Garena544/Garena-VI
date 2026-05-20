# Garena Clean Workbench VI Book

Version: v0.1  
Scope: Garena internal web tools, especially content-facing platforms, review tools, AI-assisted workflows, and lightweight operations systems.

## 1. Design Positioning

Garena Clean Workbench is the visual and interaction standard for Garena internal web products.

It is designed for tools that people use repeatedly during real work: reviewing content, managing workflows, checking outputs, publishing reports, collecting questions, coordinating operations, and using AI-assisted features.

The system should feel:

- Clean, calm, and efficient.
- Platform-like, not campaign-like.
- Content-first, not decoration-first.
- Lightly branded, not heavily themed.
- Precise enough for internal operations, but still recognizably Garena.

The goal is not to make every internal tool look like a corporate website or a game website. The goal is to create a shared product language that makes every tool easier to scan, easier to trust, and easier to maintain.

## 2. Core Design Principles

### 2.1 Work First

Every page should make the user's next action obvious.

Prioritize:

- Clear task entry points.
- Fast scanning.
- Dense but readable information.
- Batch actions.
- Search, filters, sorting, and status visibility.

Avoid:

- Decorative hero sections.
- Large promotional banners.
- Oversized cards.
- Visual elements that do not help the user decide or act.

### 2.2 Content Before Container

Most internal tools are about content, records, decisions, and workflow state. The visual system should make content easy to compare.

Default information structures:

- Tables.
- Lists.
- Queues.
- Split views.
- Side panels.
- Inline status rows.
- Section dividers.

Cards are exceptions, not defaults.

Use cards only when the content needs an independent visual object, such as:

- Tool entry points on a home page.
- Image, video, or asset thumbnails.
- Report covers.
- Empty states.
- Dialogs or popovers.
- Small summary modules with a clear purpose.

### 2.3 Light Brand, Strong System

Garena red should anchor the interface, but it should not flood the interface.

The product should feel Garena through:

- Logo placement.
- Red active states.
- Red primary actions.
- Red status accents.
- Crisp spacing and typography.
- Occasional game/content imagery where it adds context.

Do not create Garena feeling through:

- Large red backgrounds.
- Heavy gradients.
- Dark game-site navigation.
- Decorative effects.
- Repeated character art on operational pages.

### 2.4 Quiet Confidence

Internal tools should feel stable and professional. The interface should not compete with the work.

Use:

- Thin borders.
- Subtle background bands.
- Clear alignment.
- Small, meaningful accents.
- Low-radius components.

Avoid:

- Heavy shadows.
- Floating nested cards.
- Soft SaaS gradients.
- Over-rounded components.
- Large empty decorative areas.

## 3. Visual DNA

Garena Clean Workbench inherits from two official visual sources:

### 3.1 Garena Corporate Source

Inherited qualities:

- White background.
- Strong logo recognition.
- Clean global navigation.
- Red brand anchor.
- International, calm, corporate tone.

Adaptation for internal tools:

- Keep the white and red foundation.
- Increase information density.
- Replace marketing sections with workbench layouts.
- Use system components instead of campaign modules.

### 3.2 Garena Game Source

Inherited qualities:

- Energy.
- Game and content imagery.
- Sharp contrast.
- Strong media presence.
- Event and campaign awareness.

Adaptation for internal tools:

- Use game imagery only when it gives context, such as content previews, campaign references, or asset libraries.
- Use small accent details instead of full game-site styling.
- Avoid dark heavy UI unless the tool is specifically for game operations or media review.

## 4. Color System

The color system should be practical for long work sessions.

### 4.1 Primary Colors

| Token | Suggested Value | Usage |
|---|---:|---|
| Brand Red | `#E60012` | Logo, primary action, active nav, critical brand accents |
| Red Hover | `#C90010` | Primary button hover |
| Red Soft | `#FFF1F1` | Selected row background, light alert background |
| Ink | `#111827` | Main text |
| Text | `#374151` | Body text |
| Muted Text | `#6B7280` | Secondary text |
| Hairline | `#E5E7EB` | Borders and dividers |
| Page | `#F7F8FA` | App background |
| Surface | `#FFFFFF` | Main content surfaces |

Note: Brand Red should be verified against the official Garena logo asset before final release.

### 4.2 Status Colors

| Status | Color | Background | Usage |
|---|---:|---:|---|
| Success | `#12805C` | `#EAF7F1` | Completed, published, passed |
| Warning | `#B76E00` | `#FFF6E5` | Pending, due soon, needs attention |
| Danger | `#D92D20` | `#FEF3F2` | Failed, blocked, destructive |
| Info | `#2563EB` | `#EFF6FF` | AI ready, system info, neutral highlight |
| Neutral | `#4B5563` | `#F3F4F6` | Draft, inactive, archived |

### 4.3 Color Rules

Use red for:

- Primary action.
- Current navigation state.
- Selected row indicator.
- Important brand-level emphasis.
- Destructive action only when paired with clear wording.

Do not use red for:

- Every clickable text.
- Every tag.
- Large page backgrounds.
- Decorative gradients.
- Multiple competing highlights on the same page.

## 5. Typography

Recommended font stack:

```css
font-family: Inter, "Segoe UI", Arial, "Noto Sans", sans-serif;
```

For Chinese interfaces:

```css
font-family: Inter, "Segoe UI", "PingFang SC", "Microsoft YaHei", Arial, sans-serif;
```

### 5.1 Type Scale

| Role | Size | Weight | Line Height | Usage |
|---|---:|---:|---:|---|
| Page title | 24px | 700 | 32px | Main page heading |
| Section title | 18px | 700 | 26px | Main work sections |
| Subsection title | 15px | 700 | 22px | Tables, side panels |
| Body | 14px | 400 | 22px | Standard content |
| Dense body | 13px | 400 | 20px | Tables, metadata |
| Caption | 12px | 500 | 18px | Labels, helper text |
| Micro | 11px | 600 | 16px | Status, small badges |

### 5.2 Typography Rules

- Use strong weight for hierarchy, not oversized text.
- Keep headings compact inside tools.
- Avoid landing-page headline scale in operational pages.
- Do not use negative letter spacing.
- Keep table text readable at 13px or 14px.

## 6. Layout System

### 6.1 Page Shell

Default shell:

- Top global navigation.
- Optional secondary navigation.
- Main work area.
- Optional right-side detail panel.

Recommended desktop structure:

```text
┌────────────────────────────────────────────────────────────┐
│ Global Navigation                                          │
├────────────────────────────────────────────────────────────┤
│ Page Header                                                │
├────────────────────────────────────────────────────────────┤
│ Filters / Toolbar                                          │
├────────────────────────────────────────────────────────────┤
│ Main Work Area                              Detail Panel    │
│ Table / List / Queue                        Preview / Log   │
└────────────────────────────────────────────────────────────┘
```

### 6.2 Spacing

Use an 8px spacing system.

| Token | Value | Usage |
|---|---:|---|
| `space-1` | 4px | Tight icon/text gaps |
| `space-2` | 8px | Inline spacing |
| `space-3` | 12px | Compact controls |
| `space-4` | 16px | Standard component spacing |
| `space-5` | 20px | Section interior spacing |
| `space-6` | 24px | Page header spacing |
| `space-8` | 32px | Major section gaps |

### 6.3 Width

- Default content max width: 1180-1280px for centered tools.
- Full-width tools may use fluid layout with 24-32px page margins.
- Data-heavy pages should not force narrow centered layouts.
- Detail panels should usually be 320-420px wide.

### 6.4 Surface Rules

Use flat surfaces:

- 1px border.
- White background.
- Radius 4-6px.
- No shadow by default.

Use page bands:

- Light gray background for app canvas.
- White surface for primary work area.
- Thin dividers between zones.

Avoid:

- Cards inside cards.
- Floating page sections.
- Heavy shadows.
- Large rounded modules.

## 7. Navigation

### 7.1 Global Navigation

Global navigation should be simple and predictable.

Recommended structure:

```text
Garena  Product Name        Home  Review  Reports  Guide  Admin       EN  User  Sign out
```

Rules:

- Keep the Garena logo visible but modest.
- Product name should be close to the logo.
- Current nav item uses red text or red underline.
- Avoid pill-shaped nav for every item.
- Avoid decorative navigation backgrounds.

### 7.2 Secondary Navigation

Use secondary navigation when a product has multiple workflows.

Recommended forms:

- Underline tabs.
- Segmented filters.
- Left-side section list for complex tools.

Avoid:

- Large tab cards.
- Icon-only navigation without labels.
- Multi-level menus unless necessary.

## 8. Component Rules

### 8.1 Buttons

Primary button:

- Red background.
- White text.
- Used once per main action group.

Secondary button:

- White background.
- Gray border.
- Dark text.

Tertiary button:

- Text or subtle ghost style.
- Used for lower-priority actions.

Danger button:

- Use only for destructive actions.
- Pair with confirmation when irreversible.

Button sizing:

| Size | Height | Usage |
|---|---:|---|
| Small | 28px | Table row actions |
| Medium | 32px | Default controls |
| Large | 36px | Page-level primary actions |

### 8.2 Inputs and Filters

Default height: 32px.

Rules:

- Filters should sit close to the data they affect.
- Use labels for ambiguous filters.
- Search should be available on list/table pages.
- Advanced filters may collapse into a filter drawer or inline expansion.

### 8.3 Tags and Status

Tags are for classification. Status pills are for workflow state.

Rules:

- Keep labels short.
- Do not overuse red tags.
- Use neutral tags for categories.
- Use colored status pills only when status matters.

Examples:

- Category: `Leadership`, `AI Review`, `Readiness`.
- Status: `Draft`, `Needs Review`, `Ready`, `Sent`, `Blocked`.

### 8.4 Tables

Tables are the default for structured work.

Rules:

- Keep headers sticky for long lists when useful.
- Use row hover.
- Use clear empty, loading, and error states.
- Keep action columns right-aligned.
- Use selected-row left border instead of heavy background.
- Place bulk actions above the table after rows are selected.

Recommended table structure:

```text
Candidate      Workflow                 Stage          Reviewer    Updated     Action
Maya Tan       Leadership Review         Needs Review   Si Wu       Today       Open
Daniel Lee     Readiness Plan            Draft          HR Team     May 18      Continue
Anika Rao      AI Capability Review      Ready          Si Wu       May 16      Send
```

### 8.5 Lists and Queues

Use lists when content is more editorial or workflow-driven than tabular.

Good for:

- Content queues.
- Review queues.
- Recent activity.
- Report drafts.
- Notification lists.

Rules:

- Use dividers between rows.
- Keep metadata in a consistent location.
- Use a compact left status marker when needed.
- Avoid turning every row into a separate card.

### 8.6 Side Panels

Side panels are preferred for preview and editing flows.

Good for:

- Selected item preview.
- Activity log.
- Quick edit.
- AI summary review.
- Report details.

Rules:

- Keep panel width stable.
- Use section dividers.
- Do not use heavy shadows.
- Keep actions near the relevant section.

### 8.7 Dialogs

Use dialogs for:

- Confirmations.
- Short forms.
- Focused decisions.

Do not use dialogs for:

- Long editing flows.
- Multi-step review work.
- Dense data comparison.

## 9. Page Templates

### 9.1 Workbench Home

Use when the user lands in a product and needs to continue work.

Structure:

```text
Page Header
Primary Action
Workflow Filters
Main Queue/List
Optional Right Preview Panel
```

Good for:

- Leadership Assessment.
- Content Review Studio.
- AI Report tools.
- Internal approval workflows.

### 9.2 List Management Page

Use for structured records.

Structure:

```text
Title + Action
Search + Filters
Table
Pagination
Bulk Actions
```

Good for:

- User management.
- Report archive.
- Candidate list.
- Content records.

### 9.3 Review Page

Use when a user must inspect, score, comment, or approve.

Structure:

```text
Left: Content / Criteria / Evidence
Right: Notes / Score / Actions
Bottom or Top: Progress
```

Rules:

- Keep the decision controls visible.
- Keep evidence and comments close together.
- Use autosave where possible.

### 9.4 Report Page

Use for generated or publishable outputs.

Structure:

```text
Report Header
Status / Version / Owner
Preview
Comments
Export / Send Actions
```

Rules:

- Reports may use slightly more whitespace.
- Still avoid marketing-style hero design.
- Keep export and delivery states clear.

### 9.5 Content Studio Page

Use when the tool handles editorial or media work.

Structure:

```text
Content Queue
Preview Panel
Metadata
Comments / Activity
Publish or Send Actions
```

Rules:

- Use thumbnails only when they help recognition.
- Keep workflow status more prominent than visual decoration.
- Use media strips sparingly.

## 10. Imagery

Imagery should support content recognition, not decorate the interface.

Use imagery for:

- Game/content thumbnails.
- Campaign previews.
- Report covers.
- Empty states.
- Small branded strips on home pages.

Avoid imagery for:

- Generic background decoration.
- Large hero sections in tools.
- Repeated character art on every page.
- Dark overlays that reduce readability.

Recommended image treatment:

- Small to medium thumbnails.
- Clear aspect ratios.
- Minimal cropping.
- No heavy blur.
- No dark decorative overlays unless text contrast requires it.

## 11. Motion and Feedback

Motion should be functional.

Use:

- Quick hover transitions.
- Loading skeletons.
- Toasts for completed actions.
- Inline save states.
- Progress indicators for AI generation.

Avoid:

- Decorative entrance animations.
- Slow transitions.
- Excessive motion in dense work pages.

## 12. Voice and Microcopy

Tone should be clear, direct, and calm.

Button labels:

- Use verbs.
- Be specific.
- Avoid vague labels like `Submit` when the action is actually `Send report`.

Examples:

| Weak | Better |
|---|---|
| Submit | Send report |
| Confirm | Archive assessment |
| OK | Mark as reviewed |
| Go | Open review |

Error messages:

- Say what happened.
- Say how to fix it.
- Avoid blaming the user.

Example:

```text
The report could not be generated because two required scores are missing.
Add the missing scores, then generate the report again.
```

Empty state:

```text
No assessments need review.
New assessments will appear here when reviewers submit their inputs.
```

## 13. Accessibility

Minimum rules:

- Text contrast should meet WCAG AA where possible.
- Do not communicate status by color alone.
- Buttons and inputs must have visible focus states.
- Tables should preserve readable row and column labels.
- Interactive elements should have at least 32px height on desktop.
- Avoid tiny red text on pale red backgrounds.

## 14. Garena Clean Workbench Do / Don't

### Do

- Use white and light gray as the foundation.
- Use Garena red sparingly and consistently.
- Organize work into lists, tables, queues, and side panels.
- Keep pages dense but calm.
- Make actions clear and close to the relevant content.
- Use game/content imagery only when it helps recognition.
- Keep components flat, bordered, and low-radius.

### Don't

- Do not make every section a card.
- Do not build landing pages for operational tools.
- Do not use large decorative heroes by default.
- Do not flood the interface with red.
- Do not copy dark game website UI into internal tools.
- Do not use gradients or blobs as decorative backgrounds.
- Do not hide important actions behind visual polish.

## 15. First Product Application: Leadership Assessment

Recommended direction:

Leadership Assessment should become a clean review workbench, not a campaign-like homepage.

Default homepage structure:

```text
Global Nav
Page Header: Leadership Assessment
Primary Actions: Start Assessment / View Reports
Workflow Tabs: All / Active / Draft / Completed / Needs Attention
Main Queue: Candidate or Review Items
Right Panel: Selected Assessment Preview
```

Recommended homepage behavior:

- The user should immediately see what needs review.
- The three workflows should appear as rows or workflow sections, not three large cards.
- AI features should be shown as workflow capabilities, not decorative badges.
- Reports and email delivery should be visible as final workflow steps.

Suggested row structure:

```text
Workflow                              Best For                         Status         Action
Leadership Review                     Manager development review       Active         Open
Readiness & Development Plan          Promotion readiness planning     Draft          Continue
AI Capability Review                  AI readiness calibration         Ready          Generate
```

Optional right preview:

```text
Selected Workflow
Leadership Review

Steps
1. Collect input
2. Review behaviors
3. Generate report
4. Send email

Recent activity
Scope calibration updated
Report template changed
```

## 16. Open Items for v0.2

The next version should confirm:

- Official Garena red value.
- Logo clear-space and minimum size.
- Frontend UI library mapping.
- Whether dark mode is needed.
- Chinese and English copy rules.
- Component examples for forms, tables, side panels, and AI generation states.
- Responsive behavior for smaller screens.

