Agentic Medical Device Reviewer – Improved System Technical Specification (v3)
Target Platform: Hugging Face Spaces (Streamlit) • Configuration: Config-driven via agents.yaml • LLM Orchestration: Multi-LLM (OpenAI, Gemini, Anthropic, Grok)
1. Purpose & Scope
This specification defines Version 3 of the Agentic Medical Device Reviewer system. It preserves all baseline features from v1 and v2 (multi-tab Streamlit app, WOW UI themes, TFDA premarket workflows, FDA 510(k) review pipeline, template-based rewriting, skill.md generator, and API key management) and introduces a massive upgrade to document processing, agent execution capabilities, and user experience.
Key New Enhancements in v3:
Interactive PDF Trimming Module: Users can upload a PDF, select specific pages to keep/trim, download the trimmed PDF, and pass it to the agent.
Comprehensive Extractive Summarizer: The research agent generates a massive 3000~4000 word Markdown summary from the trimmed document containing exactly 5 structured tables and 20 contextualized regulatory entities.
Universal LLM Control & Prompt Chaining: Users can modify prompts and models (defaulting to gemini-3-flash-preview) for every LLM feature, keeping previous prompts and outputs contextually linked for continuous refinement.
WOW UI visual & Interactive Enhancements: 6 selectable visual effects upon LLM execution completion, 6 "AI Magics" for text manipulation, interactive live logs, dynamic indicators, and a fully interactive dashboard.
3 Additional WOW AI Features: Bringing advanced predictive intelligence and contextual cross-referencing to the regulatory workspace.
2. Baseline Capabilities (Preserved from v2)
UI & Experience: Light/Dark modes, 20 painter-inspired styles + Jackpot randomizer, multi-tab layout.
Workflows: TFDA application screening, FDA 510(k) intelligence and standards retrieval, skill.md generator.
Agent Orchestration: Config-driven agents.yaml studio, multi-provider routing (OpenAI, Gemini, Anthropic, Grok).
Architecture: Streamlit session state management, environment-first API key shielding.
3. Enhanced Document Ingestion & Trimming Module
3.1 PDF Upload & Trimming Workflow
To prevent context-window bloat and focus on relevant regulatory text, a new interactive PDF trimmer is introduced.
Upload: User uploads a .pdf document.
Page Selection UI: The system renders a page-selector interface (e.g., inputting "1-15, 22, 28-30").
Execution: A PDF manipulation utility trims the document to the selected pages.
Download: User can click "Download Trimmed Document" to save the isolated pages as a new PDF.
Agent Handoff: The trimmed PDF is subsequently sent to the extraction and Markdown conversion pipeline.
3.2 Output Language & Formatting
Global Output Selector: 繁體中文 (Traditional Chinese - Default) / English.
Applies globally to all generated text, table headers, entities, and UI elements.
Views: All outputs render in an interactive component supporting toggles between Markdown View (rendered) and Text View (raw text editing).
4. Universal LLM Control Module & Prompt Chaining
4.1 Global LLM & Prompt Configuration
Every single AI interaction (pipelines, magics, templates, summarizations) must route through a standardized UI module before execution:
Model Selector: Dropdown of all configured models, explicitly defaulting to gemini-3-flash-preview system-wide.
Prompt Editor: Text area exposing the system/user prompt for the upcoming task.
Editable Inputs: The previous stage's output is directly editable in the input buffer of the next stage.
4.2 "Keep Prompt" & Context Chaining
Prompt Persistence: When a user iterates on a summary or moves to the next agent pipeline step, a toggle allows them to "Keep Prompt on Previous Summary."
Behavior: The agent appends the new instruction while maintaining the exact context, constraints, and instructions of the prior prompt, enabling deep, iterative refinements without re-typing complex regulatory guidelines.
5. Stage 1: Comprehensive Summary Pipeline (3000~4000 Words)
The primary research agent acts on the trimmed PDF to generate an exhaustive regulatory report.
5.1 Output Requirements
Length: 3000 to 4000 words strictly enforced via system prompt instructions and multi-pass generation if needed.
Format: Grounded, well-structured Markdown.
5 Structured Tables (Mandatory):
Regulatory Scope & Device Classification Matrix
FDA / International Standards Crosswalk
Testing & Evidence Requirements Checklist
Risk Management & Hazard Identification Profile
Traceability Mapping (Input to Source to Evidence)
20 Contextual Entities (Mandatory): The model must identify exactly 20 critical regulatory entities (e.g., specific ISO codes, FDA product codes, biocompatibility endpoints, software safety classes) and provide a rich context block explaining how it applies to the specific device.
5.2 Editing & Refinement
Upon completion, the result is displayed in the Markdown/Text toggle view.
The user can manually edit the text, or use the "Universal LLM Control" to re-prompt the summary (e.g., "Expand the clinical evaluation section").
6. Document Editor: 6 WOW "AI Magics"
In any editable Markdown/Text view, users can highlight text or select the whole document and apply 6 built-in "AI Magics" (powered by the Universal LLM Control default: gemini-3-flash-preview).
AI Magic Reorganization: Restructures chaotic pasted notes into standardized regulatory headings (e.g., Background, Intended Use, Requirements, Testing).
AI Keywords (with Color-Coding): Automatically identifies critical regulatory terms and highlights them using user-defined HTML/Markdown color tags.
AI Fact-Checker & Grounding: Scans the selected text against FDA/ISO guidelines and flags unsupported claims or hallucinatory standards.
AI Tone/Style Adjuster: Converts raw engineering notes into formal, submission-ready regulatory language (or vice versa for internal memos).
AI Auto-Glossary Builder: Extracts acronyms and technical terms from the selection and appends a fully defined glossary table at the bottom.
AI Magic Formatting & Table Extractor: Detects comma-separated text or implicit lists and instantly transforms them into clean, aligned Markdown tables.
7. Post-Execution WOW Visualizations
To gamify and enhance the user experience, every successful LLM execution will trigger a visual UI effect.
Settings Module: Users can select their preferred effect from a global dropdown (or set to "Random").
6 Selectable Visual Options:
Confetti Shower (Classic celebration)
Matrix Rain (Green cascading code for "hacker/tech" feel)
Holographic Pulse (A glowing radar sweep across the screen)
Balloons Ascent (Floating elements from the bottom)
Stardust Sparkles (Sparkling trails around the output container)
Success Checkmark Burst (A bold, satisfying stamp effect in the center of the screen)
8. Three Additional WOW AI Features (App-Level)
Beyond the magics and baseline features, the following 3 high-impact AI features are added:
8.1 WOW Feature 1: AI Predictive Compliance & Submission Scorer
Function: Analyzes the final 3000-4000 word summary and outputs a "Submission Readiness Score" (0-100%).
UX: Displays a radial chart and a radar chart breaking down completeness across 5 axes (Biocompatibility, Software, Clinical, Sterilization, Mechanical). It highlights exactly what is missing before an FDA 510(k) or TFDA submission.
8.2 WOW Feature 2: AI Interactive Live Log Contextualizer
Function: Instead of standard technical terminal logs, the AI intercepts the execution stream and translates it into plain-language "thought processes" (e.g., “I am currently reading page 4. I noticed an ISO 10993 reference; checking my FDA consensus standards database to verify the latest recognized version...”).
8.3 WOW Feature 3: AI Smart Cross-Document Referencing (Ghost Links)
Function: When generating the summary, the AI creates "Ghost Links" for regulatory jargon. Hovering over a term (e.g., SaMD) opens an interactive AI tooltip that explains the term in the context of the user's specific trimmed document, without navigating away from the page.
9. WOW Interactive Indicators, Logs & Dashboard
9.1 WOW Interactive Indicator & Live Log
Animated Status Ring: A dynamic, multi-stage glowing ring that updates its state (Ingesting → Trimming → Reasoning → Formatting → Finalizing).
Streaming Live Log UI: A dedicated, collapsible terminal-like window that streams the AI's "thought process" (from WOW Feature 2) in real-time. Includes auto-scroll and color-coded tags (INFO, SEARCH, RETRIEVE, SYNTHESIZE).
9.2 WOW Interactive Dashboard
Real-time Analytics: Visualizing token usage, estimated cost savings, and average processing time.
History Tree: A visual, Git-like node tree showing how prompts were chained ("Kept Prompts"). Users can click any node to revert to a previous version of the 3000-4000 word summary.
Entity Relationship Graph: An interactive 3D force-directed graph visualizing the connections between the 20 generated entities and the 5 tables.
10. Technical Architecture & Constraints
Framework: Streamlit (Python) deployed on Hugging Face Spaces.
No Code Modification Constraint: System must remain 100% configuration-driven via agents.yaml.
State Management: Strict usage of Streamlit st.session_state to handle the large context windows of the 4000-word summaries, the uploaded/trimmed PDFs, and the prompt history tree.
Dependencies: Must utilize lightweight PDF handling libraries compatible with HF Spaces (e.g., pypdf or PyMuPDF) for the trimming module.
20 Comprehensive Follow-Up Questions
For the PDF trimming interface, do you prefer a visual thumbnail grid where users click pages to keep, or a simple text input field (e.g., "1-5, 8")?
When the user downloads the trimmed PDF, should we automatically append metadata/watermarks indicating it was trimmed by the Agentic Reviewer?
In the 3000~4000 word summary, how strictly should the model enforce the word count? (e.g., Should we implement a validation loop that forces a re-write if the output is under 3000 words?)
Regarding the 5 mandatory tables, should their column structures be strictly hardcoded in the system prompt, or dynamically decided by the AI based on the device type?
For the 20 contextual entities, do you want these presented as a dedicated glossary section at the end, or embedded inline with UI popups/tooltips?
When defaulting to gemini-3-flash-preview across all LLM features, should the user's alternate model selections be saved to their local session state or reset upon refreshing the app?
In the "Keep Prompt on previous summary" feature, should the system append the previous prompt to the system instructions or include the previous generated output as contextual memory?
For the AI Magic "AI Fact-Checker," does the system need active internet access to verify FDA databases, or should it rely purely on the underlying gemini-3-flash-preview training data?
When a user toggles the output language between Traditional Chinese and English, should the UI elements (buttons, sliders) translate dynamically as well, or only the generated Markdown?
Which visualization library (e.g., Lottie, CSS animations, Streamlit-extras) is preferred for implementing the 6 WOW post-execution visual effects?
Are the 6 post-execution visual effects meant to be purely cosmetic, or should they visually indicate the quality/score of the output (e.g., Confetti for high score, matrix for heavy data)?
For the AI Predictive Compliance Scorer, what specific baseline standards should define a "100% readiness" score?
How should the interactive live log handle extremely long execution times? (e.g., truncating older logs, saving to a downloadable .txt file?)
Should the Interactive Dashboard's "History Tree" persist across different user sessions via a database (like SQLite/Postgres), or is in-memory Streamlit session state sufficient?
If a user applies an "AI Magic" (like Auto-Glossary Builder) in the Text View, should it automatically overwrite the existing text, or propose a "Diff" for the user to accept/reject?
In the Universal LLM Control module, do you want users to have the ability to adjust advanced parameters like top_p, frequency_penalty, and presence_penalty, or just Temperature and Max Tokens?
For the "AI Magic Formatting & Table Extractor," how should the system handle highly unstructured or contradictory data that cannot be neatly placed into a table?
When rendering the 3D Entity Relationship Graph in the dashboard, do you have a preferred visualization package compatible with Streamlit (e.g., Pyvis, Plotly)?
Does the "AI Tone/Style Adjuster" magic need predefined presets (e.g., "FDA Reviewer Tone", "Internal R&D Tone", "Marketing Tone"), or will it purely rely on user text prompts?
In the event of an API rate limit or context window overflow with gemini-3-flash-preview on massive 4000-word outputs, should the system auto-fallback to a smaller model, or pause and alert the user?
