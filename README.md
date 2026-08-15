# LLM File System & Resume Assistant

An agentic file system assistant capable of parsing, searching, reading, and generating documents across multiple formats (`.pdf`, `.docx`, `.txt`) using LLM Function Calling.

## Features
- **read_file**: Extract text from `.pdf`, `.docx`, and `.txt` files with metadata.
- **list_files**: Scan directory listings with optional extension filters.
- **search_in_file**: Case-insensitive keyword search with line context.
- **write_file**: Safely writes files, automatically creating directories.
- **Autonomous Tool Calling**: Multi-turn execution loop answering natural language queries.

## Project Structure
- `fs_tools.py`: Core file system tools and JSON schemas.
- `resumes/`: Sample multi-format resume files.
- `summaries/`: Generated resume summaries.
- `requirements.txt`: Project dependencies.
