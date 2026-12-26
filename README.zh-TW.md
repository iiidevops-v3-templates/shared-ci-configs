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

`image/` 也請在分支上修改，不要直接改 `main`。GitHub Actions 會發布新的 `ghcr.io/iiidevops-v3-templates/ci-stats`，並把
digest 自動提交到該分支的 `templates/init.gitlab-ci.yml`，繼續修改前請先 pull。合併到 `main` 時不會重新建置，用的就是分支上
測過的映像。執行失敗時，分支上仍是舊的 digest，請重新執行成功後再合併。

- **不要用強制推送蓋掉自動提交的 digest。** 已經蓋掉時，請重新執行那次建置。
- **fork 送來的 `image/` 修改**，請先推到這個儲存庫的分支，因為 fork 的修改不會發布映像。
- **`main` 的「Check the CI image」失敗時**，表示映像和 `image/` 的內容不一致。專案仍會使用先前的映像，不受影響。請從 `main` 開
  分支，修改 `image/`（只改註解也可以），等 digest 自動提交後再合併。

## 授權

[MIT](LICENSE)
