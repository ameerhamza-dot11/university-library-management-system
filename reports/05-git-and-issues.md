# Git & GitHub Guide

## Setup
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
# On GitHub: New repository -> university-library-management-system
git clone https://github.com/<username>/university-library-management-system.git
cd university-library-management-system
# copy this project's files in, then:
```

## Meaningful commits (at least three)
```bash
git add README.md reports/01-project-plan.md
git commit -m "Add README, project scope, objectives, assumptions, constraints"

git add reports/02-schedule-gantt.md reports/03-wbs-raci-effort.md
git commit -m "Add Gantt chart, WBS, RACI matrix and effort estimates"

git add reports/04-risk-register.md reports/05-git-and-issues.md
git commit -m "Add risk register with mitigation strategies"

git add requirements
git commit -m "Add stakeholder analysis, requirements and SRS"

git add diagrams ui-prototype reports/06-usability-report.md
git commit -m "Add UML diagrams, UI prototype and usability report"
git push origin main
```

## Issues (one per major task, assigned)
```bash
gh issue create -t "Set up repository and README" -b "WBS 1.1.1" -a <member1>
gh issue create -t "Write scope, assumptions, constraints" -b "WBS 1.1.2" -a <member1>
gh issue create -t "Create Gantt chart, WBS, RACI, risks" -b "WBS 1.1.3-1.1.4" -a <member1>
gh issue create -t "Stakeholder analysis and requirements" -b "WBS 1.2.1-1.2.3" -a <member2>
gh issue create -t "Write SRS document" -b "WBS 1.2.4" -a <member2>
gh issue create -t "Create UML diagrams" -b "WBS 1.3" -a <member3>
gh issue create -t "Design Figma prototype" -b "WBS 1.4.1-1.4.2" -a <member3>
gh issue create -t "Usability testing and improvements" -b "WBS 1.4.3" -a <member1>
```
Take screenshots of the Issues page for submission.
