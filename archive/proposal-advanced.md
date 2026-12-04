# ArgCore Development Plan

> ArgCore = Argumentation Core, the core layer of argumentation practice.
> Project positioning: a platform for high-school students to study and build argumentation in persuasive essays. It focuses on solving the problems that students memorize material but cannot use it, and cannot assemble a working argument chain. It is not meant to be a simple quote library.
> Members: Liu Zhengdong (lead), Xu Xicheng. Repository: https://github.com/dongdong0323/ArgCore

---

## 1. Current Status Review

### 1.1 Shipped Subproject: Argument Workshop

The Argument Workshop is the runnable web tool in the current repository. Its goal is to help students turn scattered thoughts into a checkable, exportable argument chain.

**Current capabilities**

- Two starting modes: Mode A starts from a thesis (thesis → reasoning → evidence); Mode B starts from raw ideas (ideas → thesis → reasoning).
- Five card types: central thesis, reasoning, evidence, counter-question / opposing view, and idea.
- A horizontal mind map on the left and a chat panel on the right; supports selection, drag-and-drop, double-click inline editing, undo and redo.
- Structure check: whether a thesis exists, whether there are at least two reasoning cards, whether evidence is orphaned, whether reasoning cards repeat, whether transition words are present, and whether an opposing view has been added.
- Exports a Markdown writing outline: topic, central thesis, reasoning chain, evidence, opposing view, unfiled ideas, one-line logic chain, and check report.
- Day / night themes; data stored in browser localStorage; opens offline with no install step.

**Current technical layout**

| File | Responsibility |
|---|---|
| `index.html` | Page entry; open directly in a browser |
| `assets/data.js` | Configuration copy for starting modes, card types, classification rules, and check dimensions |
| `assets/workshop.js` | Local rule engine: sentence classification, thesis synthesis, structure check, outline export |
| `assets/app.js` | Page rendering, chat, mind map, drag interactions, admin overview |
| `assets/style.css` | Visual styles and responsive layout |
| `docs/design-notes.md` | Interaction design rationale and change history |

### 1.2 Actual Limitations of the Current Version

The Workshop is currently an offline local rule engine, not a real large model, and the page itself marks it as a local demo. The concrete issues are:

1. **Classification relies on keywords, not semantic understanding.** Categorization uses regular expressions matching markers such as "because / therefore / for example / someone might say". It misclassifies irony, double negatives, long sentences, or judgments without marker words, so the sentence lands in the idea pool and must be retyped manually.
2. **Replies are fixed templates, not content-specific.** Assistant messages follow templates based on how many cards exist, repeatedly saying "I put this into some block", without giving feedback tied to the sentence itself.
3. **Cards still need manual placement after classification.** In some cases the local rule downgrades a classified card to "idea"; evidence is not automatically attached to the best-matching reasoning card and must be dragged or selected from a dropdown.
4. **Thesis synthesis is templated.** When summarating a thesis, the engine extracts a stance and reason from the student sentence and slots it into a fixed pattern, easily producing generic filler that the student must rewrite.
5. **Structure check only looks at formal relations.** It can judge card count, attachment, repetition, and transition words, but cannot judge whether a viewpoint is insightful or whether evidence is true and valid.
6. **No account or cloud sync.** Content lives only in the local browser; there is no class or teacher view. On mobile, operations rely on dropdowns and the drag experience is weaker than on desktop.

### 1.3 Historical Material in the Repository

The repository keeps early project documents and test pages as planning references:

- **Project proposal (`PROPOSAL.md` /立项说明 docx):** defines the long-term direction as a structured argumentation quote library, a reasoning-skills resource pack, teaching explanation content, and an online platform; rolled out in initialization, content start-up, expansion, iteration, and closing phases.
- **Project introduction page (`ArgCore 项目介绍.html`):** a student-facing page summarizing four pain points — memorized but unusable, examples without reasoning, one material used only one way, scattered hard-to-find references; it plans four products: argumentation quote cards, writing-method documents, explanation short videos, and a search website.
- **Interactive demo page (`ArgCore 互动试用.html`):** a two-minute sample demo with two tracks — vertical serial argumentation (cross-era family-and-country material chain) and one material used multiple ways (three readings of Lu Xun), each with a material list, usage reminders, exam-style sample paragraph, and matching mini-game; used to collect first-round trial feedback.
- **Early test files:** placeholder files such as `hello.py` and `test`; `作文.pdf` is an early writing sample.

---

## 2. Core Decision: Connect a Real API Next

### 2.1 Why Connect an API

The local rules today can do formal classification and checking, but cannot understand sentence meaning, ask content-specific follow-ups, or generate a thesis tied to the topic. Connecting a real large model is the key step that moves the Workshop from a rule demo to a tool that can genuinely help students think through an argument.

The API here is the communication channel between the web page and a remote large model: the page sends the student's ideas and current argument structure to the model through a request; the model returns classification, synthesis, comments, and follow-up questions; the page then renders them as cards and chat messages.

### 2.2 Four Core Tasks the Model Takes Over After Integration

1. **Sentence classification:** judge whether a sentence is a central thesis, reasoning, evidence, opposing view, or idea, and give a reason for the classification, not just a label.
2. **Thesis synthesis:** based on existing ideas and reasons, pull together a modifiable central thesis that preserves the student's real stance instead of using empty template phrases.
3. **Argument-chain flaw check:** identify reasoning that does not support the thesis, orphaned evidence, repeated reasoning, or evidence that does not back the corresponding reason; point out exactly which step is missing.
4. **Targeted follow-up:** ask one specific follow-up about the current idea to guide the student to add a reason, an example, or a response to the opposing view, instead of repeating a fixed next-step prompt.

### 2.3 Architecture and Security Requirements

- **Keys must not be written into frontend code.** Browser source is visible to anyone opening the page, so an API key in JavaScript can be stolen directly. The correct approach is a thin backend proxy (Python FastAPI / Flask or Serverless is sufficient); the backend carries the key to call the model and returns results to the frontend.
- **Keep local rules as a fallback.** When the API is unavailable, times out, or returns an error, the system falls back to the existing keyword rules so the page does not break; local rules must still support basic structure completeness checks.
- **Return structured output.** The model should return fixed JSON (type, synthesized text, feedback, suggested attachment, classification reason) so the frontend can place cards by field, instead of parsing free text.
- **Privacy and content safety.** Built for minors; the product description should clearly state what student input is uploaded; prefer a controllable model channel and avoid arbitrary public model services.
- **Backward-compatible interface.** Keep the existing `Workshop.classify / synthesize / check / exportOutline` function interfaces unchanged; only replace the local function internals with backend requests, making switching and rollback easy.

---

## 3. Technical Development Direction

### 3.1 Phase 1: Solidify Local Rules (No Network Required, Deliverable First)

Before connecting the API, fix the hard issues in the current rule engine so the offline demo is basically usable:

1. **Add a semantic fallback for classification.** When no keyword matches, make a second pass using sentence length, judgment words, and similarity to the existing thesis, reducing misfiling into the idea pool.
2. **De-template the chat.** Classification is shown through card tags and highlights; the chat area gives only one short content-specific comment, no longer repeating "I put this into a block".
3. **Auto-attach evidence.** When classified as evidence, attach it automatically to the most similar reasoning card, while keeping a "re-attach to" dropdown entry.
4. **Remove empty phrases from synthesis.** Thesis generation must bring in the reason and stance from the student's original words, avoiding generic sentences such as "this issue deserves serious attention".

### 3.2 Phase 2: Integrate the Large Model and Backend Proxy

1. Build a thin backend wrapping four interfaces: classification, synthesis, flaw check, and follow-up; unify auth, timeout, and error handling.
2. Design prompt templates: pass in the current topic, student sentence, existing card structure, and card attachments; require the model to explain its basis before returning structured JSON.
3. Implement a fallback chain: when the model request fails, fall back to local rules and mark in the UI that local mode is active.
4. Add AI suggestion markers: distinguish cards written by the student from cards adopted from AI suggestions, for traceability and integrity reminders.

### 3.3 Phase 3: Interaction and Engineering Improvements

1. **Smart attachment suggestions.** The model suggests "attach this evidence to reasoning 2" with a one-click adopt, instead of asking the student to judge placement.
2. **Generate opposing views.** Based on the current thesis, the model proactively suggests one or two common counter-arguments to help the student rehearse responses.
3. **Strengthen the chain visualization.** Make the "because — therefore — hence" transitions explicit on the mind map, reducing parallel claims disguised as a logic chain.
4. **Multi-select and bulk classification.** Support selecting several cards at once to adjust type and attachment.
5. **Accessibility additions.** Provide a structure-tree view for screen-reader users; keep a single-pointer alternative for drag operations.
6. **More export formats.** Beyond Markdown, support Word / PDF outlines for classroom printing and peer review.

### 3.4 Phase 4: Accounts, Class, and Cloud Collaboration

1. Add an account system and cloud save to replace pure localStorage storage.
2. **Teacher / class mode:** teachers can view student outlines for peer review and centralized feedback.
3. Feedback loop: collect misclassification cases and common follow-ups from trials to keep improving prompts and the rule base.
4. Deploy to a school server or static hosting to work around Safari clearing local storage.

---

## 4. Content Development Direction

### 4.1 Product Matrix (Per the Original Proposal)

| Product | Content form | Current status |
|---|---|---|
| Argumentation quote cards | Each material tags applicable theses, entry angles (pro and con), and usage reminders; no story pile-up | First batch being collected |
| Writing-method documents | How to build an argument chain, transitions from material to viewpoint,思辨 paragraphs, common pitfalls | Framework drafted |
| Explanation short videos | One video per usage, about two minutes, with a sample paragraph | Two sample clips done |
| Search website | Quotes, documents, and videos collected in one place, searched by theme and thesis | Planned |

### 4.2 Material-Building Principles

1. **Structured processing:** each material records not only the person's story but also applicable theses, multiple readings, pro/con思辨 directions, and a sample paragraph.
2. **Scope and standard:** deepen the Chinese-spirit main line while covering historical figures, technology, social issues, and foreign humanities; the only selection criterion is whether it can actually be used in a high-school essay.
3. **One material, multiple uses:** give each material several reading angles to solve the problem that mentioning one person leads to only one intended reading.
4. **Methods over materials:** the quote library serves reasoning training; the focus is on which thesis the material supports and how to transition through analysis, avoiding a return to excerpted character stories.

### 4.3 Teaching Scenario Design

**Single class period (40–45 minutes) rhythm**

- 5 min: settle on a topic and choose a starting mode.
- 10 min: state ideas in the chat box and watch the cards appear on the left.
- 10 min: pull together the thesis, place evidence, form two or more reasoning tracks.
- 10 min: run the structure check and revise against the issue list.
- 5 min: export the outline; pair up to check whether thesis, reasoning, and evidence match.

**After-class extension:** students use the exported outline to finish a 700-word essay; in the next class, review outlines from the teacher's view and give centralized feedback.

### 4.4 Feature Mode Positioning: Coaching First, No Ghostwriting

The same API backend supports use modes split by how much autonomy is granted. The core boundary: **the AI only provides feedback, options, and follow-ups; the final judgment and final draft always stay with the student.**

**Teacher mode (primary)**

- The AI acts as a reviewer, checking flaws in the existing chain: whether reasoning holds up the thesis, whether evidence is orphaned, whether two reasons repeat.
- Leads with questions and prompts, not ready-made answers, e.g. pointing out "one step is still missing between this reason and the central thesis".
- The AI follows up after each addition; the whole process is visible and undoable.

**Partner mode (collaborative discussion)**

- The AI plays a brainstorming classmate offering alternative angles, e.g. "this stance can also be approached from a cultural-adaptation angle; consider it".
- Options are always marked as suggestions; a card enters the chain only after the student adopts it, the AI never places it automatically.
- It can proactively add one common opposing view to help the student rehearse a response.

**Kick-start mode (draft aid, replacing the ghostwriting position)**

- Keep a one-click generate, but it produces an outline draft or idea prompts — e.g. two or three optional thesis directions, suggested evidence types — not a finished essay.
- Drafts default to the idea pool, never directly occupy the central thesis slot; each draft carries the note "this is an AI starting point; revise it into your own judgment before use".
- The chain keeps markers for AI suggestions versus student-original content, clear in export.

**Why No Pure Ghostwriting Mode**

- The Workshop's output is an argument chain, not a finished piece; if the student does not take part in thinking, the generated chain cannot survive follow-up questioning and spot checks.
- Opening up ghostwriting easily leads to generic filler, padded evidence, or even fabricated facts, which are hard to check.
- From the project's educational positioning and academic integrity, the tool should be positioned as an argumentation coach / thinking tutor; public copy should not use terms such as "ghostwriting" or "one-click finished essay".

---

## 5. Phased Roadmap

| Phase | Technical tasks | Content tasks | Delivery marker |
|---|---|---|---|
| Initialization (done) | Repo setup, members added, base files archived, Workshop prototype | Proposal, intro page, two clip plans | Repo accessible, first feedback collectible |
| Local optimization | Rule fallback, de-templated replies, auto evidence attachment, de-empty synthesis | First batch of quote cards, method-document draft, two clips finalized | Offline demo usable for a trial class |
| Model integration | Backend proxy, four interfaces, prompts and structured output, local fallback | Expand high-frequency-theme material, refine sample paragraphs | Online version can do semantic classification and flaw check |
| Collaboration improvements | Accounts and cloud, teacher / class mode, multi-select classification, multi-format export | Keep expanding the library and documents, start website consolidation | Supports class peer review and centralized feedback |
| Closing | Website integration and deployment, feedback records archived, whole project documented | All materials, documents, videos online and searchable | A complete, demoable project result |

---

## 6. Risks and Notes

1. **Keys and security:** API keys live only on the backend, never in the frontend repository; open the private repo selectively when showing it.
2. **Degradation available:** if any online feature fails, the local rule version must still support basic brainstorming and checking independently.
3. **Integrity boundary:** all AI-generated content is identifiable and traceable; the tool assists ideation and does not write the essay for the student.
4. **Privacy compliance:** clearly state in the product description what minors' input is uploaded; prefer controllable channels.
5. **Feedback iteration:** each trial records misclassification cases, student stuck points, and common follow-ups, as the basis for improving rules and prompts.
