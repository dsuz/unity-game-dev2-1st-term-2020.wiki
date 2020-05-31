# 今日のテーマ

- IK

# まず試してみる

1. 適当なプロジェクトに [Unity-chan!](https://assetstore.unity.com/packages/3d/characters/unity-chan-model-18705) をインポートする（AutoBlink.cs のエラーが出る行はコメントアウトして対応する）
1. PackageManager から Cinemachine をプロジェクトにインポートする
2. さらに [IK_UnityChanWithButterfly.unitypackage](https://github.com/dsuz/unity-game-dev2-1st-term-2020/raw/master/UnityPackages/IK_UnityChanWithButterfly.unitypackage) をインポートする
3. シーン Assets/_IK_UnityChanWithButterfly/UnityChanPushesCube を開く
4. 実行する
   - 蝶が Unity ちゃんの周りを回り、それを Unity-chan が見まわしていれば期待する動作です
   - 蝶を回すために Cinemachine の Dolly Cart という機能を使っています

# IK の仕組み（その１）

- スクリプトで「蝶を見る」ように制御している
- 「蝶を見る」時に各種重みを設定している
- 「見る」時に各部位（目・首・頭・胴体）がどれくらい連動して動くかを設定できる
- どの部位を使うことができるかは、Avatar の設定があるかどうかで決まる
  - Avatar の Animation Type が Humanoid でなければ、人間の身体の IK は使えない
  - Unity-chan の Avatar には「目」が設定されていない

# 続いて試してみる

1. 追加で [IK_UnityChanPushesCube.unitypackage](https://github.com/dsuz/unity-game-dev2-1st-term-2020/raw/master/UnityPackages/IK_UnityChanPushesCube.unitypackage)  をインポートする
3. シーン Assets/_IK_UnityChanPushesCube/UnityChanPushesCube を開く
4. 画面内のキャラクターに設定されている Animator Controller に対して以下の設定をして、IK を渡すようにする
   - ![](https://user-images.githubusercontent.com/4126881/70729365-6f460f00-1d46-11ea-9678-8e1bfa0832de.png)
5. シーンを実行して箱を押すと手が前に出ることを確認する

# IK の仕組み

- スクリプトで右手と左手を PushPoint に持ってくるようにしている
- IK には Position/Rotation をセットすることができる
- IK のウェイト (0~1) を設定すると、どの程度 IK に引っ張られるかを設定できる
- IK を有効にするには Animator Controller で IK Pass を設定しなければならない
  - さっきの「蝶を見る」サンプルでも実は Animator Controller に IK Pass は設定されていた

# 課題１

サンプルのシーンでは両手の IK ターゲットが同じ Transform であるため、IK がアクティブになった時に両手が同じ場所にセットされてしまう。これを両手が離れた位置に（自然に物を押すような位置に）なるように設定し、調整せよ。

## ヒント

Transform を追加して右手用と左手用の IK ターゲットを別々に設定すればよい。

# 課題２

サンプルのシーンでは IK のウェイトが固定値であるため、アクティブになると瞬間的に腕の位置が切り替わってしまう。これを滑らかに腕を上げるように修正せよ。

## ヒント

スクリプトを修正する必要がある。IK がアクティブの時は 0 から 1 へ徐々に値が変化し、非アクティブの時は 1 から 0 へ徐々に値が変化するようにすればよい。

# 参考

IK については以下が参考になる。

- [IKを使ってモーションの一部をオブジェクトに追従させる](http://light11.hatenadiary.com/entry/2019/04/24/010715#Humanoid%E3%81%AE%E3%81%BF%E3%81%AE%E6%A9%9F%E8%83%BD)
- [UnityのIKを使って物を運ぶアニメーション](https://gametukurikata.com/animationanimator/bringik)
- [UnityのIKで地面の形に合わせて足がつくようにした](https://qiita.com/JGS_Developer/items/9798ab28a5e1d82c6ff4)

Humanoid 以外のモデルに IK を使いたい場合は、以下の記事で紹介されている Animation Rigging を使えば同じようなことができる。

- [Animation Rigging、人型以外のキャラクターにもIKを！](http://tsubakit1.hateblo.jp/entry/2019/05/07/231419)