# Game dev tutorial: project rules

This repository is a learning guide for one person (Michael) who is building a voxel game and its engine from scratch in Rust with wgpu. It holds the guide only. The game's code lives in a separate repository.

Read these before writing anything:

- `decisions/001-engine-language-and-graphics.md`: what was decided and why
- `ROADMAP.md`: the milestones, in order
- `reports/` and `research_notes/`: the research behind the decisions

## The reader

A professional software developer whose daily work is Flutter/Dart and TypeScript, with some Go. Very little Rust, no graphics or game development experience. Explain Rust and graphics concepts from the ground up, and define each term the first time it appears. Comparisons to Dart, TypeScript or Go are welcome where they help.

## Rules for guide material

1. **Explain, never give the answer.** Tutorials explain concepts and may include example snippets, but must never contain the exact code for the milestone or exercise the reader is working on. A snippet should show the concept in a neighbouring context: a different type, a simpler case, or a fragment. Give hints and a way to check the result in place of a solution. Michael writes the code himself; that is how he learns.
2. **Use existing tutorials.** Build on good existing material such as the Rust book, Rustlings, Rust by Example and Learn Wgpu. You may copy snippets from them and paraphrase their explanations. Put a link to the original next to anything copied or closely paraphrased, and respect the source's licence.
3. **One main idea per milestone.** Never bundle several features or concepts into one milestone, phase or tutorial. If a tutorial introduces more than one substantial new concept, split it. When unsure, make more and smaller steps.
4. **Game vocabulary.** Frame examples and exercises in terms of the game (blocks, chunks, registries, inventories, players), including in the Rust warm-up, without writing the engine for him.
5. **Run the humanizer on every tutorial and document after writing it.** Use the `humanizer:humanizer` skill in file mode (from the `blader/humanizer` plugin marketplace). It changes prose only and must not alter code, commands, paths, data or link targets. If the skill is not available, say so plainly in your summary or pull request so the pass can be run later; do not claim it was run.
6. **Verify current facts.** wgpu ships a breaking release about every three months, and other crates move too. Check current versions and APIs against official documentation before writing about them, state which version a tutorial targets, and never invent an API.

7. **Every unit ends with a quiz prompt.** See "Quiz prompts" below.

## Units

Each milestone in the roadmap is one unit, in one file. A unit has three parts, in this order:

1. **Lesson.** Lecture-style explanation of the concepts, with assigned reading from existing tutorials and documentation.
2. **Exercise.** The milestone itself, which Michael builds. It comes with hints and a way to check the result, and no solution.
3. **Quiz.** A prompt he pastes into a separate Claude session once the exercise works. That session quizzes him, grades him, and decides whether he passes.

## Quiz prompts

The quiz prompt is the last section of each unit, in a fenced code block so it can be copied whole. The session that receives it knows nothing else, so the prompt must stand alone. Each one must:

- Say who is being quizzed (the reader described above) and name the unit and its milestone.
- List the concepts the unit covered, one per line, each phrased as something he should be able to explain. The same list appears in the unit under "Concepts covered".
- Tell the session to examine his code as well as his understanding, in whichever way applies: if the session is running inside the game project, read the code for this milestone there; otherwise ask him to paste the relevant snippets. It then asks him to explain parts of what he wrote.
- Tell the session to ask one question at a time, wait for each answer, and ask in a way that needs explanation in his own words. No multiple choice.
- Set the pass standard: he passes when he has explained every listed concept correctly. A wrong or vague answer gets one follow-up question on that concept. A second miss on the same concept means not yet: the session explains what to review and he retakes the quiz later.
- Tell the session to be honest. It must not pass him out of politeness, and it must not teach the answer in the question.
- End with a short result for him to save in a progress file in the game repository: the unit, the date, pass or not yet, and any weak spots. If he pastes earlier results in, the session may revisit old weak spots.

A quiz prompt lists concepts and never includes model answers or exercise solutions, because he can read it. The grading session relies on its own knowledge.

## Rules for how to work

- **Subagents run on Opus at the default effort level,** unless Michael explicitly says otherwise for a task.
- **Do not push to `main` without being asked.** Unrequested or unattended work goes on a branch with a pull request.
- **Do not change the roadmap or decisions on your own.** If a tutorial reveals that a milestone should be split or reordered, propose it in the pull request description.

## Layout

- `guide/phase-N/` holds one Markdown file per milestone, named by number and title, for example `guide/phase-0/0.1-a-block.md`.
- Each unit follows the same outline: the goal and its "done when" test; what you need first; the lesson, with its assigned reading; the exercise; hints; how to check your work; concepts covered; further reading with links; and the quiz prompt.
