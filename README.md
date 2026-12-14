# 大富豪ゲーム（Java）

コンピューターと対戦するコンソール版の大富豪（トランプゲーム）です。大学のプログラミング演習の最終課題として作りました。

## できること
- 開始確認のあと、プレイヤーと CPU に手札を配って対戦
- `CardManager` クラスで手札の管理、CPU の出し札、ターン進行を担当
- `CardManagerTest` で手札まわりの動作をテスト

## 使った技術
- Java（クラス設計、`ArrayList`、`Scanner` による入力）
- JUnit 4 による単体テスト

## 動かし方
```bash
cd app/src/main/java
javac $(ls jp/ac/uryukyu/ie/e235732/*.java | grep -v Test)
java jp.ac.uryukyu.ie.e235732.Main
```

テスト（`CardManagerTest`）の実行には JUnit 4 が必要です。
