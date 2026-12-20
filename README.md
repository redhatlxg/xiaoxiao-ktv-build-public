# 晓晓呀 KTV 临时构建入口

本仓库只保存公开的构建工作流，不保存或提交晓晓呀 KTV 私有应用源码。

## 安全与构建方式

- 构建机使用 GitHub Actions 的标准 Ubuntu Runner。
- 源码在构建时从私有仓库 `redhatlxg/xiaoxiao-ktv` 的 `fix/1.9.30-hide-license-storage-details` 分支临时检出。
- 私有源码不会提交到本公开仓库，也不会作为公开构建产物上传。
- APK 和 SHA256 校验文件只上传到私有仓库 `redhatlxg/xiaoxiao-ktv` 的 Release。
- 构建目标为电视端 `:app:assembleDebug`。APK 使用 debug 签名和 `.qa` 包名，仅供测试安装，不是正式签名发布包。
- 工作流不替换正式离线授权密钥；因此生成的 APK 必须保持在私有 Release 中，不得转存到公开仓库。

## 首次设置（必须）

在本仓库添加 Actions Secret：`SOURCE_REPO_TOKEN`。

创建 GitHub Fine-grained personal access token：
1. Resource owner 选择 `redhatlxg`。
2. Repository access 仅选择 `xiaoxiao-ktv`。
3. Repository permissions 只设置 `Contents: Read and write`（用于读取私有源码并把 APK 上传到私有 Release；Metadata 为自动只读）。
4. 将 token 添加到本仓库 Settings → Secrets and variables → Actions → New repository secret，名称必须为 `SOURCE_REPO_TOKEN`。

安全要求：不要把 token 粘贴到 Issue、代码、工作流文件或聊天中。只把它保存到 GitHub Actions Secret。

## 运行与下载

工作流文件更新或在 Actions 中手动运行 **Build private Android source (private APK release)** 后，会使用公开 Runner 执行构建。成功后打开私有仓库 `redhatlxg/xiaoxiao-ktv` 的 Releases，下载标题为“晓晓呀KTV 1.9.30 盒子测试包”的 APK 和 SHA256 文件。

注意：该 APK 是 debug 测试包，不替代正式签名版本。公开构建仓库只提供构建入口；私有源码和 APK 均留在私有仓库。
