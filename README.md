Your task is to create the complete code for a web-based, visual 2D code editor for Python. The application must run as a single, self-contained HTML file that uses only standard HTML, CSS, and JavaScript.

**Objective:**

Construct an interactive application that visualizes Python code as a diagram. The user should be able to understand the structure and relationships within a simple codebase at a glance, manipulate the layout, and edit the code directly within the visual interface.

**Key Functional Requirements:**

1.  **Canvas Environment:** The application should present a pannable and zoomable canvas as the main workspace.

2.  **File Containers:**
    *   Each Python file should be represented as a distinct, labeled container (e.g., a large box with a title).
    *   These file containers must be draggable, allowing the user to rearrange them freely on the canvas.

3.  **Function Nodes:**
    *   Within each file container, every function defined in that file must be visualized as a smaller node.
    *   Each function node should be labeled with the function's name.
    *   Function nodes must be draggable within the bounds of their parent file container.

4.  **In-Node Code Editing:**
    *   The content area of each function node must be a fully functional text editor that displays the actual Python code for that function.
    *   The user must be able to click into this area, type, and modify the code directly. The editor should support standard text operations like selecting, copying, and pasting.

5.  **Call-Based Linking:**
    *   A visual connector (such as a line or an arrow) must be drawn between any two function nodes where one calls the other.
    *   These connectors must work across different file containers. For instance, if a function in `file_A.py` calls a function in `file_B.py`, a line should connect the two nodes across their respective containers.

6.  **Dynamic Interactivity and Live Updates:**
    *   **Layout Manipulation:** As the user drags either file containers or function nodes, all associated connectors must dynamically update their start and end points in real-time to stay attached.
    *   **Live Link Generation:** The application must actively parse the code being edited. If a user types a new function call into a node's editor, the corresponding visual connector should automatically appear on the diagram. Conversely, if a call is deleted, the connector should disappear.

**Example Scenario:**

Consider two Python files, `app.py` and `helpers.py`.

*   `app.py` contains a function `run_analysis()`.
*   `helpers.py` contains a function `format_data(data)`.
*   Inside the `run_analysis()` function, there is a line of code: `clean_data = format_data(raw_data)`.

The visual output should be:

1.  A large, draggable box labeled "**app.py**".
2.  Inside it, a smaller node labeled "**run_analysis**" containing its editable source code.
3.  A second large, draggable box labeled "**helpers.py**".
4.  Inside it, a smaller node labeled "**format_data**" containing its editable source code.
5.  A visual line connecting the "**run_analysis**" node to the "**format_data**" node.

**Final Deliverable:**

Generate a single `index.html` file. This file must contain all the HTML, CSS, and JavaScript required to create and run the application described above. The initial state of the application should be pre-populated with at least two Python files and a few functions, including one cross-file call, to demonstrate all features.