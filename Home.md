Welcome to the AutoRigging wiki!

# Introduction
### AutoRigging is a tool for Autodesk Maya that automates the rigging process for Rigging Artists.The   primary goal is to streamline repetitive tasks by importing a pre-built and oriented skeleton, then providing options to automatically generate controls, parent them to joints, and create IK/FK systems.

# Environment
### OS: Windows 10/11 (Compatible with Mac & Linux but not tested)
### Software: Maya 2022+
### Renderer: Not Applicable (Renderer Independent)

# Core Features
### Skeleton Importing: Import pre-oriented joint hierarchies directly into the scene.
### Automatic Naming: Automatically names all joints, controls, and utility nodes according to a consistent convention.
### Control Generation: Automatically creates and parents control curves to their corresponding joints.
### IK/FK Switching: Generates IK/FK systems for limbs with a seamless switching attribute.

# Core Principles (SSTP):
### Simple: Easy to use for artists.
### Smart: Automates complex tasks intelligently.
### Transparent: The generated rig is clean and easy to understand.
### Performant: Creates efficient rigs optimized for animation.

# Pipeline & Workflow
### Skeleton Import: Start the rig by importing a standardized skeleton.
### Control Setup: Automatically generate Offset and SDK groups for all controls.
### IK/FK Systems: Build IK/FK switches for specified limbs.
### Attribute Management: Add custom attributes to primary controls for easy access.

# Scripts & Components
### Main Application: A user-friendly UI integrated within Maya.
### Core Functions: Handles all primary logic for importing, control creation, and attribute management.
### Customization
### Control Colors: Easily customize the color of control curves.
### Mirroring: Symmetrical mirroring functionality for limbs and other components.

# Standards & Conventions
### Naming Convention: Automatically enforces a clear naming scheme for all nodes (e.g., L_arm_IK_CTRL, C_spine_01_JNT).
### Hierarchy Structure: Organizes all rig components into a clean, logical hierarchy (e.g., GEO_GRP, RIG_GRP, CTRL_GRP).

# Feedback & Debugging
### Progress Bar & Notifications: Provides real-time feedback to the user during the rigging process.
### Logging: Generates a log file to track processes and simplify debugging.