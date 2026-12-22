# HRoT_SoC_Bridge - Architecture specification

> Owner: Nguyên. Updated: 22/12/2026. Status: design only, no RTL changed yet. Plan items: B-1 (comparison with the baseline), B-2 (bridge topology).
> Baseline: `HRoT_SoC` at the tag `do-an-2-final`. Addresses and registers of the baseline are in `SoC_Memory_Map.md`, security requirements in `Security_Model.md`. Items marked TBD are not decided or not measured.

## 1. Purpose and scope

The baseline has two zones with two buses. The blocks that connect the zones (PLIC-lite, IMEM, Mailbox, two Firewall windows) sit at different places in the Secure zone. This variant groups the connecting blocks into one bridge and moves the SPI flash path into the Secure zone.

| In scope | Out of scope for this variant |
| --- | --- |
| A bridge block that groups the interrupt controller, IMEM and Mailbox | Secure Monitor |
| SPI controller and flash moved to the Secure zone, boot flow updated | PUF or TRNG |
| Comparison with the baseline in area, power and attack surface, measured | Hardware Ascon block, another core type, another bus protocol |

## 2. Baseline (verified in `SoC_Memory_Map.md` and `fw/hal/soc_map.h`)

| Block | Zone and bus | Address | Who can access it |
| --- | --- | --- | --- |
| PLIC-lite | Secure APB | `0x4000_5000` | Secure core only. The Main core interrupts are ORed, there is no controller on that side |
| IMEM (4 KB) | Secure AXI | `0x2000_0000` | Secure core writes whole words while the Main core is in reset. The Main core fetches from it |
| Mailbox | Secure APB `0x4000_6000`, Normal bus `0x4000_3000` | two windows | Both cores, same register layout |
| Firewall to App RAM | Secure AXI | `0x2001_0000` | Secure core, only while the Main core is in reset |
| Firewall to SPI | Secure AXI | `0x2002_0000` | Secure core, only while the Main core is in reset |
| SPI controller | Secure window above, Normal window `0x4000_4000` | one controller, two windows | Secure core before release, Main core after release |

Free APB slots in the Secure zone: `0x4000_2000` and `0x4000_3000` (GPIO0 and TIMER0 were removed, they return `SLVERR`).

## 3. Target topology (proposal, needs approval)

### D-1 One bridge, same register layouts

- One new module `Bridge` instantiates the existing `PLIC`, `IMEM` and `Mailbox` and exposes them to the two buses.
- Addresses and register layouts stay as in the baseline. Firmware and the 40 regression steps are not expected to change for this decision alone.
- Reason: the grouping changes the hierarchy, not the contract. It can be checked by the existing tests without touching them.

### D-2 SPI and flash in the Secure zone

- The SPI controller moves to a free Secure APB slot. Proposal: `0x4000_2000` (TBD, B-5).
- The Firewall window at `0x2002_0000` is removed. The Normal window at `0x4000_4000` is removed and returns `SLVERR`, which is the baseline rule for a window without a slave.
- The Secure core can read the flash at any time, not only while the Main core is in reset.
- The Main core firmware does not use SPI: `grep` finds no SPI use in `fw/app`. The tests under `dv/` that use the Normal SPI window are not checked yet (TBD, B-5).
- Changes outside RTL: `fw/hal/soc_map.h` (`SOC_SPI_BASE`, `APP_SPI_BASE`), `fw/secure_boot/secure_boot.c`, `vp/src/CPU_Dummy_Initiator.h`, `fw/hal/test/sb_mock.c`, `SoC_Memory_Map.md`.

## 4. Comparison with the baseline (B-1)

| Item | Baseline | Bridge variant | Status |
| --- | --- | --- | --- |
| Where PLIC, IMEM, Mailbox sit | Separate blocks in `SoC_Top` | Inside `Bridge` | Proposal |
| Addresses of those blocks | See section 2 | Unchanged (D-1) | Proposal |
| SPI controller | Secure window plus Normal window | Secure APB slot only | Proposal |
| Firewall windows | Two (App RAM, SPI) | One (App RAM) | Proposal |
| Main core access to flash | Possible after release, unused by firmware | None | Proposal |
| Area, power, timing | Measured in `docs/project/ASIC_Flow.md` and `PPA_FPGA.md` | TBD, measured in B-7 | Not measured |

## 5. Security impact (analysis, to be confirmed by tests and B-7)

| Surface | Change | Direction |
| --- | --- | --- |
| SPI pins and flash content | Only the Secure core drives them | Smaller surface |
| Firewall logic | One window less to get wrong | Smaller surface |
| Bridge as a single block | A bug there touches three functions at once | Larger blast radius |
| Interrupt path between zones | Unchanged under D-1 | Same |

## 6. Verification plan

- The 40 steps of `make test` are the regression. No step is edited, weakened or skipped to make a run pass.
- Under D-2 a step that checks the old SPI window cannot pass as it is. It is replaced by a step that checks the window now answers `DECERR` or `SLVERR`, and the replacement is listed in the commit message and reviewed.
- New tests: bridge block test, Secure core reads flash after release of the Main core, Main core access to the removed SPI window traps.
- Coverage and bug-injection runs follow the style of the baseline (`docs/verification/`).

## 7. Open questions

| ID | Question | Decision owner |
| --- | --- | --- |
| Q-B1 | Does the interrupt controller in the bridge also serve the Main core, or does the Main core keep the OR of its sources? | Nguyên, Phát |
| Q-B2 | Final SPI slot (`0x4000_2000` or another) | Nguyên |
| Q-B3 | Is the Mailbox still two register windows, or one block with two ports | Nguyên |
| Q-B4 | Which `dv/` tests use the Normal SPI window | Phát |

## 8. Milestones

| Milestone | Content | Plan items |
| --- | --- | --- |
| BR-M0 | This specification approved, repo seeded | B-1, B-2, B-3 |
| BR-M1 | `Bridge` RTL and block test, `make test` unchanged | B-4 |
| BR-M2 | SPI moved to the Secure zone, boot flow updated | B-5 |
| BR-M3 | Full regression, comparison table with measured numbers | B-6, B-7 |
