# VSCode拡張機能開発入門

## 目次
1. [VSCode拡張機能の作成方法](#vscode拡張機能の作成方法)
2. [テスト方法](#テスト方法)
3. [公開方法](#公開方法)

---

## VSCode拡張機能の作成方法

### 1. 開発環境の準備

#### 必要なツール
- Node.js (v14以上推奨)
- npm または yarn
- VSCode
- Yeoman (拡張機能のテンプレート生成用)

```bash
# YeomanとVSCode拡張機能ジェネレーターをインストール
npm install -g yo generator-code
```

### 2. プロジェクトの初期化

```bash
# 新しい拡張機能プロジェクトを作成
yo code
```

#### プロジェクト作成時の選択肢
- **拡張機能の種類**: New Extension (TypeScript) を推奨
- **拡張機能の名前**: 任意の名前
- **識別子**: 一意の識別子
- **説明**: 拡張機能の説明
- **初期化Git**: Yes
- **パッケージマネージャー**: npm または yarn

### 3. プロジェクト構造

```
my-extension/
├── .vscode/
│   ├── launch.json     # デバッグ設定
│   └── tasks.json      # ビルドタスク
├── src/
│   └── extension.ts    # メインの拡張機能コード
├── package.json        # 拡張機能の設定
├── tsconfig.json       # TypeScript設定
└── README.md
```

### 4. package.jsonの主要設定

```json
{
  "name": "my-extension",
  "displayName": "My Extension",
  "description": "Extension description",
  "version": "0.0.1",
  "engines": {
    "vscode": "^1.74.0"
  },
  "categories": ["Other"],
  "activationEvents": [
    "onCommand:my-extension.helloWorld"
  ],
  "main": "./out/extension.js",
  "contributes": {
    "commands": [
      {
        "command": "my-extension.helloWorld",
        "title": "Hello World"
      }
    ]
  }
}
```

### 5. 基本的な拡張機能コード

```typescript
// src/extension.ts
import * as vscode from 'vscode';

export function activate(context: vscode.ExtensionContext) {
    console.log('Extension "my-extension" is now active!');

    // コマンドの登録
    let disposable = vscode.commands.registerCommand('my-extension.helloWorld', () => {
        vscode.window.showInformationMessage('Hello World from my-extension!');
    });

    context.subscriptions.push(disposable);
}

export function deactivate() {}
```

### 6. ビルドと実行

```bash
# TypeScriptのコンパイル
npm run compile

# または、watchモードで自動コンパイル
npm run watch
```

---

## テスト方法

### 1. デバッグ実行

#### 方法1: VSCodeのデバッグ機能を使用
1. `F5`キーを押すか、デバッグパネルから「Launch Extension」を選択
2. 新しい「Extension Development Host」ウィンドウが開く
3. このウィンドウで拡張機能をテスト

#### 方法2: コマンドパレットから実行
1. `Ctrl+Shift+P` (Windows/Linux) または `Cmd+Shift+P` (Mac)
2. 登録したコマンド名を入力して実行

### 2. 単体テスト

#### テストフレームワークの設定
```bash
# MochaとChaiをインストール
npm install --save-dev mocha chai @types/mocha @types/chai
```

#### テストファイルの作成
```typescript
// src/test/suite/extension.test.ts
import * as assert from 'assert';
import * as vscode from 'vscode';

suite('Extension Test Suite', () => {
    test('Extension should be present', () => {
        assert.ok(vscode.extensions.getExtension('your-extension-id'));
    });
});
```

#### テスト実行
```bash
npm test
```

### 3. 統合テスト

#### テスト用のVSCodeインスタンス
```json
// .vscode/launch.json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Run Extension",
            "type": "extensionHost",
            "request": "launch",
            "args": [
                "--extensionDevelopmentPath=${workspaceFolder}"
            ],
            "outFiles": [
                "${workspaceFolder}/out/**/*.js"
            ],
            "preLaunchTask": "${workspaceFolder}/npm: watch"
        }
    ]
}
```

### 4. パフォーマンステスト

```typescript
// パフォーマンス測定の例
const startTime = Date.now();
// 処理を実行
const endTime = Date.now();
console.log(`処理時間: ${endTime - startTime}ms`);
```

### 5. エラーハンドリングのテスト

```typescript
try {
    // 拡張機能の処理
} catch (error) {
    console.error('Extension error:', error);
    vscode.window.showErrorMessage('拡張機能でエラーが発生しました');
}
```

---

## 公開方法

### 1. 公開前の準備

#### package.jsonの最終確認
```json
{
  "name": "my-extension",
  "displayName": "My Extension",
  "description": "Extension description",
  "version": "1.0.0",
  "publisher": "your-publisher-name",
  "engines": {
    "vscode": "^1.74.0"
  },
  "categories": ["Other"],
  "keywords": ["keyword1", "keyword2"],
  "repository": {
    "type": "git",
    "url": "https://github.com/your-username/your-extension.git"
  },
  "homepage": "https://github.com/your-username/your-extension#readme",
  "bugs": {
    "url": "https://github.com/your-username/your-extension/issues"
  },
  "license": "MIT"
}
```

#### README.mdの作成
```markdown
# My Extension

## 機能
- 機能1
- 機能2

## インストール方法
1. VSCodeを開く
2. 拡張機能ビューで「My Extension」を検索
3. インストール

## 使用方法
1. コマンドパレットを開く
2. 「Hello World」を実行
```

### 2. アカウントの取得とvsceツールの設定

#### Visual Studio Marketplace アカウントの取得
1. **Visual Studio Marketplace にアクセス**
   - https://marketplace.visualstudio.com/ にアクセス
   - 「Sign in」をクリック

2. **Microsoft アカウントでログイン**
   - Microsoft アカウント（Outlook.com、Hotmail.com など）でログイン
   - アカウントがない場合は「Create one!」で新規作成

3. **Publisher の作成**
   - ログイン後、「Publish extensions」をクリック
   - 「Create publisher」を選択
   - Publisher ID（一意の識別子）を設定
   - Publisher Name（表示名）を設定
   - 利用規約に同意して作成

#### Personal Access Token (PAT) の作成

1. **Azure DevOps にアクセス**
   - https://dev.azure.com/ にアクセス
   - 同じMicrosoft アカウントでログイン

2. **Personal Access Token の作成**
   - 右上のユーザーアイコンをクリック
   - 「Personal access tokens」を選択
   - 「+ New Token」をクリック

3. **Token の設定**
   - **Name**: 任意の名前（例：「VSCode Extension Publishing」）
   - **Organization**: 「All accessible organizations」を選択
   - **Expiration**: 適切な有効期限を設定（推奨：1年）
   - **Scopes**: 「Custom defined」を選択
   - **Marketplace**: 「Manage」にチェック
   - 「Create」をクリック

4. **Token の保存**
   - 生成されたTokenを必ずコピーして安全な場所に保存
   - **重要**: このTokenは二度と表示されません

#### vsceツールのインストールとログイン

```bash
# vsce (Visual Studio Code Extension Manager) をインストール
npm install -g vsce

# ログイン（初回のみ）
vsce login your-publisher-name
```

**ログイン時の入力**:
- **Personal Access Token**: 上記で作成したTokenを入力
- **Publisher ID**: 作成したPublisher IDを入力

**注意**: 
- `your-publisher-name` は上記で作成したPublisher IDに置き換えてください
- PATは機密情報なので、他人と共有しないでください

### 3. パッケージの作成

```bash
# パッケージファイル(.vsix)を作成
vsce package

# 特定のバージョンでパッケージ
vsce package 1.0.0
```

### 4. 公開方法

https://code.visualstudio.com/api/working-with-extensions/publishing-extension

#### 方法1: Visual Studio Marketplace への公開

```bash
# 直接公開
vsce publish

# 特定のバージョンで公開
vsce publish 1.0.0

# プレリリースとして公開
vsce publish --pre-release
```

#### 方法2: 手動インストール用パッケージの配布

```bash
# .vsixファイルを作成
vsce package

# 作成された.vsixファイルを配布
# ユーザーは「拡張機能」→「...」→「VSIXからインストール」でインストール可能
```

##### 手動インストールの詳細手順

**1. .vsixファイルの作成**
```bash
# プロジェクトディレクトリで実行
vsce package

# 出力例: my-extension-1.0.0.vsix
```

**2. ユーザー側でのインストール手順**

**方法A: VSCodeの拡張機能ビューから**
1. VSCodeを開く
2. 左サイドバーの「拡張機能」アイコンをクリック
3. 右上の「...」（その他のアクション）をクリック
4. 「VSIXからインストール...」を選択
5. 作成した`.vsix`ファイルを選択
6. 「インストール」をクリック

**方法B: コマンドラインから**
```bash
# VSCodeのコマンドラインからインストール
code --install-extension my-extension-1.0.0.vsix

# または、VSCode Insider版の場合
code-insiders --install-extension my-extension-1.0.0.vsix
```

**方法C: ドラッグ&ドロップ**
1. `.vsix`ファイルをVSCodeの拡張機能ビューにドラッグ&ドロップ
2. インストール確認ダイアログで「インストール」をクリック

##### 手動インストールのメリット・デメリット

**メリット**:
- Marketplace審査不要で即座に配布可能
- プライベートな配布が可能
- 特定のバージョンを直接配布可能

**デメリット**:
- 自動更新されない
- ユーザーが手動でインストールする必要がある
- 配布方法を自分で管理する必要がある

### 5. 公開後の管理

#### バージョンアップ
```bash
# パッチバージョン (1.0.0 → 1.0.1)
vsce publish patch

# マイナーバージョン (1.0.0 → 1.1.0)
vsce publish minor

# メジャーバージョン (1.0.0 → 2.0.0)
vsce publish major
```

#### 拡張機能の更新
1. コードを修正
2. `package.json`のバージョンを更新
3. `vsce publish`で公開

### 6. 公開時の注意点

#### 必須項目の確認
- [ ] `package.json`の必須フィールドがすべて記入されている
- [ ] アイコン画像が設定されている
- [ ] README.mdが適切に記述されている
- [ ] ライセンスが設定されている

#### セキュリティの考慮
- 機密情報をコードに含めない
- 外部APIを使用する場合は適切な認証を実装
- ユーザーデータの取り扱いに注意

#### パフォーマンスの最適化
- 不要な処理を避ける
- 非同期処理を適切に使用
- メモリリークを防ぐ

---

## まとめ

VSCode拡張機能の開発は以下の3つのステップで進められます：

1. **作成**: Yeomanでテンプレート生成 → コード実装 → ビルド
2. **テスト**: デバッグ実行 → 単体テスト → 統合テスト
3. **公開**: vsceでパッケージ化 → Marketplace公開 → バージョン管理

拡張機能開発は比較的簡単に始められ、VSCodeの豊富なAPIを活用することで強力な機能を実装できます。

## 参考リンク

- [VSCode Extension API Documentation](https://code.visualstudio.com/api)
- [Extension Manifest](https://code.visualstudio.com/api/references/extension-manifest)
- [VSCode Extension Samples](https://github.com/Microsoft/vscode-extension-samples)
- [Visual Studio Marketplace](https://marketplace.visualstudio.com/)

