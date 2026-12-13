# Vote image smoke test (pull-request CI)

Workflow: [`vote-smoke-test.yml`](vote-smoke-test.yml)

## What the check verifies

On every pull request (opened, new commits, reopened), one job on a GitHub-hosted `ubuntu-24.04` runner:

1. Checks out the code of the PR.
2. Builds `./vote/Dockerfile` with `./vote` as context, without `--target`, so the Dockerfile's default final stage (gunicorn on port 80) is built.
3. Starts a container from that new image, publishing container port 80 on host port 8080.
4. Sends `GET /` every 2 seconds for up to 60 seconds, each request with a 5-second timeout.
5. **Passes only if the response is HTTP 200.** A connection error, a non-200 code, a crashed container or the timeout fails the job.
6. On failure, prints the container status and logs before removing the container. The container is always removed.

A green check means: the vote image built from this PR starts and serves its home page.
A red check means: the build, the startup or the HTTP request failed. Open the failed run and read the **Show container logs** step.

Safety: the workflow uses `pull_request` (not `pull_request_target`), `contents: read` only, no secrets, and it never pushes the image or touches external infrastructure.

## How to rerun it

- **On GitHub:** push a new commit to the PR branch, or open the run in the Actions tab and click **Re-run jobs**.
- **Locally** (needs Docker), the same steps by hand:

```bash
docker build --file ./vote/Dockerfile --tag vote-smoke:local ./vote
docker run --detach --name vote-smoke --publish 8080:80 vote-smoke:local
for i in $(seq 1 30); do
  code=$(curl -s -o /dev/null -w '%{http_code}' --max-time 5 http://localhost:8080/ || true)
  echo "Attempt $i: HTTP ${code:-000}"; [ "$code" = "200" ] && break; sleep 2
done
docker logs vote-smoke
docker rm --force vote-smoke
```

## Limitation

The check only proves that the vote container starts and that `GET /` returns 200. It does not submit a vote, so it does not test the Redis connection, the worker, the database or the result app. A change that breaks voting (the POST path) but still renders the home page would pass.

Other notes: `actions/checkout` builds the PR's merge commit with the target branch (GitHub's default for `pull_request`), and host port 8080 is fixed, which is fine on a fresh hosted runner.

## Tested versions

- Baseline commit: `63e9150ca17af4ed05880d4245e486481f73fcb4`
- Final commit: the latest commit of `assessment-ci` in the pull request below (the commit that adds this README)
- Runner: GitHub-hosted `ubuntu-24.04`
- Docker: `DOCKER_VERSION`
- Pull request: https://github.com/ghazifd/example-voting-app/pull/1

## Problems found during development

The check passed on the first run against the unchanged vote app, so I broke the image on purpose to confirm it fails for the right reason.

In commit `f46650a` I changed the gunicorn entrypoint in `vote/Dockerfile` from `app:app` to `app:missing`. The image still built successfully, which is exactly the case a build-only check would miss. The container then exited at startup, and the job failed in the wait step with "Container stopped before serving traffic". The **Show container logs** step showed gunicorn's error about the missing attribute, so the cause was a container startup problem, not the CI check itself.

Failed run: https://github.com/ghazifd/example-voting-app/actions/runs/49174129540/job/151271569748

I reverted that change in commit `4b85bb5`, and the check passed again. The final pull request only adds the workflow and this README.

The fork also contains the upstream project's own workflow, **Build Vote** (`call-docker-build-vote.yaml`). It runs on pull requests too and failed with "Username and password required", because it logs in to Docker Hub and the fork has no Docker Hub credentials. That failure is unrelated to this check. I disabled that workflow in my fork's Actions settings instead of editing or deleting its file, so the pull request contains no unrelated changes.
