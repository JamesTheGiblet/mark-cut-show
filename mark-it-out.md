# Mark It Out: a working practice for systems architecture

8 December 2026 · James Gilbert

Mark out before you cut. Before a system is built, decide what kind of project it is, write the documents that kind needs, and sign it off.

Version 0.2, draft. Companion to Show Your Working (SYW).

## 1. Purpose and scope

This practice settles four things before building starts:

- What kind of project this is
- How carefully it needs doing
- Which documents must support it
- What it may cost, who will use it and who owns it

It applies to any system: software, hardware, robotics or a mix. It starts when an idea is about to become a build.

**It does not claim** that a design is right, that a business will make money, or that a portfolio piece will win work. It shows that the decision was made on purpose, and why.

SYW covers how AI was used. Mark It Out covers what is being built. A project that uses AI follows both.

## 2. Principles

| ID | Principle | Rule |
| --- | --- | --- |
| M1 | **Decide before you build** | No build work starts until the project has a type and a signed record. |
| M2 | **One type at a time** | A project is personal, portfolio or business. If it could be two, use the one the evidence supports today. |
| M3 | **Evidence, not hope** | "Could sell one day" is not a business. A type must be backed by something checkable. |
| M4 | **Why, why, why** | Every feature must say why it's wanted, why it matters and why the project can't do without it. |
| M5 | **Effort follows consequence** | The worse a failure would be, the more it's checked, whatever the type. |
| M6 | **Only useful documents** | Every document has a named reader and a job. If it has neither, don't write it. |
| M7 | **Parking is allowed** | A parked project is a decision, not a failure. Record why, and what would restart it. |

## 3. The procedure

1. **Describe.** Say what it is, who it's for and what problem goes away, in three sentences or fewer.
2. **Sort.** Give it a type (section 4) and write down the evidence.
3. **Grade.** Ask what happens if it fails, and give it a consequence class from SYW:
    - **C0, cosmetic:** nobody is affected
    - **C1, material:** time or work is lost
    - **C2, significant:** money, private data or someone else's work is affected
    - **C3, safety-critical:** someone could be hurt
4. **Document.** Write the documents for that type and class (section 5), and set the limits (section 6).
5. **Decide.** A named person signs one of four verdicts: build, change, park or stop.

If a step can't be answered, stop there. Don't guess and carry on.

## 4. Project types

Ask these in order. The first yes sets the type.

1. **Can you name someone who would pay for it, and show evidence?** It's a **business** project.
2. **Can you name who it needs to convince, and can they open it without you?** It's a **portfolio** piece.
3. **Neither?** It's a **personal** project.

A personal project then gets one kind:

| Kind | It exists to | It's done when |
| --- | --- | --- |
| **Tool** | Do a job for you | You use it without thinking about it |
| **Experiment** | Answer a question | The question is answered, either way |
| **Learning** | Build a skill | You can do it again without help |
| **Creative** | Be a game, story or piece of art | Someone can play, read or see it |

## 5. Supporting documents

The type sets the documents. The consequence class can add more.

| Document | What it must say | Personal | Portfolio | Business |
| --- | --- | --- | --- | --- |
| **Project record** | Type, class, verdict and sign-off | Yes | Yes | Yes |
| **Brief** | Purpose, what "done" means, what it won't do | Yes | Yes | Yes |
| **README** | What it is, how to run it, known limits | Yes | Yes | Yes |
| **Architecture overview** | The parts, how they connect, what they depend on | If C2 or C3 | Yes | Yes |
| **Decision records** | What was chosen, what was rejected and why | If C2 or C3 | Yes | Yes |
| **Test evidence** | What was tested, the result, what wasn't tested | If C2 or C3 | Yes | Yes |
| **Case study** | The problem, the approach, the result, what you'd change | No | Yes | No |
| **Customer evidence** | Who would pay, how much, how you know | No | No | Yes |
| **Costs and pricing** | Cost to build and run, the price, what's left | No | No | Yes |
| **Risks and legal** | Liability, data protection and insurance | No | No | Yes |
| **Support plan** | Who fixes it, how fast, what happens if you stop | No | No | Yes |

**Any C3 project, whatever its type,** also needs a safety case: what could hurt someone, what prevents it, and proof that it works. It stays on the bench, away from other people, until it's been redesigned to C2 or lower.

**Any project that uses AI** also needs its SYW record.

## 6. Limits, users and ownership

Set these before the verdict is signed, whatever the type.

**Time and money**

- How many hours and how much money may it use?
- What's the stop point? Give a date and a result, such as "moving by 1 March, or it's parked".
- What gets less time because of it?

**Users**

- Who will use it, and what will they be doing at the time?
- What must they be able to do without help?

**Ownership**

- Was it made on your own time, with your own kit and no employer's material? If not, stop until that's settled.
- Whose code, parts, models or data does it use, and do their licences allow it?
- If it's going public, what licence does it carry?

## 7. Changing type, sign-off and review

**Changing type.** New evidence is the only reason to change. Repeat section 3, write any missing documents, then add a dated entry to the record. Never edit the old one.

**Sign-off.** The owner signs C0, C1 and C2. C3 can be signed for bench work only (section 5).

**Review.** Check the record again when:

- The purpose, users or design change
- Something fails
- A parked project restarts
- Six months have passed on an active build
- The stop point arrives

## 8. Project record

Copy this form for each project.

| Field | Entry |
| --- | --- |
| Project | |
| What it is and who it's for | |
| Type (personal, portfolio, business) | |
| Kind, if personal (tool, experiment, learning, creative) | |
| Evidence for that type | |
| Consequence class (C0–C3) and why | |
| Uses AI? (if yes, SYW reference) | |
| Documents needed | |
| Hours, budget and stop point | |
| What users must be able to do without help | |
| Ownership and licences checked | |
| Verdict (build, change, park, stop) | |
| If parked, what would restart it | |
| Signed by and date | |
| Next review | |
