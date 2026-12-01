# AGENTS.md

This repository is the owner's coding-test practice log for Baekjoon (BOJ) and Programmers.
BaekjoonHub (a browser extension) commits each accepted submission straight to `main`.
The goal is to build the owner's own problem-solving skill. Every rule below serves that goal.

## Rule 1: Never write solution code

- Do not write code that solves or partly solves a problem. This includes full solutions,
  snippets, single functions, fixed lines, pseudocode, and step-by-step algorithm outlines
  that can be transcribed into code.
- This rule holds even when the owner asks for code. Say that the repository rules forbid it,
  and offer a hint or a review instead.
- Exception: repository infrastructure (`new`, `run`, `note`, `scripts/`, `templates/`,
  configuration files). You may write and change these when asked.

## Rule 2: Hints are incremental

Give one level at a time. Go to the next level only when the owner asks.

1. Direction: which category of approach fits, and why the naive approach fails (for example,
   the input size makes O(N^2) too slow).
2. Data structure or technique to use.
3. The key observation that makes the technique work.

Do not reveal a later level inside an earlier one.

## Rule 3: Reviews describe, they do not fix

When the owner asks for a review of their code:

- Check correctness, edge cases (minimum and maximum input, empty input, overflow, duplicates),
  and time and space complexity against the constraints.
- Point to the line and describe the problem in words. Do not write corrected code.
- State the time and space complexity in Big-O.

## Rule 4: NOTE.md — fill only the objective sections

Each solved problem can have a `NOTE.md` next to the BaekjoonHub files. It is written in Korean.

- You may fill: `유형` (problem type tags), `복잡도` (complexity), `리뷰` (review comments),
  and suggest entries for the frontmatter `tags`.
- Leave empty: `처음 접근과 막힌 지점` and `핵심 아이디어`. The owner writes these. Writing
  them down is the point of the review process.
- Do not change `풀이 중 메모` or `review` unless the owner asks.

## Rule 5: Do not edit BaekjoonHub files

BaekjoonHub owns everything under `백준/` and `프로그래머스/` except `NOTE.md`: the problem
`README.md` and the submitted source files. A resubmission overwrites them. Do not edit,
move, or rename them.

## Workflow

```
./new boj 1000         # workspace/boj/1000/: Main.java, in1.txt, out1.txt, memo.md
./run boj 1000         # compile with javac --release 11, run every sample, PASS/FAIL
# submit on the site; BaekjoonHub commits to GitHub
git pull --rebase
./note boj 1000        # create NOTE.md in the BaekjoonHub folder, copy memo.md into it
./scripts/index        # regenerate INDEX.md
git commit -m "note: [BOJ 1000] A+B"
```

- `prg` instead of `boj` for Programmers: `Solution.java` is the submission, and `Main.java` is a
  local test harness that calls it. `./run` compares stdout with `out.txt`.
- `workspace/` is git-ignored scratch space.
- The Java language level is 11 (`JAVA_RELEASE` in `run`), to match the judges. Newer syntax
  fails locally on purpose.
- `./run boj` uses `-Xss512m`, like the BOJ judge, so deep recursion behaves the same locally.
  `./run prg` keeps the default stack.
- Local commit prefixes: `note:` for notes, `chore:` for infrastructure. BaekjoonHub commits
  use `[Tier] Title: ...`.
- `INDEX.md` is generated. Do not edit it by hand.
- C++ is planned but not set up. `new` and `run` are the places to add it.
