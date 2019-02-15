# NHOH-R-miniCHPの使い方
## パッケージのインストール
（初回のみ）rmarkdownパッケージをインストールしてください。  
下記の一行をコピーしてコンソールで実行するとインストールされます。  
install.packages("rmarkdown")  
## 処理前の設定
処理前に下記の操作を行ってください。  
`RStudio - Menu - Session - Set working directory - To source file location`
## 入力ファイルの設定とパスの書き換え
任意の場所のフォルダ配下に「input」「external」の2フォルダを作成する。  
「input」フォルダに、ptosh-formatの実行結果のRdaファイルを格納する。  
「external」フォルダに、「option.csv」と「R-mini CHP_生年月日 性別.xlsx」を格納する。  
common.Rを開き、ソース内で「parent_path」を検索し、最初に出てくる  
parent_path <- "/Users/admin/Desktop/NHOH-R-miniCHP"  
の、ダブルクォーテーション内を「input」「external」の親フォルダのパスに変更する。  

## 処理の実行
R studioであれば、r_markdown.Rを開いて「Source」をクリックすると処理が実行される。  
parent_pathに指定したパスの下に「output」フォルダが作成される。  
「output」フォルダ配下に処理されたデータのhtmlファイルが出力される。