### Macに解析用ソフトウェアをインストール
* ダウンロードするだけのソフトウェアなどについては、ここの例ではパスを通していません。
    * 必要に応じて、パスが通っている場所にコピーするか ```~/bin``` ディレクトリを作ってコピーした上に ```~/.zshrc``` または、```~/.bash_profile``` を編集してバスを通す などの操作をしてください。
    * 常にカレントディレクトリを気にしながら作業しましょう


***


1. [[Mac UNIX環境構築ガイド|https://github.com/nibb-gitc/gitc2021sep-rnaseq/blob/main/documents/terminal.pdf]] に従って、Command Line Tools と Homebrew をインストール

2. Homebrew の formula を最新のものに更新
```
brew update
```

3. Homebrew に生物学用のformulaが収録されている brewsci/bio を tap で追加する
```
brew tap brewsci/bio
```

4. Homebrew を用いて各種ソフトウェアをインストール

```
brew install bowtie2
brew install seqkit
brew install cutadapt
brew install sratoolkit
brew install samtools
brew install salmon
brew install hisat2
brew install stringtie
brew install gffcompare
brew install blast
brew install diamond
brew install wget
```

brewでhisat2をインストールした際正常に動作しないことがあります。<br>
その場合はFAQのページを参考に対応をお願いします。 <br>
FAQ: https://github.com/nibb-gitc/gitc2021sep-rnaseq/wiki/FAQ

5. [stringtie](https://github.com/gpertea/stringtie) から、```prepDE.py``` および ```prepDE.py3``` をダウンロードしておく

6. [gffread](https://github.com/gpertea/gffread) を ```git``` および ```make``` コマンドでインストール
* 同じ gffread ディレクトリ内にインストールされます
```
git clone https://github.com/gpertea/gffread
cd gffread
make release
```
7. [TransDecoder](https://github.com/TransDecoder/TransDecoder/wiki) を ```git```コマンドでダウンロードしておく
* ダウンロードしたディレクトリ内の```TransDecoder.LongOrfs``` と ```TransDecoder.Predict``` がそのままソフトウェアとなる
```
git clone https://github.com/TransDecoder/TransDecoder
(cd TransDecoder)
```

#### 下記の方法(conda)でインストールできない場合の[[インストール|BUSCO Manual installation]]法を載せました。非常に時間がかかりますので、無理にインストールいただく必要はありません

8. miniconda を利用して [BUSCO](https://busco.ezlab.org/) をインストール　**4GBほどの空き容量が必要です**
    * Minicondaは、Pythonの環境構築パッケージである Anacondaの縮小版です。必要最低限の物がパッケージされています
    * [Anaconda](https://ja.wikipedia.org/wiki/Anaconda_(Python%E3%83%87%E3%82%A3%E3%82%B9%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3))　(Wikipedia) 
    * [Miniconda](https://docs.conda.io/en/latest/miniconda.html)（本家）

```
brew install miniconda
conda init `basename ${SHELL}`
conda config --set auto_activate_base false

（ここでターミナルを再起動）

conda activate base
```

9. conda環境が起動した状態（プロンプト前に (base) と出ている状態）でBUSCOをインストールします。（最新は5ですが、Macに入る最新は4.1.4）この作業には時間がかかります（30分〜）。
```
conda install -c bioconda -c conda-forge busco=4.1.4
```

10. インストールが終了したら、conda を終了しておきます。BUSCOを利用する時に再度起動します。
```
conda deactivate　（終了）
conda activate base　（起動）
busco
```

### 聴講生の方へ：
* 以降のソフトのインストールはオプションとします

11. eggnog-mapper のインストール　**50GBの空き容量が必要です。**
* brew で python3 と pip3 がインストールされているか確認、Python 3.9.2、pip 21.0.2... 等と出ればOK（ここでは ```/usr/local/bin``` のパスが重要、Macにプリインストールされているものや、conda で呼び出される python3 ではなく brew によって入ったものを使う）

```
/usr/local/bin/python3 -V
/usr/local/bin/pip3 -V
```

12. もしなかったら、Homebrew を用いて python3系をインストール、再度バージョンを確認

```
brew install python3
/usr/local/bin/python3 -V
/usr/local/bin/pip3 -V
```

13. brew の pip3 で eggnog-mapper をインストール（依存関係にある numpy, biopython, psutil も自動でインストールされます）
```
/usr/local/bin/pip3 install eggnog-mapper
```

14. eggnog-mapper のデータを保存するディレクトリとして、```${HOME}/eggnog-mapper-data``` を作成し、環境変数 EGGNOG_DATA_DIR を設定
```
mkdir ${HOME}/eggnog-mapper-data
export EGGNOG_DATA_DIR="${HOME}/eggnog-mapper-data"
```

15. 以下のページから download_eggnog_data.py を保存して実行

* https://raw.githubusercontent.com/eggnogdb/eggnog-mapper/master/download_eggnog_data.py

```
/usr/local/bin/python3 download_eggnog_data.py
```

16. InterProScan　**25GBの空き容量が必要です**
* インストール方法をここでは解説しません。
* [Installation requirements](https://interproscan-docs.readthedocs.io/en/latest/InstallationRequirements.html) を見て余裕があればインストールしてみてください。



#### 参考：
* [Homebrew(パッケージ管理システム）(wikipedia)](https://ja.wikipedia.org/wiki/Homebrew_(%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E7%AE%A1%E7%90%86%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0))
* [[Homebrewの使い方と用語集|https://github.com/nibb-gitc/gitc2021sep-rnaseq/blob/main/documents/brew.pdf]]
* [python (wikipedia)](https://ja.wikipedia.org/wiki/Python)
* [pip (wikipedia)](https://ja.wikipedia.org/wiki/Pip)
