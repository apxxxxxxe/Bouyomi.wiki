**※以下は最新版における情報です。インストールされているバージョンが最新版であることをご確認ください。**

## 設定の解説
Bouyomiにはいくつか設定可能な項目があり、それは```config.json```というファイル内に記述されています。

## 設定ファイルの場所
設定ファイルの場所は```(SSP本体フォルダ)/plugin/Bouyomi/config.json```です。 
![image](https://user-images.githubusercontent.com/39634779/209620707-c2b46a1e-59d1-49ef-b39b-597d0b1f25e8.png)
 
このファイルを編集することで設定の変更ができます。

![image](https://github.com/apxxxxxxe/Bouyomi/assets/39634779/1dbef06d-fafb-4568-9468-bd5fe9637fdf)  
config.jsonをエディタ(notepad.exe)で開いた様子

### (余談)JSONについて
設定ファイルは[JSON](https://www.json.org/json-ja.html)という形式で記述されています。データ形式の一種ですが、これを設定するために特別な知識は今回必要ありません。  
プログラムに読んでもらいやすいような形式で書いてあるだけだと理解していただければ結構です。

## 設定項目について
現在```config.json```では以下の3項目が設定可能です。
- ```NoVoiceByDefault```
- ```BouyomichanPath```
- ```JapaneseOnly```

以下で詳細を解説します。

### NoVoiceByDefault
default: ```false```

![image](https://github.com/apxxxxxxe/Bouyomi/assets/39634779/780807b9-1d5f-4933-961d-0e0f92ae5166)
![image](https://github.com/apxxxxxxe/Bouyomi/assets/39634779/e08abac3-782e-4f5e-a158-52d65bbd340a)

Bouyomiにおいて、デフォルトの状態では棒読みちゃん上で指定した声質で読み上げるようになっています。  
しかし、ゴーストを切り替えた直後などに意図しない声質で読み上げられるのを避けたい場合、本項目を`true`にすることで問題を解決できます。

これを`true`にすると、デフォルトの声質が`棒読みちゃん上で指定(デフォルト)`から`読み上げなし`になり、Bouyomi上で明示的に声質を指定するまで読み上げられなくなります。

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

