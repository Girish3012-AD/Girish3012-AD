# Missing Information — Action Required

*Items that need confirmation from Girish Mahajan before they can be included in the profile.*

---

## 🔴 HIGH PRIORITY — Blocks profile accuracy

### M1. Certifications
**Status:** Cannot verify without credential links.
**Claimed:**
- Machine Learning in Production — Coursera
- DevOps — Coursera
- CodeChef Python Certificate
- CodeChef Java Certificate
- CodeChef SQL Certificate

**Action:** Provide Coursera credential URLs or CodeChef certificate screenshots.
**If not provided:** Certifications section will be omitted entirely from the profile.

---

### M2. CogniSights — Team Composition
**Status:** 21 commits, SIH context — but solo vs team unknown.
**Question:** Was CogniSights built solo or as a team? What was your specific role/contribution?
**If not provided:** Will present as "collaborative SIH project" without claiming sole authorship.

---

### M3. MockInterviewer — Stripe Integration Status
**Status:** Stripe payment code exists in repo. Functionality unconfirmed.
**Question:** Is Stripe actually functional (live keys, real payments), or is it configured but untested?
**If not provided:** Will describe as "Stripe payment gateway integration" without claiming it's live.

---

### M4. CleanStreet AI — Contribution Context
**Status:** Forked repo with 3 commits (only markdown files, no original code).
**Question:** Did you contribute to this as a team member of the original project? Or was it just a fork you explored?
**If not provided:** Will be omitted from the profile entirely.

---

## 🟡 MEDIUM PRIORITY — Affects profile completeness

### M5. Devpost Hackathon Count
**Status:** Subagent failed due to network error. Could not verify.
**Question:** How many Devpost hackathons did you actually submit a project to (vs. just registered)?
**If not provided:** Will link to Devpost profile only, without claiming a specific number.

---

### M6. Retail Sales Analytics Project
**Status:** Requested in the prompt — does not exist yet.
**Question:** Do you want this built? Choose:
- **A)** Build it comprehensively (SQL + Python + Excel + Power BI) — takes significant time
- **B)** Create a skeleton repo with documentation for you to fill in
- **C)** Skip for now — focus on existing projects
**Default if no answer:** Option C (skip).

---

### M7. LeetCode Stats
**Status:** Profile returns 403 — cannot scrape stats.
**Question:** Do you want LeetCode stats displayed? If yes, provide current count.
**If not provided:** Will link to LeetCode profile only (live badge via shields.io).

---

## 🟢 LOW PRIORITY — Nice to have

### M8. Portfolio Website URL
**Status:** MyPortfolio repo exists but current deployed URL unknown.
**Question:** Is there a live URL for your portfolio website? (GitHub Pages, Vercel, Netlify?)

### M9. Email Preference
**Status:** `gpmahajan075@gmail.com` identified from previous context.
**Question:** Confirm this email is correct for public display on GitHub profile.

### M10. AI-Operating-System Repo
**Recommendation:** Archive or delete this repo — it is an identical template twin of My-Personal-Agent.
**Action required:** You need to do this manually in GitHub settings (Settings → Archive repository).
