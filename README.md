# dsh-forge-gitlab-compat

A self-managed GitLab (`17.6+`) compatible fork of `@deepseek-ai/dsh-forge-gitlab` for [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness).

适配公司自建旧版 GitLab（如 GitLab CE `17.6.x`）的 `@deepseek-ai/dsh-forge-gitlab` 兼容版插件，用于修复 DSH 原生「代码评审」页面与右侧「变更请求」卡片拉取 MR 状态失败的问题。

## Why / 为什么需要它

The built-in `@deepseek-ai/dsh-forge-gitlab` (DSH `0.3.0-rc.4`) queries three GraphQL `MergeRequest` fields that do not exist on older self-managed GitLab instances (e.g. GitLab CE `17.6.5`):

- `squashReadOnly`
- `resolvableDiscussionsCount`
- `resolvedDiscussionsCount`

On those instances, listing MRs works, but opening any MR or polling its status fails with:

```text
Field 'squashReadOnly' doesn't exist on type 'MergeRequest' (Did you mean `squashOnMerge`?);
Field 'resolvableDiscussionsCount' doesn't exist on type 'MergeRequest';
Field 'resolvedDiscussionsCount' doesn't exist on type 'MergeRequest'
```

This plugin omits those three fields from `MERGE_REQUEST_FRAGMENT` and supplies safe schema defaults (`squashReadOnly: false`, discussion counts `null`), allowing the native **Code review** page and **Change requests** panel (CI checks, mergeability, diffs, comments, reviews) to work seamlessly on self-managed GitLab `17.6+`.

## Prerequisites / 前置条件

1. Enable DSH's built-in **Change requests & worktrees** bundle (`@deepseek-ai/dsh-experimental-forge-bundle`).
2. **Disable the built-in `GitLab` (`forge-gitlab`) row** inside **Change requests & worktrees** on the Plugins page (so it does not conflict with this provider on the same host).
3. Configure your self-managed GitLab host on this plugin's **Plugins** detail page (under `hosts`, e.g. `gitlab.example.com`), and install `glab` (`>= 1.122.0`) on the host and sign in:
   ```sh
   glab auth login --hostname <your-gitlab-host>
   ```

## Install / 安装

### In DSH Desktop / Web GUI

Open **Plugins → Add plugin**, paste the release tarball URL below, click **Install**, then **Enable**:

```text
https://github.com/hapi666/dsh-forge-gitlab-compat/releases/download/v0.1.1/dsh-forge-gitlab-compat-0.1.1.tgz
```

### CLI (`dsh web`)

```sh
dsh plugin --profile web add https://github.com/hapi666/dsh-forge-gitlab-compat/releases/download/v0.1.1/dsh-forge-gitlab-compat-0.1.1.tgz
```

## Attribution & License

Derived from [`@deepseek-ai/dsh-forge-gitlab`](https://github.com/deepseek-ai/deepseek-harness) (MIT License). Licensed under the MIT License.
