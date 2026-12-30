# Day 3 – BIOS and POST Troubleshooting

## Objective
To understand BIOS/UEFI settings, identify POST errors, and record the Windows boot configuration.

## Client Details
- **Client:** Gyan Setu Classes
- **Location:** Rajkot
- **Laptop:** Dell G15 5511
- **Manufacturer:** Dell

## Tasks Completed

### Task 1: BIOS/UEFI Information
Collected BIOS and system information using PowerShell and Windows System Information.

Details recorded:
- BIOS Manufacturer and Version
- BIOS Mode: UEFI
- Secure Boot State: On
- BIOS setup photographs

**Files:**
- `bios_snapshot.txt`
- `setup_1_main.jpg`
- `setup_2_hardware.jpg`
-  `setup_3_hardware.jpg`

### Task 2: POST Code Reference
Created an Excel sheet containing POST indicators, their meanings, first safe actions, and service manual page references.

**File:** `post_code_reference.xlsx`

**Source:** Dell G15 5511 Service Manual.

### Task 3: POST Troubleshooting Tickets
Created an Excel sheet with four troubleshooting cases covering:
- DRAM LED stays lit, no display
- Three short beeps followed by a black screen
- CMOS checksum error
- No boot device found

Recorded safe first actions and escalation details.

**File:** `post_tickets.xlsx`

### Task 4: Boot Chain Proof
Collected disk, partition, and Windows Boot Configuration Data (BCD) information using PowerShell.

Commands used:
- `Get-Disk`
- `Get-Partition`
- `bcdedit /enum`

**File:** `boot_chain_proof.txt`

## Final Output
All assignment files were collected and saved in a ZIP archive.

**ZIP File:** `gyan_setu_s3.zip`

## Conclusion
This assignment helped me understand BIOS/UEFI settings, POST troubleshooting, safe diagnostic actions, and the Windows boot process.
