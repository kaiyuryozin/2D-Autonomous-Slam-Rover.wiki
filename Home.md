### Welcome to the 2D-Autonomous-Slam-Rover wiki!
## 2D Autonomous Slam Rover
### 2D Slam Bot　　　2D自律スラムローバー  

* skid steer drive : スキッドステア駆動、
* gmapping : gマッピング、
* 適応的な monte carlo localization : モンテカルロのローカライゼーション

を使用してマッピングとナビゲーションを行う。

## 起動ファイルを正常に実行するためには以下の依存関係が必要です
```
sudo apt-get install ros-kinetic-diff-drive-controller
sudo apt-get install ros-kinetic-amcl
sudo apt-get install ros-kinetic-gmapping
sudo apt-get install ros-kinetic-navigation
```

## catkin_workspaceを作成する
```
mkdir -p 2DAutoSlambot/src
cd 2DAutoSlambot
catkin_make
cd src
catkin_create pkg gslambot
cd gslambot
```
## catkinパッケージを作成した後、パッケージ内でこのレポをクローンする。
```
git clone https://github.com/YuCodes/2DAutoSlambot/edit/master/README.md
catkin_make
```

## bashrcで追加していない場合は、ワークスペースフォルダをソースする。
```
source devel/setup.bash
```
### 起動フォルダにある起動ファイルを起動する。
```
roslaunch gslambot gmaprobot.launch model：= /urdf/gmapbot.xacro
```

### キーボードを使ってロボットを動かす場合は、次のノードを実行します。
```
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

### スラムを使用して、走行させる。
```
roslaunch gslambot move_base.launch
```
出力イメージをrvizに表示する場合は、カメラをrvizに追加することもできます。