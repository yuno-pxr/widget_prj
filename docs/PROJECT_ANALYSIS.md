# MonolithWidget プロジェクト分析ドキュメント

> 作成日: 2026-03-02
> 対象ブランチ: `claude/xenodochial-vaughan`

---

## 1. プロジェクト概要

**MonolithWidget** は Electron + React + TypeScript で構築された、デスクトップ常駐型の **アバター・AI チャットウィジェットアプリ**です。

| 項目 | 内容 |
|------|------|
| バージョン | 0.1.12.2 |
| ライセンス | Apache License 2.0 |
| プラットフォーム | Windows（メイン）/ Mac・Linux（対応予定） |

### 主な機能

| 機能 | 詳細 |
|------|------|
| **AI チャット** | Gemini / OpenAI / Groq / ローカル LLM（Ollama）を設定で切り替え |
| **デスクトップアバター** | 透明ウィンドウで常時表示、ドラッグ移動、クリックスルー対応 |
| **音声入力** | vosk-browser によるローカル音声認識（オフライン対応） |
| **TTS** | Web Speech API / OpenAI TTS / VoiceVox を切り替え |
| **クリップボード監視** | テキスト・URL を 1 秒ポーリングで自動検出してチャットに送信 |
| **スキン（テーマ）** | カスタム CSS + Rive / Lottie アニメーションによる UI スキン |

---

## 2. 技術スタック

| レイヤー | 技術 |
|---------|------|
| フロントエンド | React 19, TypeScript 5.9, Vite 5 |
| デスクトップ | Electron 39 |
| スタイリング | Tailwind CSS 3 |
| 3D / VRM | Three.js + @pixiv/three-vrm + @react-three/fiber |
| アニメーション | Rive, Lottie |
| AI / LLM | @google/generative-ai, openai, groq SDK |
| 音声入力 | vosk-browser |
| アバター形式 | EMG-lite（PNG レイヤー）, VRM（3D）, Ukagaka シェル |

---

## 3. ディレクトリ構成

```
widget_prj/
├── electron/                        # Electron メインプロセス
│   ├── main.cjs                    # アプリ起動・ウィンドウ管理・IPC（1002行）
│   ├── preload.cjs                 # IPC 安全ブリッジ（82行）
│   ├── dataManager.cjs             # 設定・履歴の JSON 永続化
│   ├── skinManager.cjs             # スキン読み込み管理
│   └── ukagaka/                    # 伺か（Ukagaka）サポート
│       ├── UkagakaPackageLoader.cjs    # ZIP 解凍・検証
│       ├── DescriptParser.cjs          # descript.txt パース
│       ├── SurfacesParser.cjs          # surfaces.txt パース
│       ├── SurfaceCompositor.cjs       # レイヤー合成・画像生成
│       └── UkagakaAvatarAdapter.cjs    # V1 形式へのアダプター
│
├── src/                             # React フロントエンド
│   ├── App.tsx                     # ルートコンポーネント（846行）
│   ├── components/
│   │   ├── AvatarRenderer.tsx      # アバター表示統合（629行）
│   │   ├── VrmAvatarRenderer.tsx   # VRM 3D レンダリング
│   │   ├── SettingsModal.tsx       # 設定 UI（62KB・巨大）
│   │   ├── InputArea.tsx           # テキスト・音声入力 UI
│   │   └── HistoryList.tsx         # チャット履歴表示
│   ├── hooks/
│   │   ├── useAIConversation.ts    # AI 会話管理
│   │   ├── useAvatar.ts            # アバター状態管理
│   │   ├── useSettings.ts          # 設定の永続化・管理
│   │   ├── useTTS.ts               # TTS 管理
│   │   ├── useVoiceInput.ts        # 音声入力管理
│   │   └── useWindowControl.ts     # ウィンドウ制御
│   ├── services/
│   │   ├── aiService.ts            # AI プロバイダー統合
│   │   └── ai/
│   │       ├── geminiProvider.ts
│   │       ├── openaiProvider.ts
│   │       ├── groqProvider.ts
│   │       └── localProvider.ts
│   ├── contexts/
│   │   └── SkinContext.tsx         # スキンテーマ管理
│   └── types/
│       ├── emg_v2.ts               # EMG-lite 型定義
│       ├── skin.ts                 # スキン型定義
│       └── electron.d.ts           # Electron API 型定義
│
├── skins/                           # UI スキン定義ファイル群
├── docs/                            # ドキュメント
└── public/                          # 静的アセット
```

---

## 4. マルチウィンドウ構成

```
┌─────────────────────┐        IPC         ┌──────────────────────┐
│   メインウィンドウ    │ ◄────────────────► │  アバターウィンドウ   │
│  チャット・設定 UI   │  update-avatar-state│  透過・常時最前面     │
│  (?mode 未指定)      │  avatar-scale-sync  │  (?mode=avatar)      │
└─────────────────────┘                     └──────────────────────┘
         │                                           │
         └──────────── electron/main.cjs ────────────┘
                        グローバル状態管理
                        クリップボード監視
                        ファイルシステム操作
```

---

## 5. 発見された問題点と修正方法

### 🔴 優先度：高（バグ・セキュリティ）

---

#### 問題 1：`move-avatar-window` IPC ハンドラーの重複定義

**ファイル**: `electron/main.cjs` 行 150 と 行 989

**現状（問題のあるコード）**:
```javascript
// 行 150（削除すべき側）
ipcMain.on('move-avatar-window', (event, { dx, dy }) => {
    const [x, y] = avatarWindow.getPosition();
    avatarWindow.setPosition(Math.round(x + dx), Math.round(y + dy));
    // ↑ 整数化した x+dx を使用（丸め誤差が累積する）
});

// 行 989（残すべき側）
ipcMain.on('move-avatar-window', (event, { dx, dy }) => {
    const [x, y] = avatarWindow.getPosition();
    avatarWindow.setPosition(x + Math.round(dx), y + Math.round(dy));
    // ↑ dx のみを整数化してから加算（こちらが正しい）
});
```

**問題**: Electron は同チャンネルの `ipcMain.on` を両方実行する。`Math.round` の位置が違うため、ドラッグするたびに 2 回位置更新が走り、動きが不安定になる。

**修正**: 行 150 のハンドラーを削除する（1 行削除のみ）。

---

#### 問題 2：`dataManager.cjs` デフォルト設定のキー重複

**ファイル**: `electron/dataManager.cjs` 行 42-50 付近

**現状（問題のあるコード）**:
```javascript
const defaults = {
    apiKey: "",                   // ← 1 回目
    theme: "dark",
    themeColor: "#ef4444",
    isClipboardEnabled: true,     // ← 1 回目
    isClipboardEnabled: true,     // ← 重複！
    provider: "gemini",
    apiKey: "",                   // ← 重複！
};
```

**問題**: JavaScript は重複キーを黙って受け入れ、後の値で上書きする。意図が不明確でメンテナンス性が低い。

**修正**: 重複キーを削除して 1 つにまとめる。

---

#### 問題 3：`avatar://` プロトコルのパストラバーサル脆弱性

**ファイル**: `electron/main.cjs` 行 937-962

**現状（問題のあるコード）**:
```javascript
protocol.registerFileProtocol('avatar', (request, callback) => {
    let url = request.url.replace('avatar://', '');
    const decodedPath = decodeURIComponent(url); // ← ここで "../../" が通る
    const fullPath = path.join(AVATAR_CACHE_DIR, decodedPath); // ← 危険！
    callback({ path: fullPath });
});
```

**問題**: `avatar://../../AppData/sensitive/file` のような URI で AVATAR_CACHE_DIR 外のファイルにアクセスできる。

**修正後のコード**:
```javascript
protocol.registerFileProtocol('avatar', (request, callback) => {
    let url = request.url.replace('avatar://', '');
    const qIndex = url.indexOf('?');
    if (qIndex !== -1) url = url.substring(0, qIndex);

    try {
        const decodedPath = decodeURIComponent(url);
        // "../" を除去してパーツを再結合
        const parts = decodedPath.split('/').filter(p => p && p !== '..' && p !== '.');
        const fullPath = path.join(AVATAR_CACHE_DIR, ...parts);

        // AVATAR_CACHE_DIR 外へのアクセスを拒否（念のため確認）
        const resolved = path.resolve(fullPath);
        if (!resolved.startsWith(path.resolve(AVATAR_CACHE_DIR))) {
            callback({ error: -2 });
            return;
        }
        callback({ path: resolved });
    } catch (error) {
        callback({ error: -2 });
    }
});
```

---

#### 問題 4：デフォルトモデル名が実在しない

**ファイル**: `src/hooks/useSettings.ts`

**現状（問題のあるコード）**:
```typescript
openaiModelName: 'gpt-5.2',               // ← 存在しないモデル名
geminiModelName: 'gemini-3-flash-preview', // ← 存在しないモデル名
```

**問題**: 初期設定のまま使うと API 呼び出し時にモデル未発見エラーになる。ユーザーが設定画面に気づかない場合、アプリが動かないように見える。

**修正後のコード**:
```typescript
openaiModelName: 'gpt-4o',
geminiModelName: 'gemini-2.0-flash',
```

---

#### 問題 5：コンテキストメニューの二重発火

**ファイル**: `src/components/AvatarRenderer.tsx` 行 274-282 と 419-422

**現状（問題のあるコード）**:
```typescript
// handleMouseDown 内（行 274）
if (e.button === 2) {
    e.preventDefault();
    e.stopPropagation();
    window.electronAPI.showCostumeMenu(avatarId, activeBinds); // ← 1 回目
    return;
}

// handleContextMenu（行 419）
const handleContextMenu = (e: React.MouseEvent) => {
    e.preventDefault();
    e.stopPropagation();
    window.electronAPI.showCostumeMenu(avatarId, activeBinds); // ← 2 回目
};
```

**問題**: 右クリック時に `mousedown`（button === 2）→ `contextmenu` の順で両方発火し、コスチュームメニューが 2 回呼ばれる。

**修正**: `handleMouseDown` 内の `button === 2` ブロックを削除し、`handleContextMenu` のみに集約する。

---

### 🟡 優先度：中（機能不全・型安全性）

---

#### 問題 6：型定義の重複

**ファイル**:
- `src/components/AvatarRenderer.tsx` 行 29-44
- `src/hooks/useAvatar.ts` 行 7-29

**問題**: `AvatarLayerMap`, `AvatarData`, `VrmData` が 2 つのファイルに同一定義されており、どちらかを変更するともう一方と乖離する。

**修正**:
1. `src/types/avatar.ts` を新規作成して共通型定義を移動
2. 両ファイルで `import type { AvatarData, VrmData, AvatarLayerMap } from '../types/avatar'` に変更

---

#### 問題 7：`AvatarRenderer` Props インターフェースの分散

**ファイル**: `src/components/AvatarRenderer.tsx` 行 82-95

**現状（問題のあるコード）**:
```typescript
export const AvatarRenderer = ({
    ...
}: AvatarRendererProps & {
    developerMode?: boolean;     // ← AvatarRendererProps に含まれない
    debugPattern?: string | null;
    onActivity?: () => void;
    autoBlink?: boolean;
    avatarId?: string;
    onDragDelta?: (dx: number, dy: number) => void;
    controlsEnabled?: boolean;
})
```

**問題**: インターフェースが `AvatarRendererProps` と匿名インラインの `& {}` に分散しており、型の全体像が把握しにくい。外部からの Props 参照も困難。

**修正**: これらのプロパティを `AvatarRendererProps` インターフェースに統合する。

---

#### 問題 8：Ukagaka テンポラリディレクトリのリーク

**ファイル**: `electron/ukagaka/UkagakaPackageLoader.cjs`

**現状（問題のあるコード）**:
```javascript
constructor(filePath) {
    this.extractPath = path.join(os.tmpdir(), 'ukagaka_extract_' + Date.now());
    // ← cleanup() が存在しないため、一時ディレクトリが永続する
}
```

**問題**: Ukagaka パッケージをインストールするたびに一時ディレクトリが蓄積し、ディスクを圧迫する。

**修正後のコード**:
```javascript
// UkagakaPackageLoader に cleanup() を追加
async cleanup() {
    if (fs.existsSync(this.extractPath)) {
        fs.rmSync(this.extractPath, { recursive: true, force: true });
    }
}

// main.cjs の install-ukagaka ハンドラー内で呼ぶ
const loader = new UkagakaPackageLoader(filePath);
try {
    const result = await loader.load();
    // ... 処理 ...
    return result;
} finally {
    await loader.cleanup(); // 成功・失敗どちらでも削除
}
```

---

#### 問題 9：スキン選択が再起動後に消える

**ファイル**: `src/contexts/SkinContext.tsx`

**問題**: スキンを切り替えても `selectedSkinId` が設定ファイルに保存されないため、アプリ再起動時にデフォルトスキンに戻る。

**修正**:
```typescript
const loadSkin = async (skinIdOrData: string | SkinDefinition) => {
    // ... 既存のロード処理 ...

    // スキン ID を設定に永続化
    const skinId = typeof skinIdOrData === 'string' ? skinIdOrData : skinIdOrData.id;
    window.electronAPI?.saveSettings({ selectedSkinId: skinId });
};

// アプリ起動時に復元（SkinContext の初期化処理）
useEffect(() => {
    const savedSkinId = settings?.selectedSkinId;
    if (savedSkinId) {
        loadSkin(savedSkinId);
    }
}, []);
```

---

#### 問題 10：Shift_JIS 判定ロジックの不安定

**ファイル**: `electron/ukagaka/UkagakaPackageLoader.cjs` 行 106-114

**現状（問題のあるコード）**:
```javascript
isUtf8(buffer) {
    try {
        const str = buffer.toString('utf8');
        return !str.includes('\uFFFD'); // ← Node.js は UTF-8 失敗でエラーをスローしない
    } catch (e) {
        return false;
    }
}
```

**問題**: Node.js の `Buffer.toString('utf8')` は不正なバイト列を `\uFFFD`（置換文字）に変換するがエラーをスローしない。`\uFFFD` が含まれないShift_JIS テキストを UTF-8 と誤判定し、日本語ファイル名が文字化けする。

**修正後のコード**:
```javascript
isUtf8(buffer) {
    // U+FFFD が含まれる場合は UTF-8 ではない
    const str = buffer.toString('utf8');
    if (str.includes('\uFFFD')) return false;

    // UTF-8 バイトシーケンスの妥当性を手動チェック
    let i = 0;
    while (i < buffer.length) {
        const byte = buffer[i];
        if (byte < 0x80) { i++; continue; } // ASCII
        if (byte < 0xC2 || byte > 0xF4) return false; // 不正な先頭バイト
        const extra = byte < 0xE0 ? 1 : byte < 0xF0 ? 2 : 3;
        for (let j = 1; j <= extra; j++) {
            if (i + j >= buffer.length || (buffer[i + j] & 0xC0) !== 0x80) return false;
        }
        i += extra + 1;
    }
    return true;
}
```

---

### 🟢 優先度：低（コード品質・保守性）

---

#### 問題 11：デバッグ用 `console.log` の残存

**ファイル**: `src/components/AvatarRenderer.tsx` 行 297, 314, 326 など

**修正**: 削除するか開発ビルドのみで出力するようにガードする。
```typescript
if (process.env.NODE_ENV === 'development') {
    console.log('[AvatarRenderer] ...');
}
```

---

#### 問題 12：VRM リップシンクが音声と非連動

**ファイル**: `src/components/VrmAvatarRenderer.tsx` 行 42-47

**現状**: `Math.sin` で固定 20Hz の波形を生成して口を動かしているだけ。実際の音声データとは無関係で、AI が話していないときも口が動く。

**将来対応案**: Web Audio API の `AnalyserNode` で音量（RMS）を取得し、VRM の `aa` モーフターゲットに反映する。

```typescript
// 概念コード
const analyser = audioCtx.createAnalyser();
const dataArray = new Float32Array(analyser.fftSize);

const updateLipSync = () => {
    analyser.getFloatTimeDomainData(dataArray);
    const rms = Math.sqrt(dataArray.reduce((sum, v) => sum + v * v, 0) / dataArray.length);
    const mouthOpen = Math.min(rms * 10, 1.0); // 0〜1 に正規化
    vrm.expressionManager?.setValue('aa', mouthOpen);
};
```

---

#### 問題 13：VRM カメラ設定のハードコード

**ファイル**: `src/components/VrmAvatarRenderer.tsx`

**問題**: `fov: 30`, `position: [0, 0.0, 4.0]` が固定値で、アバターの身長によって見切れる・小さすぎるなどが起きる。

**修正**: props または設定経由でカスタマイズ可能にする。

---

#### 問題 14：IPC チャンネルの型定義不足

**ファイル**: `src/types/electron.d.ts`

以下のチャンネルが型定義に含まれていないため、TypeScript の補完・型チェックが効かない：

| チャンネル | 追加すべき型 |
|-----------|------------|
| `install-vrm` | `installVRM: () => Promise<string \| null>` |
| `show-costume-menu` | `showCostumeMenu: (avatarId: string, activeBinds: number[]) => void` |
| `ukagaka-get-costumes` | `getUkagakaCostumes: (avatarId: string) => Promise<CostumeDefinition[]>` |
| `ukagaka-set-costume` | `setUkagakaCostume: (avatarId: string, bindIds: number[]) => Promise<void>` |

---

## 6. 修正優先度まとめ

| # | 問題 | ファイル | 優先度 | 修正難易度 |
|---|------|---------|--------|-----------|
| 1 | `move-avatar-window` 重複 | `electron/main.cjs:150` | 🔴 高 | 低（1行削除） |
| 2 | `dataManager` キー重複 | `electron/dataManager.cjs:42-50` | 🔴 高 | 低（重複削除） |
| 3 | `avatar://` パストラバーサル | `electron/main.cjs:937-962` | 🔴 高 | 中 |
| 4 | 不正なデフォルトモデル名 | `src/hooks/useSettings.ts` | 🔴 高 | 低（値を変更） |
| 5 | コンテキストメニュー二重発火 | `src/components/AvatarRenderer.tsx:274` | 🔴 高 | 低（削除） |
| 6 | 型定義の重複 | `AvatarRenderer.tsx`, `useAvatar.ts` | 🟡 中 | 中 |
| 7 | Props インターフェース分散 | `src/components/AvatarRenderer.tsx` | 🟡 中 | 中 |
| 8 | Ukagaka temp 未削除 | `electron/ukagaka/UkagakaPackageLoader.cjs` | 🟡 中 | 低 |
| 9 | スキン選択の非永続化 | `src/contexts/SkinContext.tsx` | 🟡 中 | 低 |
| 10 | Shift_JIS 判定不安定 | `electron/ukagaka/UkagakaPackageLoader.cjs` | 🟡 中 | 中 |
| 11 | `console.log` 残存 | `src/components/AvatarRenderer.tsx` | 🟢 低 | 低 |
| 12 | VRM リップシンク未連動 | `src/components/VrmAvatarRenderer.tsx` | 🟢 低 | 高 |
| 13 | VRM カメラハードコード | `src/components/VrmAvatarRenderer.tsx` | 🟢 低 | 低 |
| 14 | IPC 型定義不足 | `src/types/electron.d.ts` | 🟢 低 | 低 |

---

## 7. 今後の改善提案

### コンポーネント分割

`AvatarRenderer.tsx`（629行）と `SettingsModal.tsx`（62KB）は巨大すぎる。特に `AvatarRenderer` は以下の 4 つの責務を一括して持っており、分割を推奨する：

- ドラッグ処理
- 瞬き・表情制御
- 発話アニメーション制御
- ヒットテスト（クリックスルー判定）

### テストの追加

現状テストコードが存在しない。最低限以下の単体テストを追加すべき：
- `electron/dataManager.cjs` - 設定の読み書き・マイグレーション
- `src/services/aiService.ts` - プロバイダー切り替えロジック
- `electron/ukagaka/SurfacesParser.cjs` - パース結果の検証

### 型安全性の強化

`SkinContext.getComponentConfig()` など `any` 型が使われている箇所を、適切な型に置き換える。

### エラーハンドリングの整備

VRM ロード失敗・AI API エラー時にユーザーへのフィードバック（トースト通知など）が欠如している箇所がある。

---

*このドキュメントは 2026-03-02 時点のコードを分析したものです。修正を行った際はこのドキュメントを更新してください。*
