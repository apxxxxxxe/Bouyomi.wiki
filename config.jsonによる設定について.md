**※以下は最新版における情報です。インストールされているバージョンが最新版であることをご確認ください。**

## 設定の解説
Bouyomiにはいくつか設定可能な項目があり、それは```config.json```というファイル内に記述されています。

## 設定ファイルの場所
設定ファイルの場所は```(SSP本体フォルダ)/plugin/Bouyomi/config.json```です。 
![image](https://user-images.githubusercontent.com/39634779/209620707-c2b46a1e-59d1-49ef-b39b-597d0b1f25e8.png)
 
このファイルを編集することで設定の変更ができます。

![image](https://github.com/apxxxxxxe/Bouyomi/assets/39634779/e82cf510-2624-46ee-b7c1-f7224f629b31)  
config.jsonをエディタ(notepad.exe)で開いた様子

### (余談)JSONについて
設定ファイルは[JSON](https://www.json.org/json-ja.html)という形式で記述されています。データ形式の一種ですが、これを設定するために特別な知識は今回必要ありません。  
プログラムに読んでもらいやすいような形式で書いてあるだけだと理解していただければ結構です。

## 設定項目について
現在```config.json```では以下の2項目が設定可能です。
- ```BouyomichanPath```
- ```JapaneseOnly```

以下で詳細を解説します。

### BouyomiChanPath
default: ```[]```

```BouyomiChanPath```はプラグインが起動するタイミングにあわせて起動するプログラムを指定することができます。  
BouyomiChan.exeなどを指定することによって、手動でこれらの連携ソフトを起動する手間を省くことができます。

![image](https://github.com/apxxxxxxe/Bouyomi/assets/39634779/df88fbf3-9b8f-49b2-b656-d82816a6c4ac)  
BouyomiChanPathの設定例

### JapaneseOnly
default: ```true```

棒読みちゃんにはSAPIから声質をリストアップする機能があり、その設定項目には```日本語用エンジンのみリストアップする```というものが含まれています。  

![image](https://user-images.githubusercontent.com/39634779/209561364-8c41e239-5b17-4165-ab56-b23104964e41.png)

```JapaneseOnly```はこれに対応しています。内部処理の整合性を保つため、常に両者の値は揃えてください。   
**揃っていない場合、表示がずれます(声質Aを指定したはずが、一つ下の声質Bの声になった、など)。** 

ちなみに棒読みちゃんの```日本語用エンジンのみリストアップする```オプションはデフォルトで```True```であり、よって```JapaneseOnly```もデフォルトで```true```です。  
前者を何らかの理由により変更した場合のみ編集してください。

