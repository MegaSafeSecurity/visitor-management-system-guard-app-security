# MEGA SAFE Guard / VMS — UI/UX Design System v5.1

## Brand lockup
- Main title: **MEGA SAFE**.
- Descriptor below: **SECURITY SERVICES SDN BHD**.
- Keep the supplied official logo; do not recreate or distort it.
- The product name remains Guard Tour, Visitor Register (VMS) and Security Log Book.

## Visual direction
Professional operations dashboard: calm, high-contrast, precise and dependable. The interface must work for guards on phones and administrators on desktop. Use a dark navy navigation rail, light work surfaces, restrained gold accents and clear red alarm states. Avoid decorative gradients on every card, oversized marketing sections and tiny data text.

## Tokens
| Token | Value | Role |
|---|---|---|
| Navy | `#0A1728` | Main brand and login background |
| Sidebar | `#0B1A2C` | Primary navigation |
| Dark surface | `#101F31` | Dark data panels |
| Gold | `#D7AE54` | Brand accent and primary actions |
| Red | `#C92735` | Alarm and urgent states |
| Page | `#F7F6F2` | Main application canvas |
| Ink | `#152437` | Primary text |
| Muted | `#647184` | Secondary text |
| Border | `#DCE2E8` | Dividers and card outlines |
| Blue | `#255FCA` | Secondary actions and links |
| Green | `#15803D` | Success states |

## Typography and controls
- Use the system UI font stack for reliable rendering without an external font dependency.
- Body: 14px minimum; table content: 12.5–13px; labels: 12px.
- Headings use clear weight and restrained negative tracking.
- Inputs and selects: at least 44px high; login controls and primary actions: 48px.
- Buttons: 9px radius, clear hover/focus/disabled states.
- KPI cards: 14px radius, consistent spacing and readable numbers.

## Core layouts
- Login: centered branded card, logo, title/descriptor hierarchy, visible staff ID/password/2FA labels, clear server status.
- Desktop: fixed 64px top bar, 248px navigation rail, flexible content canvas, responsive KPI grid and data tables.
- Tablet: collapsible navigation rail and full-width content.
- Mobile: compact top bar, drawer navigation, two-column KPI cards where legible, stacked forms and single-column complex panels.
- Tables stay horizontally scrollable instead of squeezing columns into unreadable text.
- Alarm and offline status bars remain prominent and high contrast.

## Accessibility and safety
- Keep native form validation, visible labels, focus rings and live status regions.
- Keep menu controls labelled and expose expanded state.
- Use `role=alert` for alarm state and polite live regions for status/toast messages.
- Honor `prefers-reduced-motion`.
- Preserve admin/guard role visibility and all server-side authorization checks.
- No visual change may bypass 2FA, role controls, QR validation or alarm acknowledgement rules.

## Reference policy
- UI UX Pro Max is the primary design guide.
- 21st.dev is the component-pattern catalogue; adapt patterns to the current vanilla HTML/CSS codebase.
- ForgeUI, UILora and Uiverse are supplementary visual references only.
- Do not paste React/Tailwind components into this application or migrate frameworks just to use a component library.
- Mobbin is not needed or purchased.
