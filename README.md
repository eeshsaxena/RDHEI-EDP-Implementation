# RDHEI-EDP — High-Capacity Reversible Data Hiding in Encrypted Images

> **Paper:** Yingqiang Qiu, Kaimeng Chen, Xiaodan Lin, Guogang Li, Huanqiang Zeng,
> *"High-Capacity Reversible Data Hiding in Encrypted Images With Edge-Directed Prediction and Adaptive Entropy Coding"*
> IEEE Signal Processing Letters, Vol. 32, 2025.
> **DOI:** [10.1109/LSP.2025.3591718](https://doi.org/10.1109/LSP.2025.3591718)

---

## What This Paper Does (Plain English)

You have a **secret grayscale image** you want to send to the cloud — encrypted — while also letting a data hider embed a secret message inside the ciphertext. The recipient can:
- Extract the hidden message, **OR**
- Recover the original image perfectly, **OR**
- Do **both**

This is **VRBE (Vacating Room Before Encryption)** — the image owner creates embedding space *before* encrypting, by compressing the image's prediction errors, and storing the compressed data inside the image's own bit-planes.

---

## Full Pipeline Diagram

```mermaid
graph TD

    %% ─── STAGE 1: IMAGE OWNER ───────────────────────────────────────
    subgraph S1["STAGE 1 — Image Owner  (Sec.II-A)"]

        IMG["📷 Cover Image X\nM×N 8-bit grayscale\nExample: 512×512 Baboon/Airplane"]

        EDP["🔮 EDP Pixel Prediction  (Eq.1)\nK=10 causal neighbours, L=5, Q=7\nX̂(m,n) = Σ a(k)·X(m−iₖ, n−jₖ)\nCoeffs a(k) trained by least-squares\nBorder pixels → X̂ = 128 (mid-grey)"]

        ERR["📉 Prediction Errors  (Eq.2)\nE(m,n) = X(m,n) − X̂(m,n)\nRange: E ∈ [−255, 255]\nSmaller errors → better compression"]

        HIST["📊 Error Histogram  (Eq.3/4)\nh = { hₑ = count(E=e), e∈[−255,255] }\nfₑ = hₑ / (M×N)"]

        THRESH["🎯 Optimal Threshold Search  (Eq.7)\nFind τ⁻ ≤ 0, τ⁺ ≥ 0 minimising:\n  cost = CL + 8·fg\n  CL = −Σfₑ·log₂fₑ − fg·log₂fg\n  fg = Σ frequencies outside [τ⁻,τ⁺]\nGrouped pixels need +8 bits overhead"]

        CLASS{"🔀 Classify Errors\nE ∈ [τ⁻, τ⁺]?\n"}

        SEP["✅ Separate Encoded\nDistinct symbol per error value\nAny e in [τ⁻, τ⁺]"]
        GRP["📦 Grouped Encoded\nSingle unified symbol\nPixel values stored in PD\n(outside threshold range)"]

        ARITH["🗜 Arithmetic Coding  (Sec.II-A-2)\nSymbol alphabet: τ⁻..τ⁺ + GroupSymbol\nFrequencies: fτ⁻,…,fτ⁺,fJ\nArithmetic encode all M×N errors → AED\nNear-optimal compression efficiency"]

        CD["📦 Compressed Data Stream CD\nHD = header (thresholds + histogram)\nPD = grouped pixel original values\nAED = arithmetic encoded errors\nCD = HD + PD + AED\nlen = |CD| stored in (3+⌈log₂MN⌉) bits"]

        SELFEMB["🧩 Self-Embedding into Bit-Planes\nReserve (3+⌈log₂MN⌉) LSB bits for len\nSubstitute low-order bit-planes with CD\nUnmodified HIGH-ORDER bit-planes\n= vacated embedding room"]

        ENC["🔒 Stream Cipher Encrypt  (Sec.II-A-3)\nGenerate R ~ Uniform[0,255]^(M×N) with KE1\nY' = R ⊕ V  (XOR per pixel)\nEncrypt len with KE2 → embed in LSB\n→ Encrypted image Y"]
    end

    %% ─── STAGE 2: DATA HIDER ────────────────────────────────────────
    subgraph S2["STAGE 2 — Data Hider  (Sec.II-B)"]
        DH1["🔑 Locate Embedding Room\nDecrypt LSB field with KE2 → len\nRoom = high-order bit-planes after CD"]
        DH2["✍ Embed Additional Data\nEncrypt AD with KH → AD_enc\nEmbed AD_enc into vacated room\n→ Marked encrypted image Z"]
    end

    %% ─── STAGE 3: RECIPIENT ─────────────────────────────────────────
    subgraph S3["STAGE 3 — Recipient  (Sec.II-C/D)"]

        REC_LEN["🔑 Recover len\nDecrypt LSB bits with KE2 → len"]

        EXTRACT["📤 Data Extraction  (Sec.II-C)\nLocate embedded zone via len\nExtract → decrypt with KH → AD"]

        DECRYPT["🔓 Image Decryption\nGenerate R with KE1 (same seed)\nV' = R ⊕ Z  (XOR self-inverse)\n→ V' contains CD in low-order planes"]

        ENTHDR["📋 Entropy Decoding  (Sec.II-D-2)\nExtract CD from low-order planes of V'\nParse HD → recover τ⁻, τ⁺, histogram\nArithmetic decode AED → errors E(m,n)\nGrouped pixels recovered from PD"]

        IMGREC["🔁 Image Recovery  (Sec.II-D-3)\nBorder pixels: X = E(m,n) + 128\nOther pixels: re-run EDP on recovered\n  X_hat = EDP prediction\n  X(m,n) = E(m,n) + X_hat(m,n)\n→ Original image X perfectly restored"]
    end

    %% ─── OUTPUT ─────────────────────────────────────────────────────
    subgraph OUT["RESULTS"]
        RES["✅ Verification\nX_rec == X     → Image PASS ✓\nAD_rec == AD   → Data  PASS ✓\n\nSuperior NER vs [27][28][29][30][31][32][33][34][35]\nDatasets: UCID, BOSSBase, BOWS-2"]
    end

    %% ─── CONNECTIONS ─────────────────────────────────────────────────
    IMG  --> EDP
    EDP  --> ERR
    ERR  --> HIST
    HIST --> THRESH
    THRESH --> CLASS
    CLASS -->|"E ∈ [τ⁻, τ⁺]"| SEP
    CLASS -->|"outside"| GRP
    SEP  --> ARITH
    GRP  --> ARITH
    GRP  --> CD
    ARITH--> CD
    CD   --> SELFEMB
    SELFEMB --> ENC

    ENC  --> DH1
    DH1  --> DH2
    DH2  --> REC_LEN
    REC_LEN --> EXTRACT
    REC_LEN --> DECRYPT
    DECRYPT --> ENTHDR
    ENTHDR --> IMGREC
    EXTRACT --> RES
    IMGREC --> RES

    S1 --> S2
    S2 --> S3
    S3 --> OUT

    %% ─── STYLES ───────────────────────────────────────────────────────
    style IMG     fill:#1e1e2e,stroke:#74c7ec,stroke-width:2px,color:#cdd6f4
    style EDP     fill:#1e1e2e,stroke:#cba6f7,stroke-width:3px,color:#cdd6f4
    style ERR     fill:#1e1e2e,stroke:#fab387,stroke-width:2px,color:#cdd6f4
    style HIST    fill:#1e1e2e,stroke:#fab387,stroke-width:2px,color:#cdd6f4
    style THRESH  fill:#181825,stroke:#f9e2af,stroke-width:3px,color:#cdd6f4
    style CLASS   fill:#313244,stroke:#f9e2af,stroke-width:2px,color:#f9e2af
    style SEP     fill:#002200,stroke:#a6e3a1,stroke-width:2px,color:#a6e3a1
    style GRP     fill:#1e1e2e,stroke:#f38ba8,stroke-width:2px,color:#cdd6f4
    style ARITH   fill:#1e1e2e,stroke:#89dceb,stroke-width:3px,color:#cdd6f4
    style CD      fill:#1e1e2e,stroke:#89b4fa,stroke-width:2px,color:#cdd6f4
    style SELFEMB fill:#1e1e2e,stroke:#89b4fa,stroke-width:2px,color:#cdd6f4
    style ENC     fill:#181825,stroke:#f38ba8,stroke-width:3px,color:#cdd6f4
    style DH1     fill:#1e1e2e,stroke:#f9e2af,stroke-width:2px,color:#cdd6f4
    style DH2     fill:#1e1e2e,stroke:#f9e2af,stroke-width:2px,color:#cdd6f4
    style REC_LEN fill:#1e1e2e,stroke:#89b4fa,stroke-width:2px,color:#cdd6f4
    style EXTRACT fill:#1e1e2e,stroke:#89dceb,stroke-width:2px,color:#cdd6f4
    style DECRYPT fill:#181825,stroke:#f38ba8,stroke-width:3px,color:#cdd6f4
    style ENTHDR  fill:#1e1e2e,stroke:#89dceb,stroke-width:2px,color:#cdd6f4
    style IMGREC  fill:#1e1e2e,stroke:#cba6f7,stroke-width:3px,color:#cdd6f4
    style RES     fill:#002200,stroke:#a6e3a1,stroke-width:3px,color:#a6e3a1
```

---

## Paper Flow — Plain English

| # | Step | Who | What it does | Key Equation |
|---|------|-----|-------------|--------------|
| 1 | **EDP Predict** | Image Owner | Predict each pixel from K=10 causal neighbours | Eq.1: X̂ = Σ a(k)·X_neighbours |
| 2 | **Error Compute** | Image Owner | E = X − X̂ ∈ [−255,255] | Eq.2 |
| 3 | **Histogram** | Image Owner | Count occurrences of each error value | Eq.3/4 |
| 4 | **Threshold Search** | Image Owner | Find τ⁻,τ⁺ minimising code length + overhead | Eq.7: min(CL + 8·fg) |
| 5 | **Arithmetic Code** | Image Owner | Compress errors → AED (near-optimal) | Entropy theory |
| 6 | **Self-Embed** | Image Owner | Store CD in low-order bit-planes of X | Sec.II-A-3 |
| 7 | **Encrypt** | Image Owner | XOR with KE1 → Y, encrypt len with KE2 | Y=R⊕V |
| 8 | **Embed AD** | Data Hider | Find room via KE2-decrypted len, embed KH-encrypted AD → Z | Sec.II-B |
| 9 | **Extract AD** | Recipient | Reverse step 8 with KE2+KH → AD | Sec.II-C |
| 10 | **Decrypt+Decode** | Recipient | XOR with KE1, extract CD, arithmetic decode → errors | Sec.II-D |
| 11 | **Recover Image** | Recipient | Re-run EDP, X = E + X̂ for each pixel | Sec.II-D-3 |

### Key Insight: Why EDP + Adaptive Entropy?

```
Standard predictors (MED, GAP) → larger prediction errors → less compressible
EDP (Li & Orchard) → smallest errors in edge regions → more compressible
More compression of errors → more bits freed up → more embedding capacity

Adaptive thresholds τ⁻, τ⁺:
  If threshold wide:  fewer grouped pixels (less overhead), but more distinct symbols
  If threshold narrow: many grouped pixels (8 bits each extra overhead)
  Optimal τ⁻, τ⁺ balances both → maximum net payload capacity
```

---

## Key Equations

| Eq. | Formula | Step |
|-----|---------|------|
| **Eq.1** | `X̂(m,n) = Σ a(k)·X(m−iₖ, n−jₖ)` | EDP prediction |
| **Eq.2** | `E(m,n) = X(m,n) − X̂(m,n)` | Prediction error |
| **Eq.3** | `h = {hₑ = count(E=e)}` | Error histogram |
| **Eq.4** | `fₑ = hₑ / ΣM·N` | Normalized frequency |
| **Eq.5** | `fg = Σ_{e<τ⁻} fₑ + Σ_{e>τ⁺} fₑ` | Grouped frequency |
| **Eq.6** | `CL = Σ fₑ log₂ fₑ + fg log₂ fg` | Code length |
| **Eq.7** | `(τ⁻,τ⁺) = argmin(CL + 8·fg)` | Optimal thresholds |
| **Stream cipher** | `Y = R ⊕ V` | Encryption / decryption |

---

## EDP Causal Neighbours (K=10, L=5)

```
With distance threshold i²+j² ≤ 5, causal (i>0 OR j<0):

  (di, dj) | dist²
  ---------|-------
  (0, -1)  |  1    ← same row, left 1
  (0, -2)  |  4    ← same row, left 2
  (1, -2)  |  5    ← prev row, left 2
  (1, -1)  |  2    ← prev row, left 1
  (1,  0)  |  1    ← directly above
  (1,  1)  |  2    ← prev row, right 1
  (1,  2)  |  5    ← prev row, right 2
  (2, -1)  |  5    ← 2 rows up, left 1
  (2,  0)  |  4    ← 2 rows up
  (2,  1)  |  5    ← 2 rows up, right 1
  Total: 10 neighbours ✓ (exactly K=10)
```

---

## Three Keys Architecture

| Key | Holder | Used For |
|-----|--------|---------|
| **KE1** | Image Owner + Recipient | Image encryption/decryption |
| **KE2** | Image Owner + Data Hider + Recipient | Encrypt/decrypt len field |
| **KH** | Data Hider + Recipient | Encrypt/decrypt additional data AD |

**Separability:**
- With KH + KE2 only → extract AD (can't see image)
- With KE1 + KE2 only → recover image X (can't see AD)
- With all three → both

---

## Results (Paper Fig.5/6)

| Image | Method | NER (bpp) |
|-------|--------|-----------|
| Baboon | This paper | **Best among all compared** |
| Airplane | This paper | **Best** |
| Tiffany | This paper | **Best** |
| Man | This paper | **Best** |

Compared against: [23][27][28][29][30][31][32][33][34][35]
Datasets validated: UCID, BOSSBase, BOWS-2

---

## Usage

```matlab
cd 'c:\iiitvd\New Paper 19.05.2026\RDHEI_EDP_Matlab'
RDHEI_EDP
```

Expected output:
```
=== RDHEI: Edge-Directed Prediction + Adaptive Entropy Coding ===
    Qiu et al., IEEE Signal Processing Letters, Vol.32, 2025

Image size:       64 × 64  (8-bit grayscale)
Additional data:  200 bits

--- STAGE 1: Image Owner ---
  (a) EDP prediction (K=10, L=5, Q=7)...
  (b) Prediction errors: range [-X, Y], mean=Z
  (c) Optimal thresholds: τ⁻=-P, τ⁺=Q
  (d) AED length: XXXX bits
  (e) HD + PD lengths: ...
  (f) CD length: XXXX bits
  (g) Embedding room: XXXX bits (X.XXXX bpp)

--- STAGE 2: Data Hider ---
  Embedded 200 bits.

--- STAGE 3: Recipient ---
  Data extraction:  PASS ✓
  Image recovery:   PASS ✓
```

## Files

| File | Description |
|------|-------------|
| `RDHEI_EDP.m` | Complete MATLAB implementation v1.0 |
| `README.md` | This file — pipeline + equations |

## Requirements
- MATLAB R2025b+
- No extra toolboxes needed (arithmetic coding implemented from scratch)
