# スキルシート（SES 形式・要約） — 島田則幸

社内ヘルプデスクの募集業務と照合できるよう、前職での仕事、研修、個人学習の内容をまとめています。[職務経歴書](./resume.md) ／ [実習と技術経験の詳細](./resume-evidence.md)

就業状況の本人確認: 2026-11-05

## 基本情報

| 項目 | 内容 |
| --- | --- |
| 希望職種 | 社内ヘルプデスク・IT サポート（一次対応） |
| 初めに担当したい業務 | 手順書に沿った問い合わせ一次受付、状況の記録、担当者への引き継ぎ、利用者への経過連絡。PC キッティング・IT 事務の補助も希望 |
| 経験を積んで関わりたい業務 | 利用者から聞いた操作の再現とアプリ修正後のテスト、監視通知を受けたときの状況確認と復旧確認 |
| 稼働開始 | 相談（2026/10/07から IT 企業でトライアル就労・社内研修中） |
| 勤務地 | 東京都内通勤可能圏 |
| 雇用形態 | 正社員志望。SES 可 |
| シフト | 24/365 監視業務のシフト勤務（夜勤を含む）に対応可能 |
| 資格 | IT パスポート、Python 3 エンジニア認定基礎・実践、PHP 8 技術者認定初級。基本情報技術者を次に受験予定（2026 年 12 月まで） |
| IT の実務経験 | なし（研修と個人学習のみ） |

## 一次対応に活かしたい経験

| 業務 | 経験の区分 | 内容 |
| --- | --- | --- |
| 利用者向けの手順づくり | 前職で実施 | 製造・物流を中心に約15年。在庫管理・ピッキングでは新人向けの場所マップと作業チェックリストを作成。動線や補充ルールも見直し、自分の作業時間を1日約1時間短縮しました。[業務改善レポート](./business-improvement/picking-improvement.md) |
| 台帳との照合・表計算 | 前職で実施 | 棚の商品と台帳を照合して品番の表記をそろえ、Excel のピボットテーブルで品番別・月別の出庫数を集計しました。貸与端末の現物と資産台帳を管理番号で照合する仕事に活かしたいです。[集計と照合の方法](./business-improvement/picking-improvement.md#33-集計に使ったツール) |
| 貸与端末の引き渡し前確認 | 架空データを使った本人の机上演習 | 管理番号と端末名は一致しましたが、シリアル番号は端末情報と台帳で違っていました。台帳の誤記と端末の取り違えの両方が考えられるため、引き渡しを保留し、実機の番号を再確認して資産管理担当に照会すると回答しました。[端末1台の照合結果と本人の判断](https://github.com/ns7jp/ns7jp.github.io/blob/3eda7d1f4edfe5c4fd6bc24ac3488ac52f3963ea/support-docs/pc-kitting-guide.md#端末1台と資産台帳の照合例) |
| 期待した動作と実際の結果を比べる | 前職で実施 | 自動販売機を仕様書に沿って操作し、不具合を報告しました。問い合わせでも、利用者が試した操作と実際に出た表示を一緒に記録して、担当者に引き継ぎたいです。[前職で担当した動作試験](https://github.com/ns7jp/ns7jp.github.io/blob/main/learning-docs/skills-reference.md#pcit基礎) |
| 問い合わせの聞き取り・案内 | 本人が受付を担当した模擬相談 | 勤怠ページが開けないという相談で、表示されたエラーとほかのシステムの利用状況を尋ねました。同僚が開けた経路と期限を聞き、ポータルからの申告を先に案内しました。[返信原文](./practice-status.md#勤怠ページが開けないときの初回受付) ／ [別件の引き継ぎ票の記入例（AI 支援）](./helpdesk-intake.md) |
| Windows のユーザーと共有フォルダ | 社内研修と個人の VM 実習 | 研修では共有先を UNC パスで開き、利用者をグループから外すとアクセスが拒否されることを確認しました。個人の VM では AI の案内で部署異動を試し、同じ利用者でサインインし直した後、新部署のファイルが読め、旧部署へのアクセスが拒否されることを確かめました。[研修の内容](#windows-server-2019-の社内研修) ／ [個人実習の記録](https://github.com/ns7jp/server/blob/main/docs/evidence/2026-11-10-kvm-ad-client-access-gpo.md#部署異動の検証) |

## 経歴（IT 関連）

研修、個人学習、職業訓練を区別しています。個人学習は **AI の手順案内を受けて本人が手元の VM を操作した記録**で、経験した工程はその工程の合格や独力での遂行能力を意味しません。

| 期間・区分 | 内容 | 経験した工程 |
| --- | --- | --- |
| 2026/10/07〜・トライアル就労先での社内研修 | ネットワーク基礎、Windows のコマンドプロンプト（CMD）、Excel、PHP を学習（11月5日確認）。[研修内容の記録](https://github.com/ns7jp/ns7jp.github.io/blob/aed5f39a70edeeade04b5259159859d2870f1d37/me.html#L190) | 検証環境でのサーバー構築演習 |
| 2026/07/21〜09/15・インフラ研修 | 仮想マシンで Windows Server・Linux サーバーを構築し、利用者アカウントとアクセス権の設定を学習 | サーバー構築、利用者・権限設定の演習 |
| 2026/11/05・個人学習 | KVM の7サービス部分構成で監視・ローカル通知・手動復旧・復旧通知を確認。後続で Grafana 表示・Loki 検索 | 監視・通知・復旧演習 |
| 2026/11/10記録整理・個人学習（実施日時未採録） | KVM 上で AD とクライアント VM の連携、部署別共有・GPO・異動後の切替等を確認 | 構築・アクセス制御の部分試験 |
| 2026/09/01〜08・個人学習 | AD 構築、System State 復元、2台目 DC・複製、FSMO 奪取、WSUS 構築 | 構築・単体試験・障害／復旧演習 |
| 2026/09/04〜15・個人学習 | Ubuntu 初期構築、LVM オンライン拡張、Docker 監視構成、Ansible・Git の練習 | 構築・単体試験・障害／復旧演習 |
| 2025/10〜2026/01・公共職業訓練 | 情報処理（Python エンジニア）コース。作品に、問い合わせの定型文を保存・編集・コピーできる Python アプリがあります。[操作例](https://github.com/ns7jp/works/blob/main/docs/demo-flow.md#定型文管理アプリ) | アプリ制作（公開コード・テストに AI 支援あり） |

AD の復元では翌日 SYSVOL 欠損が判明し、修正手順の実機検証は未完了です。WSUS は総合 **FAIL** で、修正後の通し再試験は未実施です。[結果と確認範囲](./resume-evidence.md)

11月の本人実習は AI の案内に沿った操作で、原画像・生ログはリポジトリ未収録です。外部通知、全構成の受け入れ、長期稼働の実績には数えません。[実習状況と原記録](./practice-status.md)

### Windows Server 2019 の社内研修

Hyper-V 上に Windows Server 2019 を ISO から導入し、社内研修の検証環境で次の演習に取り組みました。IT の実務案件での構築・客先常駐は未経験です。

| 演習 | 設定した内容と確認方法 |
| --- | --- |
| ドメインと名前解決 | 固定 IP を設定し、Active Directory ドメインサービス（AD DS）と DNS で新しいフォレストのドメインコントローラー（DC）を構築しました。DNS で LDAP・Kerberos・グローバルカタログの SRV レコードが自動登録され、Netlogon の再起動後に再登録されることを確認しました。 |
| アカウント・グループ管理 | 組織単位（OU）、ユーザー、グループを作成し、グループのスコープと種類を使い分けました。ユーザーの個別作成には dsadd と New-ADUser、一括登録には CSVDE と LDIFDE を使いました。 |
| ポリシー適用・共有アクセス | グループポリシー（GPO）を OU にリンクし、ログオンスクリプトとフォルダーリダイレクトを設定しました。ローカル、サイト、ドメイン、OU の適用順とリンク順を考慮し、`gpupdate /force` でポリシーを更新し、反映を確認しました。未適用時はコマンドプロンプトからの書き込み結果で権限とパスを切り分けました。共有権限と NTFS 権限を設定し、共有先を UNC パスで開いて、グループから外した場合にアクセスが拒否されることも確かめました。 |
| DC の移行・ドメイン名変更 | 移行元を全体バックアップし、`Move-ADDirectoryServerOperationMasterRole` で追加 DC に FSMO の5役割を移行しました。netdom、repadmin、dcdiag で役割の配置、複製、DC の状態を確認。旧 DC の降格・オブジェクト削除、機能レベルの引き上げ、w32tm による時刻同期の設定も行いました。ドメイン名変更の演習では rendom で名前を変更し、gpfixup で GPO の参照先を修正しました。 |
| DHCP・FTP | AD で DHCP サーバーを承認し、スコープ、リース期間、オプションを設定して検証しました。IIS では基本認証と NTFS 権限を設定した FTP サイトを作り、ポート21で接続を確認しました。 |
| SQL Server | SQL Server 2019 Developer Edition を既定インスタンス・混合認証で構築し、照合順序（Japanese_CI_AS）、tempdb、並列度の上限（4）を設定しました。SSMS と sqlcmd で接続し、テーブル作成、データの登録・読取り、カタログ照会を確認しました。 |
| ログ確認・PowerShell | `Get-WinEvent -FilterHashtable` でイベント ID 1102・4625・4719・4740・4771 を抽出しました。PowerShell 5.1 では Get-Process で対象プロセスの起動状態を調べ、停止しているときに起動し直すスクリプトを作成しました。 |
| 端末管理（MECM） | 前提となる ADK、IIS、.NET 3.5、WSUS を整備し、SQL Server 2022 を指定の照合順序（SQL_Latin1_General_CP1_CI_AS）で構築して、Microsoft Endpoint Configuration Manager のプライマリサイトを導入しました。 |
| Azure へのテスト移行 | Azure Portal で東日本リージョンに VM（Standard_D2s_v3）を作成し、ネットワークセキュリティグループ（NSG）を設定しました。Azure Migrate でテスト移行を実施しました。 |

### Linux サーバーの社内研修

2026年7月以降に受けた社内研修でのハンズオンです。設定の確認には、サーバー側の出力、監視画面、別端末でのページ表示を使いました。顧客環境でのサーバー構築は未経験です。

| 演習 | 自分で行った操作と確認 |
| --- | --- |
| 仮想マシンとネットワーク | Hyper-V の外部仮想スイッチを物理 NIC に割り当て、第1世代の VM（メモリ 4096 MB、2 vCPU、ディスク 127 GiB）に CentOS Stream 8 を新規導入しました。nmtui と nmcli で IPv4 アドレスを固定し、接続の自動開始が有効であることを確認しました。 |
| OS の初期設定と Web | 演習環境では教材の指定に沿って firewalld の停止・無効化と SELinux の無効化を行い、各状態を確認しました。タイムゾーンと chrony の参照 NTP サーバーを設定しました。Apache httpd 2.4 の導入後、別端末のブラウザーから HTTP（80番）でページが表示されることを確認しました。 |
| Zabbix による監視 | 設定ファイルの変更前に日付を付けてコピーを保存しました。Zabbix 6.4 と MySQL 8.0 を組み合わせ、PHP を 7.4 系に切り替えて utf8mb4 のスキーマを取り込みました。Agent 2 と監視テンプレートを設定し、ダッシュボードで対象ホストとの疎通を確認しました。 |
| httpd の死活監視 | シェルスクリプト（`kanshi.sh`）で httpd のプロセス数を判定し、結果をファイルに書き出しました。cron で10分ごとに実行するよう設定しました。 |
| Ansible による構成管理 | CentOS Stream 8 で Ansible 2.9.27、Stream 9 で Ansible 7.7.0（ansible-core 2.14）を使用しました。公開鍵で接続し、Ansible の ping が `pong` を返すことを確認。Playbook で nginx の導入と自動起動を設定し、実行結果の `changed` と nginx の既定ページの表示を確認しました。 |

## 主要技術

| 区分 | OS・主要技術 | 経験範囲 |
| --- | --- | --- |
| インフラ研修 | Windows Server 2022、Linux、Hyper-V、AD、DHCP、SSH、Apache、Zabbix、Ansible、Docker | 2026/7〜9 の研修で使用 |
| Windows Server 2019 社内研修 | AD DS、DNS、GPO、NTFS、DHCP、IIS、SQL Server、PowerShell、MECM、Azure Migrate | [共有先の実効権限、DC の移行、各サービスの構築・検証](#windows-server-2019-の社内研修) |
| Windows 個人学習 | Windows Server 2022、AD DS、DNS、GPO、WSUS、Windows Server バックアップ、PowerShell | 9月の構築・試験・復旧演習と、11月整理のクライアント連携・アクセス制御で使用 |
| Linux 基本設定 | Ubuntu 24.04、AlmaLinux 9、OpenSSH、UFW、LVM、systemd-timesyncd、chrony | 固定 IP・SSH 鍵認証・時刻同期・自動更新等。chrony は Ansible で適用 |
| コンテナ・監視 | Docker Compose、Nginx、Prometheus、Grafana、Loki、Alertmanager | 個人ラボの部分構成で数値とログを確認。AI の案内でアプリを停止し、同じ VM 内で障害通知を受け取り、手動復旧後に復旧通知を確認しました。[server-monitor の構成と試験結果](./resume-evidence.md#個人プロジェクト-server-monitor) |
| 構成管理・版管理 | Ansible、Git | 基礎設定の適用・変更予測と、Git のブランチ・履歴・競合を練習。個人の Ubuntu VM で AI が示した Ansible の手順を実行し、同じ状態での再実行は変更0件、手動で変えたファイルは再実行で元の内容に戻ることを確認。[ファイル管理を自動化した実習](https://github.com/ns7jp/server/blob/main/docs/evidence/2026-09-08-lab-base01-ansible-intro-practice.md) |
| 職業訓練・学習作品 | Python、Flask、PHP、MySQL、HTML / CSS / JavaScript | 2025/10〜2026/01 の職業訓練で使用。Python の定型文管理アプリでは、保存した日本語の文面を UTF-8 と CP932 のファイルから読み込むテスト例を公開。作品のコード・テストの作成と修正に AI の支援を利用。[文字コード別の単体テスト](https://github.com/ns7jp/works/blob/main/tests/test_teikei_kanri.py) |

- 設計書・手順書・試験仕様書は AI 支援で作成した学習用の文書です。設計工程の実務経験には数えていません。
- **独力再現・説明は未確認**です。[AI 支援の範囲](./resume.md#4-b-ポートフォリオにおける-ai-支援の範囲)と[技術ごとの実施・未確認範囲](./resume-evidence.md#技術ごとの経験範囲)を公開しています。
- 仮想環境での実習日時・環境・判定は、[サーバー実習の検証記録](https://github.com/ns7jp/server/blob/main/docs/evidence/README.md)にあります。
