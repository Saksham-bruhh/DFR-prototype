# DFR Full Prototype - Design Guidelines

## Design Approach

**System Selection**: Carbon Design System (IBM)
**Rationale**: Purpose-built for data-intensive enterprise applications requiring clarity, efficiency, and professional presentation of complex information.

## Typography System

**Font Family**: IBM Plex Sans (via Google Fonts CDN)
- Headers: IBM Plex Sans, 600 weight
- Body: IBM Plex Sans, 400 weight
- Data/Code: IBM Plex Mono, 400 weight

**Type Scale**:
- Dashboard Title: text-3xl (30px) font-semibold
- Section Headers: text-xl (20px) font-semibold
- Card Titles: text-lg (18px) font-semibold
- Body Text: text-base (16px)
- Data Labels: text-sm (14px)
- Metadata/Timestamps: text-xs (12px)

## Layout System

**Spacing Primitives**: Use Tailwind units of 2, 4, 6, and 8
- Component padding: p-4 or p-6
- Card spacing: gap-4
- Section margins: mb-6 or mb-8
- Grid gaps: gap-4

**Container Strategy**:
- Main dashboard: max-w-7xl mx-auto px-4
- Full-width data tables: w-full
- Card grid layouts: grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3

## Dashboard Layout Structure

**Top Navigation Bar** (sticky, full-width):
- App title/logo (left)
- Device selector dropdown (center)
- Status indicators (right): connection status, last sync timestamp
- Height: h-16, padding: px-6

**Main Dashboard Grid** (below nav):
```
Three-column responsive layout:
- Left sidebar (w-64): Device list, quick actions
- Center panel (flex-1): Primary data views, visualizations
- Right sidebar (w-80): Alerts, recent activity feed
```

**Mobile Strategy** (< md breakpoint):
- Stack all columns vertically
- Collapse left sidebar into hamburger menu
- Right sidebar becomes expandable panel

## Component Library

### Data Display Components

**Metric Cards**:
- Border-based cards (border rounded-lg)
- Padding: p-6
- Layout: Metric value (text-3xl font-bold) + Label (text-sm)
- Include trend indicators (↑↓ icons)

**Data Tables**:
- Sticky header row
- Alternating row pattern for readability
- Row padding: py-3 px-4
- Include sort indicators in headers
- Action buttons per row (text-sm)

**Chart Containers**:
- Aspect ratio: aspect-video for timeline charts
- Square (aspect-square) for pie/donut charts
- Padding: p-6
- Height constraints: h-64 for standard charts, h-96 for primary visualization

### Interactive Components

**Primary Action Buttons**:
- Size: px-6 py-3 for primary, px-4 py-2 for secondary
- Font: text-sm font-semibold
- Border radius: rounded-md
- Icons: Use Heroicons (CDN) - 20px for buttons

**Status Badges**:
- Size: px-3 py-1
- Font: text-xs font-medium uppercase tracking-wide
- Border radius: rounded-full
- States: Active, Warning, Critical, Resolved

**Device Cards** (left sidebar):
- Compact layout: p-4
- Device ID + status badge
- Last seen timestamp (text-xs)
- Click to select/filter

### Alert Components

**Alert Feed Items** (right sidebar):
- Timeline layout with connecting lines
- Icon (24px Heroicons) + Message
- Timestamp (text-xs)
- Severity indicator (border-l-4)
- Padding: p-4
- Gap between items: space-y-2

**Banner Alerts** (top of dashboard):
- Full-width notification bar
- Icon + Message + Action button
- Dismissible (X button right-aligned)
- Height: h-14

## Visualization Guidelines

**Chart.js Integration**:
- Risk Timeline: Line chart showing risk scores over time (h-96)
- Leak Path Graph: Horizontal bar chart showing data flow (h-64)
- Data Type Distribution: Donut chart (aspect-square, max-w-sm)
- Device Comparison: Multi-bar chart (h-80)

**Chart Styling**:
- Grid lines: subtle, minimal
- Labels: text-xs, IBM Plex Mono
- Tooltips: rounded-lg shadow-lg p-3
- Legend: positioned below chart, text-sm

## Special Features

**Real-time Activity Indicator**:
- Pulsing dot animation (w-2 h-2 rounded-full)
- Positioned next to "Live Monitoring" label
- No other animations throughout dashboard

**Risk Score Display**:
- Large numerical score (text-5xl font-bold)
- Score range indicator (0-100)
- Visual gauge using progress bar (h-3 rounded-full w-full)

**Forensic Export Section**:
- Dedicated card in main panel
- Export buttons: JSON, CSV format options
- Date range selector
- File size estimate display

## Grid Layouts

**Telemetry Dashboard** (main view):
- 4-column grid for metric cards: grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4
- 2-column for detailed views: grid-cols-1 lg:grid-cols-2 gap-6

**Device Management Panel**:
- List view with table layout
- Add Device button: fixed position, bottom-right (md: top-right of panel)

**Leak Detection View**:
- Timeline visualization (full-width)
- Below: 3-column grid of leak details: grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4

## Icons

**Icon Library**: Heroicons (CDN)
- Navigation: 24px outline icons
- Buttons: 20px solid icons
- Status indicators: 16px solid icons
- Data types: custom placeholder (<!-- ICON: data type -->)

**Key Icons Needed**:
- Device, Shield, Alert, Clock, Network, Lock, Eye, Download, Plus

## Accessibility & Interactions

- Focus states: ring-2 ring-offset-2 on all interactive elements
- Button states: No custom hover/active - use framework defaults
- Skip links for keyboard navigation
- ARIA labels for all data visualizations
- Table headers properly marked up