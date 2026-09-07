# VLSI Design Verification — 20-Week Placement Roadmap
**For:** 3rd-year B.E. ECE student → DV fresher-ready in 5 months
**Rule of thumb:** SystemVerilog + Verification + UVM > RTL design depth. Every week = Study → Code → Verify → Revise.

---

## 1. SKILL ROADMAP

### MUST LEARN
| Skill | Why it matters in DV |
|---|---|
| Digital Electronics | Every testbench models/checks digital behavior; interviews open with this |
| Verilog HDL | You verify RTL — you must be able to read/write it fluently |
| SystemVerilog | The verification language itself (OOP, randomization, coverage) |
| OOP for DV | UVM is 100% class-based; without OOP, UVM is unlearnable |
| Testbench architecture | Core DV skill — driver/monitor/scoreboard thinking |
| Constrained random verification | Industry-standard stimulus generation method |
| Functional coverage | Proves your tests actually exercised the design |
| SVA (Assertions) | Used everywhere for protocol/timing checking; heavily interviewed |
| Interfaces | How SV connects TB to DUT; used in every real testbench |
| Basic verification methodology | Understanding *why* UVM exists before learning UVM syntax |
| UVM | The #1 skill fresher DV job descriptions ask for |
| AMBA (APB/AHB/AXI) | Almost every DV project/interview uses one of these protocols |
| Linux | All EDA tools run on Linux; basic fluency expected day 1 |
| Git/GitHub | Needed for portfolio + real team workflows |
| C/Python scripting | Automation, scripting testbenches, some companies test this |
| RTL & simulation fundamentals | You must understand what you're verifying, and how sim works |

### IMPORTANT
- **Synthesizable vs behavioral code** — common interview trap question
- **Clocking blocks & synchronization** — used in real interfaces
- **UVM Register Abstraction Layer (RAL)** — increasingly asked, even conceptually, at fresher level
- **CDC (Clock Domain Crossing) basics** — frequently asked conceptually, not in depth
- **Verification plan / test plan writing** — shows you think like a verification engineer, not just a coder
- **Debugging waveforms (GTKWave/simulator)** — practical skill tested in many interviews/assignments
- **Formal verification (concept only)** — knowing what it is, not mastering it

### GOOD TO KNOW
- Low-power verification concepts (UPF) — mentioned only, not depth
- SystemC — awareness only
- Perl/scripting beyond Python — only if time remains
- Emulation/FPGA prototyping — awareness for interview conversation only

---

## 2. 20-WEEK ROADMAP

### MONTH 1 — Digital Fundamentals + Verilog (Weeks 1–4)

**Week 1 — Digital Logic Foundations**
1. Topics: Number systems, Boolean algebra, combinational logic, K-maps
2. Subtopics: Gates, MUX/DEMUX, encoder/decoder, adders
3. Exercises: Design/simplify 5 boolean expressions; build a 4-bit adder on paper
4. Coding target: Verilog for gates, MUX, encoder, decoder (5 modules)
5. Project/task: None yet — setup Icarus Verilog + GTKWave + VS Code
6. Interview prep: None yet (tool setup week)
7. Milestone: Simulate and view waveform for your first Verilog module

**Week 2 — Sequential Logic**
1. Topics: Latches, flip-flops, registers, counters, shift registers
2. Subtopics: Setup/hold time, clocking, synchronous vs asynchronous reset
3. Exercises: Truth tables for SR/D/JK flip-flops
4. Coding target: D-FF, counter (up/down), shift register (SIPO/PISO) in Verilog
5. Project/task: Simple 4-bit synchronous counter with testbench
6. Interview prep: Latch vs flip-flop, setup/hold time basics
7. Milestone: Simulate a counter and read its waveform confidently

**Week 3 — FSM + Verilog Constructs**
1. Topics: Moore/Mealy FSM, always blocks, blocking vs non-blocking
2. Subtopics: `always_comb`/`always_ff` (as an intro to SV style), case statements
3. Exercises: Design FSM for traffic light controller and sequence detector
4. Coding target: 2 FSMs (Moore + Mealy) with self-checking testbench
5. Project/task: Sequence detector (e.g., "1011") FSM + TB
6. Interview prep: Blocking vs non-blocking, race conditions
7. Milestone: Debug an FSM purely from waveform, no code review

**Week 4 — Verilog Testbenches + Simulation Fundamentals**
1. Topics: Verilog testbench basics, `$monitor`/`$display`, simulation flow
2. Subtopics: Synthesizable vs non-synthesizable constructs
3. Exercises: Write directed testbenches for Week 1–3 modules
4. Coding target: FIFO (basic, single clock) design + directed TB
5. Project/task: Mini-Project 1 — Synchronous FIFO (design + basic verification)
6. Interview prep: Synthesizable vs non-synthesizable, combinational vs sequential recap
7. Milestone: **End of Month 1 checkpoint** — comfortable writing & simulating basic Verilog RTL + TB

---

### MONTH 2 — SystemVerilog (Weeks 5–8)

**Week 5 — SV Data Types & Procedural Constructs**
1. Topics: logic, 2-state/4-state types, arrays, structs, enums
2. Subtopics: Dynamic arrays, associative arrays, queues
3. Exercises: Manipulate each array type (push/pop/sort/search)
4. Coding target: 5 small programs using queues/dynamic arrays/structs
5. Project/task: Rewrite Week-4 FIFO testbench using SV arrays/queues
6. Interview prep: SV data types overview
7. Milestone: Comfortable choosing the right SV data structure for a task

**Week 6 — OOP in SystemVerilog**
1. Topics: Classes, objects, constructors, inheritance, polymorphism
2. Subtopics: Virtual methods, `super`, static members, `$cast`
3. Exercises: Model a "Transaction" class hierarchy (base + derived packet types)
4. Coding target: Class-based packet generator with inheritance + polymorphism demo
5. Project/task: Transaction class for FIFO/APB (used later in TB)
6. Interview prep: OOP concepts — inheritance vs polymorphism, why OOP for DV
7. Milestone: Build and instantiate a 3-level class hierarchy correctly

**Week 7 — Randomization & Constraints**
1. Topics: `rand`/`randc`, constraint blocks, `randomize()`
2. Subtopics: Constraint solvers, in-line constraints, distribution (`dist`), soft constraints
3. Exercises: Randomize packet with weighted values, constrained address ranges
4. Coding target: Randomized transaction class with 3+ constraint blocks
5. Project/task: Constrained-random stimulus generator for FIFO transactions
6. Interview prep: Constrained random verification, `rand` vs `randc`
7. Milestone: Generate 100 legal randomized transactions with no constraint conflicts

**Week 8 — Interfaces, Processes & Inter-process Communication**
1. Topics: Interfaces, modports, clocking blocks, fork-join
2. Subtopics: Mailbox, semaphore, events
3. Exercises: Producer-consumer using mailbox; 2 concurrent processes syncing via event
4. Coding target: SV interface for FIFO with clocking block + modports
5. Project/task: Mini-Project 2 — SV-based testbench (interface-driven) for FIFO
6. Interview prep: Mailbox/semaphore/event use-cases, interfaces vs modules
7. Milestone: **End of Month 2 checkpoint** — write OOP-based, randomized, interface-driven SV testbenches

---

### MONTH 3 — Verification Concepts (Weeks 9–12)

**Week 9 — Testbench Architecture**
1. Topics: Layered TB architecture, generator, driver, monitor
2. Subtopics: Transaction-level modeling basics
3. Exercises: Diagram a layered TB for your FIFO before coding it
4. Coding target: Driver + Monitor classes for FIFO (class-based, non-UVM)
5. Project/task: Continue Mini-Project 2 → add driver/monitor
6. Interview prep: Why layered testbenches, components and their roles
7. Milestone: Driver drives DUT via interface; monitor observes and prints activity

**Week 10 — Scoreboard & Reference Model**
1. Topics: Scoreboards, reference models, self-checking testbenches
2. Subtopics: Comparing expected vs actual, error reporting
3. Exercises: Build reference model for FIFO in SV (mimic RTL behavior in software)
4. Coding target: Scoreboard comparing DUT output vs reference model
5. Project/task: Mini-Project 3 — Fully self-checking FIFO verification env (non-UVM)
6. Interview prep: Scoreboard architecture, reference model purpose
7. Milestone: Self-checking TB flags injected bugs automatically (test by forcing a bug in RTL)

**Week 11 — Functional Coverage & SVA**
1. Topics: Covergroups, coverpoints, cross coverage; assertion basics
2. Subtopics: `assert property`, immediate vs concurrent assertions, `$rose`/`$fell`
3. Exercises: Write 5 coverpoints for FIFO (empty/full/almost-full etc.); write 3 SVA for FIFO (no overflow, no underflow)
4. Coding target: Covergroup + 3–5 SVA properties bound to FIFO
5. Project/task: Add coverage + assertions to Mini-Project 3
6. Interview prep: Functional vs code coverage, assertion basics
7. Milestone: Coverage report shows >80% on defined bins; assertions catch injected protocol violation

**Week 12 — Test Planning + Intro to UVM**
1. Topics: Verification test plan, intro to methodology (why UVM), UVM philosophy
2. Subtopics: Reuse, factory concept (conceptual only this week)
3. Exercises: Write a 1-page test plan for FIFO (features, coverage goals, test list)
4. Coding target: Read/trace through a sample UVM testbench (don't write UVM yet)
5. Project/task: Finalize FIFO project on GitHub (design + non-UVM TB + coverage + assertions)
6. Interview prep: Verification methodology overview, CRV recap, coverage-driven verification
7. Milestone: **End of Month 3 checkpoint** — complete non-UVM, self-checking, coverage-driven verification environment, GitHub-ready

---

### MONTH 4 — UVM + AMBA Protocols (Weeks 13–17)

**Week 13 — UVM Base Classes & Architecture**
1. Topics: `uvm_component`, `uvm_object`, UVM phases, factory
2. Subtopics: `uvm_test`, `uvm_env`, `uvm_agent` skeleton structure
3. Exercises: Trace phase execution order with `$display` in each phase
4. Coding target: Skeleton UVM env (empty component hierarchy) for FIFO
5. Project/task: Start Medium Project 1 — UVM-based FIFO verification
6. Interview prep: UVM phases, `uvm_component` vs `uvm_object`
7. Milestone: UVM testbench compiles and runs through all phases with print statements

**Week 14 — UVM Driver, Monitor, Sequencer, Sequence**
1. Topics: `uvm_driver`, `uvm_monitor`, `uvm_sequencer`, `uvm_sequence_item`
2. Subtopics: TLM ports/exports, `get_next_item`/`item_done`
3. Exercises: Convert Week-9 driver/monitor into UVM versions
4. Coding target: UVM driver + monitor + sequencer + sequence for FIFO
5. Project/task: Continue Medium Project 1
6. Interview prep: Sequence vs sequencer, driver-sequencer handshake
7. Milestone: A UVM sequence successfully drives transactions into the DUT

**Week 15 — UVM Agent, Environment, Scoreboard, Config DB**
1. Topics: `uvm_agent`, `uvm_env`, `uvm_scoreboard`, `uvm_config_db`
2. Subtopics: Active/passive agent, TLM analysis port/export, virtual interface passing
3. Exercises: Connect monitor → scoreboard via analysis port
4. Coding target: Full UVM agent + env + scoreboard for FIFO
5. Project/task: Complete Medium Project 1 — full UVM FIFO verification env
6. Interview prep: Config DB usage, analysis port, factory overrides
7. Milestone: End-to-end UVM test runs, scoreboard passes/fails correctly

**Week 16 — APB Protocol + Protocol Verification**
1. Topics: APB protocol (signals, states, timing)
2. Subtopics: APB state machine (IDLE/SETUP/ACCESS), read/write transfers
3. Exercises: Draw APB timing diagram from spec; identify checks needed
4. Coding target: APB interface + UVM agent (driver/monitor) for APB
5. Project/task: Start Medium Project 2 — UVM-based APB verification env
6. Interview prep: APB protocol basics, APB vs AHB vs AXI overview
7. Milestone: APB agent drives read/write transactions correctly with waveform proof

**Week 17 — AHB/AXI Basics + UVM RAL Awareness**
1. Topics: AHB basics (burst, pipelining concept), AXI basics (5 channels concept)
2. Subtopics: UVM RAL concept (registers, front-door/back-door — conceptual)
3. Exercises: Compare APB vs AHB vs AXI in a table (bus width, handshake, use-case)
4. Coding target: Finish APB UVM env — add coverage + assertions
5. Project/task: Complete Medium Project 2 — APB UVM verification with coverage/SVA
6. Interview prep: AMBA protocol comparison questions, RAL concept
7. Milestone: **End of Month 4 checkpoint** — one complete protocol-based UVM verification environment, GitHub-ready

---

### MONTH 5 — Major Project + Placement Prep (Weeks 18–20 + Sprint)

**Week 18 — Major Project Design & Planning**
1. Topics: Finalize major project scope (recommend: AXI-Lite or APB with multiple slaves, UVM-based)
2. Subtopics: Write full verification plan (features, scenarios, coverage model)
3. Exercises: List all corner cases and error scenarios for chosen DUT
4. Coding target: DUT RTL finalized + interface + sequence item defined
5. Project/task: Major Project — Day 1–7 (planning + RTL + interface)
6. Interview prep: Resume draft v1
7. Milestone: Verification plan document complete; DUT compiles cleanly

**Week 19 — Major Project Build**
1. Topics: Full UVM env build-out for major project
2. Subtopics: Multiple sequences (directed + random), error injection sequences
3. Exercises: Write 5+ test scenarios (normal, boundary, error/negative)
4. Coding target: Complete driver/monitor/agent/env/scoreboard/coverage/SVA
5. Project/task: Major Project — full UVM environment functional
6. Interview prep: Practice explaining your project out loud (2-min pitch)
7. Milestone: All planned tests pass; coverage >85% on defined model

**Week 20 — Major Project Polish + Portfolio**
1. Topics: Debugging, waveform-based root-causing, regression running
2. Subtopics: Clean code, comments, README writing
3. Exercises: Intentionally break DUT, confirm TB/assertions catch it (regression proof)
4. Coding target: Finalize coverage report, assertion list, test summary
5. Project/task: Push major project to GitHub with professional README
6. Interview prep: Mock interview #1 (project deep-dive)
7. Milestone: **End of Month 5 checkpoint** — full major UVM project on GitHub, ready to present

---

## 3. DAILY STUDY PLAN

### Option A — 2–3 hrs/day (fits tightly around college)
**Weekday:** 45 min theory → 60 min coding → 45 min verification practice/revision
**Weekend:** 1 hr revision + 2–3 hrs project/coding block

### Option B — 4–5 hrs/day (faster, deeper mastery)
**Weekday:** 1 hr theory → 2 hrs coding → 1 hr verification practice → 30–45 min revision/interview Qs
**Weekend:** 1 hr revision + 3–4 hrs dedicated project work + mock problem solving

**Recommendation:** If your college schedule genuinely allows it, **Option B** gets you meaningfully deeper (especially in UVM and protocols) and leaves buffer room for the 30-day sprint. If college is heavy, **Option A** is still enough to hit every milestone in this roadmap — just protect your weekend project blocks fiercely, since that's where real skill compounds.

---

## 4. HOW TO PRACTICE (Learn → Code → Simulate → Debug → Modify → Verify → Explain)

**Verilog:** Write a counter → simulate → break the reset logic on purpose, debug via waveform → modify to add enable pin → verify with new TB → explain design choice out loud.

**SystemVerilog (OOP):** Write a Transaction class → instantiate/randomize → simulate print → break constructor deliberately, debug null object error → add inheritance → verify polymorphism works → explain class hierarchy.

**Constraints:** Write basic range constraint → randomize 20 times, observe → add conflicting constraint, debug solver failure → add `soft` constraint → verify distribution via `$display` → explain why solver failed originally.

**Randomization:** Randomize a packet → check bins hit → force a `randc` field, observe cycling → add weighted `dist` → verify weighting via histogram → explain rand vs randc.

**Assertions:** Write one `assert property` for "no two requests without grant" → bind to DUT → inject a violation, confirm it fires → add `$rose` timing check → verify pass/fail counts → explain assertion syntax.

**Coverage:** Define one covergroup → run test, check report → deliberately narrow constraints, watch coverage drop → add cross coverage → verify >80% achieved → explain coverage holes.

**Testbenches:** Write directed TB → simulate → break DUT and confirm no detection (directed TB weakness) → convert to self-checking → verify it now catches the bug → explain limitation of directed-only testing.

**UVM:** Build empty component skeleton → run, check phase prints → deliberately misconfigure `config_db`, debug null virtual interface error → add sequence → verify transaction reaches DUT via waveform → explain factory/config_db flow.

**AMBA protocols:** Implement APB driver per spec → simulate one transfer → break timing (e.g., skip SETUP state), observe protocol checker/assertion failure → add wait-states → verify against spec waveform → explain APB state machine.

---

## 5. CODING PRACTICE LIST

### Verilog
Gates → Half/Full adder → Ripple-carry adder → MUX/DEMUX → Priority encoder/decoder → Up-down counter → SIPO/PISO shift register → Moore & Mealy FSM → Synchronous FIFO → Single-port RAM → Basic UART transmitter

### SystemVerilog
Class with constructor → Inheritance (base/derived packet) → Polymorphism (virtual method override) → Randomization with `rand`/`randc` → Constraint blocks (range, weighted, soft) → Queue-based transaction buffer → Mailbox producer-consumer → Event-based synchronization → Semaphore-guarded resource access → Interface with clocking block/modport → SVA for a handshake protocol → Covergroup with cross coverage

### Verification (non-UVM then UVM)
Class-based driver → Class-based monitor → Self-checking scoreboard → Reference model matching RTL behavior → Full layered testbench (generator→driver→monitor→scoreboard) → same components rebuilt in UVM

*(Do not look for solutions online first — implement, get stuck, debug, then check references only to confirm your approach.)*

---

## 6. PROJECT ROADMAP

### Mini-Projects (5)
| # | Project | Difficulty | Duration |
|---|---|---|---|
| 1 | Synchronous FIFO — design + directed TB | Easy | Week 4 |
| 2 | SV interface-driven FIFO TB | Easy-Med | Week 8 |
| 3 | Self-checking FIFO (scoreboard + ref model) | Medium | Weeks 9–10 |
| 4 | FIFO + functional coverage + SVA | Medium | Week 11 |
| 5 | Single-port RAM — directed + randomized TB | Easy-Med | Buffer week / weekend |

Each mini-project → **Concepts:** matches the week's topic · **RTL required:** small, self-written · **Verification env:** directed → later self-checking · **GitHub output:** RTL + TB + waveform screenshot + short README · **Interview value:** proves hands-on basics.

### Medium Projects (2)
**1. UVM-based FIFO Verification (Weeks 13–15)**
- Difficulty: Medium-High | Duration: 3 weeks
- Concepts: Full UVM component hierarchy, sequences, config_db, TLM
- RTL: Reuse Month-1 FIFO design
- Verification env: Complete UVM agent/env/scoreboard
- Test scenarios: Normal fill/drain, full/empty boundary, back-to-back
- Assertions: No overflow/underflow, correct flag timing
- Coverage: FIFO states, corner-case crosses
- GitHub output: UVM env + regression log + coverage report
- Interview value: **High** — proves core UVM competency

**2. APB UVM Verification Environment (Weeks 16–17)**
- Difficulty: Medium-High | Duration: 2 weeks
- Concepts: Protocol-based UVM agent, APB state machine checking
- RTL: Simple APB slave (register file or memory-mapped peripheral)
- Verification env: UVM driver/monitor/agent per APB spec
- Test scenarios: Read/write, wait-states, back-to-back transfers, error response
- Assertions: Setup→access state sequencing, no illegal transitions
- Coverage: Address ranges, R/W crosses, wait-state scenarios
- GitHub output: Full UVM protocol env + test plan document
- Interview value: **Very high** — protocol + UVM combined is a strong fresher differentiator

### Major Final Project (Weeks 18–20)
**UVM-based AXI-Lite (or multi-slave APB) Verification Environment**
- Difficulty: High | Duration: 3 weeks
- Concepts: Full SystemVerilog + UVM + assertions + coverage + protocol verification (all combined)
- RTL: AXI-Lite slave or APB with 2–3 slaves and address decoding
- Verification env: Complete UVM testbench — driver, monitor, sequencer, multiple sequences (directed + random + error-injection), scoreboard, RAL awareness if time allows
- Test scenarios: Normal R/W, back-to-back, boundary addresses, illegal address, protocol violations, reset-mid-transaction
- Assertions: Protocol state-machine legality, handshake timing, no data corruption
- Functional coverage: Address/data cross coverage, all protocol states hit, error scenarios covered
- Expected GitHub output: Professional repo — RTL, full UVM TB, test plan, coverage report, regression script, README with architecture diagram
- Interview value: **This is your headline project** — walk through it in every interview

---

## 7. TOOLS

| Tool | Purpose | Use it for |
|---|---|---|
| **Icarus Verilog** | Free Verilog/SV simulator | Primary simulator for Months 1–3 |
| **GTKWave** | Waveform viewer | Debugging all simulations |
| **EDA Playground** | Browser-based sim (Verilog/SV/UVM, some free simulators) | Quick UVM experiments without local setup |
| **Verilator** | Fast open-source simulator/linter | Optional — good for linting, less for UVM |
| **Questa/ModelSim (student/edu license)** | Industry-standard simulator | Use if your college provides access — needed for real UVM at scale |
| **VS Code** | Editor | All coding, with Verilog/SV extensions |
| **Linux (Ubuntu, via WSL or VM)** | OS for EDA tools | Practically mandatory — install early |
| **Git/GitHub** | Version control + portfolio | Every project, from Week 1 |

**Primary recommendation:** Start with **Icarus Verilog + GTKWave + VS Code on Linux** — this gets you through Verilog and most of SystemVerilog for free. When you reach UVM (Month 4), try to get **college/educational access to Questa or VCS** if possible, since Icarus's UVM support is limited — otherwise lean on **EDA Playground's free simulator credits** for UVM practice. Vivado is not essential for DV (it's design/synthesis-focused) — skip unless your college mandates it.

---

## 8. LEARNING RESOURCES

| Subject | Resource | Type | Link | What to study from it |
|---|---|---|---|---|
| Digital Electronics | Neso Academy — Digital Electronics playlist | Video | https://www.youtube.com/@nesoacademy | Combinational/sequential logic, FSM basics |
| Verilog | HDLBits | Interactive practice | https://hdlbits.01xz.net/wiki/Problem_sets | Practice every exercise set, start to finish |
| SystemVerilog | ChipVerify — SystemVerilog tutorial | Free tutorial | <cite index="2-1">https://chipverify.com/</cite> | OOP, randomization, constraints, coverage, assertions |
| UVM | ChipVerify — UVM tutorial | Free tutorial | <cite index="11-1">https://chipverify.com/uvm</cite> | Component-by-component UVM build-up with examples |
| UVM (deeper/conceptual) | Verification Academy | Videos + articles | <cite index="3-1">https://verificationacademy.com/ — features videos, UVM & coverage reference articles, and a large community forum</cite> | UVM cookbook sections, coverage methodology |
| SVA | ChipVerify — Assertions section | Free tutorial | https://chipverify.com/systemverilog/systemverilog-assertions | `assert property` syntax, common assertion patterns |
| AMBA (APB/AHB/AXI) | ChipVerify — AMBA protocol tutorials | Free tutorial + ARM spec | https://chipverify.com/tutorials | Protocol signal lists, timing diagrams |
| Linux/Git | Official Git documentation + any "Linux command line for beginners" article | Docs/tutorial | https://git-scm.com/doc | Basic commands, branching, GitHub workflow |

*(Keep resource use disciplined — finish HDLBits + ChipVerify + Verification Academy before adding anything else. Resource-hopping wastes more time than it saves.)*

---

## 9. INTERVIEW PREPARATION (introduced gradually from Month 2)

**Digital:** Combinational vs sequential · Latch vs flip-flop · Setup/hold time · Metastability · FSM types (Moore vs Mealy) · FIFO design/depth calculation · CDC basics (why it matters, 2-FF synchronizer)

**Verilog:** Blocking vs non-blocking assignment · `always` block variants (`always_comb`/`always_ff`) · Race conditions · Synthesizable vs non-synthesizable constructs

**SystemVerilog:** 2-state vs 4-state data types · Classes/objects · Inheritance vs polymorphism (with example) · Interfaces vs modules · Randomization (`rand` vs `randc`) · Constraint solving basics · Mailbox vs event vs semaphore — when to use which

**Verification:** Testbench architecture components and roles · Driver/monitor responsibilities · Scoreboard design · Reference model purpose · Functional vs code coverage · Assertions: immediate vs concurrent · Why constrained-random over pure directed testing

**UVM:** UVM architecture diagram (explain from memory) · Component vs object · UVM phases (build/connect/run, in order) · Sequence vs sequencer · Driver-sequencer handshake (`get_next_item`/`item_done`) · Agent (active vs passive) · Environment · Scoreboard connection via analysis port · Factory and why it enables overrides · `config_db` usage · TLM ports/exports basics

**Protocols:** APB signal list + state machine · AHB burst concept (high-level) · AXI 5-channel concept (high-level) · When would you use APB vs AHB vs AXI

---

## 10. PARALLEL PLACEMENT SKILLS (secondary — small weekly targets)

| Week range | Weekly target |
|---|---|
| Weeks 1–4 | C basics: variables, loops, functions (30–45 min, 3x/week) |
| Weeks 5–8 | C: arrays, strings, pointers (30–45 min, 3x/week) |
| Weeks 9–12 | Bit manipulation problems (5/week) + basic Python syntax |
| Weeks 13–16 | Linux commands + basic shell scripting (1 script/week) |
| Weeks 17–20 | Aptitude/logical reasoning (20–30 min, daily, light) |

Keep each session under 45 minutes — this track supports placements broadly but should never eat into DV study time.

---

## 11. MONTHLY MILESTONES

**End of Month 1:** Design and simulate combinational/sequential circuits, FSMs, and a basic FIFO in Verilog with directed testbenches; comfortable reading waveforms independently.

**End of Month 2:** Write SystemVerilog programs using OOP (classes, inheritance, polymorphism), randomization with constraints, and interface/mailbox/event/semaphore-based synchronization.

**End of Month 3:** Create a complete non-UVM, self-checking verification environment (driver, monitor, scoreboard, reference model) with functional coverage and SVA, achieving >80% coverage.

**End of Month 4:** Build a full UVM verification environment (driver, monitor, sequencer, agent, env, scoreboard, config_db, factory) for at least one AMBA protocol (APB).

**End of Month 5:** Demonstrate — in an interview — a complete, professional, GitHub-hosted UVM verification project (protocol-based) with coverage and assertions, and explain every architectural decision confidently.

---

## 12. FINAL 30-DAY PLACEMENT SPRINT

| Days | Focus |
|---|---|
| 1–5 | Revision: Digital + Verilog + SV fundamentals (rapid-fire self-quiz daily) |
| 6–10 | Revision: UVM architecture + protocol (APB/AHB/AXI) deep recall |
| 11–15 | Coding: solve 2–3 SV/UVM code-writing problems/day (no references) |
| 16–18 | Debugging drills: intentionally break your major project, fix without looking at old solution |
| 19–21 | MCQs: timed DV MCQ sets (digital, Verilog, SV, UVM) — target <90 sec/question |
| 22–24 | Polish major project: clean code, finalize coverage/assertions, regression proof |
| 25–26 | GitHub polish: READMEs, architecture diagrams, pinned repos |
| 27 | Resume finalization — DV-specific keywords, quantify project outcomes |
| 28–29 | Mock interviews (2–3 sessions) — technical + project deep-dive |
| 30 | Light revision only — rest, confidence check, review checklist below |

---

## 13. FINAL READINESS CHECKLIST

- [ ] Digital fundamentals
- [ ] Verilog
- [ ] SystemVerilog
- [ ] OOP
- [ ] Randomization/constraints
- [ ] Assertions (SVA)
- [ ] Functional coverage
- [ ] Testbench architecture
- [ ] UVM
- [ ] APB/AHB/AXI
- [ ] Linux
- [ ] Git/GitHub
- [ ] C/Python basics
- [ ] 5+ mini/medium projects
- [ ] 1 major DV project (UVM + protocol + coverage + assertions)
- [ ] Resume (DV-specific)
- [ ] GitHub portfolio (clean, documented)
- [ ] Mock interviews completed

---

*Use this document weekly: find your current week in Section 2, follow the 7-point structure, and cross-check against the milestone checklist in Section 11 at each month's end.*