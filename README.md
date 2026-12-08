# Taka | ロボット制御と組み込み開発

東京でプログラミングを学んでいます。ロボット制御とAIの実機応用に関心があり、ROS 2を使った機器間通信や、カメラ入力を使ったロボット制御に取り組んでいます。

## 開発中のプロジェクト

### [LightNav-0-Raspicat](https://github.com/taka-bnbn/LightNav-0-Raspicat)

言語による指示で移動ロボット Raspberry Pi Cat を動かすために、AIの推論とロボットの制御をつなぐプロジェクトです。

- **画像入力と推論** — Intel RealSenseの画像を入力として、Jetson AGX Orin上でLightNav-0の推論を行います。
- **移動制御と通信** — 推論結果をモデル予測制御（MPC）に渡し、ROS 2経由でRaspberry Pi Catに制御指令を送ります。
- **制御指令の監視** — 通信途絶に備えるウォッチドッグと、速度制限を制御ブリッジに組み込んでいます。

## 制作・授業課題

| リポジトリ | 内容 | 主な技術 |
| --- | --- | --- |
| [Inverted Pendulum](https://github.com/taka-bnbn/Inverted_pendulum) | ESP32とWi-Fiを使った倒立振子の遠隔操作 | C、ESP32 |
| [mypkg](https://github.com/taka-bnbn/mypkg) | Yahoo!ニュースの見出しを配信するROS 2パッケージ | Python、ROS 2 |
| [Robosys_kadai](https://github.com/taka-bnbn/Robosys_kadai) | ロボットシステム学の授業課題 | Python |
| [numerical_analysis_backup](https://github.com/taka-bnbn/numerical_analysis_backup) | 数値解析学の授業で扱ったコード | C |
