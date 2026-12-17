
# 🚀 Daily Issue Automation

An automated GitHub Actions project that creates a daily GitHub Issue using my personal GitHub account and automatically closes it after 2 minutes.

This project demonstrates GitHub Actions, workflow scheduling, GitHub CLI, and Personal Access Token (PAT) authentication.

## ✨ Features

- 📅 Automatically creates one GitHub Issue every day.
- 👤 Creates issues using my personal GitHub account.
- ⏱️ Automatically closes the issue after 2 minutes.
- 🤖 Powered by GitHub Actions.
- 🔄 Supports manual workflow execution.
- 🔐 Uses GitHub Secrets for secure authentication.

## ⚙️ Automation Schedule

| Activity | Schedule |
|---|---|
| Issue Creation | Daily at 5:30 PM IST |
| Issue Auto-Close | After 2 Minutes |
| Workflow Trigger | Scheduled / Manual |

## 🔄 How It Works

1. GitHub Actions starts automatically every day.
2. The workflow generates the current date.
3. A new issue is created in this repository.
4. The issue remains open for 2 minutes.
5. GitHub Actions automatically closes the issue.

## 🔐 Security

This project uses a Fine-grained Personal Access Token (PAT).

The token is stored securely in GitHub Repository Secrets.

Secret Name:

`MY_GITHUB_TOKEN`

The token is configured with only the required repository access and Issues read/write permission.

**Never share your Personal Access Token publicly.**

## 🛠️ Technologies Used

- GitHub Actions
- GitHub CLI
- YAML
- Bash
- GitHub Personal Access Token

## 📂 Repository Structure

```text
Daily-Issue-Automation/
│
├── .github/
│   └── workflows/
│       └── daily-issue.yml
│
└── README.md
```

## ▶️ Manual Execution

You can manually execute the workflow:

1. Open the repository.
2. Navigate to the Actions tab.
3. Select Daily Issue Creator and Auto Closer.
4. Click Run workflow.

## 🎯 Project Goal

To explore GitHub automation and understand how scheduled workflows can perform repetitive tasks without manual intervention.

---

**Developed by [Rohit Kedari](https://github.com/Rohitkedari-git)**

⭐ If you find this project interesting, consider giving it a star!
