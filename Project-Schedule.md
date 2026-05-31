# Project Schedule & Sprint Milestones

## 🗺️ High-Level Schedule Table

| Milestone | Target Dates | Deliverables | Status |
| :--- | :--- | :--- | :--- |
| **Sprint 1** | [Insert Dates] | Base Yocto image compiled, bootloader configured, C-based M4 Hello World via OpenAMP | 🟡 In Progress |
| **Sprint 2** | [Insert Dates] | IPC protocol functional, Core Rust Async backend daemon polling /dev/ nodes | 🔴 Not Started |
| **Sprint 3** | [Insert Dates] | Slint UI rendering, local Axum WebSockets live, RAUC dual-rootfs OTA verified | 🔴 Not Started |

---

## 🏃‍♂️ Sprint 1 Detail Tracking

### Active Deliverables (Issues)
* **Sprint 1 - Task 1: Setup Base Yocto Layer Environment for STM32MP157F-DK2**
  * **Assignee:** [Ciprian Tironeac]
  * **Status:** In Progress
  * **Definition of Done (DoD):** The Yocto build completes successfully using `meta-st-stm32mp` without errors, produces a flashable image format, and the board successfully boots to a Linux terminal prompt over a serial debug connection.
  
* **Sprint 1 - Task 2: Establish Basic OpenAMP / RPMsg Echo Channel**
  * **Assignee:** [Ciprian Tironeac]
  * **Status:** Scheduled
  * **Definition of Done (DoD):** Coprocessor firmware compiles cleanly via STM32CubeIDE in C, loads onto the Cortex-M4 via the Linux `remoteproc` subsystem, correctly instantiates the virtual `/dev/ttyRPMSG0` node, and echoes back test strings sent from userspace.
  * **Blockers:** Dependent on completion of basic kernel boot execution (Task 1).