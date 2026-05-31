---
event: 関西Ruby会議09
event_url: https://regional.rubykaigi.org/kansai09/
event_theme: 照(Illuminate)
session_format: fixed at 20mins
conference_date: 2026-07-18
submitted_on: 2026-05-10
status: rejected
---

## Title( 公開されるタイトルです。目を引く興味深いものが好ましいです。60文字以内。)

デバッガで照らすCRubyのしくみ

## Abstract (あなたのプロポーザルについての、公開される簡潔で魅力的な説明文です。600文字以内です。)

私はRubyKaigiでCRubyの話を聞くたびに、もっと内部のしくみを理解したいという気持ちが強くなっていました。しかしCRubyのソースコードを開いてみても、C言語の壁やコードベースの大きさに圧倒されてなかなか読み進められませんでした。
そんなとき、Ruby Hack Challengeというハンズオンがきっかけで、デバッガを使ってCRubyを動かすようになりました。そうすると、ソースコードを読むだけでは理解できなかったCRubyの内部動作が理解できるようになり、CRubyに対する興味がより大きくなりました。
このトークでは、デバッガを使ってCRubyの内部動作を追う方法を紹介します。CRubyの内部に興味はあるけれど、どこから手をつければいいか分からないという方のきっかけになれば幸いです。

## Details (あなたのプロポーザルについての概要、成果、対象者など、関連する詳細があれば含めてください。)

### 想定する聞き手

- CRuby内部のしくみに興味はあるが、どこから手をつければいいか分からない方
- GDBなどのデバッガを使ったことがない方

### 内容

1. CRubyへの入口としてのデバッガ(2分)
  - RubyKaigiでCRubyの話を聞くけど、理解するのが難しい
  - なぜ難しいのか
    - CRubyの処理の流れを理解できていない
      - (これは「2. CRubyの言語処理の流れ」で説明)
    - CRubyのコードを読もうとするとC言語の壁がある
  - デバッガを使うと何が嬉しい？
    - C言語を完全に理解していなくてもデバッガで処理を進められる
      - プリプロセッサ、マクロ、ポインタ、構造体など
    - RubyKaigiや書籍で学んだ概念が具体的なイメージとして繋がる
2. CRubyの言語処理の流れ(3分)
  - Lexer
    - ソースコードを受け取り、トークン列を出力する
    - irb上で`Prism.lex("puts 'hello'")`を実行して確認できる

```
irb(main):001> Prism.lex("puts 'hello'")
=> 
...(省略)
  [[IDENTIFIER(1,0)-(1,4)("puts"), 32],
   [STRING_BEGIN(1,5)-(1,6)("'"), 32],
   [STRING_CONTENT(1,6)-(1,11)("hello"), 32],
   [STRING_END(1,11)-(1,12)("'"), 2],
   [EOF(1,12)-(1,12)(""), 2]],
 @warnings=[]>
```

  - Parser
    - トークン列を受け取り、ASTを出力する
    - `ruby --dump=parsetree -e "puts 'hello'"`でASTを確認できる

```
utsubo% ruby --dump=parsetree -e "puts 'hello'"
@ ProgramNode (location: (1,0)-(1,12))
+-- locals: []
+-- statements:
    @ StatementsNode (location: (1,0)-(1,12))
    +-- body: (length: 1)
        +-- @ CallNode (location: (1,0)-(1,12))
            +-- CallNodeFlags: ignore_visibility
            +-- receiver: nil
            +-- call_operator_loc: nil
            +-- name: :puts
            +-- message_loc: (1,0)-(1,4) = "puts"
            +-- opening_loc: nil
            +-- arguments:
            |   @ ArgumentsNode (location: (1,5)-(1,12))
            |   +-- ArgumentsNodeFlags: nil
            |   +-- arguments: (length: 1)
            |       +-- @ StringNode (location: (1,5)-(1,12))
            |           +-- StringFlags: nil
            |           +-- opening_loc: (1,5)-(1,6) = "'"
            |           +-- content_loc: (1,6)-(1,11) = "hello"
            |           +-- closing_loc: (1,11)-(1,12) = "'"
            |           +-- unescaped: "hello"
            +-- closing_loc: nil
            +-- equal_loc: nil
            +-- block: nil
```

  - Compiler
    - ASTを受け取り、ISeqを出力する
    - `ruby --dump=insns -e "puts 'hello'"`でISeqを確認できる

```
utsubo% ruby --dump=insns -e "puts 'hello'"
== disasm: #<ISeq:<main>@-e:1 (1,0)-(1,12)>
0000 putself                                                          (   1)[Li]
0001 putchilledstring                       "hello"
0003 opt_send_without_block                 <calldata!mid:puts, argc:1, FCALL|ARGS_SIMPLE>
0005 leave
```

  - VM
    - ISeqを受け取り、実行する
    - 実行結果しか見れない
    - デバッグだと内部の動作を見れる
3. CRubyの主要な処理のコールツリー(2分)
  - 主要な部分だけ抜き出すと意外とシンプル

```
- main
  - rb_main
    - ruby_options
      - ruby_process_options
        - process_options
          - process_script (Lramaの場合) 構文解析()
          - prism_script (Prismの場合) 構文解析
          - pm_iseq_new_main (Prismの場合) コンパイル
          - rb_iseq_new_main (Lramaの場合) コンパイル
    - ruby_run_node VMで実行
```

4. デバッガでVMの内部を追う(11分)

ここでは題材のRubyソースコードに対応するISeqがVMでどのように実行されているか、内部の動きを時系列順に紹介します。以下の()内に書かれている文言はスライドでソースコード+デバッガによる値の確認結果を見せる予定の内容です。

  - 題材

greet.rb
```
def greet
  puts "hello"
end
greet
```

  - デバッグを進める
    - (ruby_run_nodeの前まで処理を進めて、デバッガで引数のISeqの中身を確認する)

```
(gdb) call rb_io_write(rb_stdout, rb_iseq_disasm((const rb_iseq_t *)n))
== disasm: #<ISeq:<main>@../test.rb:1 (1,0)-(4,5)>
0000 definemethod                           :greet, greet             (   1)[Li]
0003 putself                                                          (   4)[Li]
0004 opt_send_without_block                 <calldata!mid:greet, argc:0, FCALL|VCALL|ARGS_SIMPLE>
0006 leave

== disasm: #<ISeq:greet@../test.rb:1 (1,0)-(3,3)>
0000 putself                                                          (   2)[LiCa]
0001 putchilledstring                       "hello"
0003 opt_send_without_block                 <calldata!mid:puts, argc:1, FCALL|ARGS_SIMPLE>
0005 leave                                                            (   3)[Re]
```

  - 命令ディスパッチ(vm_exec_core関数)
    - insns.defに各命令の処理内容が記載されている
    - 各命令に対応する命令ハンドラ(Cで書かれた処理内容)が呼び出される
    - (命令ハンドラにブレークポイントを設定して、そこまで処理を進める)
    - (実際に各命令に対応した命令ハンドラが実行されることをデバッガで確認する)
  - VALUEスタック
    - 命令ハンドラによってVALUEスタックに値がスタックされる
    - (以下のspの変化をGDBで確認する)
      - 命令がスタックに値をプッシュするときspが上に移動する
      - putself実行後: selfがスタックに積まれspが移動する
      - putchilledstring実行後: 文字列がスタックに積まれspが移動する
      - 命令がスタックから値をポップするときspが下に移動する
        - opt_send_without_block実行後: スタックから値が取り出されspが移動する
  - コントロールフレームスタック
    - スコープが変わるたびにコントロールフレームが積まれる
      - メソッド呼び出し、ブロック、クラス定義など
    - (以下のcfpの値をGDBで確認する)
      - greetが呼ばれるときcfpが移動する瞬間を確認する
      - leaveが実行されるとcfpが元に戻る瞬間を確認する
5. デバッガを使うことで得られた気づき(2分)
  - 期待と違う動きに気づくことができる
  - C言語の正確な知識がなくても、観たい箇所から理解を始められる
    - 命令ハンドラにブレークポイントを貼るだけで、スタックの変化という具体的な動作が見える
  - 「読む」から「動かして確かめる」へ、CRubyとの向き合い方が変わる

## Pitch (このプロポーザルを採択すべき理由と、あなたがそのテーマで講演するにふさわしい理由を説明してください。)

### このプロポーザルを採択すべき理由

私は今回のテーマである「照」から「見えづらいCRubyの仕組みに光を当てる」という解釈をしました。CRubyのデバッガであるGDBはまさにその道具であり、このプロポーザルのタイトルと直接対応しています。

またRubyのソースコードを読む際にはdebug gemなどのデバッガがよく使用されますが、CRubyの文脈ではデバッガを使って動かすという話をあまり聞きませんでした。特にVMの動きを観察するためのRubyコマンドは存在せず、デバッガを使うことで初めてその動作を目で確認できます。デバッガを使ってCRubyのしくみを追う方法を講演することでCRubyを動かすという心理的な敷居を下げ、結果的にCRubyの構造に興味を持つ人が増えることを期待しています。

### 私が講演するにふさわしい理由

私はRubyKaigi 2025に参加した後、CRubyのしくみをもっと理解したいという想いから[Shikumi.rb](https://shikumirb.connpass.com/)というコミュニティを立ち上げました。このコミュニティでは『Rubyのしくみ』を読み進めながら、[LR parser 101](https://github.com/yui-knk/lr-parser-101)や[Ruby Hack Challenge](https://github.com/ko1/rubyhackchallenge)など実際に手を動かして理解することを大事にしています。参加者と一緒に読み進める中で、理論だけでなく実際にソースコードを動かして確認することで初めてしくみが腑に落ちるという経験をしました。
このコミュニティ活動を通じて得た経験があるからこそ、私がこのテーマで講演するにふさわしいと考えています。

## Your Name (公開して問題ない名前もしくはID)

utsubo

## Speaker Bio (あなたについて、500文字以内の短い、発表内容に関連する詳細を記入してください。)

Rubyの仕組みを学ぶためのコミュニティであるShikumi.rbを共同主催しています。RubyKaigi 2026に参加する少し前にRuby Hack Challengeに取り組んでCRubyのデバッグ方法を学んでからは、CRubyのソースコードを読むことにハマっています。
