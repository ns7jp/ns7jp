# 島田則幸（Noriyuki Shimada）

**社内ヘルプデスク・ITサポートの一次対応を志望しています。** 問い合わせの聞き取り、記録、担当者への引き継ぎを通じて、利用者の仕事を支えたいです。

製造・物流を中心に約15年働きました。倉庫ではExcelで出庫数を集計し、商品の配置と補充手順を見直して、自分の作業時間を1日約1時間短縮しました。新人向けに品番入りの地図とチェックリストを作り、IT担当にはハンディ端末で在庫不足を知らせる機能を依頼しました。この機能は改修費用のため先送りになりました。[前職での改善、IT担当への依頼と計測の範囲](./docs/business-improvement/picking-improvement.md)

<!-- markdownlint-disable-next-line MD033 -->
<a id="ヘルプデスクに関連する学習"></a>

## 社内ヘルプデスクに活かせる経験

前職の派遣先では自動販売機を仕様書に沿って操作し、期待した動作と違うときに不具合を報告しました。Windows Server 2019 の社内研修では、共有フォルダーにアクセスできるグループを設定しました。利用者をそのグループから外し、同じ共有先を直接指定するとアクセスが拒否されることを確かめました。[Windows の社内研修](./docs/skill-sheet.md#windows-server-2019-の社内研修) ／ [職務経歴書](./docs/resume.md)

1. **Windowsの個人実習**　AIの案内を受けて操作しました。異動の設定後も旧部署のドライブが画面に残っていたため、同じ利用者でサインインし直しました。新部署の資料を開けることと、旧部署の共有先を直接指定すると拒否されることを両方確かめました。[部署異動の試験](https://github.com/ns7jp/server/blob/main/docs/evidence/2026-11-10-kvm-ad-client-access-gpo.md#部署異動の検証) ／ [共有ドライブが表示されなかったときの確認](https://github.com/ns7jp/server/blob/main/docs/evidence/2026-11-10-kvm-ad-client-access-gpo.md#部署別ドライブ配布と対象化の修正)
2. **一次対応の模擬チケット**　異動先の資料を開けないという架空の相談を、AIの支援でまとめました。本人の画面には「アクセスが拒否されました」と出て、同僚は同じ資料の入ったフォルダを開けます。この違いと会議の時刻を権限担当者に伝え、最後に本人が資料を開けたか確かめる例です。[受付から完了までの記入例](./docs/helpdesk-intake.md)
3. **本人が受付を担当した模擬相談**　「朝から勤怠のページが開けなくて困っています」という一文を受け、まず画面の表示と、ほかの社内システムを開けるかを尋ねました。[社員役とのやり取りと本人の返信](./docs/practice-status.md#勤怠ページが開けないときの初回受付)

<!-- markdownlint-disable-next-line MD033 -->
<a id="主な実測結果"></a>

<!-- markdownlint-disable-next-line MD033 -->
<a id="まず見ていただきたい-3-本"></a>

<!-- markdownlint-disable-next-line MD033 -->
<a id="技術担当者向けの実習記録"></a>

## 経歴・作品・連絡先

公共職業訓練を修了し、ITパスポートを含む4資格を取得しました。[スキルシート](./docs/skill-sheet.md) ／ [応募条件・連絡先](./docs/overview-for-recruiters.md)

社内研修では、Linuxに構築したWebサーバーのページを別端末から開き、Zabbixで監視対象との疎通を確認しました。個人ラボでは、AIの案内でWebの入口を停止・再開し、利用者が通る経路に再び応答が返ることを確かめました。「サイトが開けない」という問い合わせで、利用者の画面と監視側の状態をどう照合するかを学んでいます。[社内研修の操作と確認](./docs/skill-sheet.md#linux-サーバーの社内研修) ／ [個人実習の復旧記録](./docs/practice-status.md#社内サイトが開けないときの確認)

Linuxの実習、Ansibleによる自動化、Python・PHPの訓練作品は[ポートフォリオサイト](https://ns7jp.github.io/)にまとめています。

<!-- markdownlint-disable-next-line MD033 -->
<a id="3-つの前提ai-の利用を含む"></a>

[AIの支援範囲と本人が行ったこと](./docs/ai-usage.md)
