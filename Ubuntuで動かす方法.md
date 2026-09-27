どうしてもUbuntuで動かしたい場合は以下のようにセットアップする。  
なお、システムにaptとpacmanの2つのパッケージマネージャーが同居して汚くなる。  
この構成は完全にサポート外で、issueも受け付けない。

```bash
sudo apt install -y arch-install-scripts e2fsprogs nftables iproute2 util-linux make pacman-package-manager systemd-container
sudo snap install go --classic

# latest keys found at https://geo.mirror.pkgbuild.com/core/os/x86_64/
wget https://geo.mirror.pkgbuild.com/core/os/x86_64/archlinux-keyring-20260909-1-any.pkg.tar.zst
tar xf ./archlinux-keyring-20260909-1-any.pkg.tar.zst
sudo cp -r ./usr/share/pacman/keyrings/ /usr/share/ 
sudo pacman-key --init
sudo pacman-key --populate archlinux
echo net.ipv4.ip_forward=1 | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

make
sudo make install
# edit /etc/sandboxxing/config.json
sudo systemctl daemon-reload
sudo systemctl enable --now sandboxxing
```

newする時に以下のようなエラーが出るが、mirrorlistは適切に反映される（はず）。

```
...
(15/15) Checking for old perl modules...
cp: cannot stat '/etc/pacman.d/mirrorlist': No such file or directory
creating the disk image of generic (20G)
...
```