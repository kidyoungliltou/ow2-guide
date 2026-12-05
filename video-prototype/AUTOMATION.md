# 脳トレショートの自動投稿

## しくみ（毎週日曜の夜に自動で動く）
1. クラウドの Claude が、翌週（月〜日）の21本を作る。声は Mac で作っておいた VOICEVOX の音声（`voicebank/`）を使う
2. vidIQ に動画を送り、YouTube の予約投稿（毎日 7時・12時・18時、公開）の下書きを作る
3. スマホに通知が届く →「OK」と返信すると予約が確定する
   （vidIQ のルールで、公開の前に本人の確認が必要。返信がなければ何も公開されない）

費用: vidIQ の YouTube 投稿は無料（クレジットを使わない）。Claude の利用枠は少し使う。

## 最初に1回だけやること
1. Mac で声のファイルを作って送る（VOICEVOX を起動してから）
   ```
   cd ~/ow2-guide/video-prototype
   git pull
   python3 noutore.py --make-bank
   git add voicebank && git commit -m "音声バンクを追加" && git push
   ```
   セリフは全部で165個 × 声のセット2つ。数分かかる
2. vidIQ に脳トレのチャンネルをつなぐ（Claude が出すリンクを開いて許可する）
3. YouTube Studio
   - チャンネル名を変える
   - 設定 → チャンネル → 詳細設定 → 視聴者 で「いいえ、子ども向けではありません」

## セリフや声を変えたとき
`noutore.py` のセリフや `VOICE_SETS` を変えたら、1 の `--make-bank` をやり直して送る。
足りないセリフがあると、自動の回がエラーで止まって知らせが来る。
