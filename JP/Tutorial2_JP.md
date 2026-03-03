# チュートリアル
# ソケット通信によるクライアント・サーバの接続
クライアントとサーバは TCP 上で動作する WebSocket プロトコルを用いて接続し、粒子データや可視化パラメータを送受信する。  
異なるマシン間で接続する場合は、ssh のポートフォワード機能を利用する。

## ローカル接続
1台のマシンでクライアントとサーバをスタンドアロンで起動し、同一マシン内で接続する例を示す。  
この例では、**machineA**上でサーバがポート番号**60000**を待ち受け、クライアントが同じポート番号**60000**に接続することで通信を行う。

1. クライアントを起動
    - Windows
        ```
        machineA_term1> pbvr_client.exe
        ```
    - Mac
    - Linux
        ```
        machineA_term1> ./pbvr_client
        ```
    <p align="center">
        <img src="img/Tutorial2/01.png" width="30%">
        <br>
        <em>起動直後</em>
    </p>
1. サーバを起動
    - Windows
        ```
        machineA_term2> pbvr_server.exe
        ```
    - Mac
    - Linux
        ```
        machineA_term2> ./pbvr_server
        ```
    <p align="center">
        <img src="img/Tutorial2/02.png" width="30%">
        <br>
        <em>起動直後</em>
    </p>
