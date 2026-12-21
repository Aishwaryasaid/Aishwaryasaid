# Hi, I'm Aishwarya 👋

**Dashboards and AI can tell you something is wrong. I find out *why*, what it means for real users, and how to fix it.**

Cloud & DevOps engineer in London.

---

## 🔍 I love a good mystery

I love thriller movies, especially the hunt: following small clues until the real story shows up. Broken systems are the same. A fire takes out an AWS zone, a TikTok trend sends a million people to one product, or one small code change quietly goes wrong. A graph shows a spike. Working out what it means for users, and what to do first, still takes people.

---

## 🧰 How I work when something breaks

1. **Start from the user.** "Is checkout slow?" matters more than "is CPU high?"
2. **Stop the bleeding first.** Roll back, fail over, or switch the feature off. Root cause comes after.
3. **Keep everyone updated.** Short, regular updates: what's affected, what we're doing, when the next update comes.
4. **Write a blameless postmortem,** so the same thing can't happen quietly again.

---

## 💥 The case that made me love this work

### "Why is everyone signing up again?"

<sub>Inspired by an incident from my time as an on-call engineer for Amazon MSK (managed Kafka) at AWS. Names and details changed, so no company can be identified.</sub>

A shop starts a 24-hour sale. The week before, login was moved from `user_id` to a new, **empty** `email` column. Existing customers get *"account not found"*, so thousands sign up again, in the middle of the sale. Nothing is down. The database is just flooded, checkout crawls, and sales drop.

**The clue:** it showed up in Kafka first. Signup events jumped while orders fell. During a sale, that makes no sense.

**The fix was a team effort.** Developers, database engineers and the people talking to the business each held a piece of the puzzle. Together we rolled back the login change, told the business *"slow, not broken, fix is live"*, merged the duplicate accounts, and added an alert for when signups jump while logins drop.

**Why it stuck with me:** nothing in it was clever. One small change, a busy day, and a clue that didn't fit. It felt like the last ten minutes of a thriller, where everyone brings what they know and the pieces finally fit.

---

## 🐛 Real bugs I found by breaking things

- **Prometheus CloudWatch exporter chart:** the chart added `maxUnavailable` even when you set `minAvailable`, and a PodDisruptionBudget can't have both. My [fix](https://github.com/prometheus-community/helm-charts) leaves it out when `minAvailable` is set.
- **Valkey Helm chart:** a release named `off` failed to install, because YAML read the unquoted label as a boolean. [PR #383](https://github.com/valkey-io/valkey-helm/pull/383)
- **Kubernetes docs:** updated outdated field validation advice on the Debug Pods page. [PR #61070](https://github.com/kubernetes/website/pull/61070)

---

## 🚧 What I'm building now

- 🤖 **AI agents you can trust in production:** each agent has its own identity, every action can be traced, and a human approves what matters.
- 💥 **"Kubernetes broke":** real outages rebuilt in my lab, then written up.
- 🧪 [llm-devops-assistant](https://github.com/Aishwaryasaid/llm-devops-assistant) · [ci-slow](https://github.com/Aishwaryasaid/ci-slow) (pipeline cut from 2m 57s to 1m 54s)

---

## 🧠 Tools change. The *why* doesn't.

I care more about the problem a tool solves than its name. Once I understand the *why*, learning the next tool is the easy part. AWS is my home ground, and I work comfortably in Azure and Google Cloud too. I've deployed the same app to EKS, AKS and GKE to see what really changes.

**Today:** AWS · Azure · Google Cloud · Kubernetes · Helm · Docker · Terraform · Ansible · GitHub Actions · Argo CD · Flux · Prometheus · Grafana · Bedrock · Python · FastAPI · Linux

---

## 💬 Let's talk

I'm a storyteller. I write on [Medium](https://medium.com/@YOUR-MEDIUM) and love talking about what I break and learn. Want to swap outage stories or need a hand on an open-source project? **I'm here.**

**Hiring?** I'm looking for **SRE, Platform or DevOps** roles in London or the UK.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR-LINKEDIN)
[![Medium](https://img.shields.io/badge/Medium-000000?style=flat&logo=medium&logoColor=white)](https://medium.com/@YOUR-MEDIUM)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:YOUR-EMAIL)
