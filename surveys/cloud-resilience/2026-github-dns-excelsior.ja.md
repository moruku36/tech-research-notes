**日本語** | [English](2026-github-dns-excelsior.md)

# GitHubの社内DNSでゾーンの複製と問い合わせの転送を分ける

## 概要

[GitHubの設計報告](https://blog.github.com/engineering/architecture-optimization/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/)（Fabian Aguilar Gomez、2026年12月28日）。旧構成ではUnboundが再帰問い合わせとキャッシュ、NSDが権威応答、背後のPowerDNSがゾーンの原本を担当した。名前解決に失敗すると、どの層や同期処理に原因があるかを切り分けにくかった。新構成のExcelsiorは各ホストにPowerDNS RecursorとAuthoritative Serverを置き、内部ゾーンの問い合わせに手元のデータで答える。対象は社内DNSで、公開DNSのRoute 53とNS1を置き換えたという報告はない。

### 新しいゾーンが引けるまで

1. **データを配る。** Lightning Streamが各ホストの権威データベース（LMDB）の変更をAzure Blob Storage経由で複製する。各ホストがスナップショットを取り込むため、反映には時間差がある。Blobへの接続が一時的に途絶えても、手元にあるレコードには応答できる。その間の更新が届く保証はない。
2. **問い合わせを届ける。** Zone Updaterは権威サーバーのAPIからゾーン一覧を定期取得し、Recursorの転送設定と照合する。追加・削除があれば `forward-zones` を書き換えて再読み込みする。新しいゾーンが権威側に存在しても利用者から引けない場合、この設定の反映が切り分けの手がかりになる。

### 切り替え前の検証

GitHubはdnstapを使って本番の問い合わせを複製し、新構成にも送った。利用者には旧構成の応答だけを返しながら、応答の差、遅延、資源使用量を調べた。運用に取り入れるなら、既存レコードへの応答と新規ゾーンの反映を別々に測ると、更新の遅れを見落としにくい。

## 実務向け6行

1. 問い合わせに必要な依存先と更新時に使う依存先を図に分ける。
2. 旧構成だけが利用者に応答する状態で実際の問い合わせを複製する。
3. 新旧の応答差、遅延、資源使用量を記録する。
4. 各ホストの権威サーバーが新しいゾーンを認識した時刻を記録する。
5. 同じホストのRecursor経由で名前を引けた時刻と照合する。
6. 検証環境で同期を一時停止し、既存レコードの応答と復旧後の更新反映を確認する。

## 出典と確認範囲

2026-12-30 JST追加。[Lightning Stream](https://github.com/PowerDNS/lightningstream)、[SimpleblobのAzure対応](https://github.com/PowerDNS/simpleblob/pull/114)、[Recursorの転送設定](https://doc.powerdns.com/recursor/settings.html#forward-zones)を参照。GitHubでの同期遅延の上限と切り替えの合否基準は未確認。障害試験は独立に実施していない。

[テーマ索引](README.ja.md)
