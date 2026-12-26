# Shared CI configuration

[繁體中文](README.zh-TW.md)

The GitLab CI/CD configuration that projects on III DevOps include. **It is not a template:** a project created on the
platform already includes it, so there is nothing to copy.

| File | What it is for |
|---|---|
| `stages.gitlab-ci.yml` | The stages of the pipeline, and when a pipeline runs |
| `templates/init.gitlab-ci.yml` | `Initial::Report`: sends commit, language and line counts to the platform |
| `image/Dockerfile` | The image with the tools of that job |

## Changing it

Every project of a site uses `main` as soon as an administrator syncs the templates there, so try a change on a branch
first: set `ref` to that branch in one test project.

Change `image/` on a branch too, never directly on `main`. GitHub Actions then publishes a new
`ghcr.io/iiidevops-v3-templates/ci-stats` and commits its digest to `templates/init.gitlab-ci.yml` on that branch, so pull
before you go on. It does not build again on `main`, which gets the image that was tested on the branch. If the run fails,
the branch still has the old digest: run it again before you merge.

- **Do not force-push over the commit with the digest.** If it happened, run that build again.
- **For a change to `image/` from a fork**, push it to a branch of this repository first: nothing is published for a fork.
- **If "Check the CI image" fails on `main`**, the image does not match `image/`. Projects keep working with the image from
  before. Make a branch from `main`, change `image/` there, if only a comment, and merge it when the digest is committed.

## License

[MIT](LICENSE)
