# Cut to the Line: a working practice for systems engineering

8 December 2026 · James Gilbert

Mark It Out draws the line. This practice cuts to it: say what will be built, how, why that way and why with those tools, then prove it.

Version 0.2, draft. Companion to Mark It Out and Show Your Working (SYW).

## 1. Purpose and scope

Every build must answer four questions in writing before work starts:

- **What** will we do?
- **How** will we do it?
- **Why** do it that way?
- **Why** use those tools?

This practice starts when a project has a signed "build" verdict from Mark It Out. Its type and consequence class (C0–C3) carry over.

| Practice | Covers |
| --- | --- |
| Mark It Out | What kind of project it is, and whether to build it |
| Cut to the Line | How it's built, proved and looked after |
| Show Your Working | How AI was used along the way |

**It does not claim** that a system can't fail. It shows what was tested, what wasn't and who accepted the result.

## 2. Principles

| ID | Principle | Rule |
| --- | --- | --- |
| E1 | **If it can't be tested, it isn't a requirement** | Rewrite it until a test could fail it. |
| E2 | **Get it moving first** | Build the smallest version that works, then add one thing at a time. |
| E3 | **Join as you go** | Connect each part when it's built. Never finish everything and plumb it in at the end. |
| E4 | **Every choice has a loser** | Record at least one rejected option and why it lost. |
| E5 | **Lean dependencies** | Each one must earn its place and have a way out. |
| E6 | **Fail loud** | A check that can't run has failed. It never skips and reports success. |
| E7 | **Never overwrite** | Version and archive. Fix a frozen module by adding a layer. |
| E8 | **Prove it somewhere clean** | "Works on my machine" isn't proof. A fresh install is. |

## 3. What we will do

Turn the brief into numbered requirements. Each needs a reason and a test.

| ID | The system must | Because | Proved by |
| --- | --- | --- | --- |
| R1 (example) | Stop within 10 cm of an obstacle | It will run near people and pets | 20 runs at a wall, 20 stops |
| R2 (example) | Keep its log if power is lost | The log is the evidence | Pull the power mid-write, then read the log |

Cover all six kinds:

- **Function:** what it does
- **Limits:** size, speed, power, cost
- **Connections:** what it plugs into, and what passes between them
- **Failure:** what it does when something breaks
- **Users:** what they must be able to do without help
- **Security:** who could misuse it, where keys and passwords live, what data it holds

Anything without a reason comes out. Good ideas that arrive later go on a list for the next version.

## 4. How we will do it, and why that way

Work in this order. Each stage ends with something to show.

| Stage | What we do | Why here | Done when |
| --- | --- | --- | --- |
| **1. Spec** | Write the requirements and split the work into phases | Changing a sentence is cheaper than changing a build | A second AI has tried to break it |
| **2. Test plan** | Write the tests | Tests written afterwards tend to match what was built, not what was wanted | Every requirement has a test |
| **3. Build** | Build one phase | A small step shows which change caused a fault | The phase runs |
| **4. Join** | Connect it to what already works | Faults gather where parts meet | The old tests still pass |
| **5. Prove** | Run the tests, try to break or misuse it, then watch an intended user try it | Passing shows it can work, attacking shows how it fails, and using it shows what's confusing | Results are recorded, including failures |
| **6. Lock** | Version, archive, update the changelog | The next phase needs a known-good point to return to | It runs from a fresh install |

Repeat stages 3 to 6 for each phase. Don't start a phase while the last one is failing.

If a build needs a different order, change it and record why in the plan.

## 5. Why these tools

The job picks the tool. Ask five questions before using one:

1. What requirement does it meet?
2. What's the simplest thing that would also work?
3. Can it be used offline, and still be used if its maker disappears?
4. Can it be tested and repaired here?
5. How would we swap it out?

**The standard bench.** Use these by default. Using something else is fine if the plan says why.

| Job | Tool | Why | Use something else when |
| --- | --- | --- | --- |
| General code | Python, standard library first | Runs on the phone, PC and server with little to install | Timing is tight, or it runs on a microcontroller |
| Web pages and tools | Single-file HTML, or Node.js | Single-file HTML opens on any device, with no install | Several people need to share data |
| Storing data | SQLite | One file, no server, easy to back up | Many machines write at once |
| Robots and devices | ESP32 family | Cheap, wireless built in, and one family means skills carry over | It needs vision or heavy processing |
| Parts and enclosures | Blender and the Ender 3 V2 | Already owned, so a redesign costs hours rather than money | Parts need tight tolerances or carry a safety load |
| Writing code | VS Code at the desk, Termux on the phone | The same files can be worked on anywhere | — |
| Versions | Git and GitHub, with a Good / Bad / Ugly changelog | Every change can be traced and undone | The work can't leave the building |
| Declaring rules | sc capsules | Readable by people and machines, and signed | A plain config file would do |
| Breaking it | the-saboteur | Faults are injected on purpose, the same way each time | The fault is physical, so test by hand |
| Checking the record | canon-verify | Checks records without trusting whoever wrote them | There's no signed record |
| Drafting and review | AI: one to write, a second to pick holes | Fast, and a second opinion catches more | It's the final check. That's a test or a person |

Capsules, the-saboteur and canon-verify are for work that needs proof. A C0 personal project can skip them.

## 6. Sign-off, changes and faults

**How much proof.** The consequence class sets the minimum. Each class includes the one before.

| Class | Proof needed |
| --- | --- |
| **C0, cosmetic** | It runs |
| **C1, material** | Every requirement tested |
| **C2, significant** | Faults injected, security tested, fresh install |
| **C3, safety-critical** | Safety case written, and bench use only until it's redesigned to C2 or lower |

**Changes.** If a requirement changes, update its test first, then the build. If the purpose changes, go back to Mark It Out.

**Faults.** Record what happened, find the cause, fix it, then add a test that would have caught it. If it could hurt someone, stop using the system first.

## 7. Aftercare

A build isn't finished when it works. Before it goes into use, decide:

- **Watch:** how will you know it's failed, including if it fails silently?
- **Back up:** what would be lost, where is the copy, and has restoring it been tested?
- **Maintain:** what wears out, expires or needs updating, and when is it next inspected?
- **Retire:** what ends its life, and what happens to its data, keys and parts?

At each inspection, rerun the tests and record the result. A C0 project can skip this section.

## 8. Engineering plan

Copy this form for each build.

| Field | Entry |
| --- | --- |
| Project and version | |
| Mark It Out type and class | |
| **What:** requirements, each with a test | |
| What it won't do | |
| **How:** phases, smallest working version first | |
| **Why that way:** options rejected and why | |
| **Tools:** what's used and why | |
| Anything off the standard bench, and why | |
| What could fail, and what happens then | |
| Security: misuse, keys and data | |
| Test results | |
| User test: who tried it, and what happened | |
| Not tested, and known limits | |
| Aftercare: watch, back up, maintain, retire | |
| Signed by and date | |
