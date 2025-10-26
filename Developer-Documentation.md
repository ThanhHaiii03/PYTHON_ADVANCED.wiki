## Overview 
This document provides a technical overview of the AutoRigging tool for developers. The goal of this project is to provide a modular, extensible, and performant framework for automating the character rigging process in Autodesk Maya.

* Core Purpose: To automate the creation of production-ready rigs by importing pre-built skeletons and generating controls and IK/FK systems.

* Technology Stack: The tool is built with Python 3 and utilizes the Maya.cmds API for scene manipulation. The user interface is developed using PySide6.

## Setup & Launch 
To set up a development environment and run the tool, follow these steps.

### Dependencies:
 * Autodesk Maya 2022 or newer (for Python 3 support).

 * PySide6 (typically bundled with recent Maya versions).

### Installation:

 * Clone this repository to your local machine.
 * Add the root directory of the project to your Maya script paths or copy the tool's module into your Maya scripts folder.
 * How to Launch: Execute the following Python code in the Maya Script Editor to launch the application. Using reload is recommended during development to ensure the latest changes are loaded.

<img width="849" height="394" alt="image" src="https://github.com/user-attachments/assets/5470bd52-3846-4385-b95f-25c2a87eaf20" />

## Code Architecture
### Directory Structure:
[text](url)
AutoRiggingTool/
├── __init__.py         # Initializes the package and exposes the launch() function.
├── main_ui.py          # Contains the main UI class, signal/slot connections, and event handling.
├── core/
│   ├── rig_builder.py  # Core logic for building the rig (creating joints, controls, constraints).
│   └── naming.py       # Handles all naming conventions for nodes.
└── ui/
    └── main_window.ui  # UI layout file designed with Qt Designer.
### Key Modules:

main_ui.py: This is the entry point for the user. It loads the .ui file, connects UI elements (buttons, sliders) to their respective functions in the core modules, and manages the overall user experience.

core/rig_builder.py: This module contains the "engine" of the tool. It includes functions for importing skeletons, creating control hierarchies (with offset and SDK groups), setting up IK/FK systems, and applying constraints. It does not interact directly with the UI.

core/naming.py: A utility module that provides consistent names for all created nodes based on predefined rules (side, type, index, etc.). This ensures the final rig is clean and easy to navigate.

### Logic Flow:

* The launch() function creates an instance of the main UI class from main_ui.py.
* The UI class loads the main_window.ui file to display the window.
* User interactions (e.g., clicking the "Build Rig" button) trigger signals.
* These signals call methods within the UI class, which then gather necessary data from the UI fields.
* The UI methods then call the appropriate functions in core/rig_builder.py, passing the user-defined parameters to execute the rigging logic.
* The rig_builder uses the naming module to name all nodes before creating them.
* Feedback (progress, success, or errors) is returned to the UI to be displayed to the user.

### Customization & Extension ✨
* This project is designed to be extensible. Please follow these guidelines when contributing.
* Code Style: The project adheres to the PEP 8 style guide. Please use an autoformatter like Black to maintain consistency.
* Adding a New Rig Module (e.g., a Tail):
* Create a new function within core/rig_builder.py (e.g., build_tail_module()).
* This function should accept parameters like the start joint, number of joints, etc.
* Add the necessary UI elements to main_window.ui using Qt Designer.
* Connect the new UI elements to a handler method in main_ui.py that calls your new build_tail_module() function.
* Debugging: All critical processes should log information to the Maya Script Editor. Set up a more detailed logger for advanced debugging when necessary.

###Contact & Contribution ✉️
For questions, bug reports, or feature requests, please open an Issue on the project's GitHub repository. Pull requests are welcome!