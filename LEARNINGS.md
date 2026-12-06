# 学習の一次記録（つまずきログ）

> **本ドキュメントの位置付け**
>
> これは清書された設計書ではなく、**実際に手を動かして詰まった一次記録**です。
> 未経験からの信頼性は、整った設計書よりも「何が壊れて、どう直したか」という**生の学習過程**で証明されます。
> 各エントリは自分の言葉で、事実だけを短く書きます（盛らない・推測は推測と明記する）。

最終更新: 2026-09-27

---

## このログの位置付け

- 対象は server-monitor の構築・運用、および資格学習で**実際にハマったこと**。
- 「うまくいった成功談」より、**つまずきと、その後どうしたか**を優先して書く。
- 採録した証跡（スクショ・ログ）があればリンクする。
- 設計書の量ではなく、このログと[証跡](./archive/evidence-capture-checklist.md)を増やすことを現在の最優先にしています。トライアル就業中のつまずきも、機密・顧客情報に触れない範囲で随時追記します。

---

## 書き方のルール

1. 1 つの出来事につき 1 エントリ。見出しは `### YYYY-MM 何が起きたか`。
2. **症状 → 原因 → 対処 → 学び**の 4 点を必ず書く。
3. 環境（OS / バージョン）と日付を明記する。
4. 想定・未確認の部分は「（未確認）」と書き、事実と分ける。
5. 関連する設計書・証跡へリンクする。

---

## エントリ

### 2026-03 Promtail EOL から Grafana Alloy への移行

- **環境**: ローカル Linux + Docker Compose、ログ集約に Promtail を使用。
- **症状**: ログ収集コンポーネントとして設計していた Promtail が **2026-03-02 に EOL** を迎えることが分かった。設計書・構成図・ADR は Promtail 前提で書いてあった。
- **原因**: Promtail の開発終了に伴い、Grafana 公式の収集エージェントが **Grafana Alloy** に一本化された。採用を決めた時点で、保守状況と EOL 予定を確認していなかった。
- **対処**: ログ収集を Promtail から **Alloy へ移行**し、構成と設計書（[01 ログ集約](./archive/server-monitor-improvements/01-loki-log-aggregation.md)）・[ADR-0003](./archive/adr/0003-loki-for-logs.md)・[アーキテクチャ図](./archive/architecture-diagram.md) を更新した。
- **学び**: ソフトウェアの採用判断では、機能だけでなく**保守状況・EOL 予定を設計段階で確認する**こと。また、構成図・設計書・ADR の 3 か所に同じ前提が散らばっていたため修正の追跡が大変だった。以後、ADR に「見直しトリガー（EOL・メジャーバージョンアップ）」をあらかじめ書く運用にしている。
- **関連**: [ADR-0003 Loki 採用](./archive/adr/0003-loki-for-logs.md) / [アーキテクチャ図](./archive/architecture-diagram.md)

### 2026-08 UFW の allow と limit が同じ port を奪い合い、冪等性が壊れていた

- **環境**: GitHub Actions（`ubuntu-latest`）上の Molecule + docker driver。対象は `ansible/roles/common`。コンテナイメージは `geerlingguy/docker-ubuntu2204-ansible:latest`（Ubuntu 22.04）。
- **症状**: `molecule test` の `converge` は成功するのに、直後の `idempotence`（2 回目の適用で `changed=0` になることの確認）が必ず失敗した。報告されたのは次の 2 タスクだけだった。

    ```text
    ERROR Idempotence test failed because of the following tasks:
    *  => common : Allow configured TCP ports through UFW
    *  => common : Rate-limit SSH on port 22
    ```

- **原因**: 既定値 `common_ufw_allowed_tcp_ports` が `[22]` だったため、上記 2 タスクが**どちらも port 22 を対象にしていた**。ufw では同一 port への `allow` と `limit` は別々のルールにならず、**後から適用したほうが前を置き換える**。そのため実行のたびに `allow → limit → allow …` と交互に書き換わり、両タスクが永久に `changed` を返し続けていた。同じ play の `Configure UFW default incoming policy` は冪等と判定されていたため、**ufw モジュール自体は正常で、ロールが矛盾する 2 つのルールを同じ port へ適用していた**ことが原因だと切り分けられた。
- **対処**: `common_ufw_limit_ssh`（既定 `true`）と `common_ufw_ssh_port`（既定 `22`）を追加し、**rate limit の対象 port を allow のループから `difference` で除外**した。「SSH は allow ではなく limit で開放する」という設計意図はそのまま維持している。あわせて `map('int')` で型を正規化した（従来は許可一覧に文字列 `'22'` が入っていると `22 in ...` が偽になり、limit が適用されない不整合があった）。振り分けは 6 パターンで実測して確認した。
- **学び**: 文法が正しく、個々のタスクとして妥当であっても、それだけで設定が意図どおりに働いているとは言えない。今回は `ansible-lint` も `--syntax-check` も通過していたのに、**2 回適用して初めて矛盾が現れた**。しかも実害は「毎回 `changed` になる」ことにとどまらず、SSH の総当たり抑止が意図した状態で維持されないという、セキュリティ上の問題でもあった。**「設定の見た目」と「実際の状態」が一致していることを、どう担保するかを考える必要がある**と思う。今回それを捉えられたのは冪等性の確認だったが、静的検査だけでは届かない範囲があるという前提で検証手段を選ぶこと。
- **証跡**: [Molecule フル実行記録 2026-08-17](https://github.com/ns7jp/server/blob/main/docs/evidence/2026-08-17-molecule.md) ／ [修正 PR #53](https://github.com/ns7jp/server/pull/53)
- **関連**: [02 Ansible 構成管理](./archive/server-monitor-improvements/02-ansible-automation.md) / [証跡採録チェックリスト](./archive/evidence-capture-checklist.md)

### 2026-08 「コンテナだから動かせない」という自分の診断が誤りだった

- **環境**: 同上（GitHub Actions 上の Molecule + docker driver、4 ロール）。
- **症状**: `common` ロールで chrony の起動が `Service is in unknown state` で失敗した。同じ症状は `docker` ロールの docker daemon 起動でも出ていた。さらに後の `verify` 段階では `timedatectl` が次のエラーで失敗した。

    ```text
    System has not been booted with systemd as init system (PID 1). Can't operate.
    Failed to connect to bus: Host is down
    ```

- **原因**: 当初、chrony の失敗を「**コンテナはホストの時計を共有するので、中で NTP デーモンを動かせない**」と判断し、変数で無効化した。しかしこれは誤りで、実際の原因は **systemd が PID 1 として起動していなかった**ことだった。molecule-plugins の docker driver は `override_command` が既定 `true` で、指定しない限り `bash -c "while true; do sleep 10000; done"` をイメージの `CMD` に上書きする。4 つの scenario はいずれも `privileged: true`・`cgroupns_mode: host`・`/sys/fs/cgroup` のマウントという **systemd 稼働の前提を全部揃えていたのに、`command` だけ指定していなかった**ため、その準備がすべて無効化されていた。
- **対処**: 全 scenario に `command: /lib/systemd/systemd` を追加した。あわせて、誤診に基づいて入れた `common_manage_services: false` の上書きを**取り消し**、chrony 起動と sshd 再起動を実際に検証する構成へ戻した。`docker_manage_service` のほうは、daemon 起動に入れ子のコンテナランタイム（storage driver / iptables）が必要で systemd だけでは足りないため据え置き、理由づけを正確な内容へ書き直した。
- **学び**: 「環境の制約だ」と結論づけるのは、**同時に調査を打ち切る判断でもある**。今回はその判断が早すぎて、実際には `command` の指定漏れだった原因を、さらに 2 回の実行を挟むまで見落とした。打ち切っている間は、別々に見えた 3 件が 1 つの原因に由来していることにも気づけなかった。**どこまで確かめてからその判断をしてよいかが重要だ**と思う。「できない」と判断する前に、できるための前提条件が本当に揃っているかを確認すること。今回は `privileged` も cgroup も揃えておきながら、systemd を起動する指定だけが抜けていた。
- **証跡**: [Molecule フル実行記録 2026-08-17](https://github.com/ns7jp/server/blob/main/docs/evidence/2026-08-17-molecule.md) ／ [誤診した PR #52](https://github.com/ns7jp/server/pull/52) ／ [訂正した PR #54](https://github.com/ns7jp/server/pull/54)
- **関連**: [02 Ansible 構成管理](./archive/server-monitor-improvements/02-ansible-automation.md)

### 2026-08 D-1 演習: `docker kill` が `restart: unless-stopped` を無効化していた

- **環境**: ローカル Linux（WSL2 Ubuntu 24.04）+ Docker Compose。対象は `app` コンテナ（`restart: unless-stopped` 設定済み）。
- **症状**: D-1（プロセスダウン→自動復旧演習）で `docker compose kill -s KILL app` を実行すると、コンテナは確かに落ちる（`exit=137`）が、8 分以上待っても `RestartCount` が増えず、`/healthz` も復活しなかった。
- **原因**: `docker compose kill` / `docker kill` は Docker Engine の kill API を経由するため、デーモン内部で「手動で止められた」と記録され、`restart: unless-stopped` による自動復旧が無効化される（Docker の仕様）。回避策として、コンテナ内部から `docker exec <container> kill -9 1` を試したが、これは別の理由でさらに失敗した。PID 名前空間の内側から init（PID 1）へ、ハンドラを設定していないシグナルを送っても、カーネルが黙って破棄するため、そもそも届かない。
- **対処**: 両方を避けるため、コンテナのホスト側 PID（`docker inspect -f '{{.State.Pid}}'`）に対して直接 `kill -9` する方式に変更した（[PR #56](https://github.com/ns7jp/server/pull/56)）。実機で `RestartCount` が `0 → 1` に増え、RTO 13 秒で正しく自動復旧することを確認した。
- **学び**: `docker compose kill` はコンテナを確かに落とせるので、演習としては「壊せている」ように見えた。しかし Docker 内部では、Engine の API を経由した停止は `unless-stopped` から見て「意図的に止められた」ものとして扱われ、本物の障害とは区別されている。この違いは exit code や `docker compose ps` の見た目だけでは分からず、`RestartCount` が実際に増えるかまで確認して初めて気づけた。**演習・テストの「壊し方」が、本番で実際に起こりうる壊れ方と一致しているかを、どう確認すべきか**を学んだ。壊し方を1つ試して失敗を確認しただけで終わらせず（`docker exec` 経由の代替案も、別の理由でもう一度失敗している）、意図した復旧が実際に起きるところまで検証して、ようやく演習として成立した。
- **証跡**: [D-1 演習記録 2026-08-19](https://github.com/ns7jp/server/blob/main/docs/drills/logs/2026-08-19-D-1.md) ／ [修正 PR #56](https://github.com/ns7jp/server/pull/56)
- **関連**: [D-1 プロセスダウン演習](https://github.com/ns7jp/server/blob/main/docs/drills/D-1-process-down.md)

### 2026-08 「Docker がおかしい」と疑って調べたら、直したコードが反映されていなかった

- **環境**: 同上（D-1 演習、`main` ブランチでの実行）。
- **症状**: 上記の修正（PR #56）をマージした後、スクリプトを実行してもまったく同じ症状（自動復旧しない）が再現した。一方、同じ内容を手動でコマンド 1 行ずつ打つと 4 回連続で成功する。「同じ操作のはずなのに、スクリプト経由だけ必ず失敗する」という矛盾した結果になり、`docker events` でデーモンの挙動まで確認する調査に進んだ。
- **原因**: 手元の `main` ブランチが、修正をマージする前の内容のままだった。`git checkout main` はしていたが、その後 `git fetch` をしていなかったため、ローカルが持つ `origin/main` の参照自体が古く、`git status` が表示する「up to date with origin/main」が、その古い基準と比較した結果に過ぎなかった。
- **対処**: `git fetch origin main && git merge --ff-only origin/main` でブランチを取り直し、スクリプトの中身を直接見て修正が反映されていることを確認してから、再実行した。
- **学び**: 低レイヤーの調査（`docker events`、カーネルの PID 名前空間の挙動）にまで踏み込んだのに、実際の原因は `git fetch` を忘れていたという、調査を始める前に数秒で確認できたはずのことだった。`git status` が出す「up to date with origin/main」という表示を、生きた最新情報だと思い込んでいたのも一因である。**「もっと安く確認できることはないか」と立ち止まる機会**があったはずで、低レイヤーの調査に進む前に「今動いているコードは本当に直したコードか」を確認していれば、この回り道は避けられた。原因不明の・再現しない不具合に当たったときほど、まず自分の手元の前提（コード・設定・バージョン）を疑う順番を先に置く。
- **証跡**: [D-1 演習記録 2026-08-19](https://github.com/ns7jp/server/blob/main/docs/drills/logs/2026-08-19-D-1.md)（「ここまでの経緯」の表に記載）
- **関連**: 上記エントリ

### 2026-08 Hyper-V で AD DS を構築した際、クライアントがドメインを見つけられなかった

- **環境**: 社内 PC、Hyper-V、Windows Server 2022（評価版、AD DS）、クライアント側は AlmaLinux 9.7。トライアル就業先での研修中。
- **症状**: AD DS のセットアップ自体は完了したが、クライアント VM からドメインへ参加しようとすると「ドメインが見つかりません」というエラーが出た。
- **原因**: クライアント VM のネットワークアダプタが Hyper-V の NAT 設定のままで、DNS サーバーとして外部（ルーター）を向いていた。AD のドメインコントローラを DNS として参照する設定になっていなかった。
- **対処**: Hyper-V のネットワークを NAT からホストオンリー / 内部ネットワークに変更し、クライアント側の DNS 設定をドメインコントローラの IP へ手動で向けた。あわせて、ドメイン参加手順を再現できるよう、ネットワーク設定 → DNS 設定 → ドメイン参加の順序をチェックリスト化した。
- **学び**: AD ドメイン参加は「ドメインコントローラが動いていること」だけでなく「クライアントがその DC を DNS として見ていること」が前提条件だと分かった。Linux での `dig` による DNS 切り分けと同じ考え方が、Windows 側でも通用した。
- **関連**: [職務経歴書](./docs/resume.md)（同じ記録の要約）

### 2026-09 PASS・失敗件数・終了コードは、それぞれ確認している範囲が違った

- **環境**: 手元の Hyper-V 上の Ubuntu Server 24.04 VM（lab-base01）。
- **症状**:
  1. アプリの自動再起動を確認するD-1演習で、スクリプトは `recover_seconds 2`・`verdict PASS`・終了コード0を返した。
     しかし、その直後のDockerの健康状態は、まだ`starting`だった。
  2. Ansibleの演習では、途中で`FAILED`が表示されたのに、最終結果は`failed=0`・`rescued=1`・終了コード0になった。
  3. ログの照合では、ファイルを開けない場合も、内容のハッシュが一致しない場合も、終了コードは1だった。
- **原因**:
  1. 当時のD-1スクリプトは、主に`curl -f`による通信確認で復旧を判断しており、Dockerが`healthy`になることは合格条件に含めていなかった。
  2. Ansibleでは、途中の失敗に対する`rescue`の処理が成功したため、最終結果が成功扱いになった。
     `failed=0`は「途中で失敗が一度もなかった」という意味ではなかった。
  3. 終了コード1は検査の失敗を示すもので、ファイル欠落と内容不一致を区別する番号ではなかった。
- **対処**:
  D-1では、後続の確認でDockerの`healthy`とHTTP 200を確認した。
  Ansibleでは`rescued`の件数、ログ照合ではエラーメッセージを確認した。
  別名へ退避したログは元の名前に戻し、照合に成功することを確認した。
- **その後のコード修正**:
  9月14日に、D-1の合格条件へ、厳密なHTTP 200の確認と、同じコンテナが稼働し、再起動回数が増えたことの確認を追加した。
  Dockerの`healthy`になるまで待つ条件は含まれていない。
- **学び**:
  成功や失敗の表示を読むときは、その表示が何を確認した結果なのかを確かめる必要がある。
  今後は、最後の集計だけで判断せず、途中のメッセージと実際の状態も確認する。
- **証跡**: [d1](https://github.com/ns7jp/server/blob/main/docs/evidence/2026-09-08-lab-base01-d1-practice.md) ／ [block](https://github.com/ns7jp/server/blob/main/docs/evidence/practice/2026-09-14-lab-base01-block-practice.md) ／ [missing-log](https://github.com/ns7jp/server/blob/main/docs/evidence/practice/2026-09-15-lab-base01-missing-log-practice.md)

### 2026-09 appがhealthyでも、入口のnginxを止めるとアクセスできなかった

- **環境**:
  手元のUbuntu Server VM上で、Docker Composeを使用。
  nginxがアクセスを受け取り、appへ転送する2コンテナ構成。
- **症状**:
  nginxを計画停止すると、appは`healthy`のままだったが、VM上の`curl`から`127.0.0.1:8080`へアクセスできなくなった。
  curlの終了コードは7で、HTTPコードの表示は000だった。
- **原因**:
  アクセス経路は「VM上のcurl → nginx → app」だった。
  nginxを停止したため、appが正常でも要求を届けられなくなった。
　appの健康チェックはapp自身へのアクセスで行われ、nginxを通らない。そのため、appの`healthy`と、nginx経由のアクセス失敗が同時に起きた。
- **対処**:
  `docker compose start nginx`で、停止したnginxを再開した。
  その後、同じ入口から`/healthz`へアクセスし、HTTP 200が返ることを確認した。
  ポート公開の設定を新しく追加したわけではない。
- **学び**:
  appの`healthy`だけでは、利用者が使う経路全体の正常性は判断できない。
  今後は、各コンテナの状態に加えて、利用者がアクセスする入口から応答を確認する。
- **証跡**: [compose](https://github.com/ns7jp/server/blob/main/docs/evidence/2026-09-08-lab-base01-compose-practice.md)

### 2026-09 changedの数字だけでは、変更の予測と実際の適用を区別できなかった

- **環境**: 手元のUbuntu Server VM上で、Ansibleによるファイル変更の演習を実施。
- **症状**:
  適用後の確認では`--check --diff`を使う案内だったが、実際には`--diff`だけを付けた通常実行をしていた。
  ファイルがすでに指定どおりだったため、結果は`changed=0`になった。
　別の演習では、app.confの実際の値が9999、Ansibleで指定した値が8091という状態で`--check --diff`を実行した。
  `changed=1`と変更予定の差分が表示されたが、実ファイルの値は9999のままだった。
- **原因**:
  `--diff`は変更前後の差を表示する指定であり、予測モードにする指定ではなかった。
  変更を予測するには`--check`が必要だった。
　また、`changed=1`は、予測モードでは「変更が必要」という報告になり、通常実行では「変更した」という報告になるため、数字だけでは実行内容を区別できなかった。
- **対処**:
  設定ずれの演習では、予測後に実ファイルを確認し、値が9999のままであることを確かめた。
  その後、通常実行で8091へ変更した。
  同じ指定で再実行すると`changed=0`になった。
- **残っている課題**: 実行モードを取り違えないための再発防止策は未対応。
- **学び**:
  `changed=0`でも、予測モードで実行したとは限らない。
  通常実行でも、変更する必要がなければ0になる。
  今後は、実行前に`--check`の有無を確認し、実行後は集計だけでなく対象ファイルの中身も確認する。
- **証跡**: [check-diff](https://github.com/ns7jp/server/blob/main/docs/evidence/practice/2026-09-09-lab-base01-check-diff-practice.md) ／ [cycle-review](https://github.com/ns7jp/server/blob/main/docs/evidence/practice/2026-09-15-lab-base01-cycle-review-practice.md) ／ [drift](https://github.com/ns7jp/server/blob/main/docs/evidence/practice/2026-09-14-lab-base01-drift-practice.md)

---

## このログの編集ルール（2026-08-25）

**このファイルは私のみが編集します**（AI が関わったエントリと編集の内訳は、[職務経歴書 §4-b](./docs/resume.md#learningsmd-について)にあります）。
設計書は AI 支援で量産できますが、「自分が詰まった経験」は私にしか書けません。
ポートフォリオ全体の中で、最も埋めやすく、最も差がつく空白です。

書く題材の候補と、未記入のものは非公開の運営記録の
「LEARNINGS.md 記入待ちリスト」に置いています。このファイルには、
**書き終えたものだけ**を載せます。

### テンプレート

```markdown
### YYYY-MM タイトル

- **環境**:
- **症状**:
- **原因**:
- **対処**:
- **学び**:
- **証跡**:
```

---

## 関連ドキュメント

- [証跡採録チェックリスト](./archive/evidence-capture-checklist.md)
- [改善設計の実装対応表](./archive/server-monitor-improvements/README.md)
- [ADR 一覧](./archive/adr/README.md)
