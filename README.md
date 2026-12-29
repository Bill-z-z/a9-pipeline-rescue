# Pipeline Rescue: Seven Failures, One Working Release

I took over a delivery pipeline that failed at almost every stage and fixed it one pull request at a time, until a commit could go from lint to production on its own, with a human approval before prod.

```
pull request  ->  lint -> test
push to main  ->  lint -> test -> build -> dev -> [approval] -> prod -> release
```

## What was broken

| # | Stage | Fix |
|---|---|---|
| [3](https://github.com/Bill-z-z/a9-pipeline-rescue/pull/3) | Lint | Removed an unused import that failed the lint check |
| [5](https://github.com/Bill-z-z/a9-pipeline-rescue/pull/5) | Access control | Masked customer emails for the analyst role |
| [7](https://github.com/Bill-z-z/a9-pipeline-rescue/pull/7) | Cloud login | Gave the build jobs permission to request a short-lived login token, so no keys are stored |
| [9](https://github.com/Bill-z-z/a9-pipeline-rescue/pull/9) | Container | Made the app listen on the port Cloud Run assigns |
| [11](https://github.com/Bill-z-z/a9-pipeline-rescue/pull/11) | Health check | Moved it to `/health`, since Cloud Run reserves `/healthz` |
| [14](https://github.com/Bill-z-z/a9-pipeline-rescue/pull/14) | Production | Pointed the deploy at the protected environment, so approval is required |
| [15](https://github.com/Bill-z-z/a9-pipeline-rescue/pull/15) | Release | Allowed the job to create the release |

**Built with:** GitHub Actions, Docker, Google Cloud Run, Python (Flask), pytest

---
*Coursework for Cloud-Native Data Engineering (ADSP 31011), University of Chicago, December 2026. The app and the broken pipeline were supplied by the instructor; the diagnosis and fixes are mine, with help from AI tools for reading logs.*
