# 共用 CI 設定

[English](README.md)

III DevOps 上的專案會引用的 GitLab CI/CD 設定。**這不是範本**：在平台上建立的專案已經引用它，不需要複製任何檔案。

| 檔案 | 用途 |
|---|---|
| `stages.gitlab-ci.yml` | pipeline 的階段，以及什麼時候執行 |
| `templates/init.gitlab-ci.yml` | `Initial::Report`：把提交數、語言與程式行數送到平台 |
| `image/Dockerfile` | 這個工作使用的映像，工具都已裝好 |

## 修改時

站台的管理員同步範本後，該站台所有專案都會立刻使用 `main`。所以請先在分支上試：找一個測試專案，把 `ref` 改成該分支。

`image/` 有變動時，GitHub Actions 會發布新的 `ghcr.io/iiidevops-v3-templates/ci-stats`。請把那次執行摘要裡的 digest 寫進
`templates/init.gitlab-ci.yml`，在那之前仍會使用舊的映像。

## 授權

[MIT](LICENSE)
