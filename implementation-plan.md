# Node Banana - Implementation Plan

## Executive Summary

Node Banana is a visual node-based workflow application for AI image generation, built with Next.js 16, React 19, TypeScript, and React Flow. Users can build complex image generation pipelines by connecting nodes on an infinite canvas, leveraging Google Gemini models for both image and text generation, with optional OpenAI integration for text-only tasks. The application features a full-screen annotation editor with drawing tools and supports saving/loading workflows as JSON files.

---

## System Requirements

| Requirement | Version/Notes |
|-------------|---------------|
| **Node.js** | 18+ (required) |
| **npm** | Bundled with Node.js |
| **Operating System** | macOS, Windows, Linux |
| **Browser** | Chrome recommended (as noted in README) |
| **API Keys** | Google Gemini API key (required), OpenAI API key (optional) |

### Browser Requirements

- **Chrome** is recommended due to:
  - Canvas API features used by Konva.js for annotation
  - Clipboard API for copy/paste functionality
  - File drag-and-drop handling
- Other modern browsers may work but are untested

---

## Environment Variables

Create a `.env.local` file in the project root with the following variables:

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `GEMINI_API_KEY` | **Yes** | Google Gemini API key for image and text generation | `AIzaSy...` |
| `OPENAI_API_KEY` | No | OpenAI API key (only needed for OpenAI LLM provider option) | `sk-proj-...` |

### Getting API Keys

1. **Gemini API Key** (Required):
   - Visit [Google AI Studio](https://aistudio.google.com/apikey)
   - Create a new API key or use an existing one
   - Ensure the key has access to:
     - `gemini-2.5-flash-image` (Nano Banana)
     - `gemini-3-pro-image-preview` (Nano Banana Pro)

2. **OpenAI API Key** (Optional):
   - Visit [OpenAI Platform](https://platform.openai.com/api-keys)
   - Create a new secret key
   - Only needed if you want to use GPT models for text generation

---

## Step-by-Step Setup

### Prerequisites Checklist

- [ ] Node.js 18+ installed (`node --version`)
- [ ] npm available (`npm --version`)
- [ ] Git installed (`git --version`)
- [ ] Gemini API key obtained
- [ ] Chrome browser available

### Installation Steps

```bash
# 1. Clone the repository (if not already done)
git clone https://github.com/shrimbly/node-banana.git
cd node-banana

# 2. Install dependencies
npm install

# 3. Create environment file
cat > .env.local << 'EOF'
GEMINI_API_KEY=your_gemini_api_key_here
# OPENAI_API_KEY=your_openai_api_key_here  # Optional
EOF

# 4. Replace placeholder with your actual API key
# Edit .env.local and add your real GEMINI_API_KEY

# 5. Start the development server
npm run dev
```

### Accessing the Application

Open [http://localhost:3000](http://localhost:3000) in Chrome.

---

## Architecture Overview

### Directory Structure

```
node-banana/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── api/                # API routes
│   │   │   ├── generate/       # Image generation endpoint
│   │   │   │   └── route.ts    # POST /api/generate
│   │   │   └── llm/            # Text generation endpoint
│   │   │       └── route.ts    # POST /api/llm
│   │   ├── globals.css         # Global styles & React Flow theming
│   │   ├── layout.tsx          # Root layout with Toast provider
│   │   └── page.tsx            # Main application page
│   ├── components/
│   │   ├── nodes/              # Node type components
│   │   │   ├── BaseNode.tsx    # Shared node wrapper
│   │   │   ├── ImageInputNode.tsx
│   │   │   ├── AnnotationNode.tsx
│   │   │   ├── PromptNode.tsx
│   │   │   ├── NanoBananaNode.tsx
│   │   │   ├── LLMGenerateNode.tsx
│   │   │   ├── OutputNode.tsx
│   │   │   └── index.ts
│   │   ├── edges/              # Custom edge types
│   │   │   ├── EditableEdge.tsx
│   │   │   └── index.ts
│   │   ├── WorkflowCanvas.tsx  # Main React Flow canvas
│   │   ├── Header.tsx          # Application header
│   │   ├── FloatingActionBar.tsx # Bottom toolbar
│   │   ├── AnnotationModal.tsx # Full-screen annotation editor
│   │   ├── ConnectionDropMenu.tsx
│   │   ├── MultiSelectToolbar.tsx
│   │   ├── EdgeToolbar.tsx
│   │   ├── GlobalImageHistory.tsx
│   │   └── Toast.tsx
│   ├── store/                  # Zustand state management
│   │   ├── workflowStore.ts    # Main workflow state
│   │   └── annotationStore.ts  # Annotation editor state
│   ├── types/
│   │   └── index.ts            # TypeScript type definitions
│   └── utils/
│       └── gridSplitter.ts     # Grid detection/splitting utility
├── examples/                   # Example workflow files
│   ├── contact-sheet-billsSupra.json
│   ├── contact-sheet-jpow.json
│   └── contact-sheet-tim.json
├── public/                     # Static assets
├── .env.local                  # Environment variables (create this)
├── package.json
├── tsconfig.json
├── next.config.ts
├── postcss.config.mjs
├── CLAUDE.md                   # Development guide
└── README.md
```

### State Management

The application uses **Zustand** for state management with two stores:

1. **workflowStore.ts** - Main workflow state:
   - Nodes and edges management
   - Workflow execution engine
   - Copy/paste functionality
   - Save/load workflows
   - Global image history

2. **annotationStore.ts** - Annotation editor state:
   - Modal open/close
   - Drawing tools and shapes
   - Undo/redo history

### Key Technologies

| Technology | Purpose |
|------------|---------|
| **Next.js 16** | React framework with App Router |
| **React 19** | UI library |
| **TypeScript 5.9** | Type safety |
| **@xyflow/react 12** | React Flow for node graph UI |
| **Zustand 5** | State management |
| **Konva.js / react-konva** | Canvas-based annotation drawing |
| **Tailwind CSS 4** | Styling |
| **@google/genai** | Gemini API client |

### API Routes

| Route | Method | Purpose |
|-------|--------|---------|
| `/api/generate` | POST | Image generation via Gemini models |
| `/api/llm` | POST | Text generation via Gemini or OpenAI |

---

## Node Types Reference

### Available Node Types

| Node Type | Display Name | Inputs | Outputs | Description |
|-----------|--------------|--------|---------|-------------|
| `imageInput` | Image | - | image | Load images from file or drag-drop |
| `annotation` | Annotate | image | image | Draw on images (rectangles, circles, arrows, text, freehand) |
| `prompt` | Prompt | - | text | Text input for prompts |
| `nanoBanana` | Generate | image, text | image | AI image generation using Gemini |
| `llmGenerate` | Text (LLM) | text | text | AI text generation using Gemini or OpenAI |
| `output` | Output | image | - | Display final images |

### Connection Rules

- **Image handles** (green) connect only to image handles
- **Text handles** (blue) connect only to text handles
- Image inputs on generation nodes accept **multiple connections**
- Text inputs accept **single connections** (last connected wins)

### Model Options

**Image Generation (NanoBanana Node):**

| Model | API Model ID | Features |
|-------|--------------|----------|
| Nano Banana | `gemini-2.5-flash-image` | Fast, 10 aspect ratios |
| Nano Banana Pro | `gemini-3-pro-image-preview` | Higher quality, resolution options (1K/2K/4K), Google Search |

**Supported Aspect Ratios:** 1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9

**Text Generation (LLM Node):**

| Provider | Models |
|----------|--------|
| Google | gemini-2.5-flash, gemini-3-pro-preview |
| OpenAI | gpt-4.1-mini, gpt-4.1-nano |

---

## Verification Checklist

After setup, verify everything works:

### 1. Application Loads
- [ ] `npm run dev` starts without errors
- [ ] Browser opens to http://localhost:3000
- [ ] Dark-themed canvas appears with controls

### 2. Node Creation
- [ ] Click "Image" in floating toolbar - creates Image node
- [ ] Click "Prompt" - creates Prompt node
- [ ] Click "Generate" > "Image" - creates Generate node
- [ ] Drag nodes to reposition

### 3. Image Loading
- [ ] Click on Image node drop zone
- [ ] Select an image file (PNG, JPG, WebP)
- [ ] Image appears in node with dimensions

### 4. Connections
- [ ] Drag from Image node's green output handle
- [ ] Connect to Generate node's green input handle
- [ ] Drag from Prompt node's blue output handle
- [ ] Connect to Generate node's blue input handle

### 5. Workflow Execution
- [ ] Enter text in Prompt node
- [ ] Click "Run" button
- [ ] Loading spinner appears on Generate node
- [ ] Generated image appears in node (may take 10-30 seconds)

### 6. Example Workflow
- [ ] Drag a `.json` file from `/examples` folder into browser
- [ ] Workflow loads with nodes and connections
- [ ] Modify prompts as needed
- [ ] Run workflow

---

## Troubleshooting

### Common Issues

#### "API key not configured"
**Cause:** Missing or invalid GEMINI_API_KEY in .env.local

**Solution:**
1. Ensure `.env.local` exists in project root
2. Verify `GEMINI_API_KEY=your_key` is present (no quotes around key)
3. Restart the dev server (`npm run dev`)

#### "Rate limit reached"
**Cause:** Too many API requests in short time

**Solution:**
- Wait 1-2 minutes before retrying
- Consider using the free tier limits wisely

#### "No image in response" / "Model returned text instead of image"
**Cause:** Model safety filters or prompt issues

**Solution:**
- Modify prompt to be more specific
- Avoid potentially problematic content
- Try a different aspect ratio

#### Generation takes very long or times out
**Cause:** Large images or complex prompts

**Solution:**
- Try smaller/fewer input images
- Simplify prompts
- Check network connection
- API has 5-minute timeout configured

#### Annotation editor not working properly
**Cause:** Browser compatibility issue

**Solution:**
- Use Chrome browser
- Ensure pop-up blockers aren't interfering
- Check browser console for errors

#### Images not loading via drag-drop
**Cause:** File format or size issues

**Solution:**
- Use PNG, JPG, or WebP format
- Keep images under 10MB
- Try file picker button instead

#### "Cycle detected in workflow"
**Cause:** Nodes connected in a loop

**Solution:**
- Remove connections that create circular dependencies
- Workflows must be directed acyclic graphs (DAGs)

### Debug Tips

1. **Check browser console** (F12) for detailed error messages
2. **Check terminal** running `npm run dev` for API route logs
3. **Logs include request IDs** - match them between console and terminal
4. **Workflow validation errors** shown in Run button tooltip

---

## Development Notes

### Key Findings from Codebase Analysis

1. **Early Development Stage**
   - README explicitly states: "in early development and hasn't been tested off my machines"
   - Primary testing done on Chrome

2. **No TODOs or FIXMEs**
   - Code appears complete for current feature set
   - No obvious incomplete implementations found

3. **Robust Error Handling**
   - API routes have comprehensive error catching
   - Detailed logging with request IDs for debugging
   - User-friendly error messages in UI

4. **Large Payload Support**
   - `next.config.ts` sets `bodySizeLimit: "50mb"` for server actions
   - API responses can approach Next.js 5MB limit (logged warning)

5. **Models Are Recently Released**
   - `CLAUDE.md` notes: "These models are very recently released and do exist"
   - gemini-3-pro-image-preview
   - gemini-2.5-flash-preview-image-generation

6. **Grid Splitter Feature**
   - Utility for detecting and splitting contact sheet grids
   - Uses regularity-first approach with edge detection
   - Supports automatic detection or manual row/column specification

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl/Cmd + C` | Copy selected nodes |
| `Ctrl/Cmd + V` | Paste nodes (or image/text from clipboard) |
| `V` | Stack selected nodes vertically |
| `H` | Stack selected nodes horizontally |
| `G` | Arrange selected nodes in grid |
| `Backspace/Delete` | Delete selected nodes |
| `Shift + Click` | Multi-select nodes |

### Workflow File Format

```json
{
  "version": 1,
  "name": "workflow-name",
  "nodes": [...],
  "edges": [...],
  "edgeStyle": "curved" | "angular"
}
```

### Adding New Node Types

Per CLAUDE.md, to add a new node type:

1. Define data interface in `src/types/index.ts`
2. Add to `NodeType` union in `src/types/index.ts`
3. Create default data in `createDefaultNodeData()` in `workflowStore.ts`
4. Add dimensions to `defaultDimensions` in `workflowStore.ts`
5. Create component in `src/components/nodes/`
6. Export from `src/components/nodes/index.ts`
7. Register in `nodeTypes` in `WorkflowCanvas.tsx`
8. Add minimap color in `WorkflowCanvas.tsx`
9. Update `getConnectedInputs` if node produces output
10. Add execution logic in `executeWorkflow()` if needed
11. Update `ConnectionDropMenu.tsx` for source/target lists

---

## Quick Start Guide

### Your First Workflow

1. **Start the server:** `npm run dev`
2. **Open Chrome:** http://localhost:3000
3. **Add an Image node:** Click "Image" in toolbar
4. **Load an image:** Click the drop zone and select a file
5. **Add a Prompt node:** Click "Prompt" in toolbar
6. **Enter prompt:** Type "Transform this image into a watercolor painting"
7. **Add a Generate node:** Click "Generate" > "Image"
8. **Connect nodes:**
   - Drag green handle from Image to Generate's green input
   - Drag blue handle from Prompt to Generate's blue input
9. **Run:** Click the "Run" button
10. **View result:** Generated image appears in the Generate node

### Loading Example Workflows

1. Navigate to the `examples/` folder
2. Drag any `.json` file onto the browser window
3. Review the loaded workflow
4. Customize prompts as needed
5. Click "Run" to execute

---

*Generated by Claude Code - Node Banana Implementation Plan*
