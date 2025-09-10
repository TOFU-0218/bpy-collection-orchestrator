# Repository Guidelines

このリポジトリは Blender 用アドオン「bpy-collection-orchestrator」を想定しています。貢献時は以下を確認してください。

## 仕様参照（必須）

- 実装対象や機能範囲については、必ず [`REQUIREMENTS.md`](./REQUIREMENTS.md) を参照してください。  
- 本ファイル（AGENTS.md）は「開発ルール・運用方針」を扱い、機能要件や設計方針は REQUIREMENTS.md に記載されています。  
- **新機能の追加・修正を行う場合は、PR 内で REQUIREMENTS.md の該当箇所を更新することが必須です。**  
- REQUIREMENTS.md の更新を伴わない PR はレビュー対象外とします。

## ビルド・実行・開発

- パッケージ化(Zip): `Compress-Archive -Path * -DestinationPath dist\bpy-collection-orchestrator.zip -Force -Exclude '.git','dist'`
  - 生成物を Blender の「Preferences > Add-ons > Install」から読み込み。
- 開発インストール(Windows): `%APPDATA%\Blender Foundation\Blender\<version>\scripts\addons\bpy-collection-orchestrator` にこのフォルダを配置/リンク。
- ログ確認: `Window > Toggle System Console` で `print()` の出力を確認。

## コーディング規約

- Python: PEP 8 準拠、4スペースインデント、UTF-8、型ヒント歓迎。
- 命名: モジュール/変数は `snake_case`、クラスは `CamelCase`。
- Blender 慣習:
  - オペレーター `bl_idname`: `collection.orchestrator_<action>` 例: `collection.orchestrator_sync`
  - パネル `bl_idname`: `VIEW3D_PT_collection_orchestrator_*`
  - `bl_label` は短く明確に。

## テスト指針

- 単体テスト: 機能分離できる `utils/` を優先的に `pytest` で検証（例: `tests/test_utils.py`）。
- 命名: `test_<対象>.py`、関数は `test_<条件>_<期待結果>`。
- 実行例: `pytest -q`（導入済み前提）。Blender依存APIはモック化。

## コミット & PR

- コミット規約: Conventional Commits を推奨（例: `feat: add sync operator` / `fix: handle empty collections`）。
- PR 要件: 目的/変更点/影響範囲を記載。関連Issueをリンク。
- チェック: ローカルでエラーなし・スタイル遵守・動作確認済みであること。

## Git 運用

- ブランチ戦略: GitHub Flow を採用  
  - `main`: 常にデプロイ可能な状態を保持。  
  - 機能追加・修正は `feature/<short-description>` または `fix/<short-description>` ブランチを切る。  
  - 作業ブランチから `main` へのマージは必ず Pull Request を経由。  
- Rebase / Squash: マージ時は **Squash and merge** を推奨（履歴を簡潔に保つ）。
- Issue: 可能な限り作業開始前に関連 Issue を立て、PR とリンクする。  
- タグ付け: リリースは `vX.Y.Z` 形式のタグを `main` に付与。

## セキュリティ & 互換性

- 対応 Blender バージョンを明記・維持。破壊的変更は `bl_info` の `version` を更新。
- 例外は握りつぶさず `self.report({'ERROR'}, msg)` やログへ記録。
