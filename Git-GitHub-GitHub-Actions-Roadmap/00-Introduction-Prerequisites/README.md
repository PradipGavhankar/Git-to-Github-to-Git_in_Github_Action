# 00 — Introduction & prerequisites | परिचय और तैयारी

## 🎯 Roadmap goal

यह learning path Git के data model से शुरू होता है और सुरक्षित team collaboration तथा CI/CD operations तक बढ़ता है। पहले fundamentals सीखने से commands याद करने के बजाय उनके effects समझ आते हैं—और recovery के समय सही विकल्प चुनना आसान होता है।

**English:** This guide assumes no prior CI/CD experience. You will build up from file changes and commits to governed pull requests, workflow automation, platform comparisons, and an end-to-end capstone.

## ✅ Prerequisites

| पहले से जानना उपयोगी है | क्यों |
|---|---|
| Files, folders, paths, terminal basics | Git commands current directory में काम करते हैं |
| Basic YAML indentation/key-value syntax | GitHub Actions और Azure DevOps pipeline definitions पढ़ने के लिए |
| Basic software delivery idea: build, test, deploy | Pipeline stages और promotion समझने के लिए |
| Optional: HTTP, JSON, shell scripting, cloud identity | API-based automation और federated credentials के लिए |

Install Git and a text editor from their official sources. Check `git --version`; use the official GitHub CLI documentation if you choose to install `gh`. GUI clients are optional; learn the underlying Git operations first.

## 🗺️ Study method

For each module:

1. Read the concept and trade-offs before copying a command.
2. Run the lab only in a disposable sandbox.
3. Predict the result, run the command, then inspect `git status`, logs, workflow checks, or audit records.
4. Answer review questions without looking back; explain *why*.
5. Use troubleshooting steps to collect evidence before changing configuration.

### Lab safety baseline

- Use fictional names and a repository that contains no confidential data.
- For destructive Git commands, work on a throwaway branch and inspect status first.
- For cloud and ticketing examples, use mock APIs or dry-run mode; do not create real resources or tickets without authorization.
- Use short-lived, narrowly-scoped identities in an approved sandbox. Do not store credentials in the repository, workflow YAML, command history, or logs.
- Never grant an AI agent autonomous merge, credential rotation, permission escalation, or production deployment authority.

## 🧱 Learning progression

```text
Files + terminal
      ↓
Git objects and safe local workflow
      ↓
Remote collaboration and GitHub governance
      ↓
GitHub Actions workflow model and YAML
      ↓
Production controls, operations, and security
      ↓
Azure DevOps concepts (separate platform)
      ↓
Auditable automation + capstone
```

## 🧪 Starter lab: disposable repository

Run in a new temporary directory, not inside an existing project:

```bash
mkdir git-roadmap-lab
cd git-roadmap-lab
git init
git status --short --branch
```

Expected: an empty repository and a branch name that may vary by Git configuration. Do not assume every system calls the initial branch `main`; set a repository default deliberately if needed.

Create a text file, stage it, inspect the staged diff, commit, and inspect history:

```bash
printf 'A safe practice note.\n' > notes.txt
git status --short
git add notes.txt
git diff --cached
git commit -m "docs: add practice note"
git log -1 --oneline
```

**Observe:** each command changes a different part of the lifecycle. `git add` stages a snapshot; it does not publish changes.

## 🧠 Quick review

1. Why should a learner use a disposable repository?
2. Does GitHub Actions replace Git? Why not?
3. Name two things that can differ by platform plan or configuration.
4. What evidence should you inspect after a command or workflow fails?

## 🔗 Official starting points

- [Git documentation](https://git-scm.com/doc)
- [GitHub Docs](https://docs.github.com/)
- [GitHub Actions Docs](https://docs.github.com/actions)
- [Azure DevOps Docs](https://learn.microsoft.com/azure/devops/)
