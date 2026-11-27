# Container images for Tildeshot CI building. :whale:

Build environments used by [Tildeshot](https://github.com/poweruserz/tildeshot)'s Linux packaging workflow.
Copied from [flameshot-org/flameshot-dockerfiles](https://github.com/flameshot-org/flameshot-dockerfiles).

Images are published to `ghcr.io/poweruserz/ci-building:<os>-<version>`, e.g. `ghcr.io/poweruserz/ci-building:ubuntu-noble`.

Each distribution has its own workflow in `.github/workflows/`. A workflow runs when its yaml file is pushed to `main`, or on demand:

```
gh workflow run ubuntu.yml -R poweruserz/tildeshot-dockerfiles
```

or through a [repository dispatch event](https://docs.github.com/en/rest/repos/repos#create-a-repository-dispatch-event):

```
gh api repos/poweruserz/tildeshot-dockerfiles/dispatches -f event_type=fedora-build
```
