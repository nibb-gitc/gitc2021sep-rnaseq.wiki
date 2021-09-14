[BUSCO](https://busco.ezlab.org/busco_userguide.html)の、Manual installation　を試す
長丁場で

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
git clone https://github.com/Gaius-Augustus/Augustus.git
cd Augustus
make augustus
```

pythonのライブラリをインストール
```
pip3 install pandas
pip3 install biopython
```

[metaeuk](https://github.com/soedinglab/metaeuk) インストール
[ここ](https://mmseqs.com/metaeuk/)　から、metaeuk-osx-universal.tar.gz をダウンロード
