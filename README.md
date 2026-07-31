# 【社内標準マニュアル】JupyterLab インストール＆利用手順書
*(Python導入済み環境向け)*

---

### 概要・前提条件
本マニュアルは、既にPython環境が構築されているPCに対し、ブラウザ上で動作する標準の **JupyterLab** を `pip` 経由で導入し、初期設定・日本語化・各種モジュールのインストールを行うための標準手順書です。

* **対象ソフトウェア**: JupyterLab（オープンソース / 修正BSDライセンス）
* **前提条件**: PCに **Python** および **pip** がインストール済みであること

---

## 1. JupyterLabのインストール

標準のJupyterLabは、コマンドプロンプト（Windows）またはターミナル（macOS）から `pip` コマンドを使用してインストールします。

1. **コマンドプロンプト / ターミナルの起動**  
   * **Windows**: スタートメニューから `cmd` または `Command Prompt` と入力して起動します。
   * **macOS**: `ターミナル.app` を起動します。

2. **インストールコマンドの実行**  
   以下のコマンドを入力し、Enterキーを押して実行します。
   ```bash
   pip install jupyterlab
   ```

   <div align="center">
   <img src="https://drive.google.com/uc?export=view&id=140_VC95cbhV3IzO5cdS5KLPPuIwq_NtJ" width="80%">
   </div>

---

## 2. JupyterLabの起動

1. **起動コマンドの実行**  
   コマンドプロンプト／ターミナルで以下のコマンドを実行します。
   ```bash
   jupyter lab
   ```
   <div align="center">
   <img src="https://drive.google.com/uc?export=view&id=1cBXUAz5wU_Xd0_0h-6ruC8e_nfPZv9Rg" width="80%">
   </div>
   
2. **ブラウザでの表示**  
   コマンドを実行すると自動的に既定のWebブラウザ（Google Chrome, Edge等）が立ち上がり、JupyterLabの操作画面（`http://localhost:8888/lab`）が表示されます。

   > 💡 **注意**: JupyterLab使用中は、起動したコマンドプロンプト／ターミナルのウィンドウを閉じないでください（閉じるとローカルサーバーが停止します）。

   <div align="center">
   <img src="https://drive.google.com/uc?export=view&id=1vWAjftb-Y82i_w4zxHEBRs4cp0Ytg3AF" width="80%">
   </div>

---

## 3. 初期設定（日本語化）

JupyterLabのメニュー表示を日本語化する手順です。

1. **日本語化パッケージのインストール**  
   JupyterLab内のターミナル（Launcher画面の `Other` ➔ `Terminal`）、または一度JupyterLabを停止したコマンドプロンプトで以下を実行します。
   ```bash
   pip install jupyterlab-language-pack-ja-JP
   ```

   <div align="center">
   <img src="https://drive.google.com/uc?export=view&id=1dvgye7cubK3tQGBqzpC9MmsyDGZmDU22" width="80%">
   </div>

2. **JupyterLabの再起動**  
   パッケージインストール後、JupyterLabを再起動します（ブラウザを更新、またはコマンドプロンプトで `Ctrl + C` を押してサーバー停止後、再度 `jupyter lab` を実行）。

3. **表示言語の変更**  
   再起動後、上部メニューの **`Settings` ➔ `Language` ➔ `Japanese`** を選択すると、UIが日本語化されます。

   <div align="center">
   <img src="https://drive.google.com/uc?export=view&id=1IjGFin_HoW1cqoOUFrh5coq4m5qyqS_x" width="80%">
   </div>

---

## 4. 動作・環境確認


1. **新規タブを開く**  
   ランチャーから 下記のどちらかの +　を押すことで、新たなタブを開くことができ、そこからpythonを起動することが可能です。
   ```python
   print("JupyterLabの動作確認OK")
   ```

   <div align="center">
   <img src="https://drive.google.com/uc?export=view&id=1le83uPKHCtpo77mQwBbS_X_t252c5xPu" width="80%">
   </div>

2. **新規ノートブックの作成・実行**  
   ランチャーから `Notebook (Python 3)` を開き、コードセルに以下を入力して `Shift + Enter` で実行し、正しく動作することを確認します。
   ```python
   print("JupyterLabの動作確認OK")
   ```

   <div align="center">
   <img src="https://drive.google.com/uc?export=view&id=1eolWLwPzDHO29xQlSyLPaO_S8dHJG9Iw" width="80%">
   </div>

3. **ファイル操作の確認**  
   左側のファイルブラウザを利用して、作業フォルダの移動やファイルの保存・作成が問題なく行えるか確認します。

   <div align="center">
   <img src="https://drive.google.com/uc?export=view&id=1FPWcK2vRpCYA3te2MWfg3zyUekdqjWGt" width="80%">
   </div>

---

## 5. ライブラリ（モジュール）の追加インストール

業務やデータ分析に必要なPythonライブラリは、JupyterLab内のターミナル、またはノートブックセルから追加インストールできます。

### 方法A: 内蔵ターミナルからインストール
1. ランチャーの `Other` タブから **`Terminal`** を選択します。
   <div align="center">
   <img src="https://drive.google.com/uc?export=view&id=1w4hyJ1z_XIADiqhajORE01LDYZoU__VR" width="80%">
   </div>

2. 可視化ツール `seaborn` を例として、以下を実行します。
   ```bash
   pip install seaborn
   ```
   <div align="center">
   <img src="https://drive.google.com/uc?export=view&id=1RbowGsw3QLp42z4s1FTKYVYb1hGd5tBQ" width="80%">
   </div>

### 方法B: ノートブック上でインストール
ノートブックのセル内でマジックコマンド `%pip` を使うことでもインストール可能です。
```python
%pip install seaborn
```

3. インストール後、ノートブック上で `import seaborn` を実行し、正常に読み込めるか確認します。
   <div align="center">
   <img src="https://drive.google.com/uc?export=view&id=1DE1BxHm_Vu43g5GSx_9KkgcIZ2uGP1zt" width="80%">
   </div>

---

## 6. PyTorch（深層学習ライブラリ）のインストール

深層学習ライブラリ `PyTorch` の導入手順です。PCの **GPU利用可否** により指定コマンドが異なります。

1. **公式コマンドの取得**  
   [PyTorch公式ページ](https://pytorch.org/get-started/locally/) にアクセスし、OS、Package（Pip）、Python、Compute Platform（CUDAまたはCPU）を選択して表示されるコマンドをコピーします。

   <div align="center">
   <img src="https://drive.google.com/uc?export=view&id=1qKVMxeYqMt5cJV8VjcQI10NN0Mvmsb-z" width="80%">
   </div>

2. **コマンドの実行**  
   ターミナルまたはコマンドプロンプトにコピーしたコマンドを貼り付けて実行します。

> ⚠️ **注意：GPU環境とCPU環境の違い**
> * **GPU非搭載 / 利用しないPC**: `Compute Platform` で **`CPU`** を選択します。
> * **GPUを利用するPC**: あらかじめ適切なバージョンの **CUDA Toolkit**（例: [CUDA 12.6](https://developer.nvidia.com/cuda-12-6-0-download-archive)）をPCに別途インストールした上で、対応するCUDAバージョンを選択してください。


## 7. データ・設定ファイルの保存先変更（Dドライブ運用設定）

Cドライブ（ユーザープロファイル配下）ではなく、**Dドライブ上でJupyterLabの設定・データ・実行時ファイルを管理する場合**の設定手順です。ストレージ容量の節約やファイル管理の共通化のために設定を推奨します。

---

### 設定手順

1. **コマンドプロンプトの起動**  
   スタートメニューから `cmd` または `Command Prompt` と入力して起動します。

2. **環境変数の設定コマンドを実行**  
   以下のコマンドを順に入力し、実行（Enter）します。

   ```cmd
   setx JUPYTER_CONFIG_DIR D:\Jupyter\config
   setx JUPYTER_DATA_DIR D:\Jupyter\data
   setx JUPYTER_RUNTIME_DIR D:\Jupyter\runtime

setx コマンドで設定した環境変数を反映させるため、現在開いているコマンドプロンプトを一度閉じて、再度開き直してください。
