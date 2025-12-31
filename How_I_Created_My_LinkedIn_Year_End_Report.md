# How I Created My LinkedIn Year-End Report

## The Secret Behind My 14-Page Professional PDF Report

You commented "STRATEGY" - here's exactly how I built my LinkedIn Year-End Growth Report in under 30 minutes using AI.

---

## Tools Used

| Tool | Purpose | Link |
|------|---------|------|
| **LinkedIn Analytics** | Export raw data | linkedin.com |
| **Claude Code** | AI-powered analysis & report generation | claude.ai/claude-code |
| **Google NotebookLM** | Convert report to beautiful slides | notebooklm.google.com |

---

## Step-by-Step Process

### Step 1: Export LinkedIn Analytics Data

1. Go to your **LinkedIn Profile**
2. Click on **Analytics** (or "Show all analytics")
3. Navigate to **Content Performance**
4. Set date range to **Last 365 days**
5. Click **Export** to download as `.xlsx` file

**What you get:**
- Daily impressions & engagements
- Top performing posts
- Follower growth data
- Audience demographics (job titles, locations, industries, seniority)

---

### Step 2: Generate Detailed Analysis with Claude Code

Open **Claude Code** (CLI or VS Code extension) in the folder containing your exported `.xlsx` file.

**Use this prompt:**

```
Create a very detailed analysis on the current year LinkedIn growth of [YOUR NAME] and then create a very detailed and comprehensive report in a .md file. I will use that report next to create a very beautiful and intuitive infographic or slide deck using Google's NotebookLM, so make sure every single detail is nicely provided.

Also check on internet for relevant trends and updates based on system date/time [CURRENT DATE].
```

**What Claude Code does:**
- Reads your Excel file automatically
- Calculates growth metrics, engagement rates, trends
- Compares your performance to 2025 industry benchmarks
- Identifies your best performing days, posts, and patterns
- Analyzes your audience demographics
- Generates a comprehensive markdown report (mine was 10 sections!)

**Output:** A detailed `.md` report file with all your insights, tables, and data visualizations ready.

---

### Step 3: Create Slide Deck with Google NotebookLM

1. Go to **notebooklm.google.com**
2. Create a new notebook
3. Upload your `.md` report file as a source
4. Ask NotebookLM:

```
Create a professional slide deck presentation based on this LinkedIn year-end report. Make it visually appealing with key metrics highlighted.
```

5. Review and customize the generated slides
6. **Download as PDF**

**Pro tip:** NotebookLM creates beautiful, data-driven slides automatically from your structured markdown report.

---

### Step 4: Brand the PDF with Your LinkedIn Profile

The PDF from NotebookLM has their branding. Let's replace it with yours.

**In Claude Code, use this prompt:**

```
Edit the PDF file and remove the NotebookLM branding from the bottom right of every page. Replace it with my LinkedIn branding: "@in/[YOUR-USERNAME]" - make it clickable linking to my profile: "www.linkedin.com/in/[YOUR-USERNAME]"
```

**What Claude Code does:**
- Opens the PDF
- Covers the old branding on all pages
- Adds your LinkedIn handle with the LinkedIn-style blue badge
- Makes it a clickable hyperlink to your profile
- Saves a clean, professionally branded PDF

---

## Final Result

A professional, branded PDF report featuring:

- Your complete LinkedIn growth story
- Key metrics and achievements
- Audience insights and demographics
- Industry benchmark comparisons
- Beautiful visualizations
- Your personal branding with clickable LinkedIn link

**Total time:** ~30 minutes

---

## My Results Using This Strategy

| Metric | Value |
|--------|-------|
| Follower Growth | +295.6% (1,153 → 4,561) |
| Total Impressions | 235,253 |
| Members Reached | 47,823 |
| Report Pages | 14 |
| Time to Create | ~30 minutes |

---

## Pro Tips

1. **Export full year data** - More data = better insights
2. **Be specific in prompts** - Tell Claude exactly what you want
3. **Review the markdown** - Make edits before sending to NotebookLM
4. **Match your brand colors** - Ask Claude to use specific colors for the PDF branding
5. **Add clickable links** - Makes your report interactive and drives profile visits

---

## Questions?

Connect with me on LinkedIn: **[linkedin.com/in/sulaimanahmed](https://www.linkedin.com/in/sulaimanahmed)**

Happy to help you create your own year-end report!

---

*Created by Sulaiman Ahmed | December 2025*
