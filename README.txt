Bureau of Meteorology scholar paper to Fortran 77 and LaTeX demo

Run:
  bash bom_scholar_f77_latex.sh

Useful environment variables:
  SCHOLAR_EMAIL=you@example.com        polite contact email for APIs
  OPENALEX_API_KEY=...                optional
  SEMANTIC_SCHOLAR_API_KEY=...        optional, reduces rate-limit failures
  MODEL_SEED=12345                    repeatable random selection/model

Outputs:
  candidate_papers.json
  selected_paper.json
  generated_model.f
  generated_model
  simulation.csv
  report.tex
  report.pdf, if pdflatex is installed
