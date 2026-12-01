# JobFinder - Student Job Recommendation Website (India)

A modern, responsive career recommendation platform built specifically for college students, freshers, and graduates across all 36 Indian states and Union Territories.

## 🚀 Key Features

1. **Intelligent Student Input & Autocomplete**:
   - Multi-skill input with autocomplete suggestions (Java, Python, C, C++, JavaScript, React, HTML, CSS, SQL, MySQL, MongoDB, AWS, Azure, Docker, Kubernetes, ML, AI, etc.) + quick-add tags.
   - Preferred Job Role selection across 20+ specialized tech roles + **"Other Role"** custom text input.
   - Manual Indian State & UT selector (including **India – All States** for pan-India and remote searches).
   - Additional filters: Experience (Fresher, 0–1 yrs, 1–3 yrs, 3+ yrs), Qualification (B.Tech, B.E., BCA, MCA, M.Tech, B.Sc, M.Sc, Diploma, Any Degree), Work Type (Full Time, Part Time, Internship, Remote, Hybrid, On-site), and Salary (LPA).

2. **Transparent Recommendation Engine & Match Score**:
   - Multi-factor compatibility scoring (Role + Skills + Location + Experience + Qualification).
   - Interactive breakdown modal showing exact matched criteria (e.g. `✓ Java skill matched`, `✓ Telangana location matched`, `✓ Fresher position`).
   - Grounded disclaimer labeling match scores as estimated compatibility.

3. **Multi-Source Platform Search**:
   - 1-click live search query builder across 10 top hiring portals:
     - Google Jobs (interactive `ibp=htl;jobs` interface)
     - LinkedIn Jobs (with Entry-Level & Internship filters)
     - Indeed India
     - Naukri.com
     - Foundit (formerly Monster India)
     - Internshala (Internships & fresher jobs)
     - Glassdoor India
     - Wellfound (AngelList tech startups)
     - Cutshort (Direct developer hiring)
     - Freshersworld (Campus & off-campus drives)
   - Automatically generates targeted search query variations (e.g. `Java Developer Fresher Telangana`, `Java Developer SQL Spring Boot Hyderabad`, `Entry Level Java Developer Telangana`).

4. **Student Dashboard & Persistence**:
   - **Student Profile**: Customize skills, roles, and preferred state (stored in browser `localStorage`).
   - **Saved Jobs**: Bookmark opportunities with 1-click and manage them anytime.
   - **Search History**: Automatically logs past searches and allows instant re-running.

5. **Modern Responsive UI**:
   - Modern UI built with React, Vite, and Tailwind CSS.
   - Clean icons via Lucide Icons.
   - Responsive layouts: Desktop grid, tablet compact controls, and mobile collapsible filter drawers.
   - Secure external links with `target="_blank"` and `rel="noopener noreferrer"`.
   - Privacy-first: 100% client-side with no account creation or tracking required.

---

## 💻 Tech Stack

- **Frontend**: React 18, Vite 5, JavaScript (ES Modules)
- **Styling**: Tailwind CSS, PostCSS, Autoprefixer
- **Icons**: Lucide React
- **Storage**: Browser `localStorage`

---

## 🛠️ Running Locally

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

3. Build for production:
   ```bash
   npm run build
   ```
