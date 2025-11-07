## CI/CD環境設計書（Proxmox上の仮想環境）

### 1. 概要
本設計書は、自宅のProxmox VE環境上に構築するCI/CD環境の設計を目的とする。業務でのCI/CD管理に備え、GiteaとGitea Actionsを用いたCI、Flaskアプリケーションの自動デプロイを行うCD環境を構築・検証する。

### 2. ハードウェア構成
| 項目 | 内容 |
|------|------|
| ホスト機（ミニPC） | CPU: 12コア / メモリ: 16GB / ストレージ: 256GB |
| 仮想化環境 | Proxmox VE |

### 3. 仮想マシン構成
| サーバ | OS | CPU | メモリ | ストレージ | 構成 |
|--------|----|-----|--------|------------|------|
| CIサーバ | AlmaLinux 9.6 | 2コア | 4GB | 40GB | Gitea, Gitea Actions, Docker |
| CDサーバ | AlmaLinux 9.6 | 2コア | 2GB | 20GB | Flask, Gunicorn, nginx |

### 4. ネットワーク構成
- CI/CDサーバは同一LAN内で通信
- CIサーバからCDサーバへはSSH接続を使用
- rsyncによるアプリケーションの転送
- CDサーバはnginxにより外部公開可能（必要に応じて）

### 5. CI/CDワークフロー
1. 開発者がGiteaにコードをpush
2. Gitea Actionsが以下の処理を実行：
   - テストの実行
   - Dockerイメージのビルド
   - SSH + rsyncでCDサーバへアプリケーションを転送
3. CDサーバ側でGunicornを再起動
4. nginxを通じてWebアプリケーションを公開

### 6. 使用技術一覧
- **CIツール**：Gitea, Gitea Actions
- **コンテナ**：Docker
- **Webアプリ**：Flask
- **アプリケーションサーバ**：Gunicorn
- **Webサーバ**：nginx
- **OS**：AlmaLinux 9.6

### 7. 今後の展望
- CI/CDの自動化精度向上
- テストカバレッジの拡充
- Docker Composeによる複数サービスの管理
- GitOps的な運用への発展

---

※構成図やCI/CDフロー図は別途画像として作成予定
