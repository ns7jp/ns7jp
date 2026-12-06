# 希望する仕事と関連する経験

第一志望は **社内ヘルプデスク・IT サポート（一次対応）** です。まずは、問い合わせを受けて業務への影響を聞き取り、手順に沿って確認し、担当者へ状況を引き継ぐ仕事を希望しています。PC キッティングや IT 事務、監視・運用の補助にも関心があります。利用者の業務とシステムの両方を理解し、ゆくゆくは繰り返す問い合わせの原因を調べ、設定やアプリを改善できるようになりたいと考えています。

## 優先順位

<!-- markdownlint-disable-next-line MD033 -->
<a id="応募先別の最短導線"></a>

| 希望する業務 | 関連する経験・公開資料 |
| --- | --- |
| 1. 社内ヘルプデスクの一次対応 | 勤怠ページが開けない模擬相談で本人が受付を担当し、影響範囲と期限を聞き取って回避策を案内しました。共有フォルダが開けないケースの模擬チケットも公開しています。[本人の返信原文](../docs/practice-status.md#勤怠ページが開けないときの初回受付) ／ [模擬チケット（AI支援）](../docs/helpdesk-intake.md) |
| 2. PC キッティング・IT 事務の補助 | 前職で棚と台帳を照合し品番表記を統一。PC引き渡しの机上演習でも、架空の端末情報と台帳のシリアル番号不一致を検出し、引き渡しを保留して照会する判断を行いました。[前職の棚卸し](../docs/business-improvement/picking-improvement.md) ／ [照合結果と本人の判断](https://github.com/ns7jp/ns7jp.github.io/blob/3eda7d1f4edfe5c4fd6bc24ac3488ac52f3963ea/support-docs/pc-kitting-guide.md#端末1台と資産台帳の照合例) |
| 関連業務：監視・運用の一次対応補助 | 社内研修でZabbix監視・Apache公開を経験。個人実習でもWebサイトの入口（Nginx）を停止・復旧し、同じ入口から応答が戻ることを確認しました。[Linux 社内研修](../docs/skill-sheet.md#linux-サーバーの社内研修) ／ [操作と本人の説明](https://github.com/ns7jp/server/blob/main/docs/evidence/2026-11-06-nginx-guided-recovery.md) |

## 一次対応の経験から広げたい仕事

| 分野 | 一次対応から、次に取り組みたいこと | 出発点になる学習・経験 |
| --- | --- | --- |
| インフラ・ネットワーク運用 | 複数利用者から「サイトが開けない」と連絡があった際に影響範囲を整理し、担当者と一緒に通信経路とサーバー状態を確かめたいです。運用の先にはクラウド構築にも関心があります。 | Linux個人実習でWeb入口の停止・再開と応答確認を実施。AWSは設計・手順の学習段階で、実環境構築は今後の課題です。[Linux実習](https://github.com/ns7jp/server/blob/main/docs/evidence/2026-11-06-nginx-guided-recovery.md) ／ [AWSの学習範囲](https://github.com/ns7jp/aws/blob/main/evidence/level02/README.md) |
| 設定・作業の自動化 | 繰り返す定型作業から1つを選び、手作業の結果と自動化した結果を比べ、再実行しても余計な変更が起きないかを確かめたいです。 | Ubuntu個人実習でAnsibleを再実行し、変更0件および手動変更ファイルの復元を確認しました。[本人の操作と試験結果](https://github.com/ns7jp/server/blob/main/docs/evidence/2026-09-08-lab-base01-ansible-intro-practice.md#試験結果) |
| アプリケーション開発・テスト | 利用者の操作と期待結果をテストにまとめ、修正後の確認や小さな機能改修に関わりたいです。 | 前職の派遣先で自動販売機の仕様に沿った動作試験・不具合報告を担当。職業訓練でPython定型文管理アプリ等を制作しました。[操作例](https://github.com/ns7jp/works/blob/main/docs/demo-flow.md#定型文管理アプリ) ／ [コード](https://github.com/ns7jp/works/blob/main/teikei_kanri.py) |
| データベース・集計 | 問い合わせ記録を種類別に集計し、件数の多い相談から案内や手順書を改善したいです。 | 前職でExcelピボットテーブルによる出庫数集計を実施。職業訓練のPHP掲示板でSQLによるデータ結合・一覧表示を学びました。[前職の集計](../docs/business-improvement/picking-improvement.md#33-集計に使ったツール) ／ [掲示板のSQLと表示処理](https://github.com/ns7jp/works/blob/post/index.php) |

## ヘルプデスクで活かしたい技術学習

- **Windows のユーザーと権限**：研修でアカウント・GPO・共有権限の管理を学びました。個人実習でも部署異動後の再サインインによる新部署閲覧・旧部署拒否を確認しています（[部署異動の検証](https://github.com/ns7jp/server/blob/main/docs/evidence/2026-11-10-kvm-ad-client-access-gpo.md#部署異動の検証)）。
- **サイトに接続できないときの切り分け**：机上演習で、利用者が通る入口（Nginx）とアプリ内部（`/healthz`）の結果が異なるケースを確認し、次の調査箇所を判断しました（[測定結果と本人の回答](../docs/practice-status.md#社内サイトが開けないときの確認)）。
- **今後強化する範囲**：AIの案内なしで完結できる Windows クライアント一次切り分けの独力再現と、本人原文による一次対応ケースの拡充を進めています（[Windows 一次切り分け独力確認テンプレート](./evidence/templates/helpdesk-windows-independent-check.md) ／ [一次対応ロールプレイ演習シート](./helpdesk-roleplay-scenarios.md)）。

## 確認範囲と AI 支援について

IT の経験は研修・職業訓練・個人学習です。学習日・環境・確認範囲、本人の操作と AI 支援・CI 実行の区別は[実習と技術経験の詳細](./resume-evidence.md)および[AI 支援の内訳](../docs/ai-usage.md)にまとめています。

[採用ご担当者さまへ](../docs/overview-for-recruiters.md) ／ [職務経歴書](../docs/resume.md) ／ [プロフィール](../README.md)
