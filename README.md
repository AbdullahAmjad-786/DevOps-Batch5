# JobTrack TechyCamp Batch05

The course app for **TechyCamp DevOps for Beginners, Batch 05**: a small web app to track the DevOps jobs you apply to.

You'll use this same app for all 8 weeks. Every week it moves one step closer to running like a real production app for Azure.

| Week | Topic | What happens to JobTrack |
|---|---|---|
| 1 | Linux for DevOps | Run it on Linux, fix its permissions, read its logs |
| 2 | Git & GitHub | Put it in your own GitHub repo, work in branches and pull requests |
| 3 | CI with GitHub Actions | Tests run automatically on every push |
| 4 | Docker | Package it into a container |
| 5 | Microsoft Azure | Run it in the cloud |
| 6 | Terraform | Create its cloud setup from code |
| 7 | Kubernetes (AKS) | Run several copies that heal themselves |
| 8 | Deployment & monitoring | Fully automated deploys, and watching it in production |

## Run it on Linux (Week 1)

```bash
sudo apt update && sudo apt install -y nodejs npm
chmod +x scripts/start.sh
./scripts/start.sh
```

Open http://localhost:3000.

## Where things are

```
src/        the server code (Node.js + Express)
public/     the web page you see in the browser
tests/      automated tests (npm test)
scripts/    helper scripts, like start.sh
data/       your saved jobs (jobs.json), created on first run
logs/       the app's log file (app.log), created on first run
```

## Settings

Change any setting with an environment variable, for example `PORT=4000 ./scripts/start.sh`.

| Variable | Default | What it does |
|---|---|---|
| `PORT` | `3000` | The port the app listens on |
| `APP_ENV` | `development` | Shown in the page footer |
| `DATA_FILE` | `data/jobs.json` | Where jobs are saved |
| `LOG_FILE` | `logs/app.log` | Where logs are written (empty = screen only) |

---

Built for [TechyCamp DevOps for Beginners](https://www.techycamp.com/courses/devops-fundamentals).
