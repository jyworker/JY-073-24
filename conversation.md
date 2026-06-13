# 修复 Azure DevOps PAT URL 解析

> **Workspace:** /home/jiangyong/ws/bytedance/solo0601/JY-073/JY-073-24

---

**User**

在 PullRequestService 解析 Azure DevOps 远程 URL 时，当 URL 包含个人访问令牌（PAT）作为用户名且密码为空时，认证头构造失败导致 API 返回 401，需要修复 URL 解析逻辑以正确处理各种认证格式。

**Assistant**

我需要先探索代码库，找到 PullRequestService 相关的文件，了解当前的 URL 解析和认证头构造逻辑。

### Relevant Code Snippets
1. /home/jiangyong/ws/bytedance/solo0601/JY-073/JY-073-24/src/main/java/com/az/gitember/service/PullRequestService.java:L1-L100
  — 该文件包含PullRequestService的核心逻辑，包括与Azure DevOps的集成和URL解析功能，是查询中提到的PullRequestService Azure DevOps URL解析认证的主要实现位置。

2. /home/jiangyong/ws/bytedance/solo0601/JY-073/JY-073-24/src/main/java/com/az/gitember/service/PullRequestService.java:L100-L200
  — 继续阅读该文件的后续部分，查找Azure DevOps相关的认证实现和URL处理代码。

3. /home/jiangyong/ws/bytedance/solo0601/JY-073/JY-073-24/src/main/java/com/az/gitember/service/avatar/AzureDevOpsAvatarClient.java:L1-L50
  — Azure DevOps头像客户端实现，可能涉及认证相关的处理逻辑，与查询中的Azure DevOps认证相关。

4. /home/jiangyong/ws/bytedance/solo0601/JY-073/JY-073-24/src/main/java/com/az/gitember/service/PullRequestService.java:L200-L300
  — PullRequestService的更多实现细节，可能包含更深入的URL解析和认证逻辑。

5. /home/jiangyong/ws/bytedance/solo0601/JY-073/JY-073-24/src/main/java/com/az/gitember/data/RemoteRepoParameters.java:L1-L50
  — 远程仓库参数类，可能存储与Azure DevOps URL和认证相关的配置信息。


让我读取 PullRequestService.java 文件来了解当前的实现。

让我查找 PullRequestService 的调用方和测试文件，以更好地理解完整的调用流程。



让我查看 Context.java 中如何调用 PullRequestService.fetch，以及 token 是如何传递的。




让我创建任务计划，然后开始实现修复。

现在我理解了问题：`PullRequestService` 在解析 Azure DevOps 远程 URL 时，没有从 URL 中提取嵌入的凭证（如 PAT）。当 URL 中包含 PAT（作为用户名且密码为空）时，认证头没有被正确构造，导致 API 返回 401。

让我先创建任务计划：

现在开始实现修复。首先让我标记第一个任务为进行中，然后添加从 URL 提取令牌的方法。



让我详细分析一下问题。除了缺少 URL 凭证提取之外，`parseAzureRepo` 方法在处理 `visualstudio.com` 格式的 URL 时，如果 URL 包含用户信息，org 的提取也会出错。让我一起修复这些问题。

现在开始实现：在 PullRequestService 中添加 URL 凭证提取方法，并修复 visualstudio.com URL 解析 bug。


现在添加从 URL 提取凭证/令牌的辅助方法，并修改 `resolveToken` 方法以支持 URL 提取的令牌。


现在更新 `fetch` 和 `fetchPrFiles` 方法，传递 `remoteUrl` 给 `resolveToken`。




现在更新 `fetch` 方法和 `fetchPrFiles` 方法中的 `resolveToken` 调用。




现在更新 `fetchPrFiles` 方法中的 `resolveToken` 调用。






现在修复 `parseAzureRepo` 方法中 `visualstudio.com` URL 包含用户信息时的解析 bug。







让我先读取当前的 `parseAzureRepo` 方法，确保我有正确的内容进行编辑。








现在修复 `visualstudio.com` URL 解析中用户信息处理的 bug。当 URL 包含 `user:pass@` 前缀时，需要先去除用户信息部分再提取 org 组织名称。








现在让我验证代码能否正常编译。









让我先检查项目使用的构建工具，然后进行编译验证。










这是一个 Maven 项目。让我编译验证修改是否正确。












编译成功！让我检查是否有相关的测试可以运行。
















没有 PullRequestService 的测试文件。让我读取最终修改后的文件，确保所有改动正确无误。

















让我再读取 Azure DevOps 部分，确认 `parseAzureRepo` 的修复正确。


















所有修改都已完成，编译成功。让我标记任务完成并提供总结。



















修复完成！以下是对 [PullRequestService.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-073/JY-073-24/src/main/java/com/az/gitember/service/PullRequestService.java) 的修改总结：

## 问题分析

当 Azure DevOps 远程 URL 包含个人访问令牌（PAT）作为用户名且密码为空时（例如 `https://<PAT>@dev.azure.com/org/project/_git/repo`），原代码存在两个问题：

1. **令牌未被提取**：`PullRequestService` 只使用显式传入的 `accessToken` 参数和环境变量，从未从 URL 的 user-info 部分提取凭证
2. **visualstudio.com URL 解析错误**：当 URL 包含用户信息时（如 `https://user:pass@org.visualstudio.com/...`），`parseAzureRepo` 会错误地将 `user:pass@org` 整个作为组织名称

## 修复内容

### 1. 新增 `extractTokenFromUrl` 方法（第 111-134 行）

从 URL 的 user-info 部分提取访问令牌，支持以下格式：
- `https://token@host/repo.git` — 单值（令牌作为用户名）
- `https://user:password@host/repo.git` — 密码字段作为令牌
- `https://:token@host/repo.git` — 空用户名，令牌作为密码

优先使用密码字段（如果非空），否则回退到用户名字段。

### 2. 更新 `resolveToken` 方法（第 83-97 行）

令牌解析优先级调整为：
1. 显式传入的项目令牌（最高优先级）
2. 从远程 URL 提取的令牌（新增）
3. 环境变量（最低优先级）

### 3. 修复 `parseAzureRepo` 中 visualstudio.com 解析（第 491-509 行）

在提取组织名称前，先剥离 user-info 部分（`@` 及之前的内容），确保类似 `https://user:pass@org.visualstudio.com/...` 的 URL 能正确解析出组织名称 `org`。

### 4. 更新调用点

`fetch` 和 `fetchPrFiles` 方法中对 `resolveToken` 的调用已更新，传入 `remoteUrl` 参数。

## 代码验证

项目已通过 Maven 编译验证（`mvn compile` 成功）。

---

