---
title: "Logic Circuit Design"
code: "6CCE3LOD"
semester: "Autumn 2026"
level: "Undergraduate"
awards:
  - "Recognised in the 2026 student module evaluations as the second-best undergraduate module"
description: "From sequential logic and finite state machines to Verilog, circuit timing and verification, with practical FPGA design using Vivado and the Basys 3 board."

staff:
  - name: "Dr. Haiyu Mao"
    role: "Lecturer"
    url: "https://hybol1993.github.io/"

  - name: "Zihao Pu"
    role: "Teaching Assistant"
    url: "https://sail.kcl.ac.uk/people/"
---
# Aims

This course introduces the fundamental concepts and principles of analyzing and designing digital logic circuits, including both combinational and sequential logic. Students will learn essential techniques for circuit analysis, simplification, and implementation, forming a strong foundation for advanced topics such as computer architecture and digital system design. In the latter part of the course, these principles are applied using FPGA platforms, where students will gain hands-on experience in describing hardware with HDL, synthesizing designs, and deploying them to real hardware.

The resources below cover **Part 2 of the Autumn 2026 modules: lectures 6–10**, their accompanying tutorials, and the FPGA lab and coursework materials.

## Learning Outcomes

Working through these materials, students will practise how to:

1. Explain how latches, flip-flops, registers and memory store information.
2. Distinguish asynchronous and synchronous behaviour and explain the role of the clock.
3. Model sequential circuits using state diagrams, transition tables and finite state machines.
4. Describe and implement digital circuits using Verilog and FPGA design tools.
5. Analyse propagation delay, contamination delay, set-up time and hold time.
6. Check circuit functionality and timing through verification and simulation.
7. Implement and test a design on the Basys 3 FPGA board, and communicate the design using diagrams and a technical report.

---

# Lecture Schedule

Tutorial links include answers to the example questions.

| Week | Lecture date | Topic | Slides | Tutorials |
| --- | --- | --- | --- | --- |
| Week 6 | 11 November 2026 | Sequential logic: latches, memory and synchronous design | [Lecture 6](/assets/slides/lod26/lecture/Lecture%206%20-%20Haiyu.pdf) | [Tutorial 6 with answers](/assets/slides/lod26/tutorial/Example%20Questions%20-%20Week%206%20-%20Answer.pdf) |
| Week 7 | 18 November 2026 | Overview of finite state machines, flip-flops, FPGAs and hardware description languages | [Lecture 7](/assets/slides/lod26/lecture/Lecture%207%20-%20Haiyu.pdf) | [Tutorial 7 with answers](/assets/slides/lod26/tutorial/Example%20Questions%20-%20Week%207%20-%20Answer.pdf) |
| Week 8 | 25 November 2026 | Finite state machines and hardware description languages | [Lecture 8](/assets/slides/lod26/lecture/Lecture%208%20-%20Haiyu.pdf) | [Tutorial 8 with answers](/assets/slides/lod26/tutorial/Example%20Questions%20-%20Week%208%20-%20Answer.pdf) |
| Week 9 | 2 December 2026 | Verilog for finite state machines and circuit timing | [Lecture 9](/assets/slides/lod26/lecture/Lecture%209%20-%20Haiyu.pdf) | [Tutorial 9 with answers](/assets/slides/lod26/tutorial/Example%20Questions%20-%20Week%209%20-%20answer.pdf) |
| Week 10 | 9 December 2026 | Verification: circuit functionality and timing | [Lecture 10](/assets/slides/lod26/lecture/Lecture%2010%20-%20Haiyu.pdf) | [Tutorial 10 with answers](/assets/slides/lod26/tutorial/Example%20Questions%20-%20Week%2010%20-%20answer.pdf) |

---

# FPGA-based Lab

The labs use **Vivado** and the **Basys 3 FPGA board** to turn logic designs into working hardware. Begin with the installation and board setup guide, then work through the Blinky demonstration before starting the coursework.

| Component | Topic | Materials | Recording |
| --- | --- | --- | --- |
| Setup | Installing Vivado and setting up the Basys 3 board | [Installation and setup guide](/assets/slides/lod26/lab/1.VIVADO_BASYS_Install_2026.pdf) | — |
| Demo | Creating and programming an LED blinker | [Blinky demonstration](/assets/slides/lod26/lab/2.Blinky_Demo.pdf) | [Blinky demo](https://youtu.be/4wMddOFMyBE) |
| Coursework | The Digital Dungeon | [Coursework slides](/assets/slides/lod26/lab/3.LOD_CW3_2026_Intro.pdf) · [Student template (ZIP)](/assets/slides/lod26/lab/LOD_CW3_student_tmp.zip) | [Coursework walkthrough](https://youtu.be/ZO-RXPO-MEY) |

## Lab Recordings

### Blinky Demonstration

[Watch the Blinky demo on YouTube](https://youtu.be/4wMddOFMyBE).

<iframe class="course-video" width="560" height="315" src="https://www.youtube.com/embed/4wMddOFMyBE" title="Logic Circuit Design - Basys3 FPGA Demo - Blinky" loading="lazy" allow="encrypted-media; picture-in-picture; fullscreen" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

### Coursework Walkthrough

[Watch the coursework recording on YouTube](https://youtu.be/ZO-RXPO-MEY).

<iframe class="course-video" width="560" height="315" src="https://www.youtube.com/embed/ZO-RXPO-MEY" title="Logic Circuit Design - 2026 - Coursework" loading="lazy" allow="encrypted-media; picture-in-picture; fullscreen" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## The Digital Dungeon

The coursework combines two logic-design challenges in an FPGA escape-room scenario:

- **Memory Lock:** implement a four-bit D latch and equality comparator to store and check an access token.
- **Morse Gate:** implement a finite state machine that detects the sequence `1011` (dash, dot, dash, dash), including overlapping matches.

Start from the supplied student template and complete `task1.v` and `task2.v`. The template includes the top-level connections, button conditioning, display driver and board constraints. Follow the coursework slides to configure the constraints, build the design and verify its behaviour on the board.

## Practical Skills

- Create a Vivado project and add Verilog/SystemVerilog sources and board constraints.
- Synthesise and implement a design, generate a bitstream and program the FPGA.
- Check the memory lock, sequence detector and reset behaviour using the board's switches, buttons, LEDs and display.
- Document the circuit blocks, state machine, logic and verification evidence in a design report.
