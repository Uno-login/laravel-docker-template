# Laravel Lesson レビュー②

## Todo編集機能

### @method('PUT')を記述した行に何が出力されているか
input type="hidden" name="_method" value="PUT"
### findメソッドの引数に指定しているIDは何のIDか
編集したいレコードのid
### findメソッドで実行しているSQLは何か
SELECT * FROM todos WHERE id =
### findメソッドで取得できる値は何か
指定したidのレコード/idがテーブルにない場合はnull
### saveメソッドは何を基準にINSERTとUPDATEを切り替えているのか
対象のデータにそのキーが存在するかで判別し、キーが存在しない場合はINSERT、キーがすでに存在する場合はUPDATE
## Todo論理削除

### traitとclassの違いとは
traitはクラスにプロパティやメソッドを追加するための機能で、classは具体的な処理のまとまりを作成する。
### traitを使用するメリットとは
複数のクラスで共通のメソッドやプロパティを提供することができ、クラスが複数のトレイトを利用することで、複数の機能を組み合わせることができる。
## その他

### TodoControllerクラスのコンストラクタはどのタイミングで実行されるか
クラスプロパティにモデルインスタンスを代入するときに実行される
### RequestクラスからFormRequestクラスに変更した理由
バリデーションルールを設定するため
### $errorsのhasメソッドの引数・返り値は何か
引数にcontent 返り値はboolean
### $errorsのfirstメソッドの引数・返り値は何か
引数にcontent 返り値はstring
### フレームワークとは何か
アプリケーション開発の効率化のために、再利用性や記述場所などが特定しやすい構造
### MVCはどういったアーキテクチャか
Model（DBとのマッピング）、View（表示）、Controller（処理内容）
### ORMとは何か、またLaravelが使用しているORMは何か
ORMはオブジェクトとデータベースを橋渡しする仕組みでLaravelは Eloquentを使用している。
### composer.json, composer.lockとは何か
composer.jsonは依存パッケージを定義するためのファイル。composer.lockはチーム内で同じバージョンを共有するための仕組み。
### composerでインストールしたパッケージ（ライブラリ）はどのディレクトリに格納されるのか
vendorディレクトリに格納されている