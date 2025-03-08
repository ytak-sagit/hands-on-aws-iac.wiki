下記でのハンズオン環境構築

- Windows 11 Home 23H2
- WSL2 + Ubuntu v22.04
- devcontainer

参考

- [TypeScriptの開発環境をDev Containersで作る手順まとめ - Qiita](https://qiita.com/nanasi-1/items/98a89296e71e6d2321f5)
- [devcontainerのディスクのパフォーマンス改善 - Qiita](https://qiita.com/devtraenglish/items/1241e12a553772de991c)
  - `mounts` での `node_modules` の設定を参考にした
- [devcontainerの運用ベストプラクティス - Qiita](https://qiita.com/1mono2/items/5bbf91f588ab9d5cd444)

`.devcontainer/devcontainer.json` 全容
```json
{
    "name": "AWS IaC Dev Container",
    "image": "mcr.microsoft.com/vscode/devcontainers/typescript-node:1-22", // NOTE: 構築当時はまだv24は利用できなかった
    "features": {
        "ghcr.io/devcontainers/features/aws-cli:1": {},
        "ghcr.io/devcontainers/features/terraform:1": {},
        "ghcr.io/devcontainers-extra/features/aws-cdk:2": {}
    },
    "workspaceFolder": "/workspace",
    "workspaceMount": "source=${localWorkspaceFolder},target=/workspace,type=bind",
    "mounts": [
      "source=node_modules,target=${containerWorkspaceFolder}/node_modules"
    ],
    "postCreateCommand": "sudo chown node node_modules", // `node` ユーザに所有権限を付与
    "remoteUser": "node",
    "customizations": {
        "vscode": {
            "extensions": [
                "mhutchie.git-graph" // Git Graph
            ]
        }
    }
}
```

開発コンテナ作成後、
- AWS CLI によって SSO 設定
- AWS CDK によってブートストラップ実行
