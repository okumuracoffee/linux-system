# Linux Programming Samples

## 1 gccについて

```

gcc -Wall -o io io.c -v

```
-vオプションつきでコンパイルすると、実行形式が作成されるまｄふぇの詳細が出力される。
以下に詳細を記載する

### コンパイラ情報

このUbuntuのgccがどのような設定でビルドされているか

```
Using built-in specs.
# GCCがビルド時に埋め込んだ設定(specファイル)を使用するという意味。
# つまり /usr/lib/gcc/.../specs など外部設定を参照せず内部デフォルト仕様を使う。

COLLECT_GCC=gcc
# 実際に実行されているドライバプログラムのパス。通常は単に gcc。

COLLECT_LTO_WRAPPER=/usr/lib/gcc/x86_64-linux-gnu/11/lto-wrapper
# LTO(Link Time Optimization)を行うための補助プログラムのパス。

OFFLOAD_TARGET_NAMES=nvptx-none:amdgcn-amdhsa
# オフロード(例えばGPU計算)でサポートしているターゲット名。
# nvptx=NVidia用PTX, amdgcn=AMD GPU用。

OFFLOAD_TARGET_DEFAULT=1
# デフォルトで1番目のオフロードターゲットを使う設定。

Target: x86_64-linux-gnu
# コンパイル出力の対象アーキテクチャ（64bit Linux, GNUツールチェイン）。

Configured with: ../src/configure -v
# 以下はgccをUbuntuがビルドした時のconfigureオプション群。
# つまりこの環境のgccがどんな機能を有効にしてコンパイルされたか。

 --with-pkgversion='Ubuntu 11.4.0-1ubuntu1~22.04.2'
# パッケージ名表記。

 --with-bugurl=file:///usr/share/doc/gcc-11/README.Bugs
# バグ報告のURL(ローカルファイル)。

 --enable-languages=c,ada,c++,go,brig,d,fortran,objc,obj-c++,m2
# 対応している言語。C, C++, Fortran, Goなど多数。

 --prefix=/usr
# インストール先の基本パス。

 --with-gcc-major-version-only
# メジャーバージョンのみのディレクトリ構成でインストール。

 --program-suffix=-11
# 実行ファイル名に -11 を付ける（例 gcc-11）。

 --program-prefix=x86_64-linux-gnu-
# 実行ファイル名にこのプレフィックスを付与。

 --enable-shared
# 共有ライブラリとしてlibgccなどを生成。

 --enable-linker-build-id
# ビルドIDを実行ファイルに埋め込む。

 --libexecdir=/usr/lib
# 内部補助バイナリの配置先。

 --without-included-gettext
# 内蔵gettextを使わずシステムのgettextを使用。

 --enable-threads=posix
# POSIXスレッドモデルを有効化。

 --libdir=/usr/lib
# ライブラリ格納ディレクトリ。

 --enable-nls
# 多言語化(Native Language Support)を有効に。

 --enable-bootstrap
# ブートストラップビルド(自分自身で再コンパイルして検証)。

 --enable-clocale=gnu
# GNUロケール実装を使う。

 --enable-libstdcxx-debug
# libstdc++のデバッグ版をビルド。

 --enable-libstdcxx-time=yes
# 時刻関連APIを有効化。

 --with-default-libstdcxx-abi=new
# 新しいC++ ABIをデフォルトに。

 --enable-gnu-unique-object
# ELFのunique symbol特性を有効。

 --disable-vtable-verify
# 仮想関数テーブル検証を無効化。

 --enable-plugin
# GCCプラグイン機能を有効。

 --enable-default-pie
# デフォルトでPIE（位置独立実行）を有効にする。Ubuntuのハードニング設定。

 --with-system-zlib
# システムのzlibを使用。

 --enable-libphobos-checking=release
# D言語ランタイムlibphobosをリリース設定でビルド。

 --with-target-system-zlib=auto
# ターゲットシステムのzlibを自動検出。

 --enable-objc-gc=auto
# Objective-Cのガーベジコレクション対応を自動。

 --enable-multiarch
# 複数アーキテクチャ(/usr/lib/x86_64-linux-gnu 等)対応。

 --disable-werror
# コンパイル警告をエラーにしない。

 --enable-cet
# CET(Control-Flow Enforcement Technology)を有効化。Intel CPUのセキュリティ機能。

 --with-arch-32=i686
# 32bit版のターゲットCPU指定。

 --with-abi=m64
# デフォルトABIは64bit。

 --with-multilib-list=m32,m64,mx32
# 32bit/64bit/x32のマルチライブラリをサポート。

 --enable-multilib
# 複数ABI(32/64)の共存を有効に。

 --with-tune=generic
# CPU最適化を「汎用x86-64」に。

 --enable-offload-targets=nvptx-none=... , amdgcn-amdhsa=...
# GPU向けオフロードターゲットのビルド先パス。

 --without-cuda-driver
# CUDAドライバを同梱しない。

 --enable-checking=release
# リリース用の内部整合性チェック設定。

 --build=x86_64-linux-gnu
 --host=x86_64-linux-gnu
 --target=x86_64-linux-gnu
# このGCCはx86_64上で動作し、同じx86_64向けにコンパイルする「ネイティブビルド」。

 --with-build-config=bootstrap-lto-lean
# LTOブートストラップを軽量構成で行う。

 --enable-link-serialization=2
# リンク時の並列化を制御するパラメータ。

Thread model: posix
# POSIXスレッドを使用。

Supported LTO compression algorithms: zlib zstd
# LTOの中間データを圧縮する際に使えるアルゴリズム。

gcc version 11.4.0 (Ubuntu 11.4.0-1ubuntu1~22.04.2)
# GCCの最終バージョン表示。


```

## コンパイルフェーズ

この部分は GCCドライバ → Cフロントエンド(cc1) の呼び出しログ。
ここで行われるのは「Cコードの構文解析 → 中間表現生成 → アセンブリ生成」です。

出力結果は /tmp/cc9yz6jp.s に保存され、
次のフェーズ（as -v --64 ...）でアセンブリ→オブジェクト変換に進みます。

```

COLLECT_GCC_OPTIONS='-Wall' '-o' 'io' '-v' '-mtune=generic' '-march=x86-64'
# gccドライバが内部的に保持しているコンパイルオプションの一覧。
# -Wall：警告をすべて表示
# -o io：出力ファイル名を io に指定
# -v：詳細出力モード（verbose）
# -mtune=generic：汎用x86_64向けに命令スケジューリングを最適化
# -march=x86-64：x86-64アーキテクチャの命令セットを使用してコード生成

/usr/lib/gcc/x86_64-linux-gnu/11/cc1
# cc1 は GCC の「Cコンパイラ本体」。
# ここで C ソース(io.c)がアセンブリコードに変換される。
# gcc はドライバであり、実際のコンパイル作業はこの cc1 プログラムが行う。

 -quiet
# 冗長なバナー表示を抑制（静かなモード）。
# ただし -v と併用されているため、必要な情報は表示される。

 -v
# 詳細情報を出力。
# include パスや使用オプションなどを表示する。

 -imultiarch x86_64-linux-gnu
# マルチアーキテクチャ対応用のヘッダ探索パスを指定。
# 具体的には /usr/include/x86_64-linux-gnu などを include パスに追加する。

 io.c
# コンパイル対象ソースファイル。
# このファイルをC言語として読み込み、字句解析・構文解析・中間表現(IR)生成を行う。

 -quiet
# （再び出ている）cc1 内部の段階での静音フラグ。
# 同様に、不要な標準出力を抑える設定。

 -dumpbase io.c
# デバッグ出力や中間ファイル（例: .s, .o）生成時のベース名を指定。
# これにより出力ファイル名の基準が io.c になる。

 -dumpbase-ext .c
# ファイル拡張子（.c）を中間出力処理の際に利用する。
# これにより、同名で拡張子違いのファイルを区別できる。

 -mtune=generic
# CPUの最適化対象（スケジューリング最適化対象）を汎用的な x86-64 に設定。
# 実行互換性を重視する設定（特定のCPU命令を使いすぎない）。

 -march=x86-64
# 実際に生成する命令セットアーキテクチャを指定。
# ここではx86-64命令（SSE2まで標準で含む）を使用してコードを出力する。

 -Wall
# 主要な警告をすべて有効化する。
# これにより潜在的なミス（未使用変数、初期化忘れなど）を警告する。

 -version
# コンパイラバージョンや内部構成情報を出力。
# これは -v により暗黙的に追加された。

 -fasynchronous-unwind-tables
# 例外発生時やデバッグ用の「アンワインドテーブル」を非同期に生成。
# スタックトレース復元などに必要な情報を埋め込む。
# これにより GDB や backtrace() で関数呼び出し履歴が分かるようになる。

 -fstack-protector-strong
# スタック領域へのバッファオーバーフローを検知する保護機構を有効化。
# Ubuntuではデフォルトで有効。
# 関数の終了時にcanary（番犬値）をチェックして改ざんを検出。

 -Wformat-security
# printfやscanfなどのフォーマット文字列脆弱性を検出。
# 外部入力をフォーマット文字列に直接渡した場合に警告を出す。

 -fstack-clash-protection
# Stack Clash攻撃（大量スタック確保によるページ連続領域乗っ取り）対策。
# 関数呼び出し時にページごとにガードアクセスを入れる。

 -fcf-protection
# Control-Flow Protection (CET: Intelの制御フロー保護機構)を有効化。
# CPUレベルのジャンプ先検証機能（Indirect Branch Tracking等）をサポートする。

 -o /tmp/cc9yz6jp.s
# 出力先ファイルの指定。
# ここではC→アセンブリ変換結果を一時ファイル(/tmp/cc9yz6jp.s)に出力。
# 次の段階（as）がこのファイルを読み取ってオブジェクトファイル(.o)に変換する。

```

## C17コンパイラ詳細

```
GNU C17 (Ubuntu 11.4.0-1ubuntu1~22.04.2) version 11.4.0 (x86_64-linux-gnu)
compiled by GNU C version 11.4.0,
GMP version 6.2.1, MPFR version 4.1.0, MPC version 1.2.1, isl version isl-0.24-GMP

GGC heuristics:
 --param ggc-min-expand=100
 --param ggc-min-heapsize=131072

```

インクルードディレクトリ探索パス

```
ignoring nonexistent directory "/usr/local/include/x86_64-linux-gnu"
ignoring nonexistent directory "/usr/lib/gcc/x86_64-linux-gnu/11/include-fixed"
ignoring nonexistent directory "/usr/lib/gcc/x86_64-linux-gnu/11/../../../../x86_64-linux-gnu/include"

#include "..." search starts here:
#include <...> search starts here:
 /usr/lib/gcc/x86_64-linux-gnu/11/include
 /usr/local/include
 /usr/include/x86_64-linux-gnu
 /usr/include
End of search list.

```

## アセンブルフェーズ (as)

```
as -v --64 -o /tmp/ccZMxU9s.o /tmp/cc9yz6jp.s

GNU アセンブラ バージョン 2.38 (x86_64-linux-gnu)
BFD バージョン (GNU Binutils for Ubuntu) 2.38 を使用

```

# リンクフェーズ

```
COMPILER_PATH=/usr/lib/gcc/x86_64-linux-gnu/11/:/usr/lib/gcc/x86_64-linux-gnu/  # cc1/as/ld など内部コンポーネントを探す検索パス（実行ファイル群の場所）
LIBRARY_PATH=/usr/lib/gcc/x86_64-linux-gnu/11/:                               # リンカがライブラリ(.so/.a)を探す基点パス。以降は候補が優先順で並ぶ
              /usr/lib/gcc/x86_64-linux-gnu/11/../../../x86_64-linux-gnu/:    # マルチアーチの標準ライブラリディレクトリ（x86_64 専用）
              /usr/lib/gcc/x86_64-linux-gnu/11/../../../../lib/:              # より上位の /lib 系ディレクトリ
              /lib/x86_64-linux-gnu/:                                         # システム標準の 64bit ライブラリ
              /lib/../lib/:                                                   # リンク時の相対解決用（/lib からの ../lib）
              /usr/lib/x86_64-linux-gnu/:                                     # /usr 側の 64bit ライブラリ
              /usr/lib/../lib/:                                               # /usr/lib から見た ../lib
              /usr/lib/gcc/x86_64-linux-gnu/11/../../../:                     # GCC バージョン階層を遡った共通ライブラリ領域
              /lib/:                                                          # 汎用の /lib
              /usr/lib/                                                       # 汎用の /usr/lib

COLLECT_GCC_OPTIONS='-Wall' '-o' 'io' '-v' '-mtune=generic' '-march=x86-64' '-dumpdir' 'io.'  # gcc ドライバが収集した最終オプション（警告、出力名、詳細表示、最適化ターゲット、ダンプ出力先など）

/usr/lib/gcc/x86_64-linux-gnu/11/collect2                                      # ld をラップする GCC のリンカドライバ（後段で実リンカを呼ぶ）
 -plugin /usr/lib/gcc/x86_64-linux-gnu/11/liblto_plugin.so                     # LTO 用プラグインを有効化
 -plugin-opt=/usr/lib/gcc/x86_64-linux-gnu/11/lto-wrapper                       # LTO のラッパ実行ファイル指定
 -plugin-opt=-fresolution=/tmp/cc6fv1o3.res                                     # LTO のシンボル解決情報ファイル
 -plugin-opt=-pass-through=-lgcc                                                # 指定ライブラリを素通し（ld へそのまま渡す）
 -plugin-opt=-pass-through=-lgcc_s                                              # 同上（libgcc_s）
 -plugin-opt=-pass-through=-lc                                                  # 同上（libc）
 -plugin-opt=-pass-through=-lgcc                                                # 同上（再掲：libgcc）
 -plugin-opt=-pass-through=-lgcc_s                                              # 同上（再掲：libgcc_s）
 --build-id                                                                     # 実行ファイルにビルドIDを埋め込む
 --eh-frame-hdr                                                                 # 例外処理/スタック巻き戻し用のヘッダを付与
 -m elf_x86_64                                                                  # 出力の ELF フォーマット（x86_64）
 --hash-style=gnu                                                               # シンボルハッシュ形式を gnu スタイルで
 --as-needed                                                                    # 参照が無い共有ライブラリはリンクしないポリシー
 -dynamic-linker /lib64/ld-linux-x86-64.so.2                                    # 実行時に使われる動的リンカの指定
 -pie                                                                            # 位置独立実行ファイル(PIE)としてリンク（ASLR 対応のハードニング）
 -z now                                                                          # 起動時に全シンボルを即時解決（遅延解決無効化）
 -z relro                                                                        # 再配置後に一部セクションを読み取り専用に（RELROハードニング）
 -o io                                                                           # 出力ファイル名
 /usr/lib/gcc/x86_64-linux-gnu/11/../../../x86_64-linux-gnu/Scrt1.o             # PIE 用のスタートアップオブジェクト（非PIEなら crt1.o）
 /usr/lib/gcc/x86_64-linux-gnu/11/../../../x86_64-linux-gnu/crti.o              # C ランタイム初期化用プロローグ（.init 段の枠）
 /usr/lib/gcc/x86_64-linux-gnu/11/crtbeginS.o                                   # 静的コンストラクタ/デストラクタ登録開始（S=shared/PIE 系）
 -L/usr/lib/gcc/x86_64-linux-gnu/11                                            # ライブラリ検索パスの追加（優先順）
 -L/usr/lib/gcc/x86_64-linux-gnu/11/../../../x86_64-linux-gnu                  # 同上（マルチアーチ用）
 -L/usr/lib/gcc/x86_64-linux-gnu/11/../../../../lib                            # 同上（上位 /lib）
 -L/lib/x86_64-linux-gnu                                                       # 同上（システム標準 64bit）
 -L/lib/../lib                                                                 # 同上（/lib からの ../lib）
 -L/usr/lib/x86_64-linux-gnu                                                   # 同上（/usr 側 64bit）
 -L/usr/lib/../lib                                                             # 同上（/usr/lib からの ../lib）
 -L/usr/lib/gcc/x86_64-linux-gnu/11/../../..                                   # 同上（GCC ツリーを遡った共通パス）
 /tmp/ccZMxU9s.o                                                                # 直前の as が生成したオブジェクトファイル（自分のコード）
 -lgcc                                                                          # GCC ランタイム（除算補助など低レベル処理）
 --push-state --as-needed -lgcc_s --pop-state                                   # 必要時のみ libgcc_s（共有版）をリンク
 -lc                                                                            # glibc（標準Cライブラリ）
 -lgcc                                                                          # 再度 libgcc（静的/補助）
 --push-state --as-needed -lgcc_s --pop-state                                   # 必要時のみ libgcc_s（共有版）を追加
 /usr/lib/gcc/x86_64-linux-gnu/11/crtendS.o                                     # 静的コンストラクタ/デストラクタ登録終端
 /usr/lib/gcc/x86_64-linux-gnu/11/../../../x86_64-linux-gnu/crtn.o              # C ランタイム終了処理用エピローグ（.fini 段の枠）


```

## 出力ファイル

```
出力: io
形式: PIE (Position-Independent Executable)
リンク: glibc, libgcc, ld-linux-x86-64.so.2

```
