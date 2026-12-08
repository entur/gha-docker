# `gha-docker/resolve-image`

Resolves the Docker image that was built during a PR by looking up git tags created by the [push](../../../README-push.md) workflow. Intended for use in CD workflows that run after a PR is merged to `main`.

> [!TIP]
> This is useful for only building the docker image once in the CI/CD pipelines.

When the push workflow builds and pushes a Docker image, it also creates a git tag with the image tag value (e.g. `my-branch.20260409-SHA1234567`). This action finds the merged PR for the current commit, reconstructs the sanitised branch name, and looks up the most recent matching git tag to resolve the exact image that was built.

> [!NOTE]
> If no matching tag is found (e.g. docs-only changes), the action succeeds with empty `image` and `image_tag` outputs. Downstream deploy steps can use this to skip deployment.

## Usage

Add the action as a step in your CD workflow. Requires checkout with full history and tags.

```yml
jobs:
  deploy:
    if: github.event_name == 'push'
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      pull-requests: read
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
          fetch-tags: true

      - uses: entur/gha-docker/.github/actions/resolve-image@v1
        id: resolve-image

      - if: steps.resolve-image.outputs.image != ''
        run: echo "Deploying ${{ steps.resolve-image.outputs.image }}"
```

## Inputs

| INPUT        | TYPE   | REQUIRED | DEFAULT       | DESCRIPTION                                             |
| ------------ | ------ | -------- | ------------- | ------------------------------------------------------- |
| `image_name` | string | false    | `"repo_name"` | Image name to resolve. Defaults to the repository name. |
| `head_sha`   | string | false    | `""`          | Full SHA of the PR head commit. When set, only a tag built from exactly this commit is resolved. |

## Outputs

| OUTPUT      | DESCRIPTION                                                                                  |
| ----------- | -------------------------------------------------------------------------------------------- |
| `image`     | Resolved image name and tag (`image_name:image_tag`), empty if no image was built for the PR |
| `image_tag` | Resolved image tag, empty if no image was built for the PR                                   |
| `pr_number` | The PR number that was merged at the current commit                                          |

## Resolving the image built from the PR head

By default the action picks the most recent tag for the PR branch. If the last commit of the PR was never built, that can be an image from an older commit. Pass `head_sha` to only accept an image built from the PR head:

```yml
      - name: Get PR head commit
        id: pr
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          PR_NUMBER=$(gh pr list --search "$GITHUB_SHA" --state merged --json number --jq '.[0].number')
          echo "head_sha=$(gh pr view "$PR_NUMBER" --json headRefOid --jq '.headRefOid')" >> "$GITHUB_OUTPUT"

      - uses: entur/gha-docker/.github/actions/resolve-image@v1
        id: resolve-image
        with:
          head_sha: ${{ steps.pr.outputs.head_sha }}
```

PR builds run on `pull_request`, where `GITHUB_SHA` is the synthetic merge commit, so the git tag points at that merge commit and the image tag carries its short SHA, not the head's. The action therefore matches on the tag's second parent (`<tag>^2`), which is the PR head that was built. When several tags match (for example CI re-runs on the same head), the most recent one is used. When none match, `image` and `image_tag` are empty and a warning is logged.

> [!NOTE]
> Matching relies on the tag pointing at a merge commit. Tags created with `git_ref` set point at that ref instead and have no second parent, so they never match when `head_sha` is set. At most the 50 most recent tags for the branch are checked.
