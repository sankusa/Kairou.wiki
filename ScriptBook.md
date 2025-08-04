Kairouでは、ScriptBookというオブジェクトを管理単位としてイベントを構築します。  
ScriptBookはアセット形式・コンポーネント形式があり、相互変換可能(予定)です。  

### ScriptBookの基本構造
ScriptBook  
├ Page0  
│ ├ Command0  
│ ├ Command1  
│ ├ ...  
├ Page1  
│ ├ Command0  
│ ├ Command1  
│ ├ ...  
├ Page2  
├ ...  

上図のように、ScriptBookは内部に複数のページを持ち、各ページは内部に複数のコマンドを持ちます。  
<b>ScriptBookは実行時、最初のページのみ処理されます。</b>  
他のページを呼び出したい場合はページ呼び出し機能を持つコマンドを使う必要があります。  

### ScriptBookのその他の項目
#### Id
ScriptBookのIdは基本的には入力不要です。Idを使用してScriptBookを呼び出す機能を使用する場合には、一意となるIdを定める必要があります。

### Pageのその他の項目
#### Id
PageのIdは、ページ呼び出し時に必要になります。自動的に呼び出されるエントリーぺージ(0ページ目)以外は、ScriptBook内で一意となるIdを定める必要があります。  