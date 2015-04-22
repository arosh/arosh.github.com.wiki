* 日本語入力環境を整備するのが大変なので，日本語remixでインストールする
* 仮想マシンを作成するときにISOイメージを指定すると，VMwareがオートインストールしようとするので，ISOは仮想マシン作成後にマウントする
* プロキシの設定は右上のシステム設定からやるのが一番簡単．apt-get用の設定もちゃんと書いてくれる．serverな場合は[ここ](http://gihyo.jp/admin/serial/01/ubuntu-recipe/0331)を参照
* APTのリポジトリを日本最強のミラーサーバに変える
* VMwareの指示に従ってVMware-toolsをインストールしても，`open-vm-tools`および`open-vm-tools-desktop`をインストールしても，共有ディレクトリのマウントに失敗する．パッチを当てる必要があるそうなので[ここ](https://github.com/rasa/vmware-tools-patches)に従って修正済みのVMware-toolsをインストールする