# MOSAIC
### Block-Based Academic Writing and Argument Organization

MOSAIC is a lightweight, browser-based writing tool designed to help researchers organize, connect, and rearrange individual research claims while developing an academic manuscript.

## Motivation

Academic writing often involves reorganizing arguments, comparing claims from different sources, and revising the logical flow of a manuscript. Conventional text editors primarily treat writing as continuous text, making it difficult to manage individual claims independently.

MOSAIC addresses this challenge by combining free-form text editing with customizable, source-based text blocks.

## Key Features

- Free-form manuscript writing and editing
- Customizable source groups and color-coded text blocks
- Sentence- and paragraph-level organization
- Drag-and-drop block repositioning within the manuscript
- Bidirectional editing between the manuscript and the block library
- Temporary storage for unused or removed text blocks
- Clean view for reviewing the manuscript without highlights
- Automatic saving, plain-text export, and JSON backup and restoration

## How to Use

1. Create a group and add sentences or paragraphs to the block library.
2. Click or drag a block to insert it into the manuscript.
3. Select existing manuscript text to assign it to a group.
4. Click a highlighted block to edit its content.
5. Hold Ctrl (Cmd on Mac) and drag a block to reposition it.
6. Use Clean View to review the overall flow of the manuscript.

## Privacy and Data Storage

MOSAIC adopts a client-side, privacy-conscious design to support writing involving unpublished research.

All manuscript and block library data are stored locally in the user's browser through localStorage. Research content is not transmitted to external servers or AI services.

No account, external database, or AI API is required.

Users are encouraged to create regular backups, as clearing browser data may result in the loss of saved work. Local storage is not encrypted by the application.

## Development

- HTML, CSS, and JavaScript
- Browser localStorage
- AI-assisted coding (vibe coding)

The concept, functional requirements, and interaction design were developed by Ahyeon Kim, with implementation supported by AI-assisted coding.

## Author

Ahyeon Kim

2026
