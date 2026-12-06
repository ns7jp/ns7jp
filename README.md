# 島田則幸（Noriyuki Shimada）

**社内ヘルプデスク・ITサポートの一次対応を志望しています。**
製造・物流を中心に約15年間培った「台帳と現物の照合」「新人向け手順・マップ作成」「現場の困りごとの言語化」と、IT研修・個人実習で学んだ Windows / Linux の基礎を活かし、問い合わせの聞き取り・記録・担当者への引き継ぎを通じて利用者の仕事を支えたいと考えています。

| 項目 | 概要 |
| --- | --- |
| 志望職種 | 社内ヘルプデスク・ITサポート（一次対応）／ PCキッティング・IT事務・監視運用補助も可 |
| 前職の強み（約15年） | 棚と台帳の照合、Excel出庫集計による動線・補充見直し（自分の作業時間を1日約1時間短縮）、新人向け地図・チェックリスト作成、仕様書に沿った動作試験 |
| 取得資格 | ITパスポート、Python 3 エンジニア認定基礎・実践、PHP 8 技術者認定初級（基本情報技術者試験を学習中） |
| 勤務条件 | 東京都内通勤可能圏 ／ 正社員志望（SES・夜勤を含むシフト勤務可） ／ 開始時期は相談 |
| 連絡先・サイト | [ポートフォリオサイト](https://ns7jp.github.io/) ／ [応募条件・連絡先](./docs/overview-for-recruiters.md) ／ [メール](mailto:net7jp@gmail.com) |

<!-- markdownlint-disable-next-line MD033 -->
<a id="まず見ていただきたい-3-本"></a>

## まず見ていただきたい 3 資料

1. **[採用ご担当者さまへ（応募条件・強みの要約）](./docs/overview-for-recruiters.md)**
   希望業務、資格、前職とIT学習の接点を1ページにまとめています。（[職務経歴書](./docs/resume.md) ／ [スキルシート](./docs/skill-sheet.md)）
2. **[一次対応の模擬相談とチケット例](./docs/practice-status.md#勤怠ページが開けないときの初回受付)**
   「勤怠ページが開けない」相談に本人が返信した原文と、部署異動後の共有フォルダに関する[受付〜完了までの模擬チケット](./docs/helpdesk-intake.md)を掲載しています。
3. **[前職での業務改善・新人向け案内](./docs/business-improvement/picking-improvement.md)**
   Excelでの出庫数集計、棚と台帳の照合、新人向けの品番入り地図とチェックリスト作成、IT担当へのハンディ端末機能依頼（改修費用の課題で先送り）と計測範囲を整理しています。

<!-- markdownlint-disable MD033 -->
<a id="ヘルプデスクに関連する学習"></a>
<a id="主な実測結果"></a>
<a id="技術担当者向けの実習記録"></a>
<!-- markdownlint-enable MD033 -->

## 社内ヘルプデスクに活かせる経験・学習

| 領域 | 取り組み内容 | 詳細・記録 |
| --- | --- | --- |
| 問い合わせの聞き取り・案内 | 「朝から勤怠のページが開けない」模擬相談で画面表示・他システムへの影響・期限を確認し、9時半の申告を優先して同僚が使えたポータル経路を案内しました（本人原文）。 | [本人返信原文と理由](./docs/practice-status.md#勤怠ページが開けないときの初回受付) ／ [模擬チケット](./docs/helpdesk-intake.md) |
| Windows・共有フォルダ権限 | Windows Server 2019 社内研修で AD / DNS / GPO と共有権限を設定し、グループから外すとアクセスが拒否されることを確認。個人実習でも部署異動後の再サインインによる新部署閲覧・旧部署拒否を確認しました。 | [Windows 社内研修](./docs/skill-sheet.md#windows-server-2019-の社内研修) ／ [部署異動の試験](https://github.com/ns7jp/server/blob/main/docs/evidence/2026-11-10-kvm-ad-client-access-gpo.md#部署異動の検証) ／ [ドライブ配布の確認](https://github.com/ns7jp/server/blob/main/docs/evidence/2026-11-10-kvm-ad-client-access-gpo.md#部署別ドライブ配布と対象化の修正) |
| Web 疎通・監視の確認 | 社内研修で Linux 上の Apache 公開ページを別端末から確認し、Zabbix で監視対象との疎通を確認。個人ラボでも Web 入口（Nginx）の停止・再開を行い、利用者側の画面と監視側の状態を照合する観点を学んでいます。 | [Linux 社内研修](./docs/skill-sheet.md#linux-サーバーの社内研修) ／ [個人実習の復旧記録](./docs/practice-status.md#社内サイトが開けないときの確認) |
| 仕様確認・台帳照合・開発基礎 | 前職の派遣先で自動販売機を仕様書に沿って操作し不具合を報告。公共職業訓練では Python（定型文管理アプリ）や PHP・SQL（掲示板）を制作し、4資格を取得しました。 | [スキルシート](./docs/skill-sheet.md) ／ [前職と志望の接点](./docs/career-bridge.md) ／ [訓練作品（works）](https://github.com/ns7jp/works) |

## 経歴・学びの記録・その他の資料

- **経歴・希望業務**：[職務経歴書](./docs/resume.md) ／ [スキルシート](./docs/skill-sheet.md) ／ [希望する入口業務と今後の展望](./docs/target-roles.md)
- **学習と検証の記録**：[学習の一次記録（つまずきログ）](./LEARNINGS.md) ／ [実習状況と次の確認](./docs/practice-status.md) ／ [代表実績と根拠（原画像付き Linux 3事例）](./docs/evidence/featured-evidence.md)
- **追加の演習・テンプレート**：[一次対応ロールプレイ演習シート](./docs/helpdesk-roleplay-scenarios.md) ／ [補助トラックの実測証跡・独力再現テンプレート](./docs/evidence/README.md)
- **資料一覧**：応募に関係する資料と、インフラ志望時の過去資料を分けた[資料一覧](./docs/README.md)があります。
- **ポートフォリオサイト**：Linux 実習、Ansible 自動化、Python・PHP の訓練作品は[ポートフォリオサイト](https://ns7jp.github.io/)にもまとめています。

<!-- markdownlint-disable-next-line MD033 -->
<a id="3-つの前提ai-の利用を含む"></a>

## AI 支援と確認範囲について

IT の実務経験は未経験で、技術経験は社内研修・公共職業訓練・個人実習によるものです。公開資料や個人ラボでは、手順案内・コード作成・文書整理に AI（Claude / Codex）の支援を受けており、本人が操作・回答した範囲、AI の支援範囲、未実施・未確認の範囲を区別して公開しています。詳細は[AI 支援と資料作成の内訳](./docs/ai-usage.md)および[実習状況と次の確認](./docs/practice-status.md#検証範囲の読み方)をご覧ください。
