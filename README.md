# AI Dev Diary

Welcome to your AI Dev Diary! This repository is designed to track your experiences with AI tools in development.

## Workflow

This project uses a simple workflow to convert your raw thoughts into polished diary entries:

1.  **Write Raw Notes**: Create a new text file (e.g., `day-01.txt`, `experiment-cursor.txt`) in the `raw_notes/` folder.
    *   Just dump your thoughts, code snippets, and observations here. Don't worry about formatting.
2.  **Automatic Processing**: An n8n workflow (configured separately) monitors the `raw_notes/` folder.
3.  **Read Diary Entries**: The workflow processes your raw notes and commits a clean, formatted Markdown file to the `diary_entries/` folder.

## Directory Structure

*   `raw_notes/`: Place your raw text files here.
*   `diary_entries/`: Generated Markdown diary entries will appear here.
*   `raw_media/`: Place your screenshots and images here.

## Handling Images

To include an image in your diary entry:

1.  Drop the image file (e.g., `error-screenshot.png`) into the `raw_media/` folder.
2.  In your raw note text file, reference it using this format:
    `[screenshot: error-screenshot.png]`

The workflow will automatically find the image and embed it in your final diary entry.
