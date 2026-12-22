# Aklva VPM

[Aklva VPM](https://aklva.github.io/vpm/) の **Add to VCC** から追加できます。
手動で登録する場合は、VCC の Settings → Packages → Add Repository に次の URL を入力してください。

`https://aklva.github.io/vpm/index.json`

## Continuous Avatar Uploader (Aklva)

[このフォーク](https://github.com/Aklva/ContinuousAvatarUploader/releases/latest)では、
複数のアバターをグループにドラッグして一括登録できます。
本家とパッケージ ID が共通なので、Manage Project で配布元とバージョンを確認し、片方だけを導入してください。

## BlendShape Bone Fitter

[BlendShape Bone Fitter](https://github.com/Aklva/BlendShapeBoneFitter) は、髪や尻尾の
BlendShape に合わせてビルド時にボーンの位置を補正します。NDMF が必要です。
新しいリリースを一覧に反映するには、下記のワークフローを手動で実行します。

## 一覧の更新

Continuous Avatar Uploader のリリースが公開されると、フォークの Actions が
[Build Repo Listing](https://github.com/Aklva/vpm/actions/workflows/build-listing.yml)
を起動します。指定バージョンと ZIP の SHA-256 が一覧に含まれることを確認してから Pages に反映します。

配布元は [source.json](source.json) の `githubRepos` で管理します。
手動で再構築する場合は、上記ワークフローを main で実行してください。バージョンは省略できます。
