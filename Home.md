Welcome to the 2D-Autonomous-Slam-Rover wiki!
2D自律スラムローバー
スキッドステア駆動、マッピング、適応的なモンテカルロのローカライゼーションを使用してマッピングとナビゲーションを行う2D Slam Bot

起動ファイルを正常に実行するためには以下の依存関係が必要です

sudo apt-getをインストールするros-kinetic-diff-drive-controller
sudo apt-get install ros-kinetic-amcl
sudo apt-get ros-kinetic-gmappingをインストールする
sudo apt-get install ros-kinetic-navigation

// catkin_workspaceを作成する

mkdir -p 2DAutoSlambot / src
cd 2DAutoSlambot
catkin_make
cd src
catkin_create pkg gslambot
cd gslambot

// catkinパッケージを作成した後、パッケージ内でこのレポをクローンすることができます。
git clone https://github.com/YuCodes/2DAutoSlambot/edit/master/README.md
catkin_make

// bashrcで追加していない場合は、ワークスペースフォルダのソースにする
ソースdevel / setup.bash

起動フォルダにある起動ファイルを起動することができます
roslaunch gslambot gmaprobot.launch model：= /urdf/gmapbot.xacroファイルへのパス

キーボードを使ってロボットを動かす場合は、次のノードを実行します
rosrun teleop_twist_keyboard teleop_twist_keyboard.py

ボットにスラムを使用させて、これらの2つのファイル
roslaunch gslambot move_base.launch

出力イメージをrvizに表示する場合は、カメラをrvizに追加することもできます