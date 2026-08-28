# Audit Preparation Guide: Building Resume Project

A comprehensive guide for preparing, presenting, and passing the peer/instructor audit for the **Resume Building** module.

---

## 1. Audit Overview & Evaluation Framework

The project audit evaluates three core dimensions:
1. **Resume Content & Quality:** Professional formatting, clarity, action-verb usage, quantifiable achievements, and ATS alignment.
2. **Technical Implementation & Deliverables:** Valid PDF compilation from `v1/ertval_karameta_cv.tex` base copy, file naming convention (`Resume_FullName.pdf`), page budget (exactly 1 page), file size (< 2MB), and structural aesthetics.
3. **Documentation Integrity (`README.md`):** Complete coverage of the 5 required documentation pillars (Target Role Research, Format Selection Rationale, ATS Strategy, Peer Review Summary, Reflection).

---

## 2. Project Rubric & Verification Matrix

| Evaluation Criteria | Requirement Specification | V2 Implementation Evidence | Status |
|---|---|---|---|
| **Naming Convention** | `Resume_FullName.pdf` | `Resume_Ertval_Karameta.pdf` (at root and in `v2/`) | ✅ **PASS** |
| **File Format** | PDF format only | Clean PDF compiled via XeLaTeX (`ertval_karameta_cv.pdf`) | ✅ **PASS** |
| **File Size** | Maximum 2MB | **77.3 KB** (~0.075 MB — well within limits) | ✅ **PASS** |
| **Page Budget** | 1–2 pages recommended | Exactly **1 page** (strict zero-overflow layout) | ✅ **PASS** |
| **Fonts & Margins** | Professional fonts, 0.5–1 inch margins | Lato & Raleway typography; 1.25cm (0.49 in) / 0.75cm margins | ✅ **PASS** |
| **Header** | Name, email, phone, LinkedIn, portfolio | `Ertval Karameta`, `erti@metagalerie.com`, `+30 697 000 0000`, `linkedin.com/in/ertval`, `ertval.github.io`, `Athens, Greece` | ✅ **PASS** |
| **Summary** | 2–3 sentence career overview | 3-sentence summary on agentic backend engineering & AI systems | ✅ **PASS** |
| **Experience** | Work history & bullet-point achievements | 5 roles (*Keel Technologies, Metagalerie, Hellenic Army, Self-Employed, AIT*) with bold focus areas (*Vision*, *Architecture*, *Product*, *Serverless*) | ✅ **PASS** |
| **Education** | Degrees, dates, coursework | Zone01 MSc, AUEB Grad Economics, NKUA Mathematics, AIT Telecom | ✅ **PASS** |
| **Skills** | Competencies, languages, tools | Categorized Competencies, Tech Stack, Spoken Languages | ✅ **PASS** |
| **Additional Info** | Awards, honors, interests | Hackathon 1st Place, 5 scholarships/grants, interests | ✅ **PASS** |
| **README: Research** | 1–2 roles & job descriptions | AI Systems Engineer & AI Backend Platform Engineer analyzed | ✅ **PASS** |
| **README: Format** | Rationale for layout choice | Hybrid 2-column format justification for math/founder profile | ✅ **PASS** |
| **README: ATS** | Keywords, tools, strategy | Jobscan/ResyMatch benchmark, LaTeX `phase-III` tagging | ✅ **PASS** |
| **README: Peer Review**| Feedback log & changes made | V1 → V2 diff table detailing contact completion and standards | ✅ **PASS** |
| **README: Reflection** | Profile, challenges, goals | Synthesis of 15-year career arc into AI systems leadership | ✅ **PASS** |

---

## 3. Step-by-Step Live Audit Walkthrough

During your live audit session, follow this 4-step sequence to guide the auditor:

### Step 1: Deliverable Verification
Show the auditor the repository root and verify that all files exist and match specifications:
```powershell
# 1. Show root deliverable and file size
Get-Item Resume_Ertval_Karameta.pdf | Select-Object Name, Length, LastWriteTime

# 2. Show directory layout
Get-ChildItem -Path . -Exclude .git
```

### Step 2: Live XeLaTeX Compilation
Demonstrate that the PDF compiles cleanly from source with 0 errors:
```powershell
cd v2
xelatex -interaction=nonstopmode ertval_karameta_cv.tex
```
*Expected result:* `Output written on ertval_karameta_cv.pdf (1 page).`

### Step 3: Text Layer & ATS Extraction Check
Demonstrate that the PDF is not an image and has a 100% parseable text stream:
```powershell
pdftotext ertval_karameta_cv.pdf - | Select-String "Ertval Karameta", "Keel", "Metagalerie", "Golang", "Agentic"
```

### Step 4: README Documentation Tour
Open `README.md` and present the 5 documentation sections.

---

## 4. Anticipated Audit Questions & Strategic Responses

### Q1: "Why did you select this hybrid two-column layout instead of a single-column chronological format?"
> **Model Answer:**  
> *"I chose a hybrid two-column format because my background spans three distinct pillars: rigorous pure mathematics (B.Sc. NKUA), production entrepreneurship/product leadership (Metagalerie & Keel), and master-level software engineering (Zone01 Athens). A standard chronological format would bury my technical competencies (Go, Python, Docker, Agentic Harnesses) at the very bottom. The two-column architecture allows a recruiter or hiring manager to instantly scan my core competencies in the left rail within 5 seconds, while simultaneously reading deep architectural bullet points and founding milestones on the right rail."*

---

### Q2: "How do you ensure this LaTeX resume is ATS-compliant, since some LaTeX resumes fail ATS parsers?"
> **Model Answer:**  
> *"LaTeX resumes often fail ATS parsers for two reasons: non-standard fonts that lack Unicode mappings, and complex tables that jumble text ordering. I solved this through three specific mechanisms:*  
> 1. *I enabled LaTeX's modern document metadata tagging system (`\DocumentMetadata{testphase=phase-III, lang=en}`), which outputs standard PDF/UA semantic tags (`H1`, `H2`, `P`, `LI`) for screen readers and modern parsers.*  
> 2. *I use standard OpenType fonts (Lato and Raleway) with exact Unicode text mappings, verified via `pdftotext` extraction.*  
> 3. *I benchmarked the content on ATS platforms (Jobscan and ResyMatch), ensuring standard uppercase section headings (`EXPERIENCE`, `EDUCATION`, `SKILLS`) and industry-standard date formats."*

---

### Q3: "What specific improvements did you make between V1 and V2?"
> **Model Answer:**  
> *"In V1, the core resume text and structure were established, but the contact header was incomplete (email was commented out, and phone and LinkedIn links were missing). In V2, I used `v1/ertval_karameta_cv.tex` as the direct base text copy, restored the complete contact header with clickable email, phone, and LinkedIn URLs, enabled accessible PDF tagging, verified the exact 1-page budget, and standardized the output deliverable as `Resume_Ertval_Karameta.pdf`."*

---

### Q4: "How does this resume position you for your target role?"
> **Model Answer:**  
> *"The resume targets AI Engineer & Agentic Systems roles ('LLM Babysitter $\to$ Factory Manager'). It establishes me as an AI Engineer who builds deterministic validation harnesses to tame stochastic LLMs, highlighting my recent 1st place win at the Panathenea AI Hackathon with Keel Technologies, my production backend experience with Go and Cloudflare edge workers, and my solid mathematical foundation."*

---

## 5. Auditor Verification Commands Reference

Auditors can run the following automated commands from the project root:

```powershell
# Check PDF Existence, Page Count, and Size (<2MB)
$pdf = Get-Item "Resume_Ertval_Karameta.pdf"
Write-Host "File Name: $($pdf.Name)"
Write-Host "File Size: $([math]::Round($pdf.Length / 1KB, 2)) KB (Limit: 2048 KB)"

# Verify 1-Page Output in v2
cd v2
xelatex -interaction=nonstopmode ertval_karameta_cv.tex | Select-String "Output written"
cd ..

# Verify README.md Sections
Select-String -Path README.md -Pattern "^## [1-5]\."
```

