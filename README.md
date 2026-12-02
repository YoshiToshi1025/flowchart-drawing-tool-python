<table>
	<thead>
    	<tr>
      		<th style="text-align:center">English</th>
      		<th style="text-align:center"><a href="README_jp.md">日本語</a></th>
    	</tr>
  	</thead>
</table>

# HAYATE – Simple Flowchart Editor

## Overview

This project provides an open-source tool, "HAYATE – Simple Flowchart Editor," designed to make creating flowcharts quick and easy.

## Project Objectives

- Have you ever experienced any of the following difficulties or frustrations when creating flowcharts?
  - You want an easy-to-use tool for organizing business workflows and processing logic during the design phase, but cannot find a suitable one.
  - Creating flowcharts in Excel takes too much effort to arrange shapes, and editing them is cumbersome.
  - You have automatically generated flowcharts using AI, but are unsure how to refine or make practical use of them.

- To address these common challenges, I developed a flowchart editor that anyone can use with ease.
- Now that the essential features for quickly creating flowcharts are in place, the tool is available as an open-source project.

<div style="text-align: center;">
<img width="75%" src="example/Part Number Assignment System_claude-opus-5-5.png" />
</div>

## Features

- Simple flowcharts can be quickly created, saved, and re-edited.

<div style="text-align: center;">
<img width="75%" src="Docs/HAYATE_basic_op.gif" />
</div>

- Nodes can be connected by links that remain intact even when the nodes are moved. Link routing and detours can also be adjusted manually.

<div style="text-align: center;">
<img width="75%" src="Docs/HAYATE_editing.gif" />
</div>

- Flowcharts can be automatically generated through integration with generative AI.
  - Currently supported generative AI models include GPT, Gemini, Claude, Grok, and Kimi. Supported local LLM environments include LM Studio and Unsloth.
- Detailed specifications proposed by AI are also generated as sticky notes attached to individual nodes in the automatically generated flowchart.
- AI-generated flowcharts can be freely edited manually.

<div style="text-align: center;">
<img width="75%" src="Docs/HAYATE_ai_gen.gif" />
</div>

- Both vertical and horizontal swimlanes are supported.

<div style="text-align: center;">
<img width="75%" src="example/商品注文対応フロー.png" />
</div>

<div style="text-align: center;">
<img width="75%" src="example/設計作業承認フロー図_ステータス付.png" />
</div>

- Flowchart data created with this tool can be saved in JSON format and converted into Excel shapes using Excel VBA, significantly reducing the effort required to create flowcharts in Excel.

  - Conversion to Excel Shapes

<div style="text-align: center;">
<img width="75%" src="Docs/HAYATE_to_excel.gif" />
</div>

## Installation & Launch Instructions

- Prerequisites
  - Supported operating systems: Windows 11, macOS 27
  - An environment capable of running Python code with access to the Tkinter Canvas widget is required.
    - Web-based environments such as Google Colaboratory are not supported. On macOS, Tkinter must be properly configured in advance.
    - For Python-related setup instructions on macOS, please refer to the following article on note: [https://note.com/major_carp955/n/n3fc7ba37b97b](https://note.com/major_carp955/n/n3fc7ba37b97b)
  - Although the latest source code can be downloaded directly from GitHub, using Git commands is recommended to simplify future updates.

- Installation Procedure
  1. Open Command Prompt (or Terminal) and prepare a folder for checking out the source code.<br>
  2. Navigate to the checkout folder.<br>
  3. Check out the project source code from GitHub.<br>

     ```
     Initial checkout: git clone https://github.com/YoshiToshi1025/flowchart-drawing-tool-python.git
     Retrieve updates: git pull origin main
     ```

  4. (macOS only) To support Japanese characters in JSON file paths and filenames when using the Excel shape conversion VBA on macOS, the AppleScript file must be placed in the following location in advance.

     ```
     Checkout folder/AppleScript/ReadTextFile.scpt  -> ~/Library/Application Scripts/com.microsoft.Excel/
     ```

- Launching the Tool
  - Running one of the following commands checks whether the required packages are installed, installs any missing packages, and then launches the tool.<br>

    ```
    Windows 11: start_for_win11.bat
    macOS     : start_for_macOS.command
    ```

- Configuration After Launch<br>
  - When the tool is launched for the first time, an `.env` file is automatically created in the checkout folder. Edit the `.env` file using a text editor as needed.<br>
    Note: The `.env` file is excluded from Git checkout and will not be automatically overwritten.<br>

  - Display Language Selection (Japanese by default)<br>
    To use the tool in English, add the following line to the `.env` file:<br>

    ```
    i18n_lang="en"
    ```

  - API Key Configuration for Generative AI Integration<br>
    To automatically generate flowcharts using generative AI, register the API key for the AI service you wish to use.<br>
    Note: API keys must be obtained from the respective AI service providers. Usage fees apply.<br>
    Note: These settings are not required if you do not use the AI integration features.<br>

    ```
    OPENAI_API_KEY=(API Key for OpenAI GPT)
    GEMINI_API_KEY=(API Key for Google Gemini)
    ANTHROPIC_API_KEY=(API Key for Anthropic Claude)
    MOONSHOT_API_KEY=(API Key for Moonshot AI Kimi)
    XAI_API_KEY=(API Key for SpaceXAI Grok)
    UNSLOTH_API_KEY=(API Key for Unsloth)
    ```

  - Generative AI Model Selection<br>
    Select the generative AI model or local LLM environment to use.<br>
    Note: The currently recommended generative AI model is claude-opus-5-5, which provides comprehensive and detailed specifications.<br>

    ```
    AI_MODEL=Name of the generative AI model or local LLM environment
    Example 1: AI_MODEL="claude-opus-5-5"
    Example 2: AI_MODEL="lmstudio"
    ```

## How to Use the Tool (Overview)

- Node Placement: Select the Process, Decision, Terminator, I/O, Storage, Document, or SpecialNode icon from the toolbar, and specify a position on the canvas to place a node.
  - [Supported Node Types]
    - Terminator: Start, End, Subroutine
    - Process: Processing step
    - Decision: Conditional branch
    - I/O: Input/Output
    - Storage: Data storage
    - Document: Document
    - SpecialNode: Image
- Swimlane Placement: Select the Swimlane icon from the toolbar and specify a position on the canvas to place a swimlane.
  - Right-click the Swimlane icon in the toolbar to switch between vertical and horizontal swimlane orientations.
- Connecting Nodes: Select the Link icon from the toolbar and drag from the source node to the destination node to create a link between them.
- Node Selection: Select the Select icon from the toolbar, then click a node directly or drag a rectangular selection area to select nodes.
- Text Entry: Double-click a node or link on the canvas to enter or edit its text.
- Moving Nodes: Select the Select icon from the toolbar, then drag and drop a node on the canvas to move it along with its connected links.
- Modifying and Duplicating Nodes: Use mouse or keyboard operations to change the type of selected nodes, resize selected nodes or swimlanes, or duplicate them.
- Adjusting Link Routing: With a link selected, you can adjust its connection points, detour distance, and label position.
- Deleting Objects: Select the Delete icon from the toolbar to delete selected nodes, links, and swimlanes.
- UNDO/REDO: Select the UNDO or REDO icon from the toolbar to undo or redo editing operations.
- Import/Export: Export canvas contents to image files (JPEG/PNG), JSON files, or Mermaid files. Previously saved JSON or Mermaid files can also be imported to recreate flowcharts.
- Grid Display: Turn on the Grid icon in the toolbar to display a grid and enable snap-to-grid positioning. Turning it off hides the grid and removes positioning restrictions.
- Information Panel: Select Show Info Panel from the toolbar to display a panel on the right side, providing access to the release history, keyboard shortcuts, quick operation guide, tips, and other information.
- Property Editing: Select the Show Property Panel icon from the toolbar to display the Property Editor on the right side, where detailed properties of selected nodes or links can be edited.
- Automatic Flowchart Generation: Turn on the AI-generation icon in the toolbar, describe the workflow you want to generate in the right-side panel, and click the Generate button to automatically create a flowchart through generative AI integration. An API key for the selected AI service must be configured.

Note: Sample flowcharts (JSON files) are available in the `example` folder. Load them using the [Load JSON] icon to explore the tool's features and learn how to use it.

## Suggested Workflow Using This Tool

- This tool is intended to help reduce the workload involved in design tasks and prevent important specifications from being overlooked.
  1. Automatically generate an initial draft of the proposed workflow using generative AI.
  2. Review and refine business processes and operational workflows based on the automatically generated draft flowchart.
  3. Save the completed flowchart data in JSON and Mermaid formats.
  4. Design Documentation: Convert the flowchart data (JSON) into Excel shapes for use in specification documents.
  5. Automated Code Generation: Include the flowchart data (Mermaid) in a generative AI prompt to automatically generate code that conforms to the finalized specifications.

<div style="text-align: center;">
<img width="75%" src="example/AutoGen-Arrange-Excel_en.png" />
</div>

## Limitations

- Windows 11 Limitations
  - Since Python's Tkinter on Windows does not support anti-aliased rendering on the canvas, shapes and text may appear jagged rather than smooth.
  - When multiple displays use different scaling settings, the Save Image feature may not function correctly. In such cases, use a screen capture tool instead.
- Excel Shape Conversion Limitations
  - Due to limitations in Excel shape connection points, the available connection points for straight links are restricted. As a result, the converted flowchart may differ significantly from its appearance in the tool.
  - Image nodes are not supported by the conversion process.
  - If the Excel worksheet already contains shapes when the conversion process is executed, the converted shapes will not be grouped. Performing the conversion on an empty worksheet is recommended.
- Mermaid Import Limitations
  - Only four node types (Terminator, Process, Decision, and I/O) and their associated links are supported. Swimlanes and subgraphs are not supported by the import process.

## Important Notes

- Automatic flowchart generation uses the specified generative AI service. API usage fees are incurred each time a flowchart is automatically generated.

## Planned Enhancements

- Generative AI model selection within the tool
- Configuration of `.env` settings directly within the tool

## License

- This project is licensed under the MIT License.

## Release History

* 2025/12/12: Released basic features.
* 2026/01/02: Added integration with generative AI (GPT-5.2).
* 2026/03/03: Added swimlane support and the ability to toggle node highlighting.
* 2026/03/17: Added canvas resizing and scrolling support.
* 2026/03/28: Added support for multiple generative AI services (GPT, Gemini, and Claude).
* 2026/04/07: Released Excel VBA for importing flowchart JSON files (Windows version).
* 2026/04/11: Released the beta version of Excel VBA for importing flowchart JSON files (macOS version).
* 2026/04/27: Verified compatibility with the latest generative AI models (gpt-5.5 and Claude Opus 4.7) and added Mermaid export support.
* 2026/05/01: Added support for both vertical and horizontal swimlanes.
* 2026/05/13: Added support for importing Mermaid data consisting only of link statements, such as those generated by Gennai AI.
* 2026/05/14: Officially named the tool "HAYATE (颯)."
* 2026/05/26: Added sticky notes for displaying and editing detailed node descriptions.
* 2026/06/01: Added support for displaying detailed specifications for individual nodes as sticky notes during AI-powered flowchart generation.
* 2026/06/18: Added support for ellipse nodes and sticky notes in the Excel import VBA.
* 2026/06/28: Added support for duplicating selected nodes, swimlanes, and links connecting selected nodes.
* 2026/07/11: Added integration with LM Studio.
* 2026/08/15: Added support for a new generative AI service (Grok).
* 2026/08/25: Added integration with Unsloth and support for adjusting node width and height.
* 2026/09/07: Added an information panel containing the release history, operation guide, and keyboard and mouse controls.
* 2026/09/15: Added a Tips tab to the information panel.
* 2026/09/29: Added support for nodes with attached images.
* 2026/11/17: Released the Property Editor for editing node and link properties.
* 2026/11/20: Added the automatic sticky note arrangement feature.
* 2026/11/24: Added support for adjusting the stacking order of nodes and links within their respective layers.
* 2026/11/27: Updated the Excel shape conversion VBA (unified Windows and macOS versions, added support for various formatting properties, and enabled Japanese filenames on macOS) and provided tool launch scripts.
* 2026/12/03: Updated the README (added tool demonstration videos and revised installation instructions and limitations).
