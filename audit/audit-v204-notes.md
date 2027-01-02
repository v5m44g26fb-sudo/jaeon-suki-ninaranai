# v204 顔総ざらい＋UI底上げ第2段（2027-01-02）

## 顔の総ざらい
- 対象：assets の生成画像66点（favicon含む）。顔が判別できる29点を全キャストの元の参照と照合
  - なお：~/workspace/profile-inbox/nao-photos-20261104/ の実写真5点＋特徴シート
  - ジェオン：av-jaeon-gen.jpg＋特徴シート（jaeon-candidates-20261128/feature-sheet.md）
  - ビンナ／ソルア／ドヒョク：各アバター（av-bitna-gen2／av-sola-gen2／av-dohyuk-gen）
- 作り直し2点（いずれもソルア。アバター基準より顔が長く別人寄り。2点同士は一致していたが基準とズレ）：
  - ig-sola-library.jpg（IG投稿 sola1／フィード表示、図書館・白ブレザー）
  - ig-sola-street.jpg（IG投稿 sola2、夕方の街角・白ブレザー）
  - 構図・衣装・背景を維持し、アバターの顔立ち（丸みのある頬・顎の実際の proportions、過剰な丸め／痩せさせなし）へ内蔵生成で作り直し。元寸法540×1080に合わせて差し替え
  - 元画像：hidden_files/face-audit-v204/originals/、生成候補：hidden_files/face-audit-v204/candidates/
- 据え置き27点：ジェオン9点（chisel／statue／walk／jaeon2／nightlab／greenhouse／cafe2／repair／umbrella2／wheel2 の各登場分を含む）、なお単独・横顔含む各点、ビンナ2点、ドヒョク入隊2点（坊主は物語準拠で、眉・目・鼻・口の骨格がアバターと一致）、場面2点（scene-gallery／scene-rain）
- アバター／プロフィール面：av 4点＋nao-avatar-gen は照合済みでズレなし → 候補作成・保留ともになし
- 対象外：ig-gallery-main（後ろ姿）、ig-jaeon-pottery（暗所の横顔で判別不能）、顔のない35点（favicon含む）
- 生成拒否：なし

## UI変更（主要画面を Playwright で実走撮影して棚卸し）
1. ロック時計 font-weight 200→700、日付 500→600（現行iOSの太さへ）
2. 夕方ティント（#night-tint.dusk）のアルファを約半分以下へ（白いアプリ面の黄ばみ解消。夜・深夜は不変）
3. ホーム：ウィジェット間 margin 12→8px、BGMウィジェット padding圧縮、アイコン行 margin-top 18→12px・行間gap 19→15px（2行目のアイコンがドックに半分隠れる詰まりを解消）
4. カカオタブバー：背景 #f8f8f9→#fff、区切りを hairline に、タブアイコン 21→22px
5. Instagram：ロゴのフォントスタックに Bradley Hand を追加（セリフ体への落下防止）、ヘッダー／下部ナビの区切り線を淡く
6. トーク一覧の行 padding 10→9px

検証：JS構文チェック（node --check）通過、Playwright でロック／ホーム／カカオ／Instagram／カレンダーを撮影確認。実機確認は未実施。
