# Aklva VPM

[Aklva VPM](https://aklva.github.io/vpm/) の **Add to VCC** から追加できます。
手動で登録する場合は、VCC の Settings → Packages → Add Repository に次の URL を入力してください。

`https://aklva.github.io/vpm/index.json`

## Continuous Avatar Uploader (Aklva)

[このフォーク](https://github.com/Aklva/ContinuousAvatarUploader/releases/latest)では、
複数のアバターをグループにドラッグして一括登録できます。
本家とパッケージ ID が共通なので、Manage Project で配布元とバージョンを確認し、片方だけを導入してください。

## 一覧の更新

パッケージの ZIP を GitHub Releases に公開したら、
[Build Repo Listing](https://github.com/Aklva/vpm/actions/workflows/build-listing.yml)
を main で実行します。配布元は [source.json](source.json) の `githubRepos` で管理します。
