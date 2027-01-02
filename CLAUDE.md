# CLAUDE.md

This repo holds the RevealJS lecture decks, lecture notes, exercises, practice notebooks and planning files for **Học tăng cường** (Reinforcement Learning), semester 1 of 2026–2027 (`2627-1/`). Source decks come from the 2025–2026 semester in `RL-hk2-2025-2026/`.

The workspace file `../CLAUDE.md` carries the rules shared by every course: environment, static-site rules, shared CSS, writing style, `no-ai-slop`/`quill`, the sub-agent policy, visual verification and git basics. This file holds only what is specific to this course. `AGENTS.md` is the full, authoritative specification, written in Vietnamese. `prompt_lecture_note_deck.md` is the `/goal` workflow (lecture note first, then slide deck, then optional exercises) and extends `AGENTS.md` for materials and the index. Precedence: the user's instructions first, then `AGENTS.md` (and `prompt_lecture_note_deck.md` when that workflow is running), then this file, then `../CLAUDE.md`. Read the relevant section of `AGENTS.md` before any deck or materials work.

The presentation rules were aligned on 2026-10-12 with the sibling course `../math-4-AI` (its `AGENTS.md`, `CLAUDE.md`, finished deck 07, note 07 and exercises 07), with the author's MAT1101 slides in `../MAT1101/` and with the author's textbook *Học máy thống kê* in `../SML-textbook-main.zip`. Those three are style models only, never content sources.

## Principles files

The content rules for lecture notes, exercises and slide decks are in Vietnamese principle files at the repo root (user request 2026-11-18). Read the ones that apply before any note, exercise or deck work, and cite their rule numbers in briefs and findings:

- `NGUYEN-TAC-HOC-PHAN.md`: this course's own current rules (GC-RL-k, BT-RL-k, NT-RL-k, VP-RL-k), the pointer to the deck parameters P1–P11, the older course rules they replace (section 6) and open questions for the user (section 7). Course-owned: record every new course-level decision there, with date and basis, in the same turn.
- `NGUYEN-TAC-VAN-PHONG.md` (VP1–VP25, voice and language), `NGUYEN-TAC-GHI-CHU.md` (GC1–GC30, notes), `NGUYEN-TAC-BAI-TAP.md` (BT1–BT13, exercises), `NGUYEN-TAC-TRANG-CHIEU.md` (NT1–NT34, decks): byte-identical copies of `../shared/docs/`, synced by `../tools/docs/sync_shared_docs.py`; never edit them here.

For these content rules the order is: the user's instructions, then `NGUYEN-TAC-HOC-PHAN.md` with the declared P1–P11, then the four shared files, then older wording in `AGENTS.md`, this file, templates and prompts. The precedence stated above still governs everything else (workflow, files, git).

## Repo map

| Path | Contents |
|---|---|
| `2627-1/lecture-NN-<ten-bai>.html` | One RevealJS deck per lecture (01–12 exist; the `.pdf` exports beside them are untracked) |
| `2627-1/lecture-style.css` | Shared stylesheet, identical in every course; synced from `../shared/css/`, never edited here |
| `2627-1/lecture-course.css` | This course's deck styles (holds `.strand-title`), loaded after `lecture-style.css` |
| `2627-1/lecture-template.html` | Structural and visual base for new decks (untracked; copy structure, never content) |
| `2627-1/revealjs/`, `plugin/`, `vendor/{katex,marked,dompurify}/` | Local runtime; decks must not load anything from the network |
| `2627-1/img/lec-NN/` | SVG assets for each lecture |
| `2627-1/planning/lec-NN/` | `outline.md`, `storyboard.md`, `review-log.md` (plus older analysis files in some lectures) |
| `2627-1/materials/lec-NN/` | `lecture-note.md`, `exercises.md`, `thuc-hanh-<chu-de>.ipynb`; templates in `materials/_templates/` |
| `2627-1/material-viewer.{html,css,js}`, `material-index.css` | Static Markdown viewer (14 block types, `DIRECTIVE_LABELS` in the JS); course overrides in the `*-course.css` beside them |
| `2627-1/index.html` | Course index: one card per finished lecture with four resource groups |
| `RL-hk2-2025-2026/` | Source decks (PPTX/PDF) and `resources/` (homework PDFs). Untracked. |
| `.codex/` | Historical Codex setup (the OpenRouter bridge now lives in `../tools/`). Not used by the current workflow. |

## Commands

```bash
../.venv/bin/python -m reloadserver 8765          # from repo root
# deck:  http://localhost:8765/2627-1/lecture-NN-<ten-bai>.html
# note:  http://localhost:8765/2627-1/material-viewer.html?doc=materials/lec-NN/lecture-note.md&deck=lecture-NN-<ten-bai>.html
# exercises: same URL with doc=materials/lec-NN/exercises.md
git diff --check
```

There is no build step and no materials sync script in this repo.

## Course-specific rules

- **Choosing a lecture:** if the user hasn't named a source file, stop after listing `RL-hk2-2025-2026/` and ask. If the lecture number or title can't be inferred from the file name and content, ask before drafting.
- **CSS:** every deck, including the template, links `lecture-style.css` then `lecture-course.css`.
  - Reusable course rules go in `lecture-course.css`. Local CSS in a deck only for a one-slide need the course file can't meet, and it must not override the shared system.
  - No per-lecture CSS files.
  - Editing `lecture-course.css` means checking the template and every existing deck at wide and narrow sizes.
- **RevealJS config:** `lang="vi"`, 1280×720; outer `<section>` = one strand, inner `<section>` = one slide; footer at the end of `.slides` with course name, semester and lecture number.
  - Settings: `controlsLayout: "edges"`, `slideNumber: true`, `hash: true`, `hashOneBasedIndex: true`.
  - Plugins: `RevealMath.KaTeX`, `RevealNotes`, `RevealHighlight`, all local.
- **IDs:** every slide has a unique `data-slide-id`. It appears only in HTML and planning files, never on the slide face or in speaker notes.
- **Figures:** keep labels, arrow directions, legends, data and meaningful proportions exactly as in the source. Never embed rasters extracted from PDF or PPTX; without the user's explicit approval, stop that part and ask.
- **Code demos:** convert only what the source contains. Don't invent notebooks or programs unless the user asks for a practice notebook (see Materials).
- **Index:** never link `note-for-author.md` either. Only finished lectures appear.
  - Each card has four groups: **Bài giảng** (deck), **Ghi chú bài giảng** and **Bài tập** (viewer links, only once the Markdown has passed review), **Thực hành** ("Mở trên Colab" link to `https://colab.research.google.com/github/uet-iai-course/reinforcement-learning-planning/blob/main/2627-1/materials/lec-NN/<file>.ipynb` plus a download link; several notebooks get several buttons named by environment). Missing items show `Chưa có` as a status, never a fake link.

## Writing (in addition to `../CLAUDE.md`)

- **Terminology:** define or recall ("Nhắc lại:") every symbol, assumption and result before its first use on a slide or in a section; never rely on memory of an earlier lecture. The lecture's Vietnamese–English term table lives in `outline.md`.
- **Questions in lecture notes:** a genuine "**Câu hỏi.**" is answered in the next paragraph ("Ước lượng này tốt đến mức nào? Định lý sau cho biết…"), or later where the tools exist with a sentence linking back to it, or in a collapsed self-test answer; a question answered nowhere is rhetorical (VP17, VP-RL-2, revised 2026-12-19).
- **Titles** repeat across slides when an example continues.
- **Off the slide face:** internal codes from other lectures ("T7", "VD1"). A note result number such as "(Định lý 04.3)" may follow the verbal statement at most once per slide. Sources go in the notes or on a references slide, not in a per-slide footer.
- **Speaker notes** (`<aside class="notes">`): usually 40–150 syllables, up to ~250 for proofs or solutions (longer is only a `nhẹ` finding); never only metadata.
- **Voice of lecture notes (user instruction 2026-10-11, from *Học máy thống kê*):** "chúng ta" for plans, needs, method choices and limits; "ta" inside calculations; the document is never the subject ("Mục này định nghĩa…" is banned); objective sentences inside definition/theorem/algorithm blocks; no "hãy" outside exercise statements. See `AGENTS.md` §"Ngôn ngữ và biên tập".
- **`no-ai-slop`:** record the scope and result of the check in `review-log.md`. Keep definitions, result labels, assessment questions and summaries that have a learning function.
- **`quill`:** use the relevant parts of `~/.claude/skills/quill/references/workflows.md` (Outline, Threads, Character / Concept, Revise) as a checklist against `outline.md` and `storyboard.md`.

## Deck structure and content

New or rebuilt decks follow `NGUYEN-TAC-TRANG-CHIEU.md` (copy of `../shared/docs/nguyen-tac-trang-chieu.md`, never edited here), with the course parameters P1–P11 in `AGENTS.md` §"Tham số trang chiếu của học phần"; it wins over the rules below where they conflict. Existing decks (01–12; 01–10 were revised on 2026-11-13 under the older rules) keep the older rules until a logged revision pass requested by the user.

- **Strands:** 5–7 outer sections, including an opening and a conclusion.
  - Each strand has its own function, an input from the strand before, and an output the next one uses.
  - Going outside 5–7 needs a source or user reason, recorded in `storyboard.md` and `review-log.md`.
- **Opening strand, in order:** cover with a one-sentence thesis of the lecture; "Tiên quyết và quy ước" (a "Nhắc lại:" line for results reused from earlier lectures, a "Ký hiệu:" line for domains, time indices and expectation conventions); objectives; "Nội dung" (numbered strands matching the strand title slides and `#/N`, optional pre-reading line); "Vấn đề trung tâm" (one "Câu hỏi:" box stating the note's central question; per-strand answers only in the speaker notes, `NGUYEN-TAC-TRANG-CHIEU.md` NT11); a short frame slide when every method of the lecture shares one structure; "Ngữ cảnh" (≤ 4 lines) when a shared frame exists, may merge with the prerequisites slide.
- **Strand title slides (`AGENTS.md` §"Trang tiêu đề mạch"):** every strand except the opening starts with a `section.strand-title` slide, `id="mach-N"`, `data-slide-id` `<prefix>00` (or `<prefix>T` if taken).
  - Face: number in digits in `span.strand-number` ("2.", "3.", …, matching "Nội dung" and `#/N`), a noun-phrase name that differs from the first content slide's title, one short declarative lead `p.strand-lead` (≤ 25 syllables) stating what the student will know or be able to do after the strand, never "Nhu cầu:", "Muốn …, phải …" or "Người học …", no repeated sentence pattern across strands (NT12), optional `p.strand-keys` (≤ 5 noun phrases joined by " · "). Markup: `div.strand-title-body` > `h2` + `p.strand-lead` + `p.strand-keys`; styles live in `lecture-course.css`.
  - No definitions, formulas, figures, "Đầu vào/Đầu ra" or codes on the face. Notes of 40–100 syllables: inherited result, the strand's task, the output handed on. One storyboard entry each. Letter labels A, B, C stay in planning files and codes, never on the face.
  - Existing decks get strand title slides only in a logged revision pass requested by the user.
- **Conclusion strand:** its own strand title ("Tổng kết", NT15); a summary table `Kết quả | Giả thiết không được bỏ | Công thức hoặc thuật toán` with one row per main result; for multi-algorithm lectures also `Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Điều kiện dừng` and `Phương pháp | Giả thiết không được bỏ | Kết luận` for convergence theorems; a "Vấn đề trung tâm" slide listing the conditional answers to the central question of the whole lecture, not per strand, sources in the notes; one synthesis exercise from the lecture's exercises with its solution on the face; "Câu hỏi tự kiểm tra" opening with "Câu hỏi: trả lời và nêu kết quả đã dùng." and 2–4 short questions; "Bài tập về nhà" with a `Mục | Bài tập` table placing each `exercises.md` item in the strand that supplies the last knowledge it needs, and a "Ghi chú bài giảng · Bài tập" viewer link; a last slide "Tài liệu tham khảo" with a one-line link to the next lecture. No new concepts.
- **Common theoretical frame:** one per lecture, fixed in `outline.md` and `storyboard.md` before slides are finalised: central problem, shared objects and notation, assumptions, the chain definition → result → method, limits of applicability.
- **Timing:** three 50-minute periods = 150 min; the deck covers 120 min, the other 30 are exercises and code demos.
- **Follow the source:** keep the order, flow and main ideas of the chosen source deck. Merge, split, add, cut or reorder only locally to fix errors, reduce overload, restore prerequisites or complete the learning flow, and log every deviation.
- **Concept journey for every core concept:** problem → intuition → example → formal statement/algorithm → application → check.
  - A lead-in example may sit with the problem, before intuition; the storyboard says which problem it makes concrete.
  - Steps may share a slide, but may not be reordered or silently dropped. Never open a core concept with a definition or notation.
  - Algorithms: hand-compute one step or iteration with initial values first; then give inputs, outputs, assumptions, initialisation, parameters, update rule, order of operations and stopping rule. Hand example, formula and pseudocode must agree. A new method opens with the concrete limit of the previous one in one line, never with its name or pseudocode.
- **One central point per slide.** Split long derivations, pseudocode or tables; never shrink text to fit.
  - Body text ≥ 0.75em; below 0.65em only for short captions the student-perspective reviewer confirmed are readable.
- **Density (NT17 as revised 2026-12-19/20, plus the stricter TB rules in `NGUYEN-TAC-HOC-PHAN.md` §3a):** take the count from `deck_lint.py`: whitespace tokens outside KaTeX, plus one for each inline `$…$`, plus every syllable of an SVG label longer than 5 syllables; titles, display formulas, numbers in table cells and speaker notes are not counted.
  - Aim for ≤ 30 per content slide, hard cap 40 (60 for objectives, contents, summary, comparison tables, references); a slide with a figure aims for ≤ 20, cap 30; the deck median stays ≤ 30. No exceptions to the cap. Reviewers rate an over-cap slide `nghiêm trọng`, over 1.5× the cap `chặn bàn giao`.
  - ≤ 8 content lines, ≤ 20 per paragraph or list item counting inline formulas, ≤ 4 list items (TB13), ≤ 2 display formulas (TB12), ≤ 4 inline symbols and ≤ 1 new element per slide (TB11); pseudocode over 8 lines gets its own slide; ≤ 1 text box.
  - Over the cap: first draw the content as a figure or table and delete the text it carries (NT30), then split the slide or move prose to the speaker notes; never shrink fonts or swap words for symbols.
- **Slide sentences:** terse math prose ("Đặt …", "Suy ra …", "Thế vào được …", "Với mỗi mẫu chuyển, cập nhật …"). No "ta thấy", "rõ ràng", "chúng ta", or "=" used for "là". At most one closing line, which must be a conditional result or a number, never a slogan or arrow chain.
- **Opening a concept:** the problem slide starts with a short affirmative sentence stating the problem, or goes straight to a concrete example, never a "Nhu cầu:" label (NT14), then 1–3 concrete lead-in examples with numbers (in RL: a small hand-computable environment, a logged episode). The formal slide may keep the same title. "Ý nghĩa:" after a result never replaces the intuition step.
- **Result slides:** statement with assumptions, then optional "Ý nghĩa:" line, then optional one-line "Chứng minh.". The proof idea of each main result goes on its own "Ý tưởng chứng minh: <kết quả>" slide (3–5 steps, one result per slide); full proofs stay in the lecture note (NT4, NT6). Convergence results name the deciding assumptions on the face.
- **Example and exercise slides:**
  - "Ví dụ: <đối tượng>": data with numbers → "Tính …" → one step per line (for updates: target, error, new value) → result with "Diễn giải:" or a check. Continuations add the step name after a comma.
  - "Bài tập: <chủ đề>": "Câu hỏi:" typed (no screenshots), data tables in the same layout as the lead-in example. Each major cluster has one exercise whose "Lời giải:" is on the face (fragment or next slide, one reasoning step per line, ending in a short conclusion); self-study answers stay in notes. When `exercises.md` repeats a slide exercise, both solutions give the same result and the file links to the question and solution slides.
- **Running examples:** 1–2 hand-computable environments reused across concepts. Each reuse answers a new question or compares two tools on the same numbers (MC vs TD(0) on one episode, Sarsa vs Q-learning on one transition). Name them by object ("dãy bốn ô"), never "VD1". Prefer a scaled-down version of the practice-notebook environment when one exists.
- **Tables:** comparison tables for 2–4 methods on the same criteria; repeated computations use one fixed table layout with the same column names through the lecture.
- **Allowed labels:**
  - with a period: Định nghĩa. Định lý. Mệnh đề. Bổ đề. Hệ quả. Nhận xét. Thuật toán. Chứng minh. Trực quan. Ví dụ.
  - with a colon: Ý nghĩa: Diễn giải: Lưu ý: Nhắc lại: Cách khác: Dạng khác: Ký hiệu: Giả thiết: Kết luận: Đầu vào: Đầu ra: Câu hỏi: Gợi ý: Lời giải:
  - new or rebuilt decks also: Ý tưởng chứng minh. Kỹ thuật. Bảo đảm: (NT19)
- **Not copied from MAT1101:** space before "?", unlabelled questions, "Bài tập" titles without a topic, question screenshots, "=" for "là", unexplained English or abbreviations, URLs on the face, year–name history lists, slides without notes.
- **Slide links** say which result is inherited, which assumption changes, and which limit creates the next need. Signposts like "tiếp theo chúng ta…" don't count.
- **RL content standards:** distinguish agent, environment, state, observation, action, reward, policy, model and value function.
  - State domains, types, sizes, time indices, expectation conventions and termination before use.
  - Keep prediction vs control, on- vs off-policy, model-based vs model-free, $V$ vs $Q$ apart where relevant.
  - For MDPs state the Markov assumption, spaces, dynamics, reward and discount. For Bellman equations and updates check indices, conditioning, signs, discount, target and what is held fixed.
  - For deep RL distinguish online and target networks, replay buffer, bootstrap target, exploration behaviour and evaluation policy.
  - No claims of convergence, optimality, unbiasedness or stability without the deciding assumptions.
  - Recompute every numeric example, probability, expectation, value update and important tensor shape.
- **Sources:** traceable by source page or slide number. External sources only to correct or verify a claim, cited specifically.
- **Storyboard:** a section map (type, function, input, output, contribution to the central problem, strand title slide code) plus one entry per slide with its reason to exist, the need it fills, links to the previous and next slide, the objective it supports, and a decision (`giữ | sửa | gộp | tách | thêm | bỏ`) with a reason. Strand title slides get an entry whose position reads "điểm vào mạch N". Each concept cluster records the slide IDs per step, what passes from example to formula, merged or `không áp dụng` steps, and timing toward 120 minutes.

## Materials: lecture notes, exercises, practice notebooks

- **Viewer contract:** `material-viewer.html?doc=materials/lec-NN/{lecture-note,exercises}.md&deck=lecture-NN-<ten-bai>.html`, both naming the same lecture. Pipeline: protect maths → Marked → DOMPurify → restore maths → KaTeX. No build step.
- **Blocks:** `::: definition|theorem|proposition|lemma|corollary|remark|algorithm|example|application|derivation|proof|exercise|hint|solution Optional title`, closed by `:::`, not nested. A title replaces the default label. `proof`, `hint`, `solution` are collapsed by default. The list lives only in `DIRECTIVE_LABELS` in `material-viewer.js`.
- **Lecture note = self-contained textbook chapter** (`AGENTS.md` §"Tiêu chuẩn giáo trình cho ghi chú bài giảng", binding except where `NGUYEN-TAC-HOC-PHAN.md` §6 supersedes it). The deck is the summary of the note, not the reverse; on conflict during a deck build, log a proposed note change for the author and change the note only with the author's approval (`NGUYEN-TAC-TRANG-CHIEU.md`, NT3). Reading test: a prepared student reads it top to bottom without the deck and understands every sentence where it stands.
  - Content rules: `NGUYEN-TAC-GHI-CHU.md` (GC1–GC30, revised 2026-12-19) and `NGUYEN-TAC-HOC-PHAN.md` §1 (GC-RL-1–19) are authoritative. In short: problem before tool; formulas wrapped in prose; every symbol named at first appearance; steps justified at the level of GC8; core concepts (two to four per chapter) get the GC18 components, with example and non-example (GC9) next to the statement, before or after (GC10); confusions only when sourced (GC11); no fixed sentence or label after every result (GC28); section endings of one or two sentences naming a concrete limit, no "Kết mục" labels (GC15); one "**Câu hỏi tự kiểm tra.**" block with collapsed answers per `##` section (GC27); in-body citations only for copied figures, data and unproved results (GC25); no "xem trang chiếu"; full sentences; figures read in text.
  - Length (GC30, GC-RL-4; author chose E1 = A on 2026-12-20): new or rebuilt notes target 9 500–13 000 and cap 16 000 words in the `prose` column (GC30's 12 000–16 000 / 20 000 `wc -w`); under 7 500 needs a logged reason, over 16 000 a reason and the author's approval. Published notes keep 8 000–30 000 `prose` until a logged revision; Bài 10 keeps its own cap (GC-RL-18, GC-RL-19).
  - Self-contained examples, situations and exercises: restate the data inside the block.
  - Numbered environments: one counter for Định nghĩa/Định lý/Mệnh đề/Bổ đề/Hệ quả/Nhận xét/Thuật toán (`Định lý 05.2`), separate counters for Ví dụ and Bài tập; label in the block title; theorems with "Giả thiết." and "Kết luận.", "Phạm vi." only as a positive condition, no "Điều kiện áp dụng." label (GC21, GC-RL-7); proofs in labelled steps, `aligned` one relation per line, ending with $\square$.
  - Linking paragraphs: concept–concept, result–result, algorithm–variant, **"Trong thực hành."** at most once per `##` section and only when the chapter's examples, exercises or notebook use it (GC14, GC-RL-9: what the objects are in an implementation, which assumptions hold or break with function approximation / off-policy data / non-Markov observations, what the result explains), applications back to theory, previous and next lecture.
  - Chapter structure (GC-RL-1): title; intro with one central question and three to five main objects (GC16); objectives; prerequisites (bold group name + numbers + restated statement) ending with "**Câu hỏi ôn nhanh.**"; notation table per GC7 and GC-RL-6 (one meaning per letter, reading conventions of at most three lines, correspondence to the textbook's notation once); no topic map in the note (user decision 2026-11-04, all notes from 2026-11-08: the four-group classification lives in `planning/lec-NN/outline.md`, section "Phân loại chủ đề"; the note keeps only the `note-topic-id` comments); numbered sections `## 1.` … matching strands (section 1 opens with the inherited result, the concrete problem, what the chapter builds, and a figure); application situations (≥ 2, one with a real violated assumption, one tied to the practice notebook when it exists, at most four labels; GC-RL-8); chapter summary of five to eight bullets with formulas and numbers, then end-of-chapter review questions with collapsed answers (GC-RL-3); exercises in three level subsections with hint and solution; references.
  - Consult the standard textbooks for how they motivate, order and interpret each concept and log the sections in `review-log.md`: Sutton & Barto (2018); Puterman (1994) and Bertsekas (2019) for MDPs and DP; Szepesvári (2010); Bertsekas & Tsitsiklis (1996) for function approximation; Goodfellow et al. (2016) for networks; the RL chapter of *Học máy thống kê* for voice and Vietnamese terms. Never translate or copy passages. Use `materials/_templates/lecture-note.md`.
  - Review checklist before publishing: GC26 (machine counts with `../.venv/bin/python ../tools/docs/note_checks.py <note.md>`, and the new-reader pass), then `AGENTS.md` §"Kiểm định ghi chú bài giảng" where not superseded.
- **Exercises (`exercises.md`):** the official assignment set in three levels (nhận biết; tính toán hoặc chứng minh; vận dụng vào bài toán Học tăng cường). Opening paragraph on the relation to the note; table `Mạch | Mở phần | Bài tập` linking to strand title slides (`#/N/1`); "Hướng dẫn và ký hiệu" restating shared data; per exercise a `### Bài tập NN.k. Title` header, a "Mức độ:" line, "Trùng trang chiếu" links to the question and solution slides when applicable, `exercise`/`hint`/`solution` blocks, solutions with "**Câu (a).**" stages and a "**Kiểm tra lại.**" naming common mistakes. One Bài tập counter shared with the note; never repeat the note's "Bài tập củng cố". Use `materials/_templates/exercises.md`. Produced in Stage III of `prompt_lecture_note_deck.md` when the user asks.
- **Practice notebooks (user requirements from 2026-10-03):** `thuc-hanh-<chu-de>.ipynb` only when the user asks; continues the lecture: build environment → evaluation over many episodes (shared seeds; mean, sd, SE; paired comparison) → the lecture's algorithms, each with a hand-computed step checked by `assert` before the full run → evaluation in the real environment → open-ended extensions. Standalone (`%pip install -q …` in the first cell, runs on local Jupyter and Colab, tested in an empty venv — a throwaway one, not the workspace `.venv`). Markdown cell before each main code cell using the note's notation with a symbol → variable map and array shapes; comments in code. Visualise reference and learned policies with a light `<canvas>` player drawn from state arrays, plus static plots and a frame strip. No `assert` against package-version-dependent numbers. Publish every preliminary experiment used to pick a configuration. Review: author → three read-only reviews (RL/maths; student view + standalone test; pedagogy + `no-ai-slop` Detect) → fix → recheck → final check; log in `review-log.md`.
- **Sync:** when a deck changes notation, assumptions, examples or concept order, review the note, exercises and notebook too.

## Sub-agents (course settings)

The policy in `../CLAUDE.md` applies (sub-agents: standing user instruction 2026-10-07, given for `../math-4-AI` and adopted here; master: 2026-10-22; matches `AGENTS.md` §"Điều phối mô hình trong dự án"):

- **Effort:** per role, as in `../CLAUDE.md` **Effort by role**.
- The lecture-note writer and the deck writer never run together.
- **Checks the master runs on written files:** visual check, viewer check, `git diff --check`.
- **Review scope:** for a local change give the reviewer the changed part, two slides either side and the section map when flow is involved. Math reviews keep the cluster's notation, assumptions, examples and sources. If a review fails for size, split it and retry with the same model. The storyline reviewer also states `vai trò trong mạch`, `kết nối vào` and `kết nối ra`.

| Stage | Role(s) | Writes files? |
|---|---|---|
| Plan | Planning agent: goals, scope, theoretical frame, concept list and journeys, task split, risks | No |
| Source analysis | Source-to-target slide map with decisions, figure inventory, gaps and inconsistencies | No |
| Draft | Authoring agent: outline, storyboard, deck, SVGs, notes; `no-ai-slop` Edit + `eval.md`; `quill` continuity check | Yes |
| Storyboard gate | Every slide's reason to exist, six-step journeys, section functions, strand title slides, 120-min timing | No |
| Review | Five independent roles on one frozen draft: student (also measures density), RL expert, math/algorithm accuracy, academic/pedagogical critique (also `no-ai-slop` Detect), linking and storyline | No |
| Revise | One editor merges the reports, fixes HTML, SVG, outline, storyboard and notes in sequence, records rejected suggestions | Yes |
| Recheck | Math on changed content. Storyline on changed slides, ±2 neighbours and section boundaries; the whole deck if the opening, conclusion or thesis changed | No |
| Final check | Opus 5.5 verifier: technical, density count, strand titles, visual, planning sync, materials consistency, index, git; the master reviews the evidence and signs off | — |

## Visual verification (course notes)

For a new deck visit every horizontal and vertical slide; check every strand title slide at both sizes and that its number matches `#/N`. For lecture notes and exercises, open the viewer URL and check that the Markdown renders, every `:::` block is recognised, KaTeX has no errors, and nothing loads from the network.

## Lecture notes workflow (`prompt_lecture_note_deck.md`)

- Stage I produces `2627-1/materials/lec-NN/lecture-note.md` and must pass review, commit and push before Stage II edits the deck. Stage III (optional, on request) produces `exercises.md` after the deck is committed.
- Each topic has a unique `note-topic-id`; decks map back with `data-slide-id`. Notes follow the same six-step concept journey at textbook depth.
- The topic classification has four groups: `cốt lõi`, `cầu nối`, `bổ sung`, `đọc thêm`. It lives in `outline.md` ("Phân loại chủ đề"), never as a section of the lecture note. Add bridge or supplementary items only for a named gap with a specific source.

## Git (course settings)

- **Standing permission:** the user allows commit **and push** after each substantial, checked milestone without asking again (user, 2026-11-12). This covers decks, lecture notes, exercises, infrastructure and `AGENTS.md`/`CLAUDE.md`; within the `prompt_lecture_note_deck.md` workflow, a milestone is a passed stage gate.
- **Commit scope:** for a deck: the deck HTML, `img/lec-NN/`, `planning/lec-NN/`, the related `index.html` entry, and shared files that truly had to change. Never mix two lectures in one commit.
- **Commit messages:** `feat(materials-NN)` / `fix(materials-NN)` for lecture notes, exercises and notebooks; `feat(lecture-NN)` / `fix(lecture-NN)` for decks; `docs:` for `AGENTS.md`, `CLAUDE.md`, workflow files, templates and viewer infrastructure.

## Done means

- The deck keeps the source's main ideas and flow; every deviation is logged.
- Every blocking and serious finding from the five reviews is resolved and logged.
- `outline.md`, `storyboard.md` and `review-log.md` in `planning/lec-NN/` match the current deck, including `data-slide-id`s and strand title slides.
- No slide exceeds the density caps without a storyboard exception; all figures are SVG or have an approved raster exception.
- The browser check passed at both sizes; no broken resources.
- `no-ai-slop` scope and self-check result are recorded in `review-log.md`.
- Materials of the lecture (note, exercises, notebook, if any) are consistent with the deck and pass their own checks.
- `index.html` is updated for completed lectures only, with four resource groups and no links to planning files.

The handoff lists: deck file and local URL, source file, redrawn figures and raster exceptions, checks run, intended deviations, remaining limits, and (when committed) commit hash and push verification.
