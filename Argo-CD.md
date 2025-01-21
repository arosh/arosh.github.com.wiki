![スクリーンショット 2024-09-26 140101](https://github.com/user-attachments/assets/14135636-1dfe-4faa-b9f2-37a546ca1204)

### [PRUNE](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/#no-prune-resources)

リポジトリから無くなったリソースを消す

### [APPLY ONLY](https://github.com/argoproj/argo-cd/discussions/5387)

pre/post sync hooks は実行せず、単に kubectl apply だけする。

### [SKIP SCHEMA VALIDATION](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/#disable-kubectl-validation)

一部のオブジェクトは `kubectl apply --validate=false` する必要がある。そういうオブジェクトを同期したいときに有効にする。

### [PRUNE LAST](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/#prune-last)

リソースの削除は最後に実行する。デフォルトでは指定された sync wave の中で削除する。

### [APPLY OUT OF SYNC ONLY](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/#selective-sync)

ouf-of-sync なリソースだけ sync する。デフォルトでは全オブジェクトを apply する。

### [RESPECT IGNORE DIFFERENCE](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/#respect-ignore-difference-configs)

デフォルトでは application が synced かどうかの判定のみに `.spec.ignoreDifferences` が使われ、実際に apply する際 (sync stage) にはマニフェストに書かれた通りのリソースを client-side apply で 3-way-merge する。

このオプションが有効なときは sync stage の 3-way-merge でも `.spec.ignoreDifferences` が考慮されるようになる。

### [SERVER SIDE APPLY](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/#server-side-apply)

デフォルトでは client-side apply である。

### [REPLACE](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/#replace-resource-instead-of-applying-changes)

`kubectl apply` の代わりに `kubectl create` or `kubectl replace` を使う。`kubectl.kubernetes.io/last-applied-configuration` が長すぎるときなどに有効

## その他関連情報

* https://ca-srg.dev/28baefb78f0f44169b1879555dc81dbd
