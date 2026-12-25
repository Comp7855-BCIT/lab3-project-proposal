# Lab 3 — Project Proposal & Scoping

_Printable original: `Lab-03-Project-Proposal-and-Scoping.pdf`. Templates:
`Proposal-Template.md` (and `.docx`), `Problem-Definition-Matrix.md` (and
`.xlsx`)._

## Objective

In this lab, you will select a distributed system project idea for the term and
define its scope using rigorous requirement engineering techniques.

You are acting as system architects today. You will move from vague ideas to a
concrete plan (the blueprint) before writing code.

## Tools Required

1. **Collaborative whiteboard:** FigJam, Miro, Excalidraw, or a physical
   whiteboard — for brainstorming and high-level diagramming.
2. **Selection matrix:** `Problem-Definition-Matrix.md` (or the `.xlsx` file)
   — for scoring your ideas objectively.
3. **Proposal template:** `Proposal-Template.md` (or the `.docx` file) — for
   submitting your work.

---

## Phase A — Ideation (6 Marks)

### Part 1: Brainstorming (Time-boxed, ~15 minutes)

1. Open your collaborative whiteboard.
2. Set a timer and generate as many ideas as possible for a **distributed
   system**.
   - Constraint checklist:
     - Does it involve networking (client/server)?
     - Is it software-focused (no hardware building)?
     - Can it be simulated?
3. Take a screenshot or photo of the result.

### Part 2: Selection (The Matrix)

1. Open the provided Problem Definition Matrix.
2. Select your top 3 ideas from the brainstorming session.
3. Enter them into the matrix and rate each criterion from 1 (low) to 5 (high).
4. The idea with the highest total score is your winner.
5. **Discussion:** if the winner scores low on familiarity or feasibility,
   discuss simplifying the scope so you can finish it in five weeks.
6. Take a screenshot of the filled-out matrix.

### Part 3: Organization (The Product Owner)

1. Designate one team member as the **Product Owner (PO)**.
2. **Role:** the PO is the "driver" and makes the final call on which features
   are must-haves versus nice-to-haves.
   - You can rotate this role later, but for this proposal one person must sign
     off.

---

## Phase B — The Proposal (9 Marks)

### Part 1: Product Vision

Formulate a clear vision statement using Geoffrey Moore's template:

| Element | Prompt |
|---|---|
| **FOR** | Target customer |
| **WHO** | Statement of the need |
| **THE** | Product name |
| **IS A** | Product category |
| **THAT** | Key benefit / value proposition |
| **UNLIKE** | Competitor / alternative |
| **OUR PRODUCT** | Primary differentiation |

### Part 2: Epics (System Modules)

You are defining the MVP. Do **not** list small UI features; list system
modules.

- **Step 1 — Feature dump and MoSCoW:**
  - Brainstorm all features required for your vision.
  - Categorize them into **Must Have**, **Should Have**, **Could Have**, and
    **Won't Have**.
  - Record this list in your proposal.
- **Step 2 — Define 3–5 epics:**
  - Group your Must Have features into high-level epics. In a distributed
    system, epics often map to technical responsibilities.
  - Examples: Authentication Service, Messaging Core, Data Persistence.
  - Write each epic in the format:
    _As a [role], I want [module], so that [benefit]._
  - Record this in your proposal.

---

## Deliverable and Submission

Submit the completed proposal as a **PDF** in the Lab 3 dropbox by the end of
Week 3. Include:

1. A link to and image/screenshot of your brainstorm whiteboard, with the top 3
   ideas highlighted.
2. A screenshot of the filled-in Problem Definition Matrix showing how you
   scored the top 3 ideas.
3. The name of your Product Owner and why you chose them.
4. Your product vision using the template above.
5. Your MoSCoW feature list and 3–5 high-level epics.
