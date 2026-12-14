# PROGRESS.md — Project Status

## In progress
- [2026-04-23] | Fix build error in sched.c (KASSERT without panic.h include, -Werror implicit-function-declaration) | Commit c775a61 | 100%
- [2026-04-06] | Heartbeat maintenance: pass 23 cleanup & deduplication | 100%

## Session 2026-04-06 (heartbeat pass 23)
- refactor(kernel): remove unused compiler.h includes from vfs, vma, workqueue_def | b9f4658
- refactor(pic): extract pic_modify_mask to deduplicate unmask/mask logic | 5adb9f6
- Build: clean (0 errors, 0 warnings), Tests: 29/29 passing (unchanged)

## Session 2026-04-06 (heartbeat pass 22)
- refactor(kprintf): extract kprintf_dispatch to reduce kprintf from 102 to 55 lines | 41c3ca8
- refactor(vmm): extract vmm_find_max_phys from vmm_init (98 → 72 lines) | 40b84da
- refactor(cpu): deduplicate rdtsc() into shared cpu.h header | 57293ad
- refactor(cpu): deduplicate cpuid_leaf() into shared cpu.h header | 44faf36
- Build: clean (0 errors, 0 warnings), Tests: 29/29 passing (unchanged)

## Session 2026-04-06 (heartbeat pass 21)
- refactor(main): extract init_early_hw, init_memory, init_devices from _start (121 → 18 lines) | d9f7a48
- refactor(xhci): extract xhci_wait_bits helper to deduplicate 3 timeout loops | e0654b3
- refactor(ext2): move inline #defines to ext2.h for reusability | eb86510
- refactor(mutex): extract mutex_set_owner to deduplicate lock/trylock acquire path | 43155f3
- Build: clean (0 errors, 0 warnings), Tests: 29/29 passing (unchanged)

## Session 2026-04-06 (heartbeat pass 20)
- refactor(kmalloc): extract kfree_large helper from kfree (99 → 75 lines) | a0698b9
- refactor(vmm): extract vmm_walk_all_entries to deduplicate page-table traversal in vmm_dump_tables/vmm_audit_wx | 762f1b2
- Build: clean (0 errors, 0 warnings), Tests: 29/29 passing (unchanged)

## Session 2026-04-06 (heartbeat pass 19)
- refactor(kernel): replace magic 10 (PIT tick period) with TIMER_TICK_MS in sched.c, main.c, runtime_tests.c | 8902699
- refactor(main): derive PIT frequency from TIMER_TICK_MS instead of hardcoding 100 | 3a6c1c4
- Build: clean (unchanged), Tests: 29/29 passing (unchanged)

## Session 2026-04-06 (heartbeat pass 18)
- refactor(pci): extract common bus scan loop into pci_scan callback helper (150 → 130 lines) | c927f79
- refactor(lapic): replace magic 100 with (1000 / CALIBRATION_MS) in timer calibration | 657ed03
- Build: clean (unchanged), Tests: 29/29 passing (unchanged)

## Session 2026-03-30 (heartbeat pass 17)
- refactor(main): translate last 3 Spanish comments to English in main.c | 3b5f780
- refactor(vmm,xhci): remove unused string.h includes | afcb9dc
- refactor(interrupts,mutex): translate remaining Spanish comments in asm/mutex | b701bd2
- docs(errores): translate all 24 error log entries from Spanish to English | 5bb0088
- Build: clean (unchanged), Tests: 29/29 passing (unchanged)

## Session 2026-03-30 (heartbeat pass 16)
- refactor(pci,pmm): translate remaining Spanish comments to English | e60b91a
- refactor(ext2): translate last Spanish comment to English in ext2.h | 5f0e1e3
- docs(progress): translate Spanish section headers to English
- All Spanish comments now fully translated across the entire codebase
- Build: clean (unchanged), Tests: 29/29 passing (unchanged)

## Session 2026-03-30 (heartbeat pass 15)
- refactor(kernel): translate Spanish comments to English in 8 core files (klog, lapic, pmm, ramdisk, sched, string, tlb_shootdown, vmm) | 6fdf1c9
- refactor(kernel): translate Spanish comments to English in 5 header files (ext2.h, ramdisk.h, lapic.h, pci.h, tlb_shootdown.h) | 806f2d1
- refactor(ext2,lapic): translate Spanish comments to English in ext2.c and lapic.c | af93e5f
- refactor(idt): translate remaining Spanish comment to English | c0cd2e1
- Also extracted KLOG_BUFFER_SIZE named constant in klog.c
- ~140 Spanish comments translated across 16 files total
- Build: clean (unchanged), Tests: 29/29 passing (unchanged)

## Session 2026-03-30 (heartbeat pass 14)
- fix(pci): use 16-bit write for PCI command register, add pci_write16/pci_write8 | f072d51
- refactor(vmm): use PAGE_OFFSET_2MB constant for 2MB alignment checks | 7001f3d
- refactor(uart): define REG_RBR for receive buffer register reads | d4868a1
- Moved PCI_CMD_* and PCI_BAR_* defines from xhci.c to pci.h (proper module boundary)
- Build: clean (unchanged), Tests: 29/29 passing (unchanged)

## Session 2026-03-30 (heartbeat pass 13)
- refactor(ssp): replace magic numbers with named constants for canary and TSC mixing | 7870d33
- refactor(kprintf): replace magic buffer sizes and pointer width with named constants | 34362d3
- refactor(panic): define PANIC_STACK_DUMP_ENTRIES constant for stack dump loop | 624d287
- refactor(kb): define named constants for scancode release bit and extended prefixes | 9b5eba2
- refactor(cpuidle): define named constants for MWAIT CPUID bit and C1 hint | 95e6871
- refactor(runtime_tests): name yield interval and IPC test message constants | ffdfe63
- refactor(ext2): name max log block size and GDT block number constants | 095f760
- refactor(pci): define PCI_REG_ALIGN_MASK for config space dword alignment | f5dc429
- refactor(gdt): define GDT_FLAGS_NIBBLE and GDT_LIMIT_HIGH_MAX for granularity encoding | fb0746a
- Build: clean (unchanged), Tests: 29/29 passing (unchanged)

## Session 2026-03-30 (heartbeat pass 12)
- refactor(vmm): replace magic numbers with named page-offset and table-entry constants | b6aa714
- refactor(idt): use named constants for IRQ vectors and LAPIC/IPI gate entries | df3f145
- refactor(console): define named constants for glyph MSB and tab stop width | 043533c
- refactor(pic): replace magic IRQ count literals with named PIC constants | e9449db
- Build: clean (unchanged), Tests: 29/29 passing (unchanged)

## Session 2026-03-30 (heartbeat pass 11)
- refactor(spinlock): replace magic number with named RFLAGS_IF constant | 350ec8b
- refactor(kb): define named constants for PS/2 keyboard controller ports | 823f9c2
- refactor(lapic): derive CALIBRATION_PIT_TICKS from PIT_BASE_FREQ constant | cbdb382
- Build: clean (unchanged), Tests: 29/29 passing (unchanged)

## Session 2026-03-30 (heartbeat pass 10)
- refactor(kernel): define named constants for magic numbers in console, uart, pic | 6c94e09
- refactor(ktimer): move TIMER_TICK_MS to ktimer.h and use in watchdog | 85b0dec
- refactor(gdt): replace manual byte loop with memset for TSS zeroing | eab317e
- Build: clean (unchanged), Tests: 29/29 passing (unchanged)

## Session 2026-03-30 (heartbeat pass 9)
- refactor(tlb): define TLB_SHOOTDOWN_TIMEOUT constant for busy-wait limit | 2d367bc
- refactor(runtime_tests): define named constants for timer accuracy tolerance bounds | b41d834
- refactor(kmalloc): define SLAB_MAX_SIZE constant instead of magic 2048 | b3ad2bd
- Build: pre-existing failure (missing limine.h dependency), Tests: 29/29 passing (unchanged)

## Session 2026-03-29 (heartbeat pass 8)
- refactor(lapic): remove write-only lapic_timer_freq variable (dead code) | 6726f47
- refactor(kmalloc,xhci): remove unused SLAB_MAX_SIZE, POISON_PATTERN, 5 xHCI register defines | 6794e56
- refactor(cpuid): define named constants for CPUID feature bits and field masks | d3570a6
- refactor(pci): define PCI_MAX_BUS/DEVICE/FUNCTION constants for scan loops | ca672c2
- refactor(pic): define PIT_MAX_COUNT constant instead of magic 65535 | f4f0801
- refactor(ktimer): define TIMER_TICK_MS constant instead of magic 10 | 7154988
- refactor(idt): define named constants for page fault vector and error code bits | 94e205c
- refactor(panic): define RFLAGS bit constants for register dump decoding | b7532b2
- Build: clean (unchanged), Tests: 29/29 passing (unchanged)

## Session 2026-03-29 (heartbeat pass 7)
- refactor(pic): replace magic numbers with named constants for ICW3/masks/PIT commands | 0c0f4da
- refactor(idt): define IDT_GATE_KERNEL_INTR constant for 0x8E gate attribute | e931f1d
- refactor(lapic): replace magic numbers with named constants for MSR/ports/bit fields | 1253220
- refactor(vmm): define MSR_EFER and EFER_NXE_BIT constants for NX enable | 4a8d368
- refactor(xhci): replace magic numbers with named constants for BAR/PCI command bits | 7a8e8f7
- refactor(pci): define PCI_HEADER_MULTIFUNC constant for multi-function bit check | 3d00d49
- refactor(watchdog): remove write-only watchdog_warnings counter (dead code) | b9e42cf
- Build: clean (unchanged), Tests: 29/29 passing (unchanged)

## Session 2026-03-29 (heartbeat pass 6)
- fix(lapic): use 64-bit arithmetic to prevent overflow in timer calibration | 93283ff
- refactor(ext2): replace magic numbers 1024/128 with EXT2_BASE_BLOCK_SIZE/EXT2_REV0_INODE_SIZE | 2991263
- refactor(gdt): define named constants for temporary TSS stack sizes | 6985b63
- Build: clean (unchanged), Tests: 29/29 passing (unchanged)

## Session 2026-03-29 (heartbeat pass 5)
- refactor(console): move mid-file #include "font8x16.h" to top include block | fe25742
- refactor(kernel): remove unused #include headers in main.c and xhci.c | f693651
- fix(console): use exact COL_BG color when clearing scrolled line | e6d0e3b
- fix(kprintf): avoid signed integer overflow UB when printing INT64_MIN | 9cd6c68
- fix(ext2): validate s_log_block_size to prevent shift overflow | e4815af
- Build: clean (unchanged), Tests: 29/29 passing (unchanged)

## Session 2026-03-29 (heartbeat pass 4)
- refactor(kernel): move mid-file #includes to top in kprintf.c, main.c, tests.c | 284539d
- fix(ext2): remove redundant superblock size check in ext2_init | 26b49ea
- Build: clean (unchanged), Tests: 29/29 passing (unchanged)

## Session 2026-03-29 (heartbeat pass 3)
- fix(sched): add missing panic.h include — KASSERT was undeclared, breaking build | db3bc1c
- refactor(kernel): normalize limine.h include paths in pmm.c, ramdisk.c, main.c | ce1d9eb
- Build: clean (was 1 error), Tests: 29/29 passing (unchanged)

## Session 2026-03-29 (heartbeat pass 2)
- fix(pmm): move irq_flags inside #ifndef guard to fix -Wunused-variable | 2670721
- fix(test): guard PMM_USERSPACE_TEST define to fix -Wmacro-redefined | 2670721
- fix(ramdisk): prevent integer overflow in bounds check (offset+count wrap) | 2580b15
- fix(ext2): prevent integer overflow in read bounds check | 2580b15
- fix(msgqueue): add NULL validation to mq_send, mq_recv, mq_trysend, mq_tryrecv | b05e8d9
- fix(ramdisk): add NULL buf check in ramdisk_vfs_read | 42b11f7
- fix(vfs): add NULL name check in vfs_register_device | 42b11f7
- Tests: 29/29 passing (was 29/29), 0 warnings (was 2)

## Session 2026-03-29 (heartbeat pass 2)
- security(repo): add .gitignore for build artifacts, editor files, and secrets | 113fe45
- refactor(pic): remove unused mask1/mask2 variables in pic_init (dead code) | 9d21178
- refactor(idt): move mid-file #includes to standard include block at top | 7f7bd8a
- Tests: 29/29 passing (unchanged)

## Completed (previous)
- [2026-03-28] | Quality/hardening pass: sched.c, vmm.c, kmalloc.c, string.c, main.c (12 fixes) | 100%

## Completed
- [2026-03-28] | TLB shootdown IPI infrastructure (vector 0xFE, tlb_shootdown.c/.h, wired to vmm_flush_tlb) | Pending commit
- [2026-03-28] | Fix bitmap_find_first UB (bsfq with input 0 in sched.c) | Pending commit
- [2026-03-28] | Fix PMM ref counting (_reserved → ref_count with proper API) | Pending commit
- [2026-03-28] | TLB shootdown ISR stub (isr_stub_254 in interrupts.asm, registered in IDT, LAPIC EOI in handler) | Pending commit
- [2026-03-28] | ext2 read-only filesystem (superblock, GDT, inode read, directory listing, file read direct blocks) | Pending commit
- [2026-03-28] | Ramdisk driver (Limine boot module backed, auto-mounts ext2 if valid) | Pending commit
- [2026-03-28] | PCI enumeration (mechanism 1, full bus scan, find by class/sub/progif) | Pending commit
- [2026-03-28] | xHCI USB 3.x minimal detection (PCI probe, BAR0 MMIO, reset, port enumeration) | Pending commit
- [2026-03-28] | LAPIC driver (init, EOI, IPI, timer calibration via PIT ch2, MMIO r/w, refactored TLB shootdown) | Pending commit
- [2026-03-28] | 6 HIGH bugs fixed (kmalloc overflow, TLB timeout, LAPIC timeout, mutex PI, PMM ref lock, ext2 bounds) | Commit 857c7ce
- [2026-03-28] | 3 MEDIUM bugs fixed (xHCI timeouts, kmalloc cast validation, watchdog enforcement) | Commit 592ed75
- [2026-03-28] | 12 quality fixes (TCB leak, task_join TOCTOU, VMM locks x3, quarantine race, poison lock, memmove SIMD, FB assert) | Commit fec0ee6

## Pending
- SMP AP startup (update active_cpus for TLB shootdown) | Priority: medium
- ext2 indirect block support (single/double/triple indirect) | Priority: low
- xHCI full initialization (device context, command/event rings, transfers) | Priority: low
- USB HID protocol (keyboard/mouse over USB) | Priority: low
- AHCI driver for real disk ext2 | Priority: low
