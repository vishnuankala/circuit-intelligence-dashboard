# Circuit Intelligence Dashboard

A sophisticated React-based dashboard for uploading and analyzing circuit diagrams.

## Features

- **Drag & Drop Upload** — Upload PNG/JPG circuit diagrams with file preview and replace support
- **Interactive Diagram Viewer** — Zoom (scroll or toolbar), pan (drag), and reset view
- **Canvas Overlay** — Bounding box highlighting for all detected components; glowing selection for the active one
- **Component Sidebar** — Searchable, categorized list with hover metadata tooltips
- **Bidirectional Sync** — Click a component in the sidebar → auto-zoom to it on the diagram; click a bbox on the image → highlights in sidebar
- **Diagram Contrast Toggle** — Normal / High Contrast / Inverted modes for the diagram image
- **Auto-Zoom to Component** — Toggle-able feature that flies the view to a component when selected (the "wow" feature)
- **Breadcrumb + File History** — Track recently uploaded files
- **Collapsible Sidebar** — Maximize viewer workspace
- **Glassmorphic Dark UI** — Deep slate + electric cyan aesthetic with Syne + Space Mono typography
- **Framer Motion Animations** — Smooth layout transitions, sidebar slide, pulse rings on auto-zoom
- **Responsive** — Stacks vertically on tablet/mobile

## Setup

```bash
npm install
npm start
```

Then open [http://localhost:3000](http://localhost:3000).

## Project Structure

```
src/
├── components/
│   ├── UploadBox/          # Drag & drop upload bar
│   ├── DiagramViewer/      # Canvas overlay + zoom/pan viewer
│   ├── ComponentList/      # Searchable sidebar with categories
│   ├── Toolbar/            # Floating toolbar (zoom, contrast, auto-zoom)
│   └── Breadcrumb/         # File navigation breadcrumb
├── pages/
│   └── Dashboard/          # Main layout page
├── hooks/
│   └── useDashboard.js     # All shared state via custom hook
├── services/
│   └── api.js              # Mock API with component data + bbox coordinates
└── index.css               # Global CSS variables and base styles
```

## Coordinate Mapping Strategy

Components are stored with `bbox` coordinates as **percentages** of the image dimensions:
```json
{ "bbox": { "x": 35, "y": 35, "w": 28, "h": 28 } }
```
This makes them resolution-independent — the canvas overlay multiplies percentages by the rendered image size at paint time, so highlighting works correctly at any zoom level or screen size.

## Tech Stack

- React 18 (functional components, hooks)
- Framer Motion (animations)
- React Dropzone (file upload)
- Lucide React (icons)
- CSS custom properties (theming)
- HTML5 Canvas (overlay rendering)
