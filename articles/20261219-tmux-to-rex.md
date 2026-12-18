---
title: "tmuxからRexへ操作体験を移植したまとめ"
description: "tmux + Neovim環境の操作体験（Vim連携・Ctrl+fファイルピッカー・drコマンドなど）をRexへ移植したまとめ"
publish: true
tags:
  - "tech/開発環境"
  - "tech/技術メモ"
---

## はじめに

これまで tmux + Neovim を軸に組んでいた操作体験を [Rex](https://www.superlogical.com/rex/) へ移植しました。

まだ移植したばかりなので、総合的な操作感はわかりませんが、しばらく使ってみます。

https://www.superlogical.com/rex/

設定は以下と既存の [`.tmux.conf`](https://github.com/shuntaka9576/dotfiles/blob/main/home-manager/programs/tmux/.tmux.conf) をベースにしています。

https://tellme.tokyo/post/2026/12/16/rex/

:::message

この記事はSkydiveと音声でやり取りしながら作成しました。SkydiveからAntigravityに設定整理と下書きを依頼し、操作を確認。動画はSnapzyで録画し、一部をAntigravityが提案したFFmpegコマンドでトリミング・無音MP4化・マスクしてYouTubeに埋め込みました。動画にSkydiveが映り込んでいる点、ご了承ください。

:::

## 移植した操作体験

### Vim（Neovim）と Rex ペインの移動

`Ctrl+k` / `Ctrl+s` + `h/j/k/l` および Neovim 内の `<C-w>h/j/k/l` で、Neovim の分割ウィンドウと Rex ペインの境界を意識せず行き来できます。Rex 側はフォアグラウンドが Vim 系なら `Ctrl+w` を転送し、Neovim 側はウィンドウ端に到達したときに `REX_BLOCK` 経由で `focus_pane_from_vim` を呼び出します（zoom 中は移動せず、フローティングターミナルは閉じてから移動）。

<div style="margin: 1.3rem 0;"><iframe src="https://www.youtube.com/embed/HPxVGzLSwXA?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0&amp;loop=1&amp;playlist=HPxVGzLSwXA" title="YouTube video player" style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 6px;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

:::details 設定（dotfiles）

Rex → Vim 方向（`focus_pane_or_vim`）

https://github.com/shuntaka9576/dotfiles/blob/bb4f9d6/home-manager/programs/rex/init.lua#L72-L112

Vim → Rex 方向（`focus_pane_from_vim`）

https://github.com/shuntaka9576/dotfiles/blob/bb4f9d6/home-manager/programs/rex/init.lua#L114-L145

<!-- TODO: 公開コミット・行確定後に GitHub 埋め込み URL へ差し替え -->
- `home-manager/programs/rex/init.lua`（ローカル確認: L4-L30, L59-L70, L324-L327, L337-L340 / `bb4f9d6` 上の行範囲確認待ち）
- `home-manager/programs/nvim/init.lua`（ローカル確認: L6-L9, L1298-L1379 / 公開コミット・行確認待ち）

:::

### `Ctrl+f` からのフローティングファイルピッカー

任意のペインで `Ctrl+f` を押すと中央 90% のフローティングレイヤー（`File Picker`）が開き、`fd` + `fzf` で複数ファイルを選択して元のペインへ挿入できます。`Ctrl+s` で `rg` による `Grep> ` モードへ切り替えられ、`claude` / `codex` / `gemini` 上では自動で `@` プレフィックスを付与します（送信前の `cwd` / `pid` 検証と終了時のフォーカス復帰付き）。

<div style="margin: 1.3rem 0;"><iframe src="https://www.youtube.com/embed/EmuWmFc0YOM?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0&amp;loop=1&amp;playlist=EmuWmFc0YOM" title="YouTube video player" style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 6px;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

:::details 設定（dotfiles）

Rex 側アクションとキーバインド（`pick_file` / `ctrl+f`）

https://github.com/shuntaka9576/dotfiles/blob/bb4f9d6/home-manager/programs/rex/init.lua#L385-L472

パッケージ定義（`rex-file-picker`、ローカル確認: L1-L29 / `bb4f9d6` 上の行範囲確認待ち）

https://github.com/shuntaka9576/dotfiles/blob/bb4f9d6/home-manager/programs/rex/default.nix

ピッカー本体（ローカル確認: L1-L74 / `bb4f9d6` 上の行範囲確認待ち）

https://github.com/shuntaka9576/dotfiles/blob/bb4f9d6/home-manager/programs/rex/file-picker.sh

<!-- TODO: 公開コミット・行確定後に GitHub 埋め込み URL へ差し替え -->
- `home-manager/programs/tmux/scripts/grep-preview.sh`（ローカル確認: L1-L29 / 公開コミット・行確認待ち）

:::

### `dr` コマンドによる開発ワークスペース一括構築

Rex 内で `dr` を実行すると起動する AI エージェント（`c` / `x` / `o` / `p` / `a`、デフォルト `c`）を選択でき、リポジトリ/worktree 名でのタブリネームと 4 ペイン展開（左上 Neovim + NvimTree、左下 10% シェル、右 2 ペインに AI エージェント）を自動で行い、1 つ目のエージェントペインへフォーカスします。

<div style="margin: 1.3rem 0;"><iframe src="https://www.youtube.com/embed/UKHp905755o?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0&amp;loop=1&amp;playlist=UKHp905755o" title="YouTube video player" style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 6px;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

:::details 設定（dotfiles）

<!-- TODO: 公開コミット・行確定後に GitHub 埋め込み URL へ差し替え -->
- `home-manager/programs/zsh/default.nix`（ローカル確認: L119-L156 `dr()` 関数本体、L8-L9 / L20-L24 エイリアス定義 / 公開コミット・行確認待ち）

:::

### tmux 互換のパネル分割・リサイズ・タブ / セッション操作

`.tmux.conf` で使っていた `Alt+/`（右分割）・`Alt+-`（下分割）・`Alt+Shift+h/j/k/l`（リサイズ）・`Alt+t`（ペインジャンプ）や、`Ctrl+k` / `Ctrl+s` プレフィックスのズーム・コピーモード・クローズ、`Alt` 系のタブ/セッション切替をそのまま移植しています。

<div style="margin: 1.3rem 0;"><iframe src="https://www.youtube.com/embed/5hOO8rzxyDs?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0&amp;loop=1&amp;playlist=5hOO8rzxyDs" title="YouTube video player" style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 6px;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

:::details 設定（dotfiles）

<!-- TODO: 公開コミット・行確定後に GitHub 埋め込み URL へ差し替え -->
- `home-manager/programs/rex/init.lua`（ローカル確認: L318-L343, L362-L383 / `bb4f9d6` 上の行範囲確認待ち）

:::

### タブ横断ピッカー・タブ自動ソート・名前付きセッション作成（候補）

※ローカルの git 履歴未参照のため、今回の移植分か既存導入分か未確認（推測）。

`Alt+w`（`pick_tab`）で全セッション横断のネイティブタブピッカー、`Alt+Shift+s`（`sort_tabs`）でタブのアルファベット順ソート、`Alt+Shift+n`（`new_named_session`）で入力ダイアログからの名前付きセッション作成ができます。

<div style="margin: 1.3rem 0;"><iframe src="https://www.youtube.com/embed/2eB8-gEr41s?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0&amp;loop=1&amp;playlist=2eB8-gEr41s" title="YouTube video player" style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 6px;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

:::details 設定（dotfiles）

<!-- TODO: 公開コミット・行確定後に GitHub 埋め込み URL へ差し替え -->
- `home-manager/programs/rex/init.lua`（ローカル確認: L148-L295, L364, L371, L373 / `bb4f9d6` 上の行範囲確認待ち）

:::

### `rex-workspaces` 連携（候補）

※ローカルの git 履歴未参照のため、今回の移植分か既存導入分か未確認（推測）。

`babarot/tap/rex-workspaces` と `ghq list --full-path` を組み合わせ、`Cmd+n` でリポジトリを選択し、`Ctrl+Cmd+n` で worktree を作成します。設定案では選択・作成した場所で `dr` を起動し、Neovim・シェル・選択した AI エージェントを配置します。動画では、Claude CodeとNeovimを終了した後、`Workspaces: Finish Worktree` で worktree を削除する様子も示しています。

<div style="margin: 1.3rem 0;"><iframe src="https://www.youtube.com/embed/nOEwt6s16Go?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0&amp;loop=1&amp;playlist=nOEwt6s16Go" title="YouTube video player" style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 6px;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

:::details 設定（dotfiles）

<!-- TODO: 公開コミット・行確定後に GitHub 埋め込み URL へ差し替え -->
- `home-manager/programs/rex/init.lua`（ローカル確認: L345-L359 / `bb4f9d6` 上の行範囲確認待ち）
- `nix-darwin/default.nix`（ローカル確認: L50-L53, L68, L126 / 公開コミット・行確認待ち）

:::

## スマートフォンでの操作体験

スマートフォンからのRex連携も、tmuxのような操作がスマートフォン向けに最適化されていて、フリックで分割された画面間を行き来できる仕組みが便利でした。

参考までに、スマートフォンではこのような操作になります。

<div style="margin: 1.3rem 0;"><iframe src="https://www.youtube.com/embed/hUcobt9Vfi0?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0&amp;loop=1&amp;playlist=hUcobt9Vfi0" title="Rexのスマホ操作" style="width: 100%; max-width: 360px; aspect-ratio: 9 / 16; border: 0; border-radius: 6px;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

動画と同じセッションをPCで表示すると、次のようになります。

![動画と同じセッションをPCで表示した画面](https://res.cloudinary.com/dkerzyk09/image/upload/v1797635495/blog/20261219-tmux-to-rex/d6lu366bpc3wilr1eyuo.png)

## さいごに

tmuxで自分がよく使っていたコマンドは、Rexに移植できました。

しばらくRexを使ってみようかなと思います。気になった点があったら、書きたいと思います。

## 参考

https://www.superlogical.com/rex/

https://tellme.tokyo/post/2026/12/16/rex/

https://github.com/shuntaka9576/dotfiles
