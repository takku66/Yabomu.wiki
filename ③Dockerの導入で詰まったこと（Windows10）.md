## 手順
1. Docker Desktop(Windows) をインストール  
  https://www.docker.com/
2. ローカルPC上で、WSL2をインストール（DockerがLinuxの仕組みを使っているため。）
3. WSL2上でUbuntuを動かすようにインストール
4. Dockerの設定画面を開き、Ubuntuを有効化

## 詰まったこと
### Dockerの設定画面でUbuntuが表示されない
#### 事象
- 手順の1～3まではうまくいった。（というかWSLやUbuntuは既にインストールしていた。）
- 4の設定画面で、Settings - Resources - WSL INTEGRATION でUbuntuが表示される想定だったが、表示されていない。。。
#### 原因
- Ubuntuの動作環境が、WSL1だった。当初インストールしていた環境がおそらくWSL1であり、そのままになっていた。
- また、Dockerは動作環境としてWSL2を要求していた。
#### 解決策
- `wsl -l -v`でWSL上にインストールされているディストリビューションとバージョンを一覧で表示
- ここで`Ubuntu`のversionが1だったら、以下のコマンドでWSL2に変換する。  
  `wsl --set-version Ubuntu 2`（Ubuntuのところは、`wsl -l -v`で表示されているディストリビューション名に置き換え）
