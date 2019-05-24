ちょー読みにくいのであとで整形します。。

---
---

# 👀簡単に見ていく

___

## 🗒StrongParametersとは①
> StrongParameters は, require と permit からなる Action Controller のパラメータです。

___

## 🗒何ができるか
> ユーザから意図しない構造で渡ってきたパラメータに対して、コントローラおよび早期の段階で例外として処理できます。

___

## 🗒挙動

### require

必須項目を指定することができる。  
必須項目がnullだった場合に例外を出す。

```ruby
params.require(:age)
# => ActionController::ParameterMissing: param is missing or the value is empty: age
```

### permit

ホワイトリストのようなもの。  
受け取るパラメータを指定することができる。  
指定したパラメータ以外を除外する。

```ruby
received_json = {
  name: 'Bob',
  books: [
    { book_code: 0, title: 'Title_0' },
    { book_code: 1, title: 'Title_1' },
    { book_code: 2, title: 'Title_2' },
  ],
}

params = ActionController::Parameters.new(received_json)

params.permit(:name)
# Unpermitted parameters: books
# => {"name"=>"Bob"}
```

___

## 🗒コントローラで使う
`ActionController` の `params` に対して使える。

**利用例:** `params.require(:person).permit(:name, :age)`

読み解くと、 `:person` が無ければ例外を出し、 `:name` と `:age` 以外のパラメータがあれば例外を出す。

___

## 🗒コントローラ以外で使う
> ActionController::Parameters というクラスがコントローラにおける params をラップしているクラス

と言うことで、このクラスを使えばコントローラ外でも使える。

```ruby
raw_params = {user: {name: 'taro', email: 'taro@example.com'}}
params = ActionController::Parameters.new(raw_params)
params.require(:user).permit(:name, :email)
```

___

## 🗒JSONがネストしているとき
**JSON**
```ruby
{user:{name: 'taro', friend: {name: 'jiro', email: 'jiro@example.com'}}}
```

**StrongParameters**
```ruby
params.require(:user).permit(:name, friend: [:name, :email])
```

___

## 🗒許可していないパラメータで例外を出す
デフォルトでは、permitしていないパラメータは無視される。  
ログには、 `Unpermitted parameters:` が出力される。

`config/application.rb` でraiseするようにできる。

```ruby
# デフォルトは :log
config.action_controller.action_on_unpermitted_parameters = :raise
```

___

## 🗒全てのパラメータを許可する

```ruby
# デフォルトでは false
config.action_controller.permit_all_parameters = true
```

___

# 👀深掘り

___

## 🗒StrongParametersとは②
> strong_parameters とは、mass assignment で余計なパラメータをモデルの属性にセットさせないための新しい仕組みです。Rails 4.0 からはこれが標準になります。Rails2.x と 3.x はattr_accessibleやattr_protectedなどで似たような機能が提供されていましたが、これだと管理が煩雑になるケースがありました。

>2012年の3月くらいにGitHub が mass assignment の脆弱性を突かれたことで 、この問題をどうにかしようという流れが起き、最終的に strong_parameters が作られるという経緯を辿りました。

___

## 🗒mass assignmentとは
モデルのインスタンスに一度に複数のパラメータを設定すること。

___

## 🗒mass assignmentの脆弱性
ユーザーに変更されたくない隠し属性がある場合、formのフィールドを作らなければその属性が送られてくることは無い。  
しかし、ブラウザ(form)を介さないリクエストで属性を渡されてしまうと、変更を許してしまう。

___

## 🗒StrongParameter前の脆弱性対策
`attr_accessible` `attr_protected`  
この2つの機能で、モデル内で脆弱性対策をしていた。

___

## 🗒内部実装　
独立したgemとして存在するみたい [Github](https://github.com/rails/strong_parameters)

`ActionController::StrongParameters` の中身⬇️  
```ruby
module StrongParameters
    extend ActiveSupport::Concern

    included do
      rescue_from(ActionController::ParameterMissing) do |parameter_missing_exception|
        render :text => "Required parameter missing: #{parameter_missing_exception.param}", :status => :bad_request
      end
    end

    def params
      @_params ||= Parameters.new(request.parameters)
    end

    def params=(val)
      @_params = val.is_a?(Hash) ? Parameters.new(val) : val
    end
  end
```

`require` の定義  
```ruby
def require(key)
      self[key].presence || raise(ActionController::ParameterMissing.new(key))
end
```

意外とシンプル。

`permit` の定義
```ruby
def permit(*filters)
      params = self.class.new

      filters.flatten.each do |filter|
        case filter
        when Symbol, String
          permitted_scalar_filter(params, filter)
        when Hash then
          hash_filter(params, filter)
        end
      end

      unpermitted_parameters!(params) if self.class.action_on_unpermitted_parameters

      params.permit!
end
```

`permit!` の中身  
```ruby
def permit!
      each_pair do |key, value|
        value = convert_hashes_to_parameters(key, value)
        Array.wrap(value).each do |_|
          _.permit! if _.respond_to? :permit!
        end
      end

      @permitted = true
      self
end
```

aliasもあった
```ruby
alias :required :require
```

割愛します。  
同様の挙動をさせる方法を想像することはできるけど、  
思った以上に気が利いてて面白いなー。

___

# 📚References

1. [RailsのStrongParametersと友だちになった](https://qiita.com/staka121/items/b564e980fb1ae51a462e)
2. [Rails4 の Strong Parameters でリクエストパラメータを検証する](https://www.techscore.com/blog/2013/01/29/rails4-%E3%81%AE-strong-parameters-%E3%81%A7%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%82%92%E6%A4%9C%E8%A8%BC%E3%81%99%E3%82%8B/)
3. [7. StrongParameters](https://www.techscore.com/tech/Ruby/rails-4.0/strong-parameters/)
4. [Rails4のMass Assignment脆弱性対策のStrong Parametersについて](http://wada811.blogspot.com/2013/08/strong-parameters-mass-assignment-vulnerability-countermeasure-in-rails4.html?m=1)
5. [APIリファレンス](https://api.rubyonrails.org/classes/ActionController/StrongParameters.html)
6. [Rails4.0に含まれる strong_parameters について](https://blog.willnet.in/entry/2012/10/26/005901)