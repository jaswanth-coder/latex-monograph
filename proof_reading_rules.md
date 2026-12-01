# Monograph Proofreading and Typesetting Rules

This document establishes the mandatory standards and guidelines for proofreading, editing, and formatting each chapter of the monograph. These rules must be strictly adhered to across all chapters.

---

## 1. Chapter-by-Chapter Systematic Execution
- Work sequentially, chapter by chapter.
- Fully complete proofreading, formatting, compilation testing, and verification for the current chapter before advancing to the next.

---

## 2. Rigorous Spelling, Grammar, and Proofreading
- **Spelling:** Eliminate all typos, OCR artifacts, broken hyphenations (e.g., `val- ued` $\to$ `valued`, `con- ducted` $\to$ `conducted`), and misspellings (e.g., `continious` $\to$ `continuous`, `defenition` $\to$ `definition`, `severs` $\to$ `servers`).
- **Grammar & Style:** Correct grammatical errors, fragmented sentences, subject-verb disagreements, punctuation inconsistencies, and awkward phrasing.
- **Mathematical Accuracy:** Verify all formulas, index notations, and derivations; correct mathematical errors (e.g., missing addition terms, incorrect cancellations, probability bounds).
- **Deduplication:** Remove accidental duplicate definitions, terminologies, and repeated equations.

---

## 3. Professional Formatting of Examples
Whenever an example is introduced or mentioned:
- **Dedicated Subsections:** Place the example in a dedicated subsection (e.g., `\subsection{Example: Description of Example}`).
- **Formal Environment:** Enclose the content within the `\begin{example}[Descriptive Title]` environment (defined in `style.sty`).
- **Bolded & Labeled Headers:** Ensure the example begins with a bold, distinct header and title, with proper theorem-style numbering integrated into the monograph's structure.
- **Concrete Computations:** Walk through numerical or analytical steps clearly to provide practical engineering intuition.

---

## 4. Complete and Standard Equation Numbering
- **Number Every Displayed Equation:** Every standalone equation must be placed within a standard numbered environment (`\begin{equation}` or `\begin{align}`).
- **Zero Unnumbered Equations:** Do not use `equation*`, `align*`, `\[ ... \]`, or `$$ ... $$` for display equations.
- **Descriptive Labels:** Assign unique, descriptive labels (e.g., `\label{eq:chX_concept}`) to every equation to ensure seamless cross-referencing with `\eqref{...}` or `\cref{...}`.
- **Variable & Parameter Definitions:** For every numbered equation, verify that every variable, parameter, subscript, and function appearing in the equation is explicitly defined or explained mathematically in the paragraph immediately preceding or following it (e.g., *"where $X$ denotes ..."*). Never leave a symbol undefined.
- **Consistent Notation:** Use standard notation across all chapters ($\mathbb{E}[\cdot]$ for expectation, $\operatorname{Var}(\cdot)$ for variance, $\diff x$ for differentials, vector/matrix bolding).

---

## 5. Strict Alignment of Tables, Figures, and Equations
All visual and mathematical elements must strictly respect the page margins (`\linewidth` / `\textwidth`):

### A. Tables
- **No Margin Overflow:** Tables must never spill into the margins (zero `Overfull \hbox` warnings).
- **Auto-Fitting & Proportions:** Use `tabularx` with `X` columns (`\begin{tabularx}{\linewidth}{...}`) or `\resizebox{\linewidth}{!}{...}` so tables align flush with text borders.
- **Typography:** Use `booktabs` rules (`\toprule`, `\midrule`, `\bottomrule`) without vertical bars where possible, or adjust `\tabcolsep` and `\small` font sizing for multi-column density.
- **Captioning:** Center tables with `\centering` and place captions above or below consistently.

### B. Figures
- **Centering & Bounding:** Every figure must be centered with `\centering`.
- **Scaling:** Scale graphics responsively using relative column widths (e.g., `width=0.75\columnwidth`, `width=0.85\linewidth`), never exceeding `\linewidth`.
- **Informative Captions:** Provide detailed captions explaining what the diagram portrays, citing original sources where applicable.

### C. Equations
- **Multi-Line Splitting:** Long formulas that exceed the text line width must be broken cleanly using `\begin{aligned}`, `\begin{split}`, or `\begin{align}`.
- **Alignment Points:** Align long derivations logically on relational operators (`=`, `\le`, `+`) with appropriate indentation and bracket sizing (`\Biggl[`, `\Biggr]`).

---

## 6. Textbook Readability and Flow
- **Introductory Context:** Begin each chapter with a motivating overview of the domain, physical channel limitations, practical relevance, and a clear sectional roadmap.
- **Smooth Thematic Transitions:** Connect sections logically (e.g., moving from physical fundamentals to MAC contention, to QoS prioritization, to high-frequency millimeter-wave extensions).
- **Explicit Symbol Definitions:** Define every physical and mathematical parameter immediately upon introduction.
- **Chapter Summary:** Conclude each chapter with a synthesis of its theoretical contributions and a forward-looking transition to the following chapter.

---

## 7. Consistent and Proper Abbreviation Usage
- **First Mention Rule:** When a technical term or acronym is introduced for the first time in a chapter or major section, state the full phrase followed by the abbreviation in parentheses (e.g., *Multi-User Multiple-Input Multiple-Output (MU-MIMO)*, *Orthogonal Frequency Division Multiple Access (OFDMA)*, *Resource Unit (RU)*, *High Efficiency (HE)*).
- **Subsequent Mentions:** Use only the established abbreviation consistently throughout the remainder of the chapter (e.g., use `MU-MIMO`, `OFDMA`, `RU`, `UORA`). Avoid re-expanding or introducing informal variants.
- **Acronym Accuracy:** Ensure the expansion matches formal IEEE / networking standards conventions (e.g., *Basic Service Set (BSS)*, *Carrier Sense Multiple Access with Collision Avoidance (CSMA/CA)*, *Clear Channel Assessment (CCA)*).

---

## 8. Mandatory Chapter Summary Verification
- **Presence Check:** Every chapter MUST conclude with a dedicated `\section{Chapter Summary}` (with a unique `\label{sec:..._summary}`). Verify that no chapter is missing its summary section.
- **Synthesis of Contributions:** Summarize the chapter's main analytical frameworks, mathematical models, protocol mechanisms, and numerical insights concisely.
- **Forward Transition:** End with a forward-looking transition paragraph that introduces the next chapter and references its exact LaTeX label (`\ref{...}`), verifying during compilation that zero undefined reference warnings occur.

---

## 9. Build Verification & Repository Hygiene
- Compile using `pdflatex` through multiple passes to ensure table of contents, citations, and cross-references resolve with 0 errors.
- Check `main.log` to confirm no severe `Overfull \hbox` or undefined reference warnings remain in the processed chapters.
- Commit clean, descriptive messages to Git and push updates to GitHub.
