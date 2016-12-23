
## はじめに

ここでは、以下のサンプルCSVファイルを使用して操作手順を説明します

* Sample CSV
```
Name,Birthday,Gender,Married,PocketMoney
Joe Maldonado,6/4/1955,Male,N,$7028.74
Mae Ross,10/10/1981,Male,Y,$1847.49
Adele Owen,10/8/1993,Female,N,$2615.28
Nina Pope,7/24/1967,Male,Y,$6265.55
Marian Young,12/3/1969,Male,N,$9165.00
Nicholas Cruz,3/16/1971,Male,Y,$8435.71
Effie Moody,7/23/1990,Female,Y,$6883.24
Larry Carson,11/12/1970,Male,N,$723.88
Edna Watson,3/6/1967,Male,Y,$203.56
Bettie Bishop,9/17/1985,Female,N,$5471.29
Verna Fowler,12/8/1972,Male,N,$43.31
Ola Zimmerman,6/5/1961,Female,Y,$1354.57
Rachel Hart,10/3/1975,Female,Y,$8221.86
Victor Ortega,7/13/1994,Female,N,$3123.46
Cora McCarthy,5/5/1993,Male,N,$5169.83
Manuel Ellis,6/25/1965,Male,N,$6902.36
Dominic Brady,10/27/1962,Female,N,$5469.58
Olivia Clayton,10/11/1973,Male,Y,$6878.16
Matilda Medina,7/2/1998,Male,Y,$7714.14
Sallie Hodges,12/17/1984,Female,N,$619.67
Fanny Wade,11/15/1955,Female,Y,$7131.52
Allen Mathis,2/22/1953,Male,N,$5410.88
Steve Hampton,11/15/1958,Female,Y,$3942.96
Jayden Williamson,9/15/1991,Male,Y,$383.83
...
```

## CSVファイルを自動設定で読み込む

#### 1. [Configuration Script] コンボボックスで(Auto Generate)を選択します
#### 2. [Open]ボタンをクリックしてCSVファイルを選択します

![manual-01.png](https://github.com/pierre3/CsvEditSharp/blob/master/Documents/manual/manual-01.png)

#### 3. 次に表示されるダイアログで、選択したCSVファイルを元に自動生成されるConfiguration Scriptの設定を入力します

![manual-03.png](https://github.com/pierre3/CsvEditSharp/blob/master/Documents/manual/manual-03.png)

  - Config Name： Configuration Scriptの名前を指定します
  - Target File Encoding: CSVファイルのエンコーディングを指定します
  - Has Header record: CSVファイルの１行目にヘッダレコードがない場合はチェックを外します

#### 4. ダイアログで[OK]をクリックすると、次のようなConfiguration Scriptが自動生成されます

![manual-04.png](https://github.com/pierre3/CsvEditSharp/blob/master/Documents/manual/manual-04.png)

- CSVファイルのレコードがC#のクラスにマップされます
- `RegisterClassMap<T>()`内に、CsvHelperのClassMapを用いたクラスマッピングの設定が記述されています。 
  - この部分をカスタマイズすることで、CSVファイルの読み書きの設定をきめ細かく指定することが可能です。
  - 記述方法などの詳細はCsvHelperのドキュメントを参照してください。
      - [https://joshclose.github.io/CsvHelper/](https://joshclose.github.io/CsvHelper/) 

#### 5. (CSVファイル名)のタブを選択します

Configuration Scriptの設定を用いて読み込まれたCSVファイルの内容が次の様に表示されます

![manual-05.png](https://github.com/pierre3/CsvEditSharp/blob/master/Documents/manual/manual-05.png)


***

## Configuration Scriptを編集する

自動生成されたConfiguration Scriptでは、すべてのカラムが文字列として扱われます。  
Scriptを編集して、カラムの内容に応じたデータ型で扱えるようにしてみましょう。

### カラム毎のデータ型

カラム毎に割り当てるデータ型を次のように割り当てる場合を例にします

- Name: 文字列　(string)
- Birthday: 日付時刻　(DateTime)
- Gender: enum (Gender) 
- Married: 真偽値　(bool)
- PocketMoney: 実数値 (double)

#### `RegisterClassMap<T>()`の修正

Genderの選択肢を定義するためのenum定義を追加し、
`RegisterClassMap<T>()`に渡すデリゲートの中身を以下の様に書き換えます

```cs
enum Gender
{
    Male,
    Female
}
RegisterClassMap<FieldData>(classMap =>
{
    classMap.Map(m => m.Name).Name("Name");
    classMap.Map(m => m.Birthday).Name("Birthday")
    	.TypeConverterOption("M/d/yyyy");
    classMap.Map(m => m.Gender).Name("Gender");
    classMap.Map(m => m.Married).Name("Married")
    	.TypeConverterOption(true,"Y")
    	.TypeConverterOption(false,"N");
    	
    var culture = System.Globalization.CultureInfo.GetCultureInfo("en-us");
    classMap.Map(m => m.PocketMoney).Name("PocketMoney")
    	.TypeConverterOption("C")
    	.TypeConverterOption(NumberStyles.Currency)
    	.TypeConverterOption(culture);
});
```

読み取り時のカラムの書式や表示・出力時のフォーマットの指定に`TypeConverterOption()`を使用します。    
`TypeConverterOption()`には、多数のオーバーロードがあり、いろいろな設定を行うことができます。  
 詳細は[CsvHelperのドキュメント](https://joshclose.github.io/CsvHelper/)を参照ください。

