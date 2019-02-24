## WebIOPiを採用した経緯
- 最初はGUI作成用に[kivy](https://kivy.org/#home)を採用しようと考えていた
  - kivyは過去にちょっと触った経験があった
  - ただ、kivyは使用するモニタごとに適切な設定が必要らしく、今回使ったLCDではうまく表示できなかった
- 適当にネットで調べ、WebIOPiはブラウザを通じてpythonを実行できるらしく、モニタの種類に依存しない構成にできると思った

## WebIOPi用pythonスクリプトの設計思想
- できるだけ他のプログラムと疎結合になるようにしている
  - 元々はWebIOPiからmain.pyを直接叩く案もあったが、WebIOPi用pythonスクリプトは別で用意した
  - プログラムの起動は`python main.py`、プログラムの停止は`kill`コマンドを使うようにしている
  - 各パラメータの設定はファイルで書き出すようにしている
    - 設定ファイルについては[README](https://github.com/FC-TRONTO/raspi_FcTronto#%E3%83%A2%E3%83%BC%E3%82%BF%E5%88%B6%E5%BE%A1%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E8%A8%AD%E5%AE%9A%E3%81%AE%E8%AA%AC%E6%98%8E)でも説明している

## UIについて
- デザインテンプレートとして[bootstrap](https://getbootstrap.com/)を使った
  - 短時間である程度見た目をそれなりのものにできる
  - ただ、ボタンサイズが小さくて操作しづらい仕様になってしまった