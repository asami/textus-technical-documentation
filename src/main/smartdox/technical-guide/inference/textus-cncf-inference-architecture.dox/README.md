# Textus/CNCF 推論アーキテクチャ 技術ガイド

RDF系の推論、ルールエンジン、生成AIを一つのファクトモデルで結ぶ構成を説明します。意味を統合してファクトベースを作るSIE、文脈からファクトモデルを作るtextus-fact-lens（新設予定）、人の確認を担うWorkbench、CNCFの接点を第2章に示します。ファクトの区分、ファクトベースの事前生成、文脈に応じたファクトモデルの作成とMCPでの提供、動的な推論、セキュリティモデルとの連携、CNCFとの分担を扱います。本書の構成は設計案で、既存の機構と必要な実装の対応を第10章に示しています。

- [Core](content/core.yaml)
- [日本語本文](content/ja/document.yaml)
- [English](content/en/document.yaml)
- [日英SmartDox本文](index.dox)
- 図：`images/`（PlantUMLの原稿とPNG）
- 知識側のアーキテクチャ：ガイド「SimpleModeling & Textusによる知識形成とAI活用」
- 関連ガイド：[Entityを知識として扱う](../../entity-knowledge/textus-cncf-entity-knowledge.dox/README.md)

2026-12-24 初稿。Core、日英本文、図を作成。参照と日英構造の対応をローカルで検査。Cozyによる検証、確認HTML、PDFの生成は未実行。
