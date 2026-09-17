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
* **Sprint 1 - Task 1: Base Yocto OS Setup for Hardware**
  * **Assignee:** [Ciprian Tironeac]
  * **Status:** In Progress
  * **DoD:** Bitbake generates a working .sdcard image, and the physical STM32 board successfully boots to a login prompt over a serial debug channel.
  * **Note:** Production root access is now in place ahead of the first real boot: debug-tweaks (blank-password root) is disabled on the hardware build, replaced with key-only SSH root login (`ssh-root-key` recipe + `PermitRootLogin prohibit-password`). Still pending: the hardware build itself has not been run yet (`yocto_layers/build/` doesn't exist), so the physical boot DoD is not yet met.

* **Sprint 1 - Task 2: Port and Verify the OS Image on QEMU Simulation**
  * **Assignee:** [Ciprian Tironeac]
  * **Status:** ✅ Done
  * **DoD:** The Yocto build targets an emulated machine layout profile and successfully launches a local operating system instance using the native `runqemu` command.

* **Sprint 1 - Task 3: Setup Automated Local Test Execution**
  * **Assignee:** [Ciprian Tironeac]
  * **Status:** ✅ Done
  * **DoD:** A localized automation script successfully kicks off the bitbake execution, launches QEMU headlessly, runs system environment verification tests, and returns a clean pass/fail log output.