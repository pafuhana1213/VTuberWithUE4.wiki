(ひとまず雑ですが使い方などについて書きます。TODO：要整理)

# 事前準備
VRHMD, モーションコントローラのセットアップが完了し、UE4がそれらを認識していることを想定しています。そのため、エディタのVRPreviewを実行することができない（アイコンがグレーアウトしている）場合はVRデバイスのセットアップを完了した後にプロジェクトを立ち上げてください。  
Oculus：https://www.oculus.com/setup/  
Vive：https://www.vive.com/jp/setup/

# 基本的な使い方
VRPreviewを実行後、VRHMDの画面はキャラクタの視界が映り、モニタにはキャラクタを映す第三者視点の映像が表示されます。このモニタ映像をOBSなどの配信ソフトに渡して配信する形になっています。OBSのクロマキー機能を使う場合は、**BP_CaptureCamera**の**Use Green Backプロパティ**を有効にしてください。キャラクタ以外を緑で塗りつぶすようになります。  
OBS：https://obsproject.com/ja  

# 主な機能・要素
本サンプルのベースになっている資料（ https://www.slideshare.net/EpicGamesJapan/ue4vtuber ）をまずご確認ください。  

## 上半身の制御
頭(VRHMD)の位置・向きに応じて、頭から腰をFABRIKで制御しています。**BP_VTuberPawn**から頭のTransformを**AnimBP_VTuber**に渡し、ボーンの制御は**AnimBP_VTuber**のアニムグラフで行っています。

## 手の制御
モーションコントローラの位置・向きに応じて、手から肩をTwoBoneIKで制御しています。**BP_VTuberPawn**から右手・左手のTransformを**AnimBP_VTuber**に渡し、ボーンの制御は**AnimBP_VTuber**のアニムグラフで行っています。

## 指の制御
モーションコントローラの入力に応じて、グー・チョキ・パー・指差し状態をPoseアセットを使ってブレンドしています。入力部分は**BP_VTuberPawn**、Poseアセットの制御は**AnimBP_VTuber**のアニムグラフで行っています。コントローラの入力方法を変更・追加したい場合は、プロジェクト設定のインプットを編集してください。







