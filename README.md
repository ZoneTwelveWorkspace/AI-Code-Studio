This project is a unique web-based application designed to visualize and interactively edit Python codebases as dynamic 2D diagrams. Delivered as a single, self-contained `index.html` file, it leverages only standard HTML, CSS, and JavaScript to provide a powerful, intuitive interface for understanding code structure, dependencies, and relationships. Users can directly manipulate the visual layout and edit the Python code in real-time within the diagram.

## Key Functional Requirements

### 1. Canvas Environment
The core workspace is a **pannable and zoomable canvas**, providing an expansive environment where all code elements—files, functions, and their connections—reside and interact. All relationships are represented as dynamic lines/arrows that update in real-time with user actions.

### 2. File Containers ("Spaces")
Each Python file is represented as a distinct, **labeled rectangular container** with a clear **visual outline/border**. These "spaces" are **draggable** as units around the canvas, moving all contained elements together. Crucially, they **dynamically auto-scale their dimensions** to always encompass any internal function nodes that are moved or resized beyond their current boundaries.

### 3. Function Nodes
Within each file container, individual Python functions are visualized as smaller, **draggable, labeled nodes**. Each node features a title (the function name) and an **embedded, fully functional code editor** displaying the actual Python source. Nodes are constrained to move only within their parent file's boundaries, triggering parent container resizing if they approach the edges.

### 4. In-Node Code Editing
Function nodes offer **direct, live code editing** capabilities, supporting standard text operations (typing, deleting, copy/paste). A global toolbar control provides a **line wrapping toggle** for all editors:
*   **Wrap ON:** Text automatically wraps within the node's current width, with the node's width adapting to content if necessary.
*   **Wrap OFF:** Text does not wrap, enabling horizontal scrolling within the node. In this mode, function nodes become **resizable in both width and height**, with their parent file containers dynamically adjusting to accommodate new dimensions.

### 5. Dynamic Connectors and Link Visualization
The application generates **real-time visual connectors (lines/arrows)** to illustrate code relationships dynamically. These links update instantly with code edits or layout changes:
*   **Function Call Links:** Arrows connect caller function nodes to callee function nodes.
*   **Import Links:** Arrows connect file containers to show module import dependencies.
*   **Reference Links:** A distinctly styled arrow indicates where variables, functions, or names are referenced (used without being directly called).

Both **intra-file (within a container)** and **cross-file (between containers)** connections are fully supported, visible, and drawn inside the same canvas environment.

### 6. Live Updates & Interactivity
A robust **live parsing engine** continuously analyzes the code as it's being edited. New function calls, imports, or references typed into an editor instantly generate corresponding visual connectors, while removed code automatically removes existing links. All connectors dynamically adjust their start and end points as nodes or containers are dragged or resized, ensuring visual coherence. Links drawn inside a file container are as clearly visible as cross-container links.

### 7. Toolbar Controls
A dedicated **toolbar** provides essential controls for managing the diagram:
*   **Add File Container (Space):** Creates a new, empty file 'space' on the canvas.
*   **Add Function Node:** Inserts a new, blank function node into a selected (or default) file container.
*   **Toggle Line Wrapping:** Globally switches all code editors between wrapped and non-wrapped modes.
All newly created elements are immediately interactive and participate in the live parsing and linking logic.

### 8. Initial State
Upon opening the `index.html` file, the application presents a **pre-populated demo codebase** showcasing all key features. This includes:
*   At least two clearly outlined file containers.
*   Multiple function nodes within each, with editable Python code.
*   Visual connectors demonstrating cross-file function calls, import dependencies (file-to-file), and reference links (node-to-node).
*   Fully functional drag-and-drop, code editing, auto-resizing behaviors, and interactive toolbar features.

---

## How to Run

To run this application, simply download the `index.html` file and open it with any modern web browser (e.g., Chrome, Firefox, Edge, Safari). No installation or server setup is required.
