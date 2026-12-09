# Mark, Cut, Show: how the three practices work together

8 December 2026 · James Gilbert

Mark, Cut, Show is a lightweight method for building things, with or without AI. Every decision that matters is backed by evidence and written down, and the proof needed grows with the harm a failure could do.

Version 0.1, draft. Covers Mark It Out, Cut to the Line and Show Your Working (SYW).

## 1. The core rule

**Claim → Evidence → Decision → Record**

1. **Claim:** say what you believe, in words that could turn out to be wrong.
2. **Evidence:** show something checkable.
3. **Decision:** a named person accepts it, rejects it or sends it back.
4. **Record:** write down all three, with the date.

A claim without evidence is a guess, and it's recorded as one. A decision without a record has to be made again.

| Practice | Claim | Evidence | Decision | Record |
| --- | --- | --- | --- | --- |
| **Mark It Out** | This is a business project | A named customer who would pay | Build | Project record |
| **Cut to the Line** | The robot stops within 10 cm | 20 runs, 20 stops | Accept | Engineering plan |
| **Show Your Working** | This AI output is safe to use here | The checks it passed | Approve for use | SYW record |

## 2. The three practices

| | Mark It Out | Cut to the Line | Show Your Working |
| --- | --- | --- | --- |
| **Asks** | Should we build it, and as what? | How do we build it, and does it work? | How was AI used, and who signed it off? |
| **Trade** | Systems architecture | Systems engineering | AI assurance |
| **Starts when** | An idea is about to become a build | The verdict is "build" | AI is first used on the project |
| **Ends when** | The verdict is signed | The system is retired | AI is no longer used on it |

The first two run in order. SYW runs alongside both, and a project that uses no AI skips it.

## 3. How they connect

1. **Mark.** Sort the project, grade it C0 to C3, set its limits and sign a verdict.
2. **Cut.** Carry the type and class across. Plan, build, prove and look after it.
3. **Show.** Whenever AI is used in either, record what went in, what came out, what checked it and who approved it.

**Going back is normal:**

| If | Go back to |
| --- | --- |
| The purpose, users or type change | Mark It Out |
| The consequence class goes up | Mark It Out, then redo the proof |
| A test fails | The failing stage in Cut to the Line |
| AI output turns out to be wrong | The SYW record, then whatever relied on it |
| The stop point arrives | Mark It Out, for a new verdict |

## 4. Shared rules

- **One class per project.** Mark It Out sets C0 to C3, and the other two use it. A single use of AI can be graded higher, never lower.
- **Proof grows with harm.** Light touch for C0, everything for C3.
- **A person decides.** AI can draft and pick holes. It can't sign.
- **Fail loud.** A check that can't run has failed.
- **Never rewrite the record.** Corrections are new entries.
- **Write it once.** If one practice has recorded something, the others point to it.
- **If two practices disagree, stop.** Fix the documents before carrying on.

## 5. Limits and status

**It does not claim** that a decision was right, only that anyone can see how it was made.

**It isn't independent proof.** When one person builds, tests and signs, the record shows care, not a second opinion.

**The parts aren't new.** Safety cases already link claims to evidence, and architecture decision records already log choices. This method joins those ideas in a form one person can use.

**It hasn't been tested yet.** It becomes version 1.0 when one real project has gone through all three practices and the problems found have been fixed.
