# Karotter Make it a Quote

Karotter上で動作する、非公式のMake it a Quote Botです。

このBotは、既存のサービスである[Make it a Quote](https://miq.moe/ja-JP)へのオマージュとして作成された非公式サービスです。元のサービスおよびその運営者とは関係ありません。

利用する前に、[利用規約](terms.md)と[プライバシーポリシー](privacy_policy.md)を確認してください。

## 使い方

画像にしたい投稿へ返信するか、その投稿を引用して、本文に次のメンションを入れてください。

```text
@Make_it_a_Quote
```

対象投稿は、次の優先順位で決まります。

1. メンション投稿の返信元
2. メンション投稿の引用元

返信元も引用元もない投稿でメンションだけしても、画像は生成されません。

生成できるのは、Botから確認できる公開投稿だけです。非公開アカウントの投稿、公開範囲が限定された投稿、コミュニティ投稿、期限切れの投稿、本文が空の投稿は生成されません。

対象投稿に年齢制限やR18設定がある場合、生成投稿にもその制限を引き継ぎます。対象投稿の内容が自動判定に該当した場合も、画像は生成されません。

## 生成オプション

メンションの後ろにオプションを付けると、その回だけ見た目を変更できます。

```text
@Make_it_a_Quote color white serif
```

### アイコン

- `color`、`colour`、`c`: カラーアイコン
- `monochrome`、`mono`、`m`: モノクロアイコン

初期設定はモノクロです。

### 背景

- `white`、`whiteback`、`wb`、`w`: 白背景
- `black`、`blackback`、`bb`、`b`: 黒背景

初期設定は黒背景です。

### フォント

- `mplus`
- `dot`
- `serif`
- `yuji`

初期設定は`mplus`です。

オプションの区切りには、空白、ハイフン、カンマ、`|`、全角空白、`、`が使えます。メンション直後の最大8語までを読み取ります。

## コマンド

コマンドは、メンションの後ろに`cmd`または`command`を付けて使います。

```text
@Make_it_a_Quote cmd
@Make_it_a_Quote command
```

コマンド一覧を返信します。

### 設定

```text
@Make_it_a_Quote cmd set
@Make_it_a_Quote cmd setting
```

設定できる項目を返信します。

```text
@Make_it_a_Quote cmd set color
@Make_it_a_Quote cmd set mono
@Make_it_a_Quote cmd set white
@Make_it_a_Quote cmd set black
@Make_it_a_Quote cmd set font serif
@Make_it_a_Quote cmd set enable
@Make_it_a_Quote cmd set disable
```

アイコン、背景、フォントの設定は、設定したユーザーが生成を依頼した時に適用されます。生成オプションを直接指定した場合は、その指定が優先されます。

`enable`と`disable`は、自分の投稿を生成されることの許可・不許可です。`disable`に設定したユーザーの投稿は、他のユーザーが依頼しても生成されません。

現在の設定は次で確認できます。

```text
@Make_it_a_Quote cmd get
```

## 生成画像の削除

生成画像を添付した投稿へ、次のどちらかで返信すると削除できます。

```text
@Make_it_a_Quote delete
@Make_it_a_Quote del
```

削除できるのは、生成を依頼したユーザーと、元投稿者だけです。それ以外のユーザーが送っても削除されません。

この削除機能で削除できるのは、Botが生成記録を保存している投稿だけです。記録がない投稿は削除できません。

## 反応しない場合

次の場合は、画像生成、コマンド、削除のいずれにも反応しません。

- サービスBANされているユーザーがメンションした場合
- サービスBANされているユーザーの投稿を生成しようとした場合
- Botアカウントがメンションした場合

## データの取り扱い

Botは、生成、設定、削除、利用制限のために、KarotterのユーザーID、投稿ID、設定内容、生成記録、サービスBAN記録などを運営者のPCへ保存します。

生成時には、対象投稿の本文、ユーザー名、表示名、アイコンを使用します。生成画像と対象投稿の情報は、運営確認のため、運営者が管理するDiscordへログとして送信されます。

詳しくは[プライバシーポリシー](privacy_policy.md)を確認してください。

## 運営

BluePision

代表者: 鳩/てぃ

問い合わせ先: [Discordサポートサーバー](https://discord.gg/wj7XvRQMC2)
