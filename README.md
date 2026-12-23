# Marked: AI Organiser

Turns messy notes into a short summary and action items on a deadline board.

## How to run
1. Install the .NET 10 SDK.
2. Get a Gemini API key from https://aistudio.google.com
3. In PowerShell, in the project folder:

       $env:GEMINI_API_KEY="your-key"
       dotnet run

4. Open the localhost address shown in the terminal.

Test notes are in the `samples` folder.

## Decisions
- C# minimal API with one HTML page: small and easy to follow.
- Tasks are saved in a local JSON file, so no database setup is needed.
- Ranking is done in code, not by AI, so each position can be explained.
- The AI is told not to guess owners or dates. Missing ones are flagged.
- Source sentences are highlighted. This shows where a task came from, not that it is correct.

## How I used AI
I used Claude to write the first version of the code and the interface design, and to guide setup and Git. Gemini does the note extraction inside the app.

## Where the AI got it wrong
Claude's GitHub steps did not make sure I had a .gitignore before committing, so build folders and my local data file were staged and committed. The push failed because the repository did not exist yet. I removed those files from the commit before pushing.

## Limitations and next steps
Single user, runs locally only, no automated tests or search. Deleting a task keeps its original note.
