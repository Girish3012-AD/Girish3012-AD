# Recommendations — GitHub Profile & Repository Improvements

---

## Profile-Level Recommendations

### R1. Rename `Integreated-Accademic-Management-System`
The repository name contains two typos: "Integreated" and "Accademic".
**Recommended name:** `academic-management-system`
**Impact:** High — typos look unprofessional in recruiter portfolio review.
**How:** GitHub Settings → Rename repository.

### R2. Archive `AI-Operating-System`
This is an identical, unmaintained clone of `My-Personal-Agent`.
**Impact:** Medium — having duplicate repos confuses visitors.
**How:** GitHub Settings → Archive repository.

### R3. Add Screenshots to All Major Projects
Currently zero repositories have screenshots in their README.
**Priority order:** Academic Management System → MockInterviewer → Customer Churn → SATQuery AI
**How:** Take screenshots of running application, add to `screenshots/` folder in each repo.

### R4. Fix `Linkedin.ai` README
The README claims automated scheduling and AI content generation that does not exist in the code.
**Action:** Rewrite README to say: "An interactive React/Vite UI prototype for a LinkedIn content creator tool."
**Impact:** Critical — misrepresentation is a significant risk in technical interviews.

---

## Repository-Specific Recommendations

### Academic Management System
- Fix typos in repo name
- Add `requirements.txt` to root if not present
- Add screenshots of each role dashboard
- Add a live demo via Railway or Render (this app is fully runnable)

### Customer Churn Prediction
- Add screenshots of Streamlit dashboard
- Add a brief demo GIF or video link
- Consider deploying Streamlit dashboard to Streamlit Cloud (free)

### MockInterviewer
- Clarify whether Stripe payment is fully functional
- Add a demo video/GIF of the interview flow
- Add deployment URL if deployed

### SATQuery AI
- Add architecture diagram (data flow: NL input → multi-specialist → Leaflet output)
- Add sample output screenshots
- Document team contributions if applicable

### My-Personal-Agent
- Rename to `ai-agentic-workbench` or `agentic-dev-os`
- Update README to accurately describe it as an agentic architecture prototype
- Note that AI inference uses mock handlers (no live LLM)

### SEMPROJECT
- Verify live demo is still accessible at https://semproject-alpha.vercel.app
- Add screenshots of admin dashboard and complaint analytics

---

## Profile README Improvements (Already Applied)
- ✅ Corrected CodeChef username to `rcp_fy_24316`
- ✅ Added MockInterviewer as Gemini XPRIZE hackathon project
- ✅ Added Academic Management System as flagship
- ✅ Fixed typing animation (5 roles)
- ✅ Added ML workflow and GenAI workflow animations
- ✅ Removed Linkedin.ai from featured projects
- ✅ Removed CleanStreet AI from featured projects
