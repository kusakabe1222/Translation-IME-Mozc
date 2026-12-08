# Changelog

[日本語](#変更履歴)

## 3.34.6345.100 (first release)

The first public release of Translation IME, built on Mozc 3.34.6345.

- Tap **Shift** while composing Japanese to see it in up to 17 languages in the
  candidate window. Languages appear as they arrive; **Enter** or **1 – 9** inserts one.
- Select text and press **Shift + Henkan** to translate it: other languages into
  Japanese, Japanese into your languages. **Enter** replaces the selection. Works in
  TSF applications and, for long selections too, in standard Windows edit controls.
- Translations by DeepL or Google Cloud Translation with your own API key. Keys are
  stored encrypted (AES-256-GCM, protected by the TPM when available and by DPAPI).
- Translation is off in password and PIN fields. No telemetry.
- Settings app and messages in English and Japanese, following the Windows display
  language.
- Installs next to Mozc or Google Japanese Input: its own name, folders and identifiers.
- Diagnostic trace for troubleshooting (key codes only, never text), off by default.

---

## 変更履歴

## 3.34.6345.100 (最初のリリース)

Mozc 3.34.6345 をもとにした Translation IME の最初の公開版です。

- 日本語の入力中に **Shift** を押して離すと、最大 17 言語の訳を候補ウィンドウに表示します。
  届いた言語から順に表示し、**Enter** か **1 – 9** で挿入します。
- 文字を選択して **Shift + 変換** を押すと、選択範囲を翻訳します (外国語は日本語に、
  日本語は設定した言語に)。**Enter** で選択範囲を置き換えます。TSF 対応アプリに加え、
  Windows 標準の入力欄では長い選択範囲にも対応します。
- 翻訳には DeepL または Google Cloud Translation を、ご自身の API キーで使います。
  キーは暗号化して保存します (AES-256-GCM、TPM があれば TPM と DPAPI で保護)。
- パスワード欄と PIN 欄では翻訳しません。利用状況の送信はありません。
- 設定アプリとメッセージは、Windows の表示言語に合わせて英語か日本語で表示します。
- 独自の名前・フォルダー・識別子を使うため、Mozc や Google 日本語入力と同時に入れられます。
- 問題を調べるための診断トレース (キーコードのみ、文字は記録しない) を用意しました。通常はオフです。
