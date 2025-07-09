# 開発者ガイド

Docusaurus Editorの開発・拡張・コントリビューションに関するガイドです。

## 開発環境のセットアップ

### 前提条件

- **Node.js**: v18.0.0 以上
- **npm**: v8.0.0 以上
- **Git**: v2.20.0 以上
- **VS Code**: v1.80.0 以上

### プロジェクトのクローン

```bash
# リポジトリのクローン
git clone https://github.com/your-username/docusaurus-editor.git
cd docusaurus-editor

# 依存関係のインストール
npm install

# 開発用ビルド
npm run watch
```

### 開発用VS Codeの起動

```bash
# 拡張機能ホストでの起動
code --extensionDevelopmentPath=. --disable-extensions
```

## プロジェクト構造

```
src/
├── extension.ts           # メインエントリーポイント
├── treeView.ts           # TreeViewの実装
├── dragAndDrop.ts        # ドラッグ&ドロップ機能
├── gitHandler.ts         # Git操作
├── newFileHandler.ts     # ファイル作成
├── previewProvider.ts    # プレビュー機能
├── categoryHandler.ts    # カテゴリ管理
├── completionProvider.ts # コード補完
├── visualEditor.ts       # ビジュアルエディタ
├── markdownTemplates.ts  # テンプレート管理
└── test/                 # テストファイル
    ├── extension.test.ts
    └── categoryHandler.test.ts

resources/                # リソースファイル
├── docusaurus-icon.svg
└── icon.svg

scripts/                  # ビルドスクリプト
└── update-changelog.js

package.json              # パッケージ設定
tsconfig.json            # TypeScript設定
webpack.config.js        # Webpack設定
```

## 開発ワークフロー

### 1. 機能開発

```bash
# 機能ブランチの作成
git checkout -b feature/new-feature

# 開発
# ... コード編集 ...

# テスト実行
npm test

# ビルド確認
npm run compile
```

### 2. テスト

```bash
# ユニットテスト
npm run test

# 統合テスト
npm run test:integration

# カバレッジ
npm run test:coverage
```

### 3. コードの品質確認

```bash
# ESLint
npm run lint

# 自動修正
npm run lint:fix

# TypeScript型チェック
npm run type-check
```

## アーキテクチャ

### 主要コンポーネント

```typescript
// extension.ts - メインエントリーポイント
export function activate(context: vscode.ExtensionContext) {
  // TreeView の初期化
  const treeProvider = new DocusaurusTreeProvider();
  const treeView = vscode.window.createTreeView('docusaurusEditor', {
    treeDataProvider: treeProvider,
    dragAndDropController: new DragAndDropController()
  });

  // コマンドの登録
  registerCommands(context);
  
  // イベントハンドラの設定
  setupEventHandlers(context);
}
```

### データフロー

```mermaid
graph TD
    A[User Action] --> B[Command Handler]
    B --> C[TreeView Provider]
    C --> D[File System]
    C --> E[Git Handler]
    D --> F[Frontmatter Parser]
    E --> G[Remote Repository]
    F --> H[TreeView Update]
    G --> H
```

### モジュール間の依存関係

```typescript
// 依存関係の例
export class TreeViewProvider {
  constructor(
    private gitHandler: GitHandler,
    private fileHandler: FileHandler,
    private categoryHandler: CategoryHandler
  ) {}
}
```

## 新機能の追加

### 1. コマンドの追加

```typescript
// package.json
{
  "contributes": {
    "commands": [
      {
        "command": "docusaurusEditor.newCommand",
        "title": "New Command",
        "icon": "$(add)"
      }
    ]
  }
}

// extension.ts
vscode.commands.registerCommand('docusaurusEditor.newCommand', () => {
  // 実装
});
```

### 2. 設定オプションの追加

```typescript
// package.json
{
  "contributes": {
    "configuration": {
      "properties": {
        "docusaurusEditor.newSetting": {
          "type": "boolean",
          "default": true,
          "description": "新しい設定の説明"
        }
      }
    }
  }
}

// 使用方法
const config = vscode.workspace.getConfiguration('docusaurusEditor');
const newSetting = config.get<boolean>('newSetting', true);
```

### 3. TreeViewアイテムの拡張

```typescript
export class CustomTreeItem extends vscode.TreeItem {
  constructor(
    public readonly label: string,
    public readonly customProperty: string
  ) {
    super(label, vscode.TreeItemCollapsibleState.None);
    
    // カスタマイズ
    this.tooltip = `Custom: ${customProperty}`;
    this.iconPath = new vscode.ThemeIcon('custom-icon');
  }
}
```

## テストの書き方

### ユニットテスト

```typescript
import * as assert from 'assert';
import * as vscode from 'vscode';
import { CategoryHandler } from '../categoryHandler';

suite('CategoryHandler Tests', () => {
  test('should create category file', async () => {
    const handler = new CategoryHandler();
    const result = await handler.createCategory('test', 1);
    
    assert.strictEqual(result.label, 'test');
    assert.strictEqual(result.position, 1);
  });
});
```

### 統合テスト

```typescript
import * as vscode from 'vscode';
import * as path from 'path';

suite('Extension Integration Tests', () => {
  test('should activate extension', async () => {
    const ext = vscode.extensions.getExtension('publisher.docusaurus-editor');
    await ext?.activate();
    
    assert.ok(ext?.isActive);
  });
});
```

### モックの使用

```typescript
import * as sinon from 'sinon';

suite('GitHandler Tests', () => {
  let gitStub: sinon.SinonStub;
  
  setup(() => {
    gitStub = sinon.stub(vscode.commands, 'executeCommand');
  });
  
  teardown(() => {
    gitStub.restore();
  });
  
  test('should execute git command', async () => {
    gitStub.returns(Promise.resolve());
    
    // テスト実行
    await gitHandler.commit('test message');
    
    assert.ok(gitStub.calledWith('git.commit'));
  });
});
```

## デバッグ

### VS Codeでのデバッグ

```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Launch Extension",
      "type": "extensionHost",
      "request": "launch",
      "args": ["--extensionDevelopmentPath=${workspaceFolder}"],
      "outFiles": ["${workspaceFolder}/out/**/*.js"],
      "preLaunchTask": "${workspaceFolder}:npm: watch"
    }
  ]
}
```

### ログ出力

```typescript
// 開発者ツールでのログ
console.log('Debug info:', data);

// 出力パネルでのログ
const outputChannel = vscode.window.createOutputChannel('Docusaurus Editor');
outputChannel.appendLine('Debug message');
outputChannel.show();
```

### ブレークポイント

```typescript
export function debugFunction() {
  debugger; // ブレークポイント
  
  // デバッグ対象のコード
  const result = processData();
  return result;
}
```

## パフォーマンス最適化

### メモリ使用量の最適化

```typescript
// 弱参照の使用
const cache = new WeakMap<vscode.TextDocument, ParsedData>();

// 不要な参照の解放
dispose() {
  this.disposables.forEach(d => d.dispose());
  this.cache.clear();
}
```

### 非同期処理の最適化

```typescript
// Promise.all を使用した並列処理
const [files, gitStatus] = await Promise.all([
  this.loadFiles(),
  this.getGitStatus()
]);

// デバウンス処理
private debounce<T extends (...args: any[]) => any>(
  func: T,
  delay: number
): T {
  let timeoutId: NodeJS.Timeout;
  return ((...args: any[]) => {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => func.apply(this, args), delay);
  }) as T;
}
```

### キャッシュ戦略

```typescript
class FileCache {
  private cache = new Map<string, CacheEntry>();
  private maxSize = 100;
  
  get(path: string): CacheEntry | undefined {
    const entry = this.cache.get(path);
    if (entry && !this.isExpired(entry)) {
      return entry;
    }
    this.cache.delete(path);
    return undefined;
  }
  
  set(path: string, data: any): void {
    if (this.cache.size >= this.maxSize) {
      const firstKey = this.cache.keys().next().value;
      this.cache.delete(firstKey);
    }
    
    this.cache.set(path, {
      data,
      timestamp: Date.now()
    });
  }
}
```

## リリースプロセス

### 1. バージョン管理

```bash
# パッチバージョンアップ
npm version patch

# マイナーバージョンアップ
npm version minor

# メジャーバージョンアップ
npm version major
```

### 2. CHANGELOG の更新

```bash
# 自動生成
npm run changelog

# 手動編集
# CHANGELOG.md を確認・編集
```

### 3. パッケージング

```bash
# VSIX ファイルの作成
vsce package

# マーケットプレースへの公開
vsce publish
```

### 4. GitHub Release

```bash
# タグの作成
git tag v1.0.0
git push origin v1.0.0

# GitHub Actionsでの自動リリース
# .github/workflows/release.yml が実行される
```

## コントリビューション

### Pull Request の手順

1. **Issue の確認**
   - 既存のIssueを確認
   - 新しい機能の場合は事前にIssueを作成

2. **ブランチの作成**
   ```bash
   git checkout -b feature/issue-123
   ```

3. **開発とテスト**
   ```bash
   npm test
   npm run lint
   ```

4. **コミット**
   ```bash
   git commit -m "feat: add new feature (#123)"
   ```

5. **Pull Request の作成**
   - テンプレートに従って記述
   - レビューアーの指定

### コードスタイル

```typescript
// ESLint設定に従う
// prettier での自動フォーマット

// 命名規則
class PascalCase {}
const camelCase = '';
const UPPER_SNAKE_CASE = '';

// JSDoc コメント
/**
 * ファイルを作成する
 * @param path ファイルパス
 * @param content ファイル内容
 * @returns 作成されたファイル情報
 */
async function createFile(path: string, content: string): Promise<FileInfo> {
  // 実装
}
```

### ドキュメント

```markdown
# 新機能のドキュメント追加
- README.md の更新
- wiki ページの追加
- API ドキュメントの更新
- JSDoc コメントの記述
```

## トラブルシューティング

### 開発時のよくある問題

#### TypeScript エラー

```bash
# 型定義の更新
npm run type-check

# VS Code TypeScript サーバーの再起動
Ctrl+Shift+P → "TypeScript: Restart TS Server"
```

#### ビルドエラー

```bash
# 依存関係の再インストール
rm -rf node_modules package-lock.json
npm install

# キャッシュのクリア
npm run clean
```

#### テストの失敗

```bash
# 詳細なログ
npm test -- --verbose

# 特定のテストのみ実行
npm test -- --grep "specific test"
```

### デバッグのヒント

1. **VS Code 開発者ツール** を活用
2. **出力パネル** でログを確認
3. **ブレークポイント** での段階的実行
4. **Mock** を使用した単体テスト

## 参考資料

### VS Code Extension API

- [VS Code Extension API](https://code.visualstudio.com/api)
- [TreeView API](https://code.visualstudio.com/api/references/vscode-api#TreeView)
- [Command API](https://code.visualstudio.com/api/references/vscode-api#commands)

### TypeScript

- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [TypeScript ESLint](https://typescript-eslint.io/)

### Testing

- [Mocha](https://mochajs.org/)
- [Sinon](https://sinonjs.org/)
- [VS Code Testing](https://code.visualstudio.com/api/working-with-extensions/testing-extension)

### Git

- [simple-git](https://github.com/steveukx/git-js)
- [Git API](https://docs.github.com/en/rest)

### Docusaurus

- [Docusaurus Documentation](https://docusaurus.io/)
- [Markdown Features](https://docusaurus.io/docs/markdown-features)

## FAQ

### Q: 新しいコマンドを追加するには？

A: `package.json` の `contributes.commands` に定義を追加し、`extension.ts` でコマンドハンドラを登録してください。

### Q: 設定項目を追加するには？

A: `package.json` の `contributes.configuration` に設定を定義し、コードで `vscode.workspace.getConfiguration()` を使用してアクセスしてください。

### Q: TreeView のアイテムをカスタマイズするには？

A: `DocusaurusTreeProvider` クラスの `getTreeItem` メソッドをオーバーライドして、カスタム `TreeItem` を返してください。

### Q: テストが失敗する場合は？

A: 依存関係の確認、キャッシュのクリア、VS Code の再起動を試してください。それでも解決しない場合は、詳細なエラーメッセージを確認してください。
