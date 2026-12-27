# Textus/CNCF 推論アーキテクチャ 技術ガイド

知識をInformation、Idea、ファクトの三段階で扱い、textus-knowledge-workbenchで確認したInformationから、textus-fact-lensが提供するファクトまでを結ぶ構成を説明します。RDF系の推論とルールエンジンでファクトを導き、生成AIに渡します。ファクトの区分、FactSpaceの事前構築、FactSceneのMCPによる提供と動的な推論、セキュリティモデルとの連携、CNCFとの分担を扱います。本書の構成は設計案で、既存の機構と必要な実装の対応を第10章に示しています。

- [Core](content/core.yaml)
- [日本語本文](content/ja/document.yaml)
- [English](content/en/document.yaml)
- [日英SmartDox本文](index.dox)
- 図：`images/`（PlantUMLの原稿とPNG）
- 知識側のアーキテクチャ：ガイド「SimpleModeling & Textusによる知識形成とAI活用」
- 関連ガイド：[Entityを知識として扱う](../../entity-knowledge/textus-cncf-entity-knowledge.dox/README.md)

2026-12-24 初稿。Core、日英本文、図を作成。参照と日英構造の対応をローカルで検査。Cozyによる検証、確認HTML、PDFの生成は未実行。
