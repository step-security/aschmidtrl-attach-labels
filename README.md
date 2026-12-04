[![StepSecurity Maintained Action](https://raw.githubusercontent.com/step-security/maintained-actions-assets/main/assets/maintained-action-banner.png)](https://docs.stepsecurity.io/actions/stepsecurity-maintained-actions)

# aschmidtrl-attach-labels
[![CI][CI]][CI-status]

A GitHub Action that attach label(s) to a PR or an Issue.
This action extract the number from a pull request or issue by default. You don't need to specify the pull request number by `${{ github.event.pull_request.number }}` or `${{ github.event.issue.number }}` by your own.
Very simple!

## Usage
### 1. With comma seperated labels list

```yml
      - name: Add labels
        uses: step-security/aschmidtrl-attach-labels@v1
        with:
          labels: hello,bye
```

### 2. With line break seperated labels list

This is just an example to show one way in which this action can be used.

```yml
on: pull_request
jobs:
  auto-merge:
    - name: Merge
        uses: step-security/aschmidtrl-attach-labels@v1
        with:
          labels: |
            hello
            bye
```

### Action inputs

| Name | Description | Default |
| --- | --- | --- |
| `labels` | Label to attach. Either line break seperated of comma seperated | -(Required) |
| `repostiory` | The GitHub repository containing the pull request | Current repository | 
| `number` | The number of the pull request. | `github.event.pull_request.number` or  `github.event.issue.number` |
| `token` | `GITHUB_TOKEN` or a `repo` scoped [PAT](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token). | `GITHUB_TOKEN` |

### Action outputs

Nothing.

## License

[MIT](LICENSE)

<!-- Badge links -->
[CI]: https://github.com/step-security/aschmidtrl-attach-labels/workflows/build-test/badge.svg
[CI-status]: https://github.com/step-security/aschmidtrl-attach-labels/actions?query=workflow%3Abuild-test
