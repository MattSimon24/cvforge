# CVForge - AI Resume Tailoring Tool 

An application that allows user to have a tailored cv/resume on the go.

This application aims to streamline the process of editing and tailoring resumes to match the job description. Since AI has been widely used for ATS scans, this tool then helps the user leverage AI to have a resume and a cover letter to pass the AI screening.

Get a tailored, ATS - friendly resume as LaTex source and compiled with just one click.


> 🚧 In active development. Progress tracked in the roadmap below.

## Why
    Job hunting can be a tedious task of repetitive reading of job descriptions(JD), highlighting keywords, and restructuring of resumes to match the JD. Although there are a lot of preexisting AI tools for automating job applications, recruiters see the value in applying manually and having a tool that automates the repetitive tasks for a job hunter can help him streamline this process.

## How it works

```mermaid
flowchart LR
    A[Next.js UI] -->|JD + resume| B[FastAPI]
    B -->|structured prompt| C[Claude API]
    C -->|LaTeX source| B
    B -->|pdflatex ×2| D[PDF]
    D -->|validate: 1 page?| B
    B -->|.tex + .pdf| A
```

The interesting engineering lives in the validation loop: model output
is sanitized, compiled, page-counted, and automatically sent back for
tightening if it overflows one page — a self-healing pipeline rather
than a raw LLM passthrough.

## Stack

`FastAPI` · `Next.js` · `Claude API` · `LaTeX (TeX Live)` · `Docker`

## Roadmap

- [ ] Core generation pipeline (JD + resume → LaTeX)
- [ ] LaTeX compilation with self-healing retry
- [ ] One-page validation loop
- [ ] Web UI with live PDF preview
- [ ] PDF resume upload & parsing
- [ ] Cover letter generation
- [ ] Deployed demo
- [ ] iOS app (Phase 2)

## Running locally

_Coming with the Day 1 pipeline — will cover env setup, TeX install,
and `uvicorn` startup._

## License

MIT