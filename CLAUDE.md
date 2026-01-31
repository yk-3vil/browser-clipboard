# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

ブラウザ上でテキストファイルを読み込み、行ごとにクリップボードへコピーできるReactアプリケーション。UTF-8とShift-JISエンコーディングに対応。

## 開発コマンド

```bash
# 依存関係インストール
npm install

# 開発サーバー起動 (Vite)
npm run dev

# TypeScriptコンパイル + 本番ビルド
npm run build

# Lint実行
npm run lint

# 本番サーバー起動 (ビルド後、ポート3000)
npm run start-browser-clipboard
```

## 技術スタック

- React 19 + TypeScript
- Vite (ビルドツール)
- CSS Modules (スタイリング)
- ESLint (typescript-eslint, react-hooks, react-refresh)

## アーキテクチャ

```
src/
├── App.tsx                      # ルートコンポーネント
├── FileReaderComponent.tsx      # ファイル読み込み・エンコーディング選択
├── CopyToClipboardList.tsx      # 行リスト表示・クリップボードコピー
└── *.module.css                 # 各コンポーネントのスタイル
```

**データフロー**: `App` → `FileReaderComponent`（ファイル読み込み）→ `CopyToClipboardList`（行表示・コピー機能）

## 開発時の注意点

- 複数のファイルリーダーを追加する場合は `App.tsx` に `<FileReaderComponent />` を追加
- ポート番号変更は `package.json` の `start-browser-clipboard` スクリプトを編集
- ファイル入力後は同一ファイル再選択に対応するため `input.value` をリセット済み
