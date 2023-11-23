### Xcodeのバージョンアップしたときに Xib や Storyboard を開くと toolsVersion が更新され git の差分が出てしまう問題を解決する方法

プロジェクトルートで ibtool コマンドを実行。

```
$ find ./otonari-iOS -name "*.storyboard" -or -name "*.xib" | xargs -IFILE xcrun ibtool --upgrade FILE --write FILE
$ find ./DesignableKit -name "*.storyboard" -or -name "*.xib" | xargs -IFILE xcrun ibtool --upgrade FILE --write FILE
```

toolsVersion の一括更新はできたが、  
`<device id="retina6_1" orientation="portrait" appearance="light"/>`  
や  
`<deployment identifier="iOS"/>`  
が逆に消えてしまうため、開くと差分ができてしまう。  


参考：  
https://qiita.com/horimislime/items/1997bfcfe312ee63f3b7  

----
