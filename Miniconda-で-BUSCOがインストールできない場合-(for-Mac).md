[BUSCO](https://busco.ezlab.org/busco_userguide.html)の、Manual installation　を試す

長丁場かつ、

Augustusに必要なもののインストール
```
brew install boost
brew install mysql
brew install mysql++
brew install gsl
brew install lp_solve
brew install bamtools
brew install suite-sparse
```

Augustusインストール
```
cd
git clone https://github.com/Gaius-Augustus/Augustus.git
cd Augustus
make augustus
```

pythonのライブラリをインストール
```
pip3 install pandas
pip3 install biopython
pip3 install sepp
```

[metaeuk](https://github.com/soedinglab/metaeuk) インストール

[ここ](https://mmseqs.com/metaeuk/)　から、metaeuk-osx-universal.tar.gz をダウンロードして解凍、以下は metaeuk がホームディレクトリにあるものとし、```/usr/local/bin``` にシンボリックリンクを置いてパスを通す

```
sudo ln -s ~/metaeuk/bin/metaeuk /usr/local/bin/metaeuk
```

Prodigal インストール
```
brew install prodigal
```

HMMER インストール
[ここ](http://hmmer.org/)　から Download source をクリックしてダウンロード、解凍
```
cd hmmer-3.3.2
./configure
make
make install
```



