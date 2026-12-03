# 🏛️ CMS Medicare ESRD PPS Pricer on IBM Enterprise COBOL 6.5.0

<!-- AWS_TOP_BADGE_START -->
> **LIVE on AWS Marketplace (`$1,000/mo` flat per container, 100% Air-Gapped, Zero Sales Calls):** [Cobol.IQ (52 Mainframe MCP Tools)](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) | [Decode.IQ (C/C++ -> Safe Rust, IBM i RPG -> Linux, Parity)](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) | [All Listings](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok)
> **100% Commercial Output Ownership (`$0` runtime tax):** Ship, modify, or sell generated code to clients with zero royalties or vendor lock-in.
<!-- AWS_TOP_BADGE_END -->

> **Federal Production Release 2021.2 — Live Bare-Metal IBM z/OS Compilation & Ground Truth Forensic Anatomy**

[![Mainframe Host](https://img.shields.io/badge/IBM%20z%2FOS-V2R5%20(z16)-002D62?style=flat&logo=ibm)](https://github.com/coboliqcom/esrd-pricer-cobol65-verified)
[![Compiler](https://img.shields.io/badge/Enterprise%20COBOL-v6.5.0%20(P260922)-blue?style=flat)](https://github.com/coboliqcom/esrd-pricer-cobol65-verified)
[![ESCAL212 Status](https://img.shields.io/badge/ESCAL212-RETCODE%20CC%200004%20(0%20Errors)-success?style=flat)](spool/JOB07697_ESCAL212_SYSPRINT.txt)
[![ESDRV212 Status](https://img.shields.io/badge/ESDRV212-RETCODE%20CC%200004%20(0%20Errors)-success?style=flat)](spool/JOB07705_ESDRV212_SYSPRINT.txt)

---

## 📌 1. Industry Context: The AI Migration Illusion vs Real-World Ground Truth

Across the IT industry, enterprise narratives claim that generative AI models (LLMs) and off-the-shelf cloud transpilers can automatically convert decades of legacy enterprise code into modern cloud-native architectures in weeks.

This repository serves as **empirical, laboratory-grade proof of why naive migration approaches fail and why legacy core logic behaves the way it does**.

We tested original, federal production source code from the **Centers for Medicare & Medicaid Services (CMS)**: the **End-Stage Renal Disease (ESRD) Prospective Payment System (PPS) Pricer (Release 2021.2)**, responsible for calculating billions of dollars in dialysis reimbursement claims across the United States. 

The code was compiled on a live mainframe (**IBM z/OS Dallas Host, port 10443**) running the latest **IBM Enterprise COBOL for z/OS Version 6.5.0 (September 2026 build: `P260922`)**.

---

## 🔬 2. Forensic Anatomy: Legacy COBOL is an "In-Memory RAM Spreadsheet", Not an OOP Application

In the header comments of [`app/cbl/ESCAL212.cbl`](app/cbl/ESCAL212.cbl#L35), the original federal CMS engineer documented the calculation methodology:
```cobol
003500* THIS METHOD WAS VERIFIED VIA TEDIOUS EXCEL SPREADSHEET CALCULATIONS *
004400* I DISCOVERED BY ACCIDENT THAT BOB CHRISTY NEGLECTED TO ACCOUNT FOR 
004500* CBSAS CHANGING OVER TIME. THESE TESTS ARE TEMPORARY SO THAT THE PRICER
004600* CAN BE DELIVERED TO THE FISCAL INTERMEDIARIES ON TIME...
```

This production code reveals fundamental truths about legacy systems:
1. **Zero Object-Oriented Abstraction:** Logic operates directly on byte buffers (`memset` / `memcpy`), with no classes, factory patterns, or database wrappers during claim execution.
2. **Flat In-Memory Wage-Index Tables:** In [`app/cbl/ESDRV212.cbl`](app/cbl/ESDRV212.cbl#L4668), CBSA geographic wage adjustment tables are not SQL databases or JSON files. They are flat 32-byte literal strings:
   ```cobol
   05 PIC X(32) VALUE '00308050004083170050778900607491'.
   ```
   The driver slices these strings in RAM using byte offsets and `MOVE` operations (bytes 0–3 for CBSA code `0030`, bytes 4–7 for wage factor `0.8050` with scale `V9(4)`).
3. **Absence of Defensive Arithmetic Boundaries:** The program contains zero `ON SIZE ERROR` statements. It relies strictly on hardware truncation of most-significant digits in System/360 architecture when temporary registers overflow.

---

## 💥 3. The Ordeal: 4 Bare-Metal Traps Overcome on IBM Enterprise COBOL 6.5

Compiling this vintage federal code on a modern compiler featuring an **LLVM/W-Code optimization backend** triggered three consecutive failures before clean binary generation was achieved:

| # | Symptom / Failure on z/OS | Root Cause | CobolIQ Engineering Resolution |
|---|---|---|---|
| **1** | **Interleaved Empty Records in PDS** | Uploading source text with Windows CRLF (`\r\n`) line breaks caused the z/OSMF REST API to interpret `\r` as an end-of-record and `\n` as an additional empty 80-byte record in the FB-80 dataset. | Enforced in-memory normalization: every line padded with spaces to exactly 80 columns (`.ljust(80)[:80]`) and concatenated strictly with single `\n` (LF) delimiters. |
| **2** | **`ABEND U4093 REASON=0000001C`** | The default JES2 job region size (4 MB) was insufficient for the 64-bit Enterprise COBOL 6.5 compiler engine, exhausting 31-bit Language Environment (LE) heap/stack storage. | Explicitly allocated unconstrained region on the JCL `EXEC` card: `//COB EXEC PGM=IGYCRCTL,REGION=0M`. |
| **3** | **`ABEND S722` (JES2 Spool Line Limit)** | Expanding CBSA wage-index copybooks in `ESDRV212` yields **6,908 source lines**. Default compiler `SOURCE` options produced over 10,000 lines of print listings, exceeding the JES2 installation spool limit. | Silenced compiler listing dumps for static tables: `PARM='...,NOSOURCE,NOXREF,NOMAP'` and set `/*JOBPARM LINES=50`. |
| **4** | **LLVM Optimization & Arithmetic Drift** | Modern LLVM optimization passes apply algebraic reassociation, vectorization, and standard binary truncation, breaking 40-year-old packed-decimal assumptions. | **Engaged IBM Hardware-Emulation Flags:** `ARITH(COMPAT)` + `TRUNC(STD)` + `DISPSIGN(COMPAT)` + `NUMPROC(NOPFD)` to force the modern processor to emulate 1964 System/360 math. |

---

## 📊 4. Live z/OS Verification Logs (JES2 Spool Output)

### A. Calculation Subroutine `ESCAL212` (Job ID: `JOB07697`)
```text
1PP 5655-EC6 IBM Enterprise COBOL for z/OS  6.5.0 P260922       ESCAL212  Date 11/27/2026
...
LineID  Message code  Message text
        IGYSC0205-W   Warning message(s) were issued during library phase processing.
        IGYLI0090-W   3 sequence errors were found in this program.
-Messages    Total    Informational    Warning    Error    Severe    Terminating
Printed:       1                          1
-* Statistics for COBOL program ESCAL212:
 *    Source records = 2644
 *    Data Division statements = 354
 *    Procedure Division statements = 564
 *    Program complexity factor = 585
End of compilation 1,  program ESCAL212,  highest severity 4.
Return code 4
```
👉 Full raw spool listing: [`spool/JOB07697_ESCAL212_SYSPRINT.txt`](spool/JOB07697_ESCAL212_SYSPRINT.txt)

### B. Master Driver Subroutine `ESDRV212` (Job ID: `JOB07705`)
```text
1PP 5655-EC6 IBM Enterprise COBOL for z/OS  6.5.0 P260922       ESDRV212  Date 11/27/2026
...
LineID  Message code  Library phase message text
        IGYLI0090-W   5 sequence errors were found in this program.
-* Statistics for COBOL program ESDRV212:
 *    Source records = 6908
 *    Data Division statements = 359
 *    Procedure Division statements = 181
 *    Program complexity factor = 191
End of compilation 1,  program ESDRV212,  highest severity 4.
Return code 4
```
👉 Full raw spool listing: [`spool/JOB07705_ESDRV212_SYSPRINT.txt`](spool/JOB07705_ESDRV212_SYSPRINT.txt)

---

## 🗂️ 5. Repository File Index

| File Path | Type | Description |
|---|---|---|
| [`app/cbl/ESCAL212.cbl`](app/cbl/ESCAL212.cbl) | COBOL Source | Core Medicare ESRD PPS calculation engine (2,253 lines). |
| [`app/cbl/ESDRV212.cbl`](app/cbl/ESDRV212.cbl) | COBOL Source | Main driver and annual version dispatcher (1,166 lines, 6,908 expanded). |
| [`app/cpy/RTCCPY.cpy`](app/cpy/RTCCPY.cpy) | Copybook | Return Code definitions (83 lines). |
| [`app/cpy/WAGECPY.cpy`](app/cpy/WAGECPY.cpy) | Copybook | MSA wage-adjusted base rate record definitions (43 lines). |
| [`app/cpy/BILLCPY.cpy`](app/cpy/BILLCPY.cpy) | Copybook | Patient claim input/output record `BILL-NEW-DATA` (265 lines). |
| [`app/cpy/ESBUN210.cpy`](app/cpy/ESBUN210.cpy) | Copybook | Bundled CBSA wage index static memory table (2,744 lines). |
| [`app/cpy/ESCOM151.cpy`](app/cpy/ESCOM151.cpy) | Copybook | Composite CBSA wage index static memory table (2,016 lines). |
| [`app/cpy/ESWRT151.cpy`](app/cpy/ESWRT151.cpy) | Copybook | MSA wage-adjusted rate static memory table (441 lines). |
| [`app/cpy/DSCNTRL.cpy`](app/cpy/DSCNTRL.cpy) | Copybook | Environment switcher (Mainframe vs Micro Focus PC) (124 lines). |
| [`jcl/COMPILE_ESCAL212.jcl`](jcl/COMPILE_ESCAL212.jcl) | JES2 JCL | Production compilation JCL specifying `REGION=0M` and `ARITH(COMPAT)`. |
| [`jcl/COMPILE_ESDRV212.jcl`](jcl/COMPILE_ESDRV212.jcl) | JES2 JCL | Production compilation JCL with `NOSOURCE` suppression preventing `S722` abends. |
| [`spool/JOB07697_ESCAL212_SYSPRINT.txt`](spool/JOB07697_ESCAL212_SYSPRINT.txt) | Spool Output | Raw compiler SYSPRINT listing on IBM Enterprise COBOL 6.5.0 (`CC 0004`). |
| [`spool/JOB07705_ESDRV212_SYSPRINT.txt`](spool/JOB07705_ESDRV212_SYSPRINT.txt) | Spool Output | Raw compiler SYSPRINT listing on IBM Enterprise COBOL 6.5.0 (`CC 0004`). |

---

## ⚖️ 6. The Architectural Takeaway: Recompiling vs Modernizing

There is a massive distinction in enterprise IT between:
1. **In-Place Compiler Recompilation (V4 $\to$ V6 on z/OS):**  
   The code stays on the same z/Architecture hardware, where IBM spent millions of dollars building backward-compatibility compiler options (`ARITH(COMPAT)`, `TRUNC(STD)`). Even here, latent bugs and unaligned memory overlays frequently emerge.
2. **Off-Host Modernization (COBOL $\to$ Java / Cloud Microservices):**  
   Translating this logic into generic Java `BigDecimal` or Python without understanding System/360 byte truncation rules inevitably introduces rounding errors (penny drift) and unhandled edge cases on Day 1.

**CobolIQ / DecodeIQ CodeTruth Engine** extracts the deterministic algebraic specification directly from the abstract syntax tree (AST), synthesizing zero-allocation, mathematically verified safe implementations in Safe Rust (`#![forbid(unsafe_code)]`) or C++ with bit-level parity.

---

### 🛡️ Attribution & Licensing
- **Source Code Origin:** United States Department of Health and Human Services (HHS) / Centers for Medicare & Medicaid Services (CMS). Public domain software (United States Government Work).
- **Forensic Verification & Mainframe Test Execution:** CobolIQ / DecodeIQ Systems Engineering Team.

<!-- DECODEIQ_MCP_CTA_START -->
---

## Deploy Cobol.IQ & Decode.IQ on AWS Marketplace (100% Air-Gapped Containers)

Run the deterministic **CodeTruth & MCP Engines** directly inside your private AWS VPC (Amazon ECS, EKS, Fargate, or on-prem Docker/Kubernetes) with zero telemetry and zero LLM hallucinations:

- **AWS Marketplace — Cobol.IQ (LIVE):** [Cobol.IQ - COBOL & Mainframe MCP Engine for AI Agents and Humans](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) — **`$1,000/month` flat per container** (SCMP Standard Contract, 52 deterministic mainframe MCP tools, `cobol2rust`, verified Java Spring Boot / FastAPI synthesis, 42.2 MB non-root Linux container).
- **AWS Marketplace — Decode.IQ (LIVE):** [Decode.IQ - C/C++ to Safe Rust & IBM i RPG to Linux MCP Engine](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) — **`$1,000/month` flat per container** (17 MCP tools, real-time C/C++ LSP, `decodeiq`, `rpg2rust`, `rapidcobol`, forensic `compare-parity`, 39.0 MB non-root Linux container).
- **100% Commercial Output Ownership (`$0` Runtime Tax, Zero Lock-In):** Every line of code generated, lifted, or hardened by our engines (Safe Rust, Safe C, Safe Go, Java Spring Boot, Python FastAPI/Django, OpenAPI) belongs **100% to you**. Use it internally, ship it in commercial products, or sell it to your clients with **$0 runtime royalties, zero per-vCPU fees, and zero vendor lock-in**.
- **Compatible AI Agents & IDEs:** Streamable HTTP MCP (`0.0.0.0:8000/mcp`) and stdio MCP for Amazon Bedrock, Amazon Q Developer, Claude Code, Cursor, and VS Code.
- **Storefront, Live Demos & Enterprise Inquiries:** [AWS Seller Profile](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok) | [coboliq.com](https://coboliq.com) | `sales@coboliq.com` (async written inquiries, zero sales calls)
<!-- DECODEIQ_MCP_CTA_END -->
