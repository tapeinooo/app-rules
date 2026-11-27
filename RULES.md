# 自分用アプリの共通ルール

tapeinooo の自分用 Android アプリ・ウィジェットを Claude Code で作るときの決まり。
新しく作るときも、今あるアプリを直すときも、これに合わせる。見本は `tapeinooo/lecture-notes`（たぺいノート）。

ルールを変えたいときは、このファイルを直す（各アプリには写さない。各アプリの CLAUDE.md はここを指すだけ）。

---

## 1. ビルドとリリース（GitHub で自動）

- ビルドは GitHub Actions で行う。Mac で手作業のビルド・リリースはしない（スマホから頼むだけで新しい版が出せるように）。
- ワークフローは `templates/build.yml` をそのまま `.github/workflows/build.yml` に置く。
  - どのブランチへの push でもビルドする（壊れていないかの確認）。
  - **main への push だけ** Releases に出す。タグは `v1.0.<通し番号>`、添付は `<リポジトリ名>-v1.0.<番号>.apk`、説明は変更の記録（コミットのメッセージ）。
- 変更の記録（コミットのメッセージ）は日本語で、何が変わったかが利用者に分かるように書く（そのまま更新の知らせに出る）。
- Android の SDK は Claude Code の作業場所にないことが多い。ビルドが通るかは GitHub Actions の結果で確かめ、失敗したらログを読んで直す。

## 2. 版の番号（自動）

- `versionCode` = GitHub Actions の通し番号、`versionName` = `1.0.<通し番号>`。手で上げない。
- `app/build.gradle.kts`：

```kotlin
// GitHub Actions の実行番号を版の番号にする（Releases のタグ v1.0.<番号> と同じ）
val buildNumber = (project.findProperty("buildNumber") as String?)?.toIntOrNull() ?: 1
android {
    defaultConfig {
        versionCode = buildNumber
        versionName = "1.0.$buildNumber"
    }
    buildFeatures { buildConfig = true }
}
```

- 今の版の番号は、アプリのホーム画面（ウィジェットは設定画面）にいつも小さく出す。

## 3. 署名の鍵

- アプリごとに専用の鍵を1つ作り、**ずっと同じ鍵**を使う（鍵が変わると上書きで更新できず、アンインストール＝データが消える）。
- 鍵はリポジトリの `app/release.keystore` に置き、パスワードは `build.gradle.kts` に書く（自分用なので手軽さを優先。公開のリポジトリでは誰でも見られるが、偽のアプリを作られても自分のリポジトリには書き込めず、アプリは自分のリポジトリからしか更新を取らない）。
- 作り方（Claude Code の作業場所で作ってよい）：

```sh
keytool -genkeypair -v -keystore app/release.keystore -alias <名前> -keyalg RSA -keysize 2048 -validity 36500 \
  -storepass <パスワード> -keypass <パスワード> -dname "CN=<名前>"
```

```kotlin
signingConfigs {
    create("release") {
        storeFile = file("release.keystore")
        storePassword = "<パスワード>"; keyAlias = "<名前>"; keyPassword = "<パスワード>"
    }
}
buildTypes {
    release { signingConfig = signingConfigs.getByName("release") }
    debug { signingConfig = signingConfigs.getByName("release") }
}
```

- 縮小（R8）はオンにする（`isMinifyEnabled = true`、`isShrinkResources = true`、`templates/proguard-rules.pro`）。入れたあとに動かない所が出たら、keep の規則を足す。

## 4. アプリの中の更新（どのアプリも同じ作り）

- 部品は `templates/Updater.kt`（取ってくる・入れる）と `templates/UpdateUi.kt`（画面）。`<package>`・`<repo>` を置き換えて使う。
- 動き：
  1. 起動時に `Updater.check()` を IO スレッドで呼び、GitHub の最新リリースのタグの番号が今の `versionCode` より大きければ知らせる。
  2. ホーム画面のいちばん上に `UpdateBanner()`（新しい版があるときだけ。変更の内容と「更新する」）。
  3. 設定のいちばん上（タブがあれば「よく使う」の上）に `UpdateSection()`（今の版と「更新を確認」）。
  4. 「更新する」→ 進み具合を出しながらダウンロード → インストール画面。「この提供元のアプリを許可」がまだならその画面へ案内する。
- 必要なもの（AndroidManifest.xml）：

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />
<provider
    android:name="androidx.core.content.FileProvider"
    android:authorities="${applicationId}.files"
    android:exported="false"
    android:grantUriPermissions="true">
    <meta-data android:name="android.support.FILE_PROVIDER_PATHS" android:resource="@xml/file_paths" />
</provider>
```

`res/xml/file_paths.xml`：`<paths><cache-path name="cache" path="." /></paths>`

- 自動でこっそり入れ替えることはしない（必ず利用者が「更新する」を押す）。
- リポジトリは公開にする（非公開だとログインなしでは Releases を取れず、アプリの中の更新が動かない）。

## 5. 個人情報と秘密

- コミットの作者は `tapeinooo <tapeinooo@users.noreply.github.com>`（本当のメールアドレスを出さない）。作業場所で最初に設定する：
  `git config user.name tapeinooo && git config user.email tapeinooo@users.noreply.github.com`
- API キーなどの秘密はリポジトリに入れない。アプリの設定画面で入れてもらい、端末の中だけに保存する。チャットに貼ってもらわない。
- 記録のデータ（録音・日記・数値など）は端末の中に置く。外に送るのは、利用者が決めた所（自分の Google ドライブなど）だけ。
- 通信は必要なことだけに使い、README に何のために通信するかを書く。

## 6. 画面の約束

- 日本語はやさしく短く。言葉より分かりやすいアイコンを使う。
- 確定（✓）は右端（右利き）。やめる（✕）はその左。
- なるべく別の窓（ダイアログ）を開かず、その場で入力・確認する。
- 消す・止めるなど戻せない操作は、その場で一度確かめる（または「元に戻す」を出す）。消したものはできればゴミ箱に入れ、しばらく戻せるようにする。
- 大事なボタンは上の方に置く。

## 7. 各アプリに置くもの

- `CLAUDE.md`：`templates/CLAUDE.md` をもとに、アプリの説明を足す。
- `README.md`：何をするアプリか・入れ方・更新・通信の使い道・注意。

## 8. 今あるアプリをこのルールに合わせるとき

- 署名の鍵が変わると、一度アンインストールが要る（データが消える）。先にアプリのバックアップ（書き出し）をしてもらう。
- Mac の debug 鍵（`~/.android/debug.keystore`、パスワード `android`、別名 `androiddebugkey`）で署名していたアプリは、その鍵をリポジトリに移せば鍵が変わらず、アンインストールせずに切り替えられる（Mac から入れてもらう必要がある）。
- 版の番号を自動に切り替えるときは、今の versionCode より通し番号が小さいと更新できない。そのときは `-PbuildNumber` に足す数（例：`${{ github.run_number }} + 100`）を決めて、このルールの例外として CLAUDE.md に書く。
