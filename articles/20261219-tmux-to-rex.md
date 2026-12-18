---
title: "tmuxからRexへ操作体験を移植したまとめ"
description: "tmux + Neovim環境の操作体験（Vim連携・Ctrl+fファイルピッカー・drコマンドなど）をRexへ移植したまとめ"
publish: true
tags:
  - "tech/開発環境"
  - "tech/技術メモ"
---

## はじめに

これまでtmux + Neovimを軸に組んでいた操作体験を[Rex](https://www.superlogical.com/rex/)へ移植しました。

まだ移植したばかりなので、総合的な操作感はわかりませんが、しばらく使ってみます。

設定は以下と既存の[`.tmux.conf`](https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/tmux/.tmux.conf)をベースにしています。

https://tellme.tokyo/post/2026/12/16/rex/

:::message

この記事はSkydiveと音声でやり取りしながら作成しました。SkydiveからAntigravityに設定整理と下書きを依頼し、操作を確認。動画はSnapzyで録画し、一部をAntigravityが提案したFFmpegコマンドでトリミング・無音MP4化・マスクしてYouTubeに埋め込みました。動画にSkydiveが映り込んでいる点、ご了承ください。

:::

## 移植した操作体験

### Vim（Neovim）とRexペインの移動

`Ctrl+k` / `Ctrl+s` + `h/j/k/l`およびNeovim内の`<C-w>h/j/k/l`で、Neovimの分割ウィンドウとRexペインの境界を意識せず行き来できます。Rex側はフォアグラウンドがVim系なら`Ctrl+w`を転送し、Neovim側はウィンドウ端に到達したときに`REX_BLOCK`経由で`focus_pane_from_vim`を呼び出します（zoom中は移動せず、フローティングターミナルは閉じてから移動）。

<div style="margin: 1.3rem 0;"><iframe src="https://www.youtube.com/embed/HPxVGzLSwXA?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0&amp;loop=1&amp;playlist=HPxVGzLSwXA" title="VimとRexのペイン移動" loading="lazy" style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 6px;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

:::details 設定（dotfiles）

ヘルパー関数（方向定義・Vimプロセス判定 / アクティブウィンドウ状態取得）

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/rex/init.lua#L4-L30

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/rex/init.lua#L59-L70

Rex → Vim方向（`focus_pane_or_vim`）

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/rex/init.lua#L72-L112

Vim → Rex方向（`focus_pane_from_vim`）

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/rex/init.lua#L114-L145

Rex側キーバインド（`ctrl+s` / `ctrl+k` + `h/j/k/l`）

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/rex/init.lua#L324-L327

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/rex/init.lua#L337-L340

Neovim側（`<C-k>`マッピング / `nvim-tmux-navigation` + `REX_BLOCK`連携）

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/nvim/init.lua#L6-L9

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/nvim/init.lua#L1297-L1379

:::

### `Ctrl+f`からのフローティングファイルピッカー

任意のペインで`Ctrl+f`を押すと中央90%のフローティングレイヤー（`File Picker`）が開き、`fd` + `fzf`で複数ファイルを選択して元のペインへ挿入できます。`Ctrl+s`で`rg`による`Grep>`モードへ切り替えられ、`claude` / `codex` / `gemini`上では自動で`@`プレフィックスを付与します（送信前の`cwd` / `pid`検証と終了時のフォーカス復帰付き）。

<div style="margin: 1.3rem 0;"><iframe src="https://www.youtube.com/embed/EmuWmFc0YOM?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0&amp;loop=1&amp;playlist=EmuWmFc0YOM" title="RexのCtrl-Fファイル検索" loading="lazy" style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 6px;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

:::details 設定（dotfiles）

Rex側アクションとキーバインド（`pick_file` / `ctrl+f`）

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/rex/init.lua#L385-L472

パッケージ定義（`rex-file-picker`）

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/rex/default.nix#L1-L29

ピッカー本体（`file-picker.sh`）

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/rex/file-picker.sh#L1-L74

Grepモード用プレビュー（`grep-preview.sh`）

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/tmux/scripts/grep-preview.sh#L1-L29

:::

### `dr`コマンドによる開発ワークスペース一括構築

Rex内で`dr`を実行すると起動するAIエージェント（`c` / `x` / `o` / `p` / `a`、デフォルト`c`）を選択でき、リポジトリ/worktree名でのタブリネームと4ペイン展開（上段にNeovim + NvimTreeとAIエージェント2ペイン、下段に10%シェル）を自動で行い、1つ目のエージェントペインへフォーカスします。

<div style="margin: 1.3rem 0;"><iframe src="https://www.youtube.com/embed/UKHp905755o?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0&amp;loop=1&amp;playlist=UKHp905755o" title="Rexのdrコマンド" loading="lazy" style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 6px;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

:::details 設定（dotfiles）

`dr()`関数本体

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/zsh/default.nix#L119-L156

エージェント起動用エイリアス定義

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/zsh/default.nix#L8-L9

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/zsh/default.nix#L20-L24

:::

### tmux互換のペイン分割・リサイズ・タブ / セッション操作

`.tmux.conf`で使っていた`Alt+/`（右分割）・`Alt+-`（下分割）・`Alt+Shift+h/j/k/l`（リサイズ）・`Alt+t`（ペインジャンプ）や、`Ctrl+k` / `Ctrl+s`プレフィックスのズーム・コピーモード・クローズ、`Alt`系のタブ/セッション切替をそのまま移植しています。

<div style="margin: 1.3rem 0;"><iframe src="https://www.youtube.com/embed/5hOO8rzxyDs?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0&amp;loop=1&amp;playlist=5hOO8rzxyDs" title="Rexのペイン分割とリサイズ" loading="lazy" style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 6px;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

:::details 設定（dotfiles）

`Ctrl+s` / `Ctrl+k`プレフィックスのキーバインド

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/rex/init.lua#L317-L343

`Alt`系のペイン分割・リサイズ・タブ / セッション操作

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/rex/init.lua#L361-L383

:::

### タブ横断ピッカー・タブ自動ソート・名前付きセッション作成

`Alt+w`（`pick_tab`）で全セッション横断のネイティブタブピッカー、`Alt+Shift+s`（`sort_tabs`）でタブのアルファベット順ソート、`Alt+Shift+n`（`new_named_session`）で入力ダイアログからの名前付きセッション作成ができます。

<div style="margin: 1.3rem 0;"><iframe src="https://www.youtube.com/embed/2eB8-gEr41s?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0&amp;loop=1&amp;playlist=2eB8-gEr41s" title="Rexのタブ自動ソートとタブ横断ピッカー" loading="lazy" style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 6px;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

:::details 設定（dotfiles）

タブ自動ソート（`sort_tabs` / `Alt+Shift+s`）

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/rex/init.lua#L147-L198

タブ横断ピッカー（`pick_tab` / `Alt+w`）

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/rex/init.lua#L200-L250

名前付きセッション作成（`new_named_session` / `Alt+Shift+n`）

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/rex/init.lua#L252-L295

:::

### `rex-workspaces`連携

`babarot/tap/rex-workspaces`と`ghq list --full-path`を組み合わせ、`Cmd+n`でリポジトリを選択し、`Ctrl+Cmd+n`でworktreeを作成します。選択・作成した場所で`dr`を起動し、Neovim・シェル・選択したAIエージェントを配置します。動画では、Claude CodeとNeovimを終了した後、`Workspaces: Finish Worktree`でworktreeを削除する様子も示しています。

<div style="margin: 1.3rem 0;"><iframe src="https://www.youtube.com/embed/nOEwt6s16Go?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0&amp;loop=1&amp;playlist=nOEwt6s16Go" title="Rexのworktree作成と削除" loading="lazy" style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 6px;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

:::details 設定（dotfiles）

`rex-workspaces`設定・キーバインド

https://github.com/shuntaka9576/dotfiles/blob/8493be3/home-manager/programs/rex/init.lua#L345-L359

Homebrewパッケージ定義（`babarot/tap` / `rex-workspaces` / `rex-app`）

https://github.com/shuntaka9576/dotfiles/blob/8493be3/nix-darwin/default.nix#L49-L53

https://github.com/shuntaka9576/dotfiles/blob/8493be3/nix-darwin/default.nix#L68

https://github.com/shuntaka9576/dotfiles/blob/8493be3/nix-darwin/default.nix#L126

:::

## スマートフォンでの操作体験

スマートフォンからのRex連携も、tmuxのような操作がスマートフォン向けに最適化されていて、フリックで分割された画面間を行き来できる仕組みが便利でした。

参考までに、スマートフォンではこのような操作になります。

<div style="margin: 1.3rem 0;"><iframe src="https://www.youtube.com/embed/hUcobt9Vfi0?autoplay=1&amp;mute=1&amp;playsinline=1&amp;rel=0&amp;loop=1&amp;playlist=hUcobt9Vfi0" title="Rexのスマホ操作" loading="lazy" style="width: 100%; max-width: 360px; aspect-ratio: 9 / 16; border: 0; border-radius: 6px;" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

動画と同じセッションをPCで表示すると、次のようになります。

![動画と同じセッションをPCで表示した画面](https://res.cloudinary.com/dkerzyk09/image/upload/v1797635495/blog/20261219-tmux-to-rex/d6lu366bpc3wilr1eyuo.png)

## さいごに

tmuxで自分がよく使っていたコマンドは、Rexに移植できました。

しばらくRexを使ってみようかなと思います。気になった点があったら、書きたいと思います。

## 参考

https://www.superlogical.com/rex/

https://tellme.tokyo/post/2026/12/16/rex/

https://github.com/shuntaka9576/dotfiles
