# MaskCycleReceipt｜NumPyマスク代入の周期パターン移行点検票

[配布ZIPをダウンロード](./MaskCycleReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


欠損箇所の補正、分類値の差替えなどのデータ整形で周期値をマスク代入するとき、NumPy の putmask はC順の絶対位置で値を参照し、place は True の選択位置だけを数えます。同じ引数でも結果が変わり、更新された値は後で上書きされるまで残ります。

指定した配列群と更新チェックポイントで **選択したセルを旧版結果へ戻し、その他のセルは候補版結果を保護**するため、候補APIのまま使える最小編集の値ベクトルを求めます。不成立な周期長には、同じ剰余スロットに異なる値を要求する具体的な2セル、許容値不足の根拠を示します。

## すぐ試す

Python 3.10+ と既に導入済みの NumPy。検証済み：CPython 3.12.16 / NumPy 2.3.5、CPython 3.13.5 / NumPy 2.2.4（Linux）。通信・アカウント・費用不要。ZIP展開先で未作成の出力名を使用。

    python mask_cycle_receipt.py audit examples/02-length-breaks-collision/old.tsv examples/02-length-breaks-collision/candidate.tsv examples/02-length-breaks-collision/cases.json examples/02-length-breaks-collision/controls.json my-receipt.json
    python mask_cycle_receipt.py apply examples/02-length-breaks-collision/old.tsv examples/02-length-breaks-collision/candidate.tsv examples/02-length-breaks-collision/cases.json examples/02-length-breaks-collision/controls.json my-receipt.json my-repaired.tsv
    python mask_cycle_receipt.py consume my-repaired.tsv examples/02-length-breaks-collision/cases.json my-checkpoints.json
    python mask_cycle_receipt.py undo my-repaired.tsv my-receipt.json my-restored.tsv

例02では place で index 0 と2へ10、20を割り当てていたものを putmask に移行。周期長2では0と2が同じスロットになり、両方を復元できません。周期長3なら新しいスロット2を作る1編集で成立。

例01：絶対位置から選択順への移行／03・04：他ケースまたは保護セルとの衝突／05・06：上書きされなかったセルの前後チェックポイントの矛盾／07：後工程も復元対象にして成立／11：同一最小コストの2長さから短い方を採用／12：追加未拘束スロット3個×各3択＝最小解27個／14：int8に収まらない許可値を除外／15〜17：int64最小・最大、F順、間引き/負ストライド、3次元／22：32長さと巨大な正確な解数／26：後工程の再書込みで復元・保護が両立。

## 入力

UTF-8 TSV、タブ区切り、空行/#注釈可。mode=putmaskまたはplace、values=1〜32個の標準10進符号付き整数（int64範囲）。候補modeは固定、修正するのはvaluesのみ。

    mode	putmask
    values	10	20

cases.json:

    [{"id":"batch_a","shape":[2,3],"dtype":"int16",
      "layout":"F","mask_layout":"strided","initial":[0,0,0,0,0,0],
      "steps":[
        {"id":"s1","mask":[false,true,false,false,true,false],"restore":[1,4]},
        {"id":"s2","mask":[false,false,false,true,false,false],"restore":[1,4]}
      ]}]

shapeは1〜3次元、各0〜16、全128セル以下（0要素可）。initialと各maskは正確な要素数のC順平坦化リスト。maskはJSON真偽値のみ。dtype=int8/int16/int32/int64。layoutとmask_layoutは別々にC、F、strided（最後軸の間引き）、reverse（最後軸の負ストライド）から選択。別個の値・マスク配列および非対象backing領域を持つビューを新規作成します。

各stepを記載順に更新し、その直後をチェックポイントとする。restoreはその時点で旧値へ戻すC順0始まりのセル索引。その他の全セルは候補値を保護。今のstepで書いていなくても最後の以前の書込みを保持します。全ケースと呼出しで共通の周期ベクトルを使い、周期位置は毎回初期化。少なくとも1セルを選択。

controls.json:

    {"lengths":[1,2,3,4],"allowed_values":[10,20,30],"max_edits":2}

明示した許可長さ（1〜32、重複なし）、許可整数値（1〜32個）、予算0〜32。allowed_valuesには候補値ベクトルの全値を含める。旧・候補の全値が全ケースのdtypeへ正確に収まること。許可値のうちどれかのdtypeに収まらない値は除外（未使用の値も実APIがベクトル全体で変換するため）。旧値が許可に含まれなくてもよいが、復元に必要ならHOLD。

## 最小編集とレシート

各許可長Lで、最後に書いたstepの絶対位置iまたはTrueの選択順jを使い、putmaskならi mod L、placeならj mod Lへ必要値を割り当てる。未書込セルは初期値固定。1スロットに相違する値が必要な場合 collision、必要値が許可されない場合 domain_violation。case、checkpoint、index、writer、absolute、selected_ordinal、phase、value、restoreを証拠として出す。

矛盾なしなら拘束スロットは必要値、未拘束の既存スロットは候補値、追加の未拘束スロットは最小許可値（他の同コスト選択も解数に数える）。編集数＝同位置の異なる値の数＋末尾追加/削除数。任意位置挿入・移動は対象外。長さ間は最小編集数、短い長さ、値ベクトルの数値辞書順。総最小コストの解数はオーバーフローを避け10進文字列で記録。解なし/予算外はHOLD。

実NumPyで旧・候補と各成立長の代表最小ベクトル（予算外含む）を全ケース・チェックポイントで実行し、独自予測/要求結果と一致を要求。値・マスク配列、shape・dtype、間引き/負ストライドの非対象backing保持を照合。レシートにold/candidate/wanted/result、last_writer、各スロット、成立診断・解数・native実行数を記録。

auditはJSONレシートのみ生成（READY=0、HOLD=3）。HOLDでも根拠や予算外最小ベクトルを確認可。applyは4入力・同じNumPyで全計画を再計算しレシートのバイト一致を要求、READY時だけ新TSVを生成。values行以外の注釈・混在LF/CRLF・終端改行有無を保持。undoは出力と候補エスクローのSHA-256・再パッチ一致を検証し元候補を別ファイルへ完全復元。consumeは実NumPyの各チェックポイント配列をJSON（C順平坦化）に出力。上書き不可。入力/dtype/実行/整合性/I/Oエラー=2。

制限：最大16ケース、各12ステップ、全4,096チェックポイントセル、各192,000 B入力、許可長/値各32。int64の精度はJSON/Python整数として扱う（JavaScriptの安全整数域を超える値には注意）。固定マスク、独立の配列、正確な整数dtype、宣言した形状・ビューに限定。浮動小数、NaN、object、空の値ベクトル、キャスト丸め/桁溢れ、配列エイリアス/重複メモリ、動的マスク、ブロードキャスト、任意データファイル/コード読込、全入力での同値、本番直接適用、速度改善は対象外。レシートに値と候補原文が入るため、個人情報・本番機密・実認証・秘密を入力しない。ハッシュは整合性照合で署名ではなく、書込み中断時の原子性は保証しない。

## 検証

NumPy 2.3.5/2.2.4各々250契約、468ケース、1,158チェックポイント、8,843セル。独立反復子/記号スロット/コストDPと639長さ・28,923ベクトルの総当たりに一致。647長さ判定、100成立長、544衝突（399選択/保護）、4許容値不足、40 READY/210 HOLD。実NumPy1,078ケース実行・2,573更新、31,772保護領域/マスクbackingセル。追加の密な640ケース・1,920更新・9,216セル・17,664ガードセルも一致。実CLI36例、20 READY/16 HOLD、92回実consume・217更新・4,088セル、20完全復元。詳細はMETHODS.md・verification/*.json。他OS・実利用需要・本番組込未検証。

MIT License。README.en.mdに英語版。
