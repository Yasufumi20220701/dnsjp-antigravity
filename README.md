<img src="assets/icon.png" width="72" height="72" alt="DNSJP">

# DNSJP for Google Antigravity

管理するドメインのメール認証、TLS 証明書の期限、メール移転後の受信先を会話から確認できます。DNSJP にログインし、連携するドメインを選びます。API キーの入力やローカルサーバーの起動は不要です。

Check email authentication, TLS certificate expiry and mail routing for domains you manage. Sign in to DNSJP and choose the domains to share. The plugin uses a remote MCP server with OAuth and dynamic client registration.

## 初回の接続

1. [DNSJP の一般会員](https://dnsjp.jp/signup?intent=api&plan=free)としてメール認証を済ませます。管理者アカウントは接続に使えません。
2. このリポジトリをダウンロードして展開し、`plugin.json` があるフォルダーで `agy plugin validate --strict .` を実行します。検査後に `agy plugin install .` で追加します。別の DNSJP 接続がある場合は二重に登録しないでください。
3. Antigravity CLI で `/mcp` を開き、`dnsjp_remote` の Authenticate を選びます。アプリの場合は Customizations → Installed → MCP Servers から認証を開始します。
4. ブラウザーで接続先が `https://dnsjp.jp` であることを確認してログインします。接続先と共有される情報を読み、自分が管理するドメインだけを許可します。サブドメインも個別に指定します。
5. 認証コードの入力を求められた場合は、認証を開始した Antigravity の所定の欄にだけ入力します。会話やファイルには貼らないでください。

## 最初の確認

「DNSJP で架空のメール認証診断を見せて。実照会はしないで」と依頼します。架空の診断例と月間利用量の試算では実際のドメインを照会しません。試算は月間上限との比較です。利用中の残り枠は実照会時に確認できます。

実際の照会では、許可したドメイン名を添えて依頼してください。

| 目的 | 依頼の例 |
|---|---|
| メール認証 | SPF、DKIM 候補、DMARC を調べて、判断できない項目を分けて |
| 証明書 | TLS 証明書の有効期限と残り日数を教えて |
| メール移転 | 指定した移転先の受信ホストが公開 MX に含まれるか確認して |
| 運用レポート | 直近7日間の DNS 変更と証明書の警告、診断点数の推移、DMARC の集計をドメイン別にまとめて |

運用レポートは Starter、Pro、Enterprise で利用でき、1回の依頼で最大5ドメインを指定できます。記録がない期間は正常と判断できません。個別メールの到達、署名の有無、証明書の自動更新の成否は別途確認してください。

## 利用枠と情報の共有

接続先は `https://dnsjp.jp/mcp` です。DNSJP に対象名と確認内容が送られ、照会や診断結果が記録されることがあります。会話サービスには入力内容と結果の要約、利用枠などの情報が渡ります。実照会は1項目・1ドメインにつき1回の API 枠を使います。共有できる情報だけを入力してください。

DNS の書き換え、監視設定の変更、購入や契約変更はできません。連携をやめるときは [DNSJP の接続管理](https://dnsjp.jp/dashboard/connections)で該当する許可を解除し、Antigravity の `/plugin` で DNSJP を無効にします。すでに会話サービスへ渡したデータはそのサービスで管理してください。

[接続案内](https://dnsjp.jp/api.html#remote-mcp) ・ [利用規約](https://dnsjp.jp/terms.html#remote-mcp) ・ [プライバシーポリシー](https://dnsjp.jp/privacy.html#remote-mcp) ・ [お問い合わせ](https://dnsjp.jp/contact.html)

提供者　井上康文
