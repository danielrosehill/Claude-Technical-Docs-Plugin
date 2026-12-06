Add a human-AI attribution section to the README.md of this repository.

This section exists because agentic AI should be used liberally and without shame, humans should be transparent about using it, and it is good practice to say which parts of a project were the human's work and which were generated or enhanced by AI.

Ask the user to describe the authorship split between their own contributions and the AI's, unless they already gave it (you may already know much of it from the session). For example:

"I wrote the prompts, created the scaffold, and came up with the idea. Claude refactored the code, added error handling, and wrote the documentation."

Once you have it:

1. Insert an attribution section into README.md near the end of the file. If an attribution or acknowledgements section already exists (for example crediting other projects), slot this one in after it. Use a clear heading such as `## Human & AI Authorship`.

2. In that section, describe factually and neutrally:
   - what the user contributed directly
   - what was AI-assisted or AI-generated

3. After the attribution content, add this under a sub-heading one level lower than the attribution heading:

   ### About this attribution

   This attribution section promotes transparent use of AI tools. Projects that clearly distinguish human and AI contributions help set a healthy norm for the broader developer community.

4. Stage README.md, commit with a short message such as "Add human-AI attribution to README", and push.

Confirm when done and show the section that was added.

For a badge-style "AI assisted" notice instead of a written split, use `add-vibe-coding-disclosure`.
