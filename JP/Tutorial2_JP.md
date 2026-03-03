# チュートリアル
# ソケット通信によるクライアント・サーバの接続
クライアントとサーバはTCP上で動作するWebSocketプロトコルを用いて接続し、粒子データや可視化パラメータを送受信する。  
異なるマシン間で接続する場合は、sshのポートフォワード機能を利用する。  

## ローカル接続
1台のマシンでクライアントとサーバをスタンドアロンで起動し、同一マシン内で接続する方法を示す。  
この例では、**machineA**上でサーバがポート番号**60000**で待ち受け、クライアントが同じポート番号**60000**に接続することで通信を行う。  
1. サーバを起動
    ```
    machineA_trem1> ./pbvr_server
    ```
    <p align="center">
        <img src="img/Tutorial2/01.png" width="80%">
        <br>
        <em>起動直後</em>
    </p>
1. クライアントを起動
    ```
    machineA_trem2> ./pbvr_client
    ```
    <p align="center">
        <img src="img/Tutorial2/02.png" width="80%">
        <br>
        <em>起動直後</em>
    </p>
1. 接続
    - 接続先アドレスが正しいことを確認する
        - 接続先アドレス `ws://127.0.0.1:60000`
    - Connectボタンを押す
    <p align="center">
        <img src="img/Tutorial2/03.png" width="80%">
        <br>
        <em>起動直後</em>
    </p>

## リモート接続
異なるマシンをssh ポートフォワードで接続し**machineA**でクライアント、**machineB**でサーバを起動し接続する例を示す。  
基本的にsshポートフォワードが確立した後の起動方法はスタンドアロンと同じである。  
1. sshポートフォワード
    ```
    machineA_term1> ssh -L 60000:localhost:60000 machineB
    machineB_term1> # sshでmachineBに接続したためプロンプトが接続先マシンに変わる
    ```
1. サーバを起動
    ```
    machineB_trem1> ./pbvr_server
    ```
1. クライアントを起動
    ```
    machineA_trem2> ./pbvr_client
    ```
1. 接続
    - 接続先アドレスが正しいことを確認する
        - 接続先アドレス `ws://127.0.0.1:60000`
    - Connectボタンを押す

## ログインノード経由で対話ノードに接続する例(PBS環境)
HPCクラスタ環境では、計算ノード**interactive**に外部から直接接続することはできない。  
そのため、ログインノード**machineB**を経由して対話ノードを確保しsshポートフォワードを用いて接続する。
1. sshポートフォワード
    ```
    machineA_term1> ssh -L 50000:interactive:60000 machineB
    machineB_term1>
    ```    
    ※ `interactive` には、後で割り当てられる対話ノード名を指定する。(ノード名が固定されている場合のみ)
1. インタラクティブノードをを確保(PBS)
    ```
    machineB_term1> qsub -I -q sc4di -P job -l select=1:ncpus=4:mpiprocs=1:ompthreads=4 -l walltime=0:10:00
    interactive>
    ```
    ※ 表示された `interactive` が今回割り当てられた対話ノード名となる。
1. サーバ起動
    ```
    interactive> ./pbvr_server
    ```
1. クライアント起動
    ```
    machineA_term2> pbvr_client.exe
    ```

1. 接続
    - 接続先アドレスが正しいことを確認する
        - 接続先アドレス`ws://127.0.0.1:50000`
    - Connectボタンを押す

## サンプルデータを使用した可視化事例
sample_data.tar.gzに格納されている`fld`データを使用した可視化処理例を以下に示す。  
1. フィルタ処理  
sample_data/fldに格納されているparam.txtを以下のように編集する
    ```
    #
    in_dir=/sample_data/fld
    out_dir=/sample_data/fld/out #指定したディレクトリが存在していない場合は手動で作成すること。
    out_prefix=gt5d
    field_file=gt5d.fld
    start_step=0
    end_step=4
    ```
1. フィルタプログラムを実行
    ```
    ./pbvr_filter param.txt
    ```
    上記の例ではデフォルトのSPLITファイル形式、領域分割数を1としている。この処理によって指定ディレクトリ(`out_dir`)に以下のファイルが生成される。
    ```
    gt5d.pfi                             - pfiファイル
    gt5d_YYYYYYY_ZZZZZZZ_connect.dat     - 要素構成ファイル
    gt5d_YYYYYYY_ZZZZZZZ_coord.dat       - ノード座標ファイル
    gt5d_XXXXX_YYYYYYY_ZZZZZZZ.kvsml     - kvsmlファイル
    gt5d_XXXXX_YYYYYYY_ZZZZZZZ_value.dat - 成分ファイル
    ```

1. クライアントとサーバを起動
    <p align="center">
        <img src="img/Tutorial2/04.png" width="80%">
        <br>
        <em>起動直後</em>
    </p>
1. クライアントとサーバを接続
    <p align="center">
        <img src="img/Tutorial2/05.png" width="80%">
        <br>
        <em>接続後</em>
    </p>
1. ボリュームデータ(.pfi)と伝達関数ファイル(.tf/.tfe)を指定して初回導通を行う
1. ObjectEditorのApplyを押す
    <p align="center">
        <img src="img/Tutorial2/06.png" width="80%">
        <br>
        <em>Apply押下後</em>
    </p>
1. 時系列の更新を行う
    <p align="center">
        <img src="img/Tutorial2/07.png" width="80%">
        <br>
        <em>時系列更新後</em>
    </p>
