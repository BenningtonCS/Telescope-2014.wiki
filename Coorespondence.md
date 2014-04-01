### Email to Meredith Hughes (Wesleyan U.) from Alan Rogers (MIT):

`Hi Meredith,`

`The machine is running Red Hat Enterprise Linux Client release 5.8 (Tikanga) with a 2.6.18 kernel.  CentOS may be worth considering, given their focus on full binary compatibility with RHEL.  Detailed system information is attached.`

`And just to mention it, there are newer drivers out there for the PCI-DAS 4020/12 card.  (With 3.x kernel support.)`

`Regards,`
`Tim`


`Dear Meredith,`
     `The minimum requirements for the PC using the current code is a PCI`
`slot and an AMD processor. The only operating system currently supported`
`is Linux kernel 2.6 or later. With help from a student in IT you could:`

`1] Get the FFT software for an Intel processor`

`2] Convert to Windows - a windows driver is available for the`
`PCI-DAS4020/12 ADC card.`

`3] Use a MAC`

`We are planning on doing some further development this summer I hope to`
`release an update for the Linux version using the AMD processor and`
`pending more tests we may put out a version using a Realtek USB TV dongle`
`instead of the PCI-DAS4020/12 card - I would still plan to use Linux and`
`leave it up to the user to convert to other operating systems. I realize`
`that many users would prefer Windows (as in the old SRT) but currently I`
`have no help or plans to make the conversion. I think you should consider`
`a new PC with PCI, AMD processor and Linux. If you pick out one your IT`
`likes you might want to check the model with us before you purchase it. I`
`expect there are some Linux users at Wesleyan? You might want to talk with`
`one of them and your IT person.`

                 `best regards Alan`


`Detailed information from Tim's attachment:`

`Linux reu5 2.6.18-308.1.1.el5 #1 SMP Fri Feb 17 16:47:13 EST 2012 i686 athlon i386 GNU/Linux`

`Red Hat Enterprise Linux Client release 5.8 (Tikanga)`

`processor	: 0`
`vendor_id	: AuthenticAMD`
`cpu family	: 15`
`model		: 107`
`model name	: AMD Athlon(tm) 64 X2 Dual Core Processor 4400+`
`stepping	: 1`
`cpu MHz		: 1000.000`
`cache size	: 512 KB`
`physical id	: 0`
`siblings	: 2`
`core id		: 0`
`cpu cores	: 2`
`apicid		: 0`
`fdiv_bug	: no`
`hlt_bug		: no`
`f00f_bug	: no`
`coma_bug	: no`
`fpu		: yes`
`fpu_exception	: yes`
`cpuid level	: 1`
`wp		: yes`
`flags		: fpu vme de pse tsc msr pae mce cx8 apic mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ht syscall nx mmxext fxsr_opt rdtscp lm 3dnowext 3dnow nonstop_tsc pni cx16 lahf_lm cmp_legacy svm extapic cr8legacy 3dnowprefetch ts fid vid ttp tm stc 100mhzsteps`
`bogomips	: 2009.10`

`processor	: 1`
`vendor_id	: AuthenticAMD`
`cpu family	: 15`
`model		: 107`
`model name	: AMD Athlon(tm) 64 X2 Dual Core Processor 4400+`
`stepping	: 1`
`cpu MHz		: 1000.000`
`cache size	: 512 KB`
`physical id	: 0`
`siblings	: 2`
`core id		: 1`
`cpu cores	: 2`
`apicid		: 1`
`fdiv_bug	: no`
`hlt_bug		: no`
`f00f_bug	: no`
`coma_bug	: no`
`fpu		: yes`
`fpu_exception	: yes`
`cpuid level	: 1`
`wp		: yes`
`flags		: fpu vme de pse tsc msr pae mce cx8 apic mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ht syscall nx mmxext fxsr_opt rdtscp lm 3dnowext 3dnow nonstop_tsc pni cx16 lahf_lm cmp_legacy svm extapic cr8legacy 3dnowprefetch ts fid vid ttp tm stc 100mhzsteps`
`bogomips	: 2009.10`

`MemTotal:      2073904 kB`
`MemFree:       1817544 kB`
`Buffers:         17088 kB`
`Cached:         155580 kB`
`SwapCached:          0 kB`
`Active:          81316 kB`
`Inactive:       149660 kB`
`HighTotal:     1178496 kB`
`HighFree:       957512 kB`
`LowTotal:       895408 kB`
`LowFree:        860032 kB`
`SwapTotal:     2096472 kB`
`SwapFree:      2096472 kB`
`Dirty:              12 kB`
`Writeback:           0 kB`
`AnonPages:       58420 kB`
`Mapped:          10492 kB`
`Slab:            12904 kB`
`PageTables:       1332 kB`
`NFS_Unstable:        0 kB`
`Bounce:              0 kB`
`CommitLimit:   3133424 kB`
`Committed_AS:   125400 kB`
`VmallocTotal:   114680 kB`
`VmallocUsed:      5736 kB`
`VmallocChunk:   108768 kB`
`HugePages_Total:     0`
`HugePages_Free:      0`
`HugePages_Rsvd:      0`
`Hugepagesize:     4096 kB`
`# dmidecode 2.11`
`SMBIOS 2.5 present.`
`33 structures occupying 1242 bytes.`
`Table at 0x000F0000.`

`Handle 0x0000, DMI type 0, 24 bytes`
`BIOS Information`
	`Vendor: Dell Inc.`
	`Version: 1.0.3`
	`Release Date: 06/15/2007`
	`Address: 0xE0000`
	`Runtime Size: 128 kB`
	`ROM Size: 512 kB`
	`Characteristics:`
		`PCI is supported`
		`PNP is supported`
		`APM is supported`
		`BIOS is upgradeable`
		`BIOS shadowing is allowed`
		`Boot from CD is supported`
		`Selectable boot is supported`
		`BIOS ROM is socketed`
		`EDD is supported`
		`5.25"/360 kB floppy services are supported (int 13h)`
		`5.25"/1.2 MB floppy services are supported (int 13h)`
		`3.5"/720 kB floppy services are supported (int 13h)`
		`3.5"/2.88 MB floppy services are supported (int 13h)`
		`Print screen service is supported (int 5h)`
		`8042 keyboard services are supported (int 9h)`
		`Serial services are supported (int 14h)`
		`Printer services are supported (int 17h)`
		`CGA/mono video services are supported (int 10h)`
		`ACPI is supported`
		`USB legacy is supported`
		`LS-120 boot is supported`
		`ATAPI Zip drive boot is supported`
		`BIOS boot specification is supported`
		`Targeted content distribution is supported`
	`BIOS Revision: 1.0`

`Handle 0x0001, DMI type 1, 27 bytes`
`System Information`
	`Manufacturer: Dell Inc.`
	`Product Name: Inspiron 531`
	`Version: 00`
	`Serial Number: BTN2QD1`
	`UUID: 44454C4C-5400-104E-8032-C2C04F514431`
	`Wake-up Type: Power Switch`
	`SKU Number:  `
	`Family:  `

`Handle 0x0002, DMI type 2, 8 bytes`
`Base Board Information`
	`Manufacturer: Dell Inc.`
	`Product Name: 0RY206`
	`Version: ...`
	`Serial Number: ..CN6986177E0617.`

`Handle 0x0003, DMI type 11, 5 bytes`
`OEM Strings`
	`String 1: www.dell.com`

`Handle 0x0004, DMI type 3, 17 bytes`
`Chassis Information`
	`Manufacturer: Dell Inc.`
	`Type: Desktop`
	`Lock: Not Present`
	`Version: Chassis Version`
	`Serial Number: BTN2QD1`
	`Asset Tag:           `
	`Boot-up State: Safe`
	`Power Supply State: Safe`
	`Thermal State: Safe`
	`Security Status: None`
	`OEM Information: 0x00000000`

`Handle 0x0005, DMI type 208, 10 bytes`
`OEM-specific Type`
	`Header and Data:`
		`D0 0A 05 00 02 01 FE 00 0E 02`

`Handle 0x0006, DMI type 212, 18 bytes`
`OEM-specific Type`
	`Header and Data:`
		`D4 12 06 00 70 00 71 00 00 10 2D 2E FF FF 00 00`
		`00 00`

`Handle 0x0007, DMI type 212, 93 bytes`
`OEM-specific Type`
	`Header and Data:`
		`D4 5D 07 00 70 00 71 00 00 46 7A 7B 51 00 65 F0`
		`00 52 00 65 F0 01 53 00 65 F0 02 6E 00 4E F7 08`
		`23 00 64 3F C0 9E 00 3E F8 02 9D 00 3E F8 00 A3`
		`00 3A FC 01 A1 00 3A FC 00 6D 00 55 FE 01 55 00`
		`55 FE 00 4A 01 54 FE 01 4B 01 54 FE 00 2D 00 4E`
		`E7 08 22 40 65 F0 04 FF FF 00 00 00 00`

`Handle 0x0008, DMI type 212, 18 bytes`
`OEM-specific Type`
	`Header and Data:`
		`D4 12 08 00 70 00 71 00 00 00 00 00 FF FF 00 00`
		`00 00`

`Handle 0x0009, DMI type 218, 17 bytes`
`OEM-specific Type`
	`Header and Data:`
		`DA 11 09 00 2E 14 88 00 00 00 00 FF FF 00 00 00`
		`00`

`Handle 0x000A, DMI type 221, 19 bytes`
`OEM-specific Type`
	`Header and Data:`
		`DD 13 0A 00 00 00 00 00 00 00 00 00 00 00 00 00`
		`00 00 00`

`Handle 0x000B, DMI type 222, 13 bytes`
`OEM-specific Type`
	`Header and Data:`
		`DE 0D 0B 00 00 00 00 00 00 00 00 00 00`

`Handle 0x000C, DMI type 4, 40 bytes`
`Processor Information`
	`Socket Designation: Socket AM2 `
	`Type: Central Processor`
	`Family: Athlon 64`
	`Manufacturer: AMD`
	`ID: B1 0F 06 00 FF FB 8B 17`
	`Signature: Family 15, Model 107, Stepping 1`
	`Flags:`
		`FPU (Floating-point unit on-chip)`
		`VME (Virtual mode extension)`
		`DE (Debugging extension)`
		`PSE (Page size extension)`
		`TSC (Time stamp counter)`
		`MSR (Model specific registers)`
		`PAE (Physical address extension)`
		`MCE (Machine check exception)`
		`CX8 (CMPXCHG8 instruction supported)`
		`APIC (On-chip APIC hardware supported)`
		`SEP (Fast system call)`
		`MTRR (Memory type range registers)`
		`PGE (Page global enable)`
		`MCA (Machine check architecture)`
		`CMOV (Conditional move instruction supported)`
		`PAT (Page attribute table)`
		`PSE-36 (36-bit page size extension)`
		`CLFSH (CLFLUSH instruction supported)`
		`MMX (MMX technology supported)`
		`FXSR (FXSAVE and FXSTOR instructions supported)`
		`SSE (Streaming SIMD extensions)`
		`SSE2 (Streaming SIMD extensions 2)`
		`HTT (Multi-threading)`
	`Version: AMD Athlon(tm) 64 X2 Dual Core Processor 4400+`
	`Voltage: 1.3 V`
	`External Clock: 200 MHz`
	`Max Speed: 3700 MHz`
	`Current Speed: 2300 MHz`
	`Status: Populated, Enabled`
	`Upgrade: Socket 940`
	`L1 Cache Handle: 0x000D`
	`L2 Cache Handle: 0x000E`
	`L3 Cache Handle: Not Provided`
	`Serial Number:  `
	`Asset Tag:  `
	`Part Number:  `
	`Core Count: 2`
	`Core Enabled: 2`
	`Thread Count: 2`
	`Characteristics:`
		`64-bit capable`

`Handle 0x000D, DMI type 7, 19 bytes`
`Cache Information`
	`Socket Designation: L1 Cache`
	`Configuration: Enabled, Not Socketed, Level 1`
	`Operational Mode: Write Back`
	`Location: Internal`
	`Installed Size: 256 kB`
	`Maximum Size: 256 kB`
	`Supported SRAM Types:`
		`Synchronous`
	`Installed SRAM Type: Synchronous`
	`Speed: Unknown`
	`Error Correction Type: Single-bit ECC`
	`System Type: Data`
	`Associativity: 4-way Set-associative`

`Handle 0x000E, DMI type 7, 19 bytes`
`Cache Information`
	`Socket Designation: L2 Cache`
	`Configuration: Enabled, Not Socketed, Level 2`
	`Operational Mode: Write Back`
	`Location: Internal`
	`Installed Size: 1024 kB`
	`Maximum Size: 1024 kB`
	`Supported SRAM Types:`
		`Synchronous`
	`Installed SRAM Type: Synchronous`
	`Speed: Unknown`
	`Error Correction Type: Single-bit ECC`
	`System Type: Unified`
	`Associativity: 4-way Set-associative`

`Handle 0x000F, DMI type 9, 13 bytes`
`System Slot Information`
	`Designation: PCI1`
	`Type: 32-bit PCI`
	`Current Usage: Available`
	`Length: Short`
	`ID: 1`
	`Characteristics:`
		`5.0 V is provided`
		`PME signal is supported`

`Handle 0x0010, DMI type 9, 13 bytes`
`System Slot Information`
	`Designation: PCI2`
	`Type: 32-bit PCI`
	`Current Usage: In Use`
	`Length: Short`
	`ID: 2`
	`Characteristics:`
		`5.0 V is provided`
		`PME signal is supported`

`Handle 0x0011, DMI type 9, 13 bytes`
`System Slot Information`
	`Designation: PCIEX16`
	`Type: x16 PCI Express`
	`Current Usage: In Use`
	`Length: Short`
	`ID: 1`
	`Characteristics:`
		`5.0 V is provided`
		`PME signal is supported`

`Handle 0x0012, DMI type 9, 13 bytes`
`System Slot Information`
	`Designation: PCIEX1_1`
	`Type: x1 PCI Express`
	`Current Usage: Available`
	`Length: Short`
	`ID: 2`
	`Characteristics:`
		`5.0 V is provided`
		`PME signal is supported`

`Handle 0x0013, DMI type 13, 22 bytes`
`BIOS Language Information`
	`Language Description Format: Long`
	`Installable Languages: 3`
		`n|US|iso8859-1`
		`n|US|iso8859-1`
		`r|CA|iso8859-1`
	`Currently Installed Language: n|US|iso8859-1`

`Handle 0x0014, DMI type 16, 15 bytes`
`Physical Memory Array`
	`Location: System Board Or Motherboard`
	`Use: System Memory`
	`Error Correction Type: None`
	`Maximum Capacity: 4 GB`
	`Error Information Handle: Not Provided`
	`Number Of Devices: 4`

`Handle 0x0015, DMI type 17, 27 bytes`
`Memory Device`
	`Array Handle: 0x0014`
	`Error Information Handle: Not Provided`
	`Total Width: 64 bits`
	`Data Width: 64 bits`
	`Size: 1024 MB`
	`Form Factor: DIMM`
	`Set: None`
	`Locator: DIMM_1`
	`Bank Locator: Not Specified`
	`Type: DDR2`
	`Type Detail: None`
	`Speed: 667 MHz`
	`Manufacturer: AD00000000000000`
	`Serial Number: 00001194`
	`Asset Tag: 010736`
	`Part Number: HYMP512U64CP8-Y5  `

`Handle 0x0016, DMI type 17, 27 bytes`
`Memory Device`
	`Array Handle: 0x0014`
	`Error Information Handle: Not Provided`
	`Total Width: 64 bits`
	`Data Width: 64 bits`
	`Size: 1024 MB`
	`Form Factor: DIMM`
	`Set: None`
	`Locator: DIMM_2`
	`Bank Locator: Not Specified`
	`Type: DDR2`
	`Type Detail: None`
	`Speed: 667 MHz`
	`Manufacturer: AD00000000000000`
	`Serial Number: 00005196`
	`Asset Tag: 010736`
	`Part Number: HYMP512U64CP8-Y5  `

`Handle 0x0017, DMI type 17, 27 bytes`
`Memory Device`
	`Array Handle: 0x0014`
	`Error Information Handle: Not Provided`
	`Total Width: 64 bits`
	`Data Width: 64 bits`
	`Size: No Module Installed`
	`Form Factor: DIMM`
	`Set: None`
	`Locator: DIMM_3`
	`Bank Locator: Not Specified`
	`Type: Unknown`
	`Type Detail: None`
	`Speed: Unknown`
	`Manufacturer: None`
	`Serial Number: None`
	`Asset Tag: None`
	`Part Number: None`

`Handle 0x0018, DMI type 17, 27 bytes`
`Memory Device`
	`Array Handle: 0x0014`
	`Error Information Handle: Not Provided`
	`Total Width: 64 bits`
	`Data Width: 64 bits`
	`Size: No Module Installed`
	`Form Factor: DIMM`
	`Set: None`
	`Locator: DIMM_4`
	`Bank Locator: Not Specified`
	`Type: Unknown`
	`Type Detail: None`
	`Speed: Unknown`
	`Manufacturer: None`
	`Serial Number: None`
	`Asset Tag: None`
	`Part Number: None`

`Handle 0x0019, DMI type 19, 15 bytes`
`Memory Array Mapped Address`
	`Starting Address: 0x00000000000`
	`Ending Address: 0x0007FFFFFFF`
	`Range Size: 2 GB`
	`Physical Array Handle: 0x0014`
	`Partition Width: 1`

`Handle 0x001A, DMI type 20, 19 bytes`
`Memory Device Mapped Address`
	`Starting Address: 0x00000000000`
	`Ending Address: 0x0003FFFFFFF`
	`Range Size: 1 GB`
	`Physical Device Handle: 0x0015`
	`Memory Array Mapped Address Handle: 0x0019`
	`Partition Row Position: 1`

`Handle 0x001B, DMI type 20, 19 bytes`
`Memory Device Mapped Address`
	`Starting Address: 0x00040000000`
	`Ending Address: 0x0007FFFFFFF`
	`Range Size: 1 GB`
	`Physical Device Handle: 0x0016`
	`Memory Array Mapped Address Handle: 0x0019`
	`Partition Row Position: 1`

`Handle 0x001C, DMI type 20, 19 bytes`
`Memory Device Mapped Address`
	`Starting Address: 0x00000000000`
	`Ending Address: 0x000000003FF`
	`Range Size: 1 kB`
	`Physical Device Handle: 0x0017`
	`Memory Array Mapped Address Handle: 0x0019`
	`Partition Row Position: 1`

`Handle 0x001D, DMI type 20, 19 bytes`
`Memory Device Mapped Address`
	`Starting Address: 0x00000000000`
	`Ending Address: 0x000000003FF`
	`Range Size: 1 kB`
	`Physical Device Handle: 0x0018`
	`Memory Array Mapped Address Handle: 0x0019`
	`Partition Row Position: 1`

`Handle 0x001E, DMI type 32, 11 bytes`
`System Boot Information`
	`Status: No errors detected`

`Handle 0x001F, DMI type 12, 5 bytes`
`System Configuration Options`
	`Option 1:  `

`Handle 0x0020, DMI type 127, 4 bytes`
`End Of Table`

`Linux version 2.6.18-308.1.1.el5 (mockbuild@x86-002.build.bos.redhat.com) (gcc version 4.1.2 20080704 (Red Hat 4.1.2-52)) #1 SMP Fri Feb 17 16:47:13 EST 2012`
`BIOS-provided physical RAM map:`
 `BIOS-e820: 0000000000010000 - 000000000009f000 (usable)`
 `BIOS-e820: 000000000009f000 - 00000000000a0000 (reserved)`
 `BIOS-e820: 00000000000f0000 - 0000000000100000 (reserved)`
 `BIOS-e820: 0000000000100000 - 000000007fee0000 (usable)`
 `BIOS-e820: 000000007fee0000 - 000000007fee3000 (ACPI NVS)`
 `BIOS-e820: 000000007fee3000 - 000000007fef0000 (ACPI data)`
 `BIOS-e820: 000000007fef0000 - 000000007ff00000 (reserved)`
 `BIOS-e820: 00000000f0000000 - 00000000f4000000 (reserved)`
 `BIOS-e820: 00000000fec00000 - 0000000100000000 (reserved)`
`1150MB HIGHMEM available.`
`896MB LOWMEM available.`
`found SMP MP-table at 000f4c70`
`Memory for crash kernel (0x0 to 0x0) notwithin permissible range`
`disabling kdump`
`Using x86 segment limits to approximate NX protection`
`On node 0 totalpages: 524000`
  `DMA zone: 4096 pages, LIFO batch:0`
  `Normal zone: 225280 pages, LIFO batch:31`
  `HighMem zone: 294624 pages, LIFO batch:31`
`DMI 2.5 present.`
`DMI: Dell Inc. Inspiron 531/0RY206, BIOS 1.0.3 06/15/2007`
`Using APIC driver default`
`ACPI: RSDP (v002 DELL                                  ) @ 0x000f7030`
`ACPI: XSDT (v001 DELL    AS09    0x42302e31 AWRD 0x00000000) @ 0x7fee3100`
`ACPI: FADT (v003 DELL    AS09    0x42302e31 AWRD 0x00000000) @ 0x7fee9380`
`ACPI: SLIC (v001 DELL    AS09    0x42302e31 AWRD 0x00000000) @ 0x7fee9580`
`ACPI: SSDT (v001 DELL    AS09    0x00000001  LTP 0x00000001) @ 0x7fee9740`
`ACPI: HPET (v001 DELL    AS09    0x42302e31 AWRD 0x00000098) @ 0x7fee9a00`
`ACPI: MCFG (v001 DELL    AS09    0x42302e31 AWRD 0x00000000) @ 0x7fee9a80`
`ACPI: MADT (v001 DELL    AS09    0x42302e31 AWRD 0x00000000) @ 0x7fee94c0`
`ACPI: DSDT (v001 DELL    AS09    0x00001000 MSFT 0x03000000) @ 0x00000000`
`ACPI: PM-Timer IO Port: 0x1008`
`ACPI: Local APIC address 0xfee00000`
`ACPI: LAPIC (acpi_id[0x00] lapic_id[0x00] enabled)`
`Processor #0 15:11 APIC version 16`
`ACPI: LAPIC (acpi_id[0x01] lapic_id[0x01] enabled)`
`Processor #1 15:11 APIC version 16`
`ACPI: LAPIC_NMI (acpi_id[0x00] high edge lint[0x1])`
`ACPI: LAPIC_NMI (acpi_id[0x01] high edge lint[0x1])`
`ACPI: HPET id: 0x10de8201 base: 0xfefff000`
`Using ACPI for processor (LAPIC) configuration information`
`Intel MultiProcessor Specification v1.4`
    `Virtual Wire compatibility mode.`
`OEM ID: OEM00000 Product ID: PROD00000000 APIC at: 0xFEE00000`
`I/O APIC #2 Version 17 at 0xFEC00000.`
`Enabling APIC mode:  Flat.  Using 1 I/O APICs`
`Processors: 2`
`Allocating PCI resources starting at 80000000 (gap: 7ff00000:70100000)`
`Detected 2310.470 MHz processor.`
`Built 1 zonelists.  Total pages: 524000`
`Kernel command line: ro root=LABEL=/ rhgb quiet pci=noacpi`
`mapped APIC to ffffd000 (fee00000)`
`mapped IOAPIC to ffffc000 (fec00000)`
`Enabling fast FPU save and restore... done.`
`Enabling unmasked SIMD FPU exception support... done.`
`Initializing CPU#0`
`CPU 0 irqstacks, hard=c0773000 soft=c0753000`
`PID hash table entries: 4096 (order: 12, 16384 bytes)`
`spurious 8259A interrupt: IRQ7.`
`Console: colour VGA+ 80x25`
`Dentry cache hash table entries: 131072 (order: 7, 524288 bytes)`
`Inode-cache hash table entries: 65536 (order: 6, 262144 bytes)`
`Memory: 2070296k/2096000k available (2207k kernel code, 24436k reserved, 919k data, 232k init, 1178496k highmem)`
`Checking if this processor honours the WP bit even in supervisor mode... Ok.`
`hpet0: at MMIO 0xfefff000 (virtual 0xf8800000), IRQs 2, 8, 31`
`hpet0: 3 32-bit timers, 25000000 Hz`
`Using HPET for base-timer`
`Calibrating delay loop (skipped), value calculated using timer frequency.. 4620.94 BogoMIPS (lpj=2310470)`
`Security Framework v1.0.0 initialized`
`SELinux:  Initializing.`
`SELinux:  Starting in permissive mode`
`selinux_register_security:  Registering secondary module capability`
`Capability LSM initialized as secondary`
`Mount-cache hash table entries: 512`
`CPU: After generic identify, caps: 178bfbff ebd3fbff 00000000 00000000 00002001 00000000 0000011f`
`CPU: After vendor identify, caps: 178bfbff ebd3fbff 00000000 00000000 00002001 00000000 0000011f`
`CPU: L1 I Cache: 64K (64 bytes/line), D cache 64K (64 bytes/line)`
`CPU: L2 Cache: 512K (64 bytes/line)`
`CPU 0(2) -> Core 0`
`CPU: After all inits, caps: 178bf3ff ebd3fbff 00000000 01000410 00002001 00000000 0000011f`
`Intel machine check architecture supported.`
`Intel machine check reporting enabled on CPU#0.`
`Checking 'hlt' instruction... OK.`
`SMP alternatives: switching to UP code`
`ACPI: Core revision 20060707`
`ACPI: setting ELCR to 0ea0 (from 0ca0)`
`CPU0: AMD Athlon(tm) 64 X2 Dual Core Processor 4400+ stepping 01`
`SMP alternatives: switching to SMP code`
`Booting processor 1/1 eip 11000`
`CPU 1 irqstacks, hard=c0774000 soft=c0754000`
`Initializing CPU#1`
`Calibrating delay using timer specific routine.. 4621.01 BogoMIPS (lpj=2310505)`
`CPU: After generic identify, caps: 178bfbff ebd3fbff 00000000 00000000 00002001 00000000 0000011f`
`CPU: After vendor identify, caps: 178bfbff ebd3fbff 00000000 00000000 00002001 00000000 0000011f`
`CPU: L1 I Cache: 64K (64 bytes/line), D cache 64K (64 bytes/line)`
`CPU: L2 Cache: 512K (64 bytes/line)`
`CPU 1(2) -> Core 1`
`CPU: After all inits, caps: 178bf3ff ebd3fbff 00000000 01000410 00002001 00000000 0000011f`
`Intel machine check architecture supported.`
`Intel machine check reporting enabled on CPU#1.`
`CPU1: AMD Athlon(tm) 64 X2 Dual Core Processor 4400+ stepping 01`
`Total of 2 processors activated (9241.95 BogoMIPS).`
`ExtINT not setup in hardware but reported by MP table`
`ENABLING IO-APIC IRQs`
`..TIMER: vector=0x31 apic1=0 pin1=2 apic2=0 pin2=0`
`Using local APIC timer interrupts.`
`checking TSC synchronization across 2 CPUs: `
`CPU#0 had 562 usecs TSC skew, fixed it up.`
`CPU#1 had -562 usecs TSC skew, fixed it up.`
`Brought up 2 CPUs`
`sizeof(vma)=84 bytes`
`sizeof(page)=32 bytes`
`sizeof(inode)=340 bytes`
`sizeof(dentry)=136 bytes`
`sizeof(ext3inode)=492 bytes`
`sizeof(buffer_head)=52 bytes`
`sizeof(skbuff)=176 bytes`
`migration_cost=153`
`checking if image is initramfs... it is`
`Freeing initrd memory: 2559k freed`
`NET: Registered protocol family 16`
`ACPI: bus type pci registered`
`PCI: Using MMCONFIG`
`Setting up standard PCI resources`
`ACPI: Interpreter enabled`
`ACPI: Using PIC for interrupt routing`
`ACPI: No dock devices found.`
`Linux Plug and Play Support v0.97 (c) Adam Belay`
`pnp: PnP ACPI init`
`pnp: IRQ 8 override to level, low`
`PCI: setting IRQ 8 as level-triggered`
`pnp: PnP ACPI: found 10 devices`
`usbcore: registered new driver usbfs`
`usbcore: registered new driver hub`
`PCI: Probing PCI hardware`
`PCI: Probing PCI hardware (bus 00)`
`PCI: Transparent bridge - 0000:00:04.0`
`PCI: Using IRQ router default [10de/03ea] at 0000:00:00.0`
`PCI->APIC IRQ transform: 0000:00:01.1[A] -> IRQ 10`
`PCI->APIC IRQ transform: 0000:00:02.0[A] -> IRQ 7`
`PCI->APIC IRQ transform: 0000:00:02.1[B] -> IRQ 11`
`PCI->APIC IRQ transform: 0000:00:05.0[B] -> IRQ 11`
`PCI->APIC IRQ transform: 0000:00:07.0[A] -> IRQ 5`
`PCI->APIC IRQ transform: 0000:00:08.0[A] -> IRQ 11`
`PCI->APIC IRQ transform: 0000:00:08.1[B] -> IRQ 10`
`PCI->APIC IRQ transform: 0000:01:09.0[A] -> IRQ 7`
`PCI->APIC IRQ transform: 0000:02:00.0[A] -> IRQ 7`
`NetLabel: Initializing`
`NetLabel:  domain hash size = 128`
`NetLabel:  protocols = UNLABELED CIPSOv4`
`NetLabel:  unlabeled traffic allowed by default`
`pnp: 00:01: ioport range 0x1000-0x107f could not be reserved`
`pnp: 00:01: ioport range 0x1080-0x10ff has been reserved`
`pnp: 00:01: ioport range 0x1400-0x147f has been reserved`
`pnp: 00:01: ioport range 0x1480-0x14ff could not be reserved`
`pnp: 00:01: ioport range 0x1800-0x187f has been reserved`
`pnp: 00:01: ioport range 0x1880-0x18ff has been reserved`
`pnp: 00:08: iomem range 0xf0000000-0xf3ffffff has been reserved`
`pnp: 00:09: iomem range 0xcce00-0xcffff has been reserved`
`pnp: 00:09: iomem range 0xf0000-0xf7fff could not be reserved`
`pnp: 00:09: iomem range 0xf8000-0xfbfff could not be reserved`
`pnp: 00:09: iomem range 0xfc000-0xfffff could not be reserved`
`PCI: Bridge: 0000:00:04.0`
  `IO window: b000-0000`
  `MEM window: fde00000-00000000`
  `PREFETCH window 0x00000000fdd00000-0x00000000fddfffff`
`PCI: Bridge: 0000:00:09.0`
  `IO window: a000-0000`
  `MEM window: f8000000-00000000`
  `PREFETCH window 0x00000000e0000000-0x00000000efffffff`
`PCI: Bridge: 0000:00:0b.0`
  `IO window: 9000-0000`
  `MEM window: fdc00000-00000000`
  `PREFETCH window 0x00000000fdb00000-0x00000000fdbfffff`
`PCI: Setting latency timer of device 0000:00:04.0 to 64`
`PCI: Setting latency timer of device 0000:00:09.0 to 64`
`PCI: Setting latency timer of device 0000:00:0b.0 to 64`
`NET: Registered protocol family 2`
`IP route cache hash table entries: 32768 (order: 5, 131072 bytes)`
`TCP established hash table entries: 131072 (order: 8, 1048576 bytes)`
`TCP bind hash table entries: 65536 (order: 7, 524288 bytes)`
`TCP: Hash tables configured (established 131072 bind 65536)`
`TCP reno registered`
`apm: BIOS version 1.2 Flags 0x07 (Driver version 1.16ac)`
`apm: disabled - APM is not SMP safe.`
`audit: initializing netlink socket (disabled)`
`type=2000 audit(1365796081.633:1): initialized`
`highmem bounce pool size: 64 pages`
`Total HugeTLB memory allocated, 0`
`VFS: Disk quotas dquot_6.5.1`
`Dquot-cache hash table entries: 1024 (order 0, 4096 bytes)`
`SELinux:  Registering netfilter hooks`
`Initializing Cryptographic API`
`alg: No test for crc32c (crc32c-generic)`
`ksign: Installing public key data`
`Loading keyring`
`- Added public key C4E82B221DEBFAB4`
`- User ID: Red Hat, Inc. (Kernel Module GPG key)`
`io scheduler noop registered`
`io scheduler anticipatory registered`
`io scheduler deadline registered`
`io scheduler cfq registered (default)`
`pci 0000:00:00.0: Enabling HT MSI Mapping`
`pci 0000:00:04.0: Enabling HT MSI Mapping`
`pci 0000:00:05.0: Enabling HT MSI Mapping`
`pci 0000:00:07.0: Enabling HT MSI Mapping`
`pci 0000:00:08.0: Enabling HT MSI Mapping`
`pci 0000:00:08.1: Enabling HT MSI Mapping`
`pci 0000:00:09.0: Enabling HT MSI Mapping`
`pci 0000:00:0b.0: Enabling HT MSI Mapping`
`Boot video device is 0000:02:00.0`
`PCI: Setting latency timer of device 0000:00:09.0 to 64`
`PCI: Setting latency timer of device 0000:00:0b.0 to 64`
`pci_hotplug: PCI Hot Plug PCI Core version: 0.5`
`ACPI: Fan [FAN] (on)`
`ACPI: Thermal Zone [THRM] (20 C)`
`Real Time Clock Driver v1.12ac`
`hpet_resources: 0xfefff000 is busy`
`Non-volatile memory driver v1.2`
`Linux agpgart interface v0.101 (c) Dave Jones`
`Serial: 8250/16550 driver $Revision: 1.90 $ 4 ports, IRQ sharing enabled`
`brd: module loaded`
`Uniform Multi-Platform E-IDE driver Revision: 7.00alpha2`
`ide: Assuming 33MHz system bus speed for PIO modes; override with idebus=xx`
`NFORCE-MCP61: IDE controller at PCI slot 0000:00:06.0`
`NFORCE-MCP61: chipset revision 162`
`NFORCE-MCP61: not 100% native mode: will probe irqs later`
`NFORCE-MCP61: 0000:00:06.0 (rev a2) UDMA133 controller`
    `ide0: BM-DMA at 0xf000-0xf007, BIOS settings: hda:DMA, hdb:DMA`
`Probing IDE interface ide0...`
`Probing IDE interface ide0...`
`Probing IDE interface ide1...`
`ide-floppy driver 0.99.newide`
`usbcore: registered new driver hiddev`
`usbcore: registered new driver usbhid`
`drivers/usb/input/hid-core.c: v2.6:USB HID core driver`
`PNP: No PS/2 controller found. Probing ports directly.`
`serio: i8042 KBD port at 0x60,0x64 irq 1`
`serio: i8042 AUX port at 0x60,0x64 irq 12`
`mice: PS/2 mouse device common for all mice`
`md: md driver 0.90.3 MAX_MD_DEVS=256, MD_SB_DISKS=27`
`md: bitmap version 4.39`
`TCP bic registered`
`Initializing IPsec netlink socket`
`NET: Registered protocol family 1`
`NET: Registered protocol family 17`
`Using IPI No-Shortcut mode`
`ACPI: (supports S0 S3 S4 S5)`
`Initalizing network drop monitor service`
`Time: tsc clocksource has been installed.`
`Freeing unused kernel memory: 232k freed`
`Write protecting the kernel read-only data: 417k`
`PCI: Setting latency timer of device 0000:00:02.1 to 64`
`ehci_hcd 0000:00:02.1: EHCI Host Controller`
`ehci_hcd 0000:00:02.1: new USB bus registered, assigned bus number 1`
`ehci_hcd 0000:00:02.1: debug port 1`
`PCI: cache line size of 64 is not supported by device 0000:00:02.1`
`ehci_hcd 0000:00:02.1: irq 11, io mem 0xfe02e000`
`ehci_hcd 0000:00:02.1: USB 2.0 started, EHCI 1.00, driver 10 Dec 2004`
`usb usb1: configuration #1 chosen from 1 choice`
`hub 1-0:1.0: USB hub found`
`hub 1-0:1.0: 10 ports detected`
`ohci_hcd: 2005 April 22 USB 1.1 'Open' Host Controller (OHCI) Driver (PCI)`
`PCI: Setting latency timer of device 0000:00:02.0 to 64`
`ohci_hcd 0000:00:02.0: OHCI Host Controller`
`ohci_hcd 0000:00:02.0: new USB bus registered, assigned bus number 2`
`ohci_hcd 0000:00:02.0: irq 7, io mem 0xfe02f000`
`usb usb2: configuration #1 chosen from 1 choice`
`hub 2-0:1.0: USB hub found`
`hub 2-0:1.0: 10 ports detected`
`USB Universal Host Controller Interface driver v3.0`
`SCSI subsystem initialized`
`libata version 3.00 loaded.`
`sata_nv 0000:00:08.0: version 3.5`
`PCI: Setting latency timer of device 0000:00:08.0 to 64`
`scsi0 : sata_nv`
`scsi1 : sata_nv`
`ata1: SATA max UDMA/133 cmd 0x9f0 ctl 0xbf0 bmdma 0xd800 irq 11`
`ata2: SATA max UDMA/133 cmd 0x970 ctl 0xb70 bmdma 0xd808 irq 11`
`usb 2-3: new full speed USB device using ohci_hcd and address 2`
`usb 2-3: configuration #1 chosen from 1 choice`
`hub 2-3:1.0: USB hub found`
`hub 2-3:1.0: 4 ports detected`
`ata1: SATA link up 3.0 Gbps (SStatus 123 SControl 300)`
`ata1.00: ATA-7: WDC WD1600AAJS-75PSA0, 05.06H05, max UDMA/133`
`ata1.00: 312500000 sectors, multi 1: LBA48 NCQ (depth 0/32)`
`ata1.00: configured for UDMA/133`
`usb 2-3.2: new low speed USB device using ohci_hcd and address 3`
`usb 2-3.2: configuration #1 chosen from 1 choice`
`input: Dell Dell USB Mouse as /class/input/input0`
`input,hidraw0: USB HID v1.10 Mouse [Dell Dell USB Mouse] on usb-0000:00:02.0-3.2`
`usb 2-3.3: new low speed USB device using ohci_hcd and address 4`
`ata2: SATA link up 1.5 Gbps (SStatus 113 SControl 300)`
`ata2.00: ATAPI: TSSTcorp CD-RW/DVD-ROM TS-H493B, D200, max UDMA/33`
`ata2.00: configured for UDMA/33`
  `Vendor: ATA       Model: WDC WD1600AAJS-7  Rev: 05.0`
  `Type:   Direct-Access                      ANSI SCSI revision: 05`
`SCSI device sda: 312500000 512-byte hdwr sectors (160000 MB)`
`sda: Write Protect is off`
`sda: Mode Sense: 00 3a 00 00`
`SCSI device sda: drive cache: write back`
`SCSI device sda: 312500000 512-byte hdwr sectors (160000 MB)`
`sda: Write Protect is off`
`sda: Mode Sense: 00 3a 00 00`
`SCSI device sda: drive cache: write back`
 `sda: sda1 sda2 sda3 sda4 < sda5 >`
`sd 0:0:0:0: Attached scsi disk sda`
  `Vendor: TSSTcorp  Model: CDRWDVD TS-H493B  Rev: D200`
  `Type:   CD-ROM                             ANSI SCSI revision: 05`
`PCI: Setting latency timer of device 0000:00:08.1 to 64`
`scsi2 : sata_nv`
`scsi3 : sata_nv`
`ata3: SATA max UDMA/133 cmd 0x9e0 ctl 0xbe0 bmdma 0xc400 irq 10`
`ata4: SATA max UDMA/133 cmd 0x960 ctl 0xb60 bmdma 0xc408 irq 10`
`usb 2-3.3: configuration #1 chosen from 1 choice`
`input: KVM USB KVM SWITCH as /class/input/input1`
`input,hidraw0: USB HID v1.00 Keyboard [KVM USB KVM SWITCH] on usb-0000:00:02.0-3.3`
`input: KVM USB KVM SWITCH as /class/input/input2`
`input,hidraw0: USB HID v1.00 Mouse [KVM USB KVM SWITCH] on usb-0000:00:02.0-3.3`
`device-mapper: uevent: version 1.0.3`
`device-mapper: ioctl: 4.11.6-ioctl (2011-02-18) initialised: dm-devel@redhat.com`
`device-mapper: dm-raid45: initialized v0.2594l`
`EXT3-fs: INFO: recovery required on readonly filesystem.`
`EXT3-fs: write access will be enabled during recovery.`
`kjournald starting.  Commit interval 5 seconds`
`EXT3-fs: recovery complete.`
`EXT3-fs: mounted filesystem with ordered data mode.`
`SELinux:  Disabled at runtime.`
`SELinux:  Unregistering netfilter hooks`
`type=1404 audit(1365796106.209:2): selinux=0 auid=4294967295 ses=4294967295`
`802.1Q VLAN Support v1.8 Ben Greear <greearb@candelatech.com>`
`All bugs added by David S. Miller <davem@redhat.com>`
`input: PC Speaker as /class/input/input3`
`EDAC MC: Ver: 2.0.1 Feb 17 2012`
`forcedeth: Reverse Engineered nForce ethernet driver. Version 0.64.`
`PCI: Setting latency timer of device 0000:00:07.0 to 64`
`sd 0:0:0:0: Attached scsi generic sg0 type 0`
`scsi 1:0:0:0: Attached scsi generic sg1 type 5`
`forcedeth 0000:00:07.0: ifname eth0, PHY OUI 0x732 @ 1, addr 00:1a:a0:56:ab:f6`
`forcedeth 0000:00:07.0: highdma pwrctl mgmt lnktim msi desc-v3`
`hda_intel: Disable MSI for Nvidia chipset`
`PCI: Setting latency timer of device 0000:00:05.0 to 64`
`sr0: scsi3-mmc drive: 8x/48x writer cd/rw xa/form2 cdda tray`
`Uniform CD-ROM driver Revision: 3.20`
`sr 1:0:0:0: Attached scsi CD-ROM sr0`
`hda_codec: ALC888: BIOS auto-probing.`
`EDAC MC0: Giving out device to k8_edac Athlon64/Opteron: DEV 0000:00:18.2`
`floppy0: no floppy controllers found`
`work still pending`
`lp: driver loaded but no devices found`
`ACPI: Power Button (FF) [PWRF]`
`ACPI: Power Button (CM) [PWRB]`
`ACPI: Mapper loaded`
`dell-wmi: No known WMI GUID found`
`md: Autodetecting RAID arrays.`
`md: autorun ...`
`md: ... autorun DONE.`
`device-mapper: multipath: version 1.0.6 loaded`
`EXT3 FS on sda5, internal journal`
`kjournald starting.  Commit interval 5 seconds`
`EXT3 FS on sda1, internal journal`
`EXT3-fs: mounted filesystem with ordered data mode.`
`kjournald starting.  Commit interval 5 seconds`
`EXT3 FS on sda3, internal journal`
`EXT3-fs: mounted filesystem with ordered data mode.`
`Adding 2096472k swap on /dev/sda2.  Priority:-1 extents:1 across:2096472k`
`powernow-k8: Found 1 AMD Athlon(tm) 64 X2 Dual Core Processor 4400+ processors (2 cpu cores) (version 2.20.00)`
`powernow-k8:    0 : fid 0xf (2300 MHz), vid 0xa`
`powernow-k8:    1 : fid 0xe (2200 MHz), vid 0xb`
`powernow-k8:    2 : fid 0xc (2000 MHz), vid 0xd`
`powernow-k8:    3 : fid 0xa (1800 MHz), vid 0xf`
`powernow-k8:    4 : fid 0x2 (1000 MHz), vid 0x12`
`Loading iSCSI transport class v2.0-871.`
`libcxgbi:libcxgbi_init_module: tag itt 0x1fff, 13 bits, age 0xf, 4 bits.`
`libcxgbi:ddp_setup_host_page_size: system PAGE 4096, ddp idx 0.`
`Chelsio T3 iSCSI Driver cxgb3i v2.0.0 (Jun. 2010)`
`iscsi: registered transport (cxgb3i)`
`Time: hpet clocksource has been installed.`
`NET: Registered protocol family 10`
`lo: Disabled Privacy Extensions`
`IPv6 over IPv4 tunneling driver`
`sit0: Disabled Privacy Extensions`
`cnic: Broadcom NetXtreme II CNIC Driver cnic v2.5.7 (July 20, 2011)`
`Broadcom NetXtreme II iSCSI Driver bnx2i v2.7.0.3 (Aug 04, 2011)`
`iscsi: registered transport (bnx2i)`
`iscsi: registered transport (tcp)`
`iscsi: registered transport (iser)`
`iscsi: registered transport (be2iscsi)`
`eth0: no IPv6 routers present`
`eth0: link down.`
`acqrsPCI: module license 'Proprietary' taints kernel.`
`acqrsPCI: Initializing module acqrsPCI (Acqiris IO Driver) version 1.6.12`
`acqrsPCI:   compiled for linux kernel version 2.6.18-92.1.13.el5`
`acqrsPCI: debug level = 0x00 (insmod acqrsPCI.o dbgl=N) `
`acqrsPCI:   N: 0x1 DMA; 0x2 interrupt function; 0x4 module r/w ioctrl; 0x8 end of acquisition `
`acqrsPCI:   N: 0x10 initialization; 0x20 memory allocations `
`acqrsPCI: Major Number = 124`
`PCI-DAS4020-12.v1.18: Board #0 BADR0 = 0xf897c000, BADR2 = 0xf89d6000, BADR3 = 0xf8a92000 `
`PCI-DAS4020-12.v1.18: IRQ=7 8/29/2007 Warren J. Jasper <wjasper@tx.ncsu.edu>`
`00:00.0 RAM memory: NVIDIA Corporation MCP61 Memory Controller (rev a1)`
`00:01.0 ISA bridge: NVIDIA Corporation MCP61 LPC Bridge (rev a2)`
`00:01.1 SMBus: NVIDIA Corporation MCP61 SMBus (rev a2)`
`00:01.2 RAM memory: NVIDIA Corporation MCP61 Memory Controller (rev a2)`
`00:02.0 USB controller: NVIDIA Corporation MCP61 USB 1.1 Controller (rev a3)`
`00:02.1 USB controller: NVIDIA Corporation MCP61 USB 2.0 Controller (rev a3)`
`00:04.0 PCI bridge: NVIDIA Corporation MCP61 PCI bridge (rev a1)`
`00:05.0 Audio device: NVIDIA Corporation MCP61 High Definition Audio (rev a2)`
`00:06.0 IDE interface: NVIDIA Corporation MCP61 IDE (rev a2)`
`00:07.0 Bridge: NVIDIA Corporation MCP61 Ethernet (rev a2)`
`00:08.0 IDE interface: NVIDIA Corporation MCP61 SATA Controller (rev a2)`
`00:08.1 IDE interface: NVIDIA Corporation MCP61 SATA Controller (rev a2)`
`00:09.0 PCI bridge: NVIDIA Corporation MCP61 PCI Express bridge (rev a2)`
`00:0b.0 PCI bridge: NVIDIA Corporation MCP61 PCI Express bridge (rev a2)`
`00:18.0 Host bridge: Advanced Micro Devices [AMD] K8 [Athlon64/Opteron] HyperTransport Technology Configuration`
`00:18.1 Host bridge: Advanced Micro Devices [AMD] K8 [Athlon64/Opteron] Address Map`
`00:18.2 Host bridge: Advanced Micro Devices [AMD] K8 [Athlon64/Opteron] DRAM Controller`
`00:18.3 Host bridge: Advanced Micro Devices [AMD] K8 [Athlon64/Opteron] Miscellaneous Control`
`01:09.0 Unassigned class [ffff]: Measurement Computing PCI-DAS4020/12 (rev 02)`
`02:00.0 VGA compatible controller: NVIDIA Corporation G86 [GeForce 8300 GS] (rev a1)`
