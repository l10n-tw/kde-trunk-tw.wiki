我們歡迎任何人加入 KDE 翻譯團隊！在您申請到 KDE Developer Account 之前，可以先將翻譯傳送到這裡。記得 Tag 一下 `@pan93412` 這樣我才看得到。

## Workflow
流程類似 [KSVNTManage](https://github.com/l10n-tw/KSVNTManage) 所列出的流程。

## Pull
傳送 Pull Request 至此 Repository。傳送 Pull Request 後，預設解 Conflict 的方法是 `git checkout --ours -- .`，但如果是該翻譯已被其他擁有 DA 的使用者翻譯走，則會使用 `git checkout --theirs -- .` 。