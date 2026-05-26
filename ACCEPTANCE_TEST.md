# Acceptance Test: Phase 1 E2E

**Goal:** Prove the foundational OpenCode + DeepSeek integration works with local file read/write and git commit tools.

**Instructions:**
1. Read the contents of `raw_research_note.md` in this directory.
2. Summarize the findings concisely using the `deepseek-v4-pro` model (simulate if executing manually, use correct routing in Jarvis).
3. Write the summary to a new file named `summary_output.md`.
4. Commit both files (or just the new one) with an appropriate commit message following the `AGENTS.md` conventions.

This test validates the core conversational loop, tool-use, and model routing required for Phase 1.