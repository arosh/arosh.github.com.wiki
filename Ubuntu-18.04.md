## ISO イメージ
イメージには ubuntu-18.04.2-live-server-amd64.iso と ubuntu-18.04.2-server-amd64.iso（live が付かないほう）がある。live が付くほうはかっこいいインストーラー、live が付かないほうは伝統的な Debian インストーラーが起動する。Debian インストーラでインストールすると cloud-init が入らないので場合によってはうれしい。

live が付かないほうのインストーラーは以下からダウンロードできる。

http://cdimage.ubuntu.com/ubuntu/releases/18.04/release/

## Hyper-V

以前は linux-virtual linux-tools-virtual linux-cloud-tools-virtual をインストールするのが良かったはずなのだが、今では linux-azure だけでよい？

https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v/supported-ubuntu-virtual-machines-on-hyper-v