# DeepThought Business Analytics — Part B Submission

**Name:** Jeshwanth  
**Date:** 29 May 2026  
**Submission:** Internshala chat (hand-drawn diagram) + GitHub (this document)

---

## Question 1: Sourcing Methods

*How else would you find companies that match the Federer profile across India?*

---

### Method 1: Drug Control Administration (DCA) / CDSCO Facility Lists
**What it is:** Central Drugs Standard Control Organisation (CDSCO) and each state's Drug Control Administration publish lists of GMP-approved, USFDA-inspected, and WHO-GMP-certified manufacturing facilities.

**Why it works for this ICP:** This directly identifies E1 producers (they manufacture, they have facilities) who have already invested in regulatory compliance (strong C3 and C7 signal). A USFDA-approved facility that exists in the ₹50–₹500Cr band is almost certainly a Federer candidate.

**How to use it:** Download the Telangana DCA approved list → cross-reference with Tofler revenue → filter for ₹50–₹500Cr → check MCA for promoter vs PE ownership.

**Limitation:** These lists include subsidiaries of large groups and MNC affiliates — need a second filter for ownership structure.

---

### Method 2: PHARMEXCIL / CHEMEXCIL / APEDA Member Directories
**What they are:** Industry export promotion councils — Pharmaceutical Export Promotion Council (PHARMEXCIL), Chemicals and Allied Products Export Promotion Council (CHEMEXCIL), and Agricultural and Processed Food Products Export Development Authority (APEDA).

**Why it works:** Export council membership = proven export capability = C5 tailwind confirmed + E1 producer confirmed + regulated market access. Companies in these directories are actively exporting to the US, EU, or regulated markets — this is a C5+C6 double-signal built into the sourcing.

**How to use it:** Download the PHARMEXCIL member list → filter by city → cross-reference on Tofler for revenue band → verify on LinkedIn for founder background.

**Limitation:** Lists can be outdated (annual renewal). Some large-cap companies also appear — need revenue filter.

---

### Method 3: DSIR-Recognized R&D Centre Database
**What it is:** Department of Scientific and Industrial Research (DSIR) publishes a list of recognized in-house R&D units. Companies apply for DSIR recognition and get tax benefits.

**Why it works:** DSIR recognition is a very strong C3 (Differentiated) signal — it means the company has a genuine R&D center, is investing in science, and has been audited by government for research quality. Science-founder archetype (C4) companies almost always have DSIR recognition. This directly narrows the universe to Federer-type companies.

**How to use it:** Download DSIR recognized units list (available on dsir.gov.in) → filter by state and sector → cross-reference with Tofler revenue.

**Limitation:** DSIR list is publicly available but not always current. Some recognized units are subsidiaries of large groups.

---

### Method 4: BioAsia / CPhI India / CPHI Mumbai Exhibitor Lists
**What they are:** BioAsia (Hyderabad's annual life sciences conference) and CPhI India (pharmaceutical industry trade show) publish full exhibitor directories.

**Why it works:** Companies that exhibit at these events are actively investing in sales development, have real products/capabilities to showcase, and are at a stage where they're building business relationships. This is a C6 (Growth Signals) signal — companies that show up at industry events are not stagnant. The ₹50Cr–₹500Cr band is heavily represented (large companies have private meetings; startups can't afford booths).

**How to use it:** Download BioAsia 2025/2026 exhibitor list → cross-reference with Tofler → filter for ICP signals.

**Limitation:** Exhibitor lists capture companies actively marketing, but not all Federer companies attend. Some stagnant companies exhibit as marketing theater.

---

### Method 5: LinkedIn Boolean Search + Sales Navigator
**What it is:** Structured LinkedIn searches for founders and decision-makers with specific credentials (PhD, IIT, BITS, ISRO background) at companies of the right employee size (200–2000) in target cities.

**Why it works:** Directly surfaces C4 (Decision-Maker Quality) signals. A search for: `"Founder" OR "MD" OR "CMD" in ("Hyderabad" OR "Telangana") at ("pharma" OR "biotech" OR "life sciences") with "PhD" or "IIT"` returns science-founder archetype companies that most databases miss.

**Also useful:** LinkedIn job postings for "SAP" or "ERP" roles at companies in the target city = strong C7 signal.

**Limitation:** Manual and time-intensive. LinkedIn rate limits bulk searches without Sales Navigator license.

---

### Method 6: MCA / Tofler Programmatic Screening
**What it is:** Ministry of Corporate Affairs (MCA) has a bulk data download option. Tofler provides structured revenue + director data for Indian private companies.

**Why it works:** This is the fastest way to programmatically filter the universe. MCA data allows you to filter: state = Telangana + NIC code = pharma/biotech/chemicals + revenue band + year of incorporation → generates a list of candidate companies. Then Tofler cross-reference for revenue and director names.

**Specific NIC codes useful:**
- 2100 (Manufacture of basic pharmaceutical products)
- 2109 (Other pharmaceutical products)
- 2011 (Manufacture of basic chemicals)
- 7210 (R&D in natural sciences and engineering)

**Limitation:** MCA bulk data is not free and requires parsing. Revenue data lags by 1–2 years.

---

### Method 7: Government PLI Scheme Beneficiary Lists
**What it is:** The PLI (Production Linked Incentive) scheme for pharmaceuticals and API manufacturing publishes beneficiary lists.

**Why it works:** PLI beneficiaries are by definition: (a) producers with manufacturing capability (E1), (b) growing/expanding (C6), (c) in sectors with government tailwinds (C5). A company that qualified for PLI has cleared government due diligence — this is a high-quality shortlist filter.

**Limitation:** PLI beneficiaries can include subsidiaries of large groups; need ownership filter.

---

### Method 8: Patent Database (IP India + Espacenet)
**What it is:** Search the Indian patent database (ipindia.gov.in) or European patent office (Espacenet) for companies filing pharma/biotech patents headquartered in target cities.

**Why it works:** Patent filings = IP-based differentiation = strong C3 signal. A company with 5+ patents in the last 5 years from Hyderabad, in the pharma/biotech space, in the ₹50–₹500Cr revenue range, is almost certainly a Federer target.

**Limitation:** Patent filings are in the name of inventors, not always the company. Requires cross-referencing. Also lags reality by 18 months (publication delay).

---

## Question 2: The 1000-Company Proposal

*If offered the internship, how would I build a list of 1000 ICP-qualified companies within one month?*

---

### Framing the Problem

1,000 ICP-qualified companies ≠ 1,000 company names. Every company on the list must genuinely pass E1 + E2 gates AND score ≥60 on the Federer framework. Based on the ~30% yield DT cited, I need to investigate approximately 3,000–4,000 companies to find 1,000 true positives.

The constraint is: 4 weeks × 5 days × ~8 hours = ~160 hours. At manual research speed (~45 min/company), I can personally investigate ~210 companies. The remaining 2,800–3,800 must be semi-automated.

**The strategy: human-designed, AI-executed, human-verified.**

---

### Week 1: Universe Building (Target: 5,000 raw company names)

**Goal:** Gather the widest possible universe before filtering.

**Sources to pull simultaneously:**
1. MCA bulk data download → filter by NIC codes for pharma, biotech, specialty chemicals → revenue band ₹30–₹700Cr (wider than ICP to allow for data lag) → Telangana + Maharashtra + Gujarat + Tamil Nadu + Karnataka
2. PHARMEXCIL member directory (full download)
3. CHEMEXCIL member directory
4. DSIR recognized R&D units list (full download)
5. PLI beneficiary lists for pharma + API
6. BioAsia 2024/2025 exhibitor lists
7. CPhI India exhibitor lists
8. Telangana + Maharashtra + Gujarat + Tamil Nadu DCA approved facility lists
9. FICCI + CII pharma sector member lists
10. Tofler bulk export → pharma + biotech NIC codes → 8 target cities

**Tools:** Python scripts to download, parse, and deduplicate across sources. Claude/Gemini to assist with data cleaning and standardization.

**Expected output:** 5,000–8,000 raw company records (with duplicates, before filtering).

**Week 1 deliverable:** Deduplicated master company list with: name, city, NIC code, revenue band (where available), source.

---

### Week 2: Automated First-Pass Qualification (Target: 1,500 post-filter)

**Goal:** Apply programmatic filters to get from 5,000–8,000 to ~1,500 candidates.

**Automated filters:**
1. **Revenue filter:** Remove companies with revenue >₹600Cr or <₹30Cr (using Tofler API or batch lookup)
2. **Ownership filter:** Cross-reference with PE/VC database (Tracxn, Crunchbase) → flag PE-backed and remove
3. **E1 gate automation:** Classify by NIC code + cross-check with MCA activity type → remove traders, pure services, distributors
4. **MNC filter:** Cross-reference company names against known MNC subsidiary patterns and CIN corporate structure
5. **Activity filter:** Check MCA last AGM date → remove companies with no AGM in past 2 years (stagnant)
6. **Website filter:** Automated website checker → flag companies with no website or single-page placeholder

**Tools:** 
- Python (pandas, requests) for data processing
- Claude API for NIC code classification and company type disambiguation (prompt: "Given this company name, NIC code, and MCA description, is it a producer or trader?")
- Tofler bulk lookup for revenue bands
- GitHub Copilot for scripting

**Semi-automated scoring pipeline:**
Build a Python script that queries LinkedIn via LinkedIn Sales Navigator API (or manual data entry) for:
- Employee count (200–2000 = correct range)
- Founder title mentions PhD/IIT/BITS/ISRO in bio
- Open roles mentioning SAP/ERP (C7 signal)

**Expected output:** ~1,500–2,000 companies with automated pre-scores.

**Week 2 deliverable:** Filtered list with automated gate results and preliminary signals for each criterion.

---

### Week 3: Manual Deep-Dives + AI-Assisted Scoring (Target: 1,000 scored companies)

**Goal:** Score each of the ~1,500 candidates against C3–C8 with evidence.

**Process:**
1. Divide 1,500 companies into batches of 50
2. For each batch, use this workflow:
   - Claude prompt: "Given the following company [website content, LinkedIn profile, Tofler data, news], score it on C3–C8 using the Federer framework. For each criterion, cite specific evidence or flag as 'requires verification.'"
   - Human review of each Claude output (~5 min/company)
   - Flag borderline companies for deeper manual research

3. For A-band candidates (projected ~200–300 companies):
   - Full manual research (45–60 min each)
   - LinkedIn founder background verification
   - MCA director appointment date check (C8)
   - News/press release search for growth signals (C6)
   - Job posting check for SAP/ERP mentions (C7)

**Quality control:** Random sample 10% of B-band and C-band companies each week for manual verification. If error rate >20%, adjust the automation prompt.

**Expected output:** ~1,000–1,200 companies with full Federer scores (A, B, C bands) and evidence.

**Week 3 deliverable:** Scored master list with evidence for every criterion. A-band companies ready for outreach. B/C-band flagged for further review.

---

### Week 4: Quality Review, Enrichment, and Handoff (Target: 1,000 clean, verified)

**Goal:** Final quality pass, remove false positives, enrich with personalization hooks.

**Activities:**
1. **False positive audit:** Pull the 50 lowest-confidence A-band companies → manually verify → remove any that don't hold up
2. **Personalization hook writing:** For each A-band and B-band company, write a 1-line hook for outreach (Claude-assisted, human-reviewed)
3. **Contact enrichment:** For every A-band company, find the founder/MD LinkedIn profile → verify background → note outreach entry point
4. **Revenue re-verification:** For any company where revenue is estimated (not confirmed from Tofler/MCA), flag and note data confidence level
5. **Final deduplication:** Ensure no company appears twice under different names

**Expected output:** 1,000 verified, scored, enriched company profiles ready for DT's outreach pipeline.

---

### Realistic Yield Estimates

| Stage | Companies | Timeline |
|-------|-----------|----------|
| Raw universe pull | 5,000–8,000 | Week 1 |
| After automated filters | 1,500–2,000 | Week 2 |
| After Federer scoring | 1,000–1,200 | Week 3 |
| After quality review | 1,000 confirmed | Week 4 |
| A-band (strong Federer) | ~200–300 | — |
| B-band (probable Federer) | ~500–600 | — |
| C-band (borderline) | ~200 | — |

---

### Risk and Quality Control

**Risk 1: False positives from automated scoring**
Mitigation: Random 10% manual spot-checks per week. Any batch with >20% error rate triggers full manual review.

**Risk 2: Revenue data lag**
MCA filings can be 12–18 months old. Fast-growing companies may have exceeded ₹500Cr ceiling.
Mitigation: Flag all companies with FY23 revenue >₹400Cr for manual revenue re-check before including in A/B-band.

**Risk 3: Ownership structure misclassification**
Some PE-backed companies don't disclose this publicly.
Mitigation: Cross-check Tracxn/Crunchbase for all A-band candidates before finalizing.

**Risk 4: Data sources missing truly private companies**
Some of the best Federer companies are too private for Tracxn, not on LinkedIn, and have minimal web presence.
Mitigation: Industry association directories (BDMA, local pharma clusters) and reference calls from early interviews tend to surface these.

---

### Key Tools Required

| Tool | Use | Est. Cost |
|------|-----|-----------|
| Tofler Pro | Revenue + director data for 1000+ companies | ₹15,000/month |
| LinkedIn Sales Navigator | Founder background, company size, job postings | ₹8,000/month |
| Claude API | Automated scoring, data classification | $100–200/month |
| Tracxn | PE/VC ownership check | ₹10,000/month |
| Python + GitHub Copilot | Automation scripts | Free / ₹1,000/month |
| MCA bulk data | Company universe | Free (government data) |

---

*The hand-drawn diagram of this plan (sourcing funnel, weekly stages, tools at each stage, quality checkpoints) has been submitted directly in the Internshala chat window as required.*

---
*Jeshwanth | DeepThought Business Analytics Internship | May 2026*
