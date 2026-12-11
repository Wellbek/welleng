---
name: homework
description: "Solve a graded assignment end to end: solve freely, rewrite in the course's own methods and notation, compare the two, grade with fresh subagents and revise. Use for /welleng:homework, problem sheets, exercise sets and take-home exams."
disable-model-invocation: true
---

# Homework

Open a todo list with one entry per phase: read, solve, rewrite, compare, grade, revise, hand back.
The arguments may name the number of graders, the course material and the output format.
Default to two graders, the lecture material in the working folder and the format of the student's earlier submissions.

## Phase A: Read

1. Read the whole sheet, including the points per part, the due date and the submission rules.
   Render any formula that text extraction garbles, and read it from the image.
2. Read the course folder's instruction files and the student's earlier submissions and grading feedback.
   Earlier work sets the format, the macros and the tone.
3. List what each part asks for, so no requested item is missed.
   Restate a part to yourself until it has only one reading.
   When two readings remain, pick the one the course material supports and note it.

## Phase B: Solve freely

Solve every part with whatever method is fastest and surest, with no constraint on style.
Check every number with a script, never by eye.
Keep the answers, and the method each one used, as the baseline in a scratch file.

## Phase C: Rewrite in the lecture's terms

Skip this phase when no lecture material is given, and say so.

1. Extract the relevant lectures to text and read them in full before rewriting.
   Note each definition, proposition, algorithm, worked example and exercise, with the slide or page number printed on it.
2. Rewrite each part with the lecture's method, notation, symbols and names.
   Replace any method the lectures do not teach, even when it is shorter.
3. Cite a lecture result only where a theorem is actually used, by lecture and printed slide or proposition number.
   Leave plain definitions and arithmetic uncited.
4. Write it as a strong student would.
   Show the working the question asks for and stop.
   Leave out wrap-up remarks, extra checks nobody asked for, explanations of the citation scheme and uniform italic labels.
   Use plain tables.
5. Build the output and look at every page.
   Keep each heading with its content and fix any overflow.

## Phase D: Compare

Put the baseline and the rewrite side by side, one row per part: baseline method and result, lecture method and result, and whether they agree.
A disagreement is a bug in one of the two.
Find it before grading.

## Phase E: Grade

Spawn the graders in one message as fresh `welleng:worker` subagents on the `verification` role from `../mode/roles.md`.
Each gets the paths of the sheet, the solution, its source and the lectures, and the instruction to edit nothing.
Each grader:

- derives every answer from the sheet before reading the solution's answer for that part, with scripts for the arithmetic;
- gives points per part out of the sheet's points, and the total;
- scores lecture adherence from 0 to 10, checking every citation against the slide it names;
- scores how human it reads from 0 to 10, listing the concrete tells;
- mentions submission rules the solution breaks, such as a handwritten-only rule, without deducting for them;
- returns a ranked list of fixes with locations.

Do not edit the solution while a grader is still reading it.

## Phase F: Revise

1. Judge every finding on its merits and apply the ones that hold.
   When graders conflict, choose one rule and apply it to the whole document.
2. A correctness finding needs proof by your own recomputation before you change an answer.
3. Rebuild, look at every page again, then spawn one fresh grader on the final version.
   The scores you report must come from the version you hand back.

## Hand back

Commit and push the sheet and the solution when the user's instructions ask for it.

**Reply:** the three scores from the final grader, with the earlier rounds for comparison, what the rewrite changed against the baseline, what remains, and any submission rule the user must still meet by hand.
