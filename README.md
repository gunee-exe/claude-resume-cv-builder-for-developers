# Claude Skill: ATS-Optimized Resume, CV & Application Materials Builder

A [Claude Skill](https://www.anthropic.com/) that builds ATS-optimized resumes and CVs for developers, CS students, and technical professionals. It also generates tailored cover letters, LinkedIn outreach messages, WhatsApp inquiries, and application emails, all matched to the specific job you're applying for.

Once installed, Claude automatically loads this skill whenever you ask for a resume, CV, cover letter, or application/outreach message, no need to invoke it by name.

## What it does

- **Builds industry-standard resumes and CVs** structured correctly for your experience level (entry-level/student vs. 3+ years experienced), following current resume conventions (XYZ bullet formula, standard section headings, ATS-safe fonts and layout).
- **Targets an ATS score of 85+** by checking structural parseability, keyword matching against the job posting, and quantification of every bullet before considering a CV done.
- **Tailors content to a specific job posting** by extracting the hard skills and keywords the posting emphasizes and mirroring that language wherever truthfully applicable.
- **Writes cover letters** with the same one-page, tailored, no-fluff standard as the CV.
- **Writes application emails, LinkedIn messages, and WhatsApp outreach**, following a consistent structure: greeting, context on how you found the recipient and why the opportunity intrigues you, a self-introduction leading with your most relevant experience, a clear ask, and a genuine thank-you close.
- **Delivers both .docx (editable source) and PDF (the version to actually send)** for every CV and cover letter.

## Who it's for

Developers, CS students and grads, and other technical professionals applying for internships, entry-level roles, or experienced engineering positions.

## Installation

This skill works in [claude.ai](https://claude.ai), Claude Desktop, and Claude Cowork.

1. Download `technical-cv-builder.zip` from this repository (see **Releases** or the repo root).
2. In Claude, go to **Settings → Customize → Skills**.
3. Click **"+" → "Create skill"**.
4. Upload the zip file you downloaded.
5. Toggle the skill on. It will now activate automatically whenever it's relevant to your request.

No configuration needed beyond that. The skill reads your resume/background from whatever you've uploaded or pasted in the conversation (or from your Project's files, if you're using a Claude Project to keep a master resume on hand).

## Usage examples

Once installed, just talk to Claude naturally:

- *"Build me a CV for this internship posting"* (paste the posting or attach your background)
- *"Tailor my resume for this backend engineer role at [company]"*
- *"Write a cover letter for this application"*
- *"Draft a LinkedIn message to the hiring manager for this role"*
- *"Write an email applying for this position, I'm attaching my resume"*

Claude will ask for your background/master resume if it doesn't already have it, and for the job posting if you want a tailored version.

## What's inside

```
technical-cv-builder/
└── SKILL.md    # Full instructions: structure rules, bullet-writing formula,
                 # formatting spec, ATS checklist, and messaging templates
```

The `SKILL.md` file documents:
1. How the skill sources your background material
2. How resume structure adapts to experience level
3. The XYZ bullet-writing formula and action-verb guidance
4. Punctuation, tone, and formatting specifications (fonts, margins, spacing)
5. Contact info conventions
6. Delivery format (.docx + PDF)
7. The full ATS optimization checklist (parseability, keyword matching, quantification, file hygiene)
8. Best practices and structure for application emails, LinkedIn messages, and WhatsApp outreach
9. Job-posting tailoring logic

Read the full file directly in this repo for the complete instruction set.

## Why ATS optimization matters

Most mid-to-large companies filter resumes through Applicant Tracking System (ATS) software before a human ever sees them. A resume that isn't structured for ATS parsing (multi-column layouts, graphics, non-standard section names, missing keywords) can get filtered out regardless of how strong the candidate actually is. This skill builds every resume against the structural and keyword-matching criteria ATS tools actually score against.

## Contributing

Suggestions and improvements welcome. Open an issue or submit a pull request.

## License

MIT License — free to use, modify, and distribute.
