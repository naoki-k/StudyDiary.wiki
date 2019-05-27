遊び疲れてちゃんと調べられなかった...

---
---

# 👀簡単に見ていく

___

## 🗒Validationとは

言わずもがな

___

## バリデーションの種類

![Validation](https://github.com/naoki-k/StudyDiary/blob/picture/validation.jpg)

___

## 🗒ActiveRecord::Validations

モデルとデータベースが値をやり取りする際の、値に対する制約をかけているところ。

**内部的には、引数をもとにコールバックを生成している**

___

## 🗒使い方①(共通Validatorを指定する)

```ruby
validates :content, presence: true, length: { maximum: 140 }
```

___

## 🗒使い方②(メソッドのシンボルを渡す)

そのクラス特有のバリデーションをする場合。

```ruby
validate  :picture_size

  private

    # アップロードされた画像のサイズをバリデーションする
    def picture_size
      if picture.size > 5.megabytes
        errors.add(:picture, "should be less than 5MB")
      end
    end
```

___

## 🗒モデルのバリデーションとStrongParameters

railsは、 `Skinny Controller, Fat Model` の精神でコーディングをする。  
でも、なんでもモデルに任せれば良いというわけではなく、それぞれのレイヤーで担当すべきバリデーションがある。  
Controllerは受け取った情報をモデルに渡す係だから、値の仕様に詳しくなくとも送るデータかどうかは判別すべき  
マスアサインメントの脆弱性も対策できる。  
Modelは値の詳細な仕様を元に検証する必要がある。  
Controllerを介さないこともあるから、一応Modelでも存在チェックをする。  

___

## 🗒Activeレコードオブジェクトのライフサイクル

> 通常、Railsアプリケーションが運用されている間、オブジェクトは作成され、更新され、そして削除されます。  
 Activeレコードは、アプリケーションとデータの制御のために、このオブジェクトのライフサイクルにフックする機能を提供してくれます。  
オブジェクトの状態が切り替わる前後に、コールバックによって任意の処理をトリガ出来るようになります。  

___

## 🗒俺なりの捕捉(あってるかわからん)

コントローラはプロジェクト全体の流れでコーディングするが、モデルはオブジェクトのライフサイクルの中でコーディングするイメージ。  
Railsではテーブルのレコードをモデルのインスタンスにして扱うので、レコードに機能を積んで旅をさせる。  
モデルのコーディングは、仕組みを書いていくことと、制約を掛けていくことの２つがあるように思う。  
インスタンスを一人歩きさせまくるので、シングルトンメソッドの作り方、privateの掛け方がキモになる気がする。  

___

## 🗒コールバック

> コールバックはオブジェクトのライフサイクルの特定タイミングで呼び出されるメソッドです。   
コールバックを使えば、Activeレコードが作成された時、保存された時、削除された時、検証された時、またデータベースから読み込まれた時など、 任意のタイミングで実行するコードを書くことが出来るようになります。  
 
___

## 🗒Validationコールバックはいつ呼ばれるか

```
create
create!
save
save!
update
update!
```

___

## 🗒呼ぶタイミングを指定する

```ruby
validates :username, presence: true, on: :create
```

___

## 🗒トリガーを引く

valid?メソッドでトリガーを引くことができる。

```ruby
モデルオブジェクト.valid?
```

___

## 🗒カスタムバリデータ

>カスタムバリデータ (validator) は、ActiveModel::Validatorを継承するクラスです。  
これらのクラスでは、validateメソッドを実装する必要があります。  
このメソッドはレコードを1つ引数に取り、それに対してバリデーションを実行します。  
カスタムバリデータはvalidates_withメソッドを使って呼び出します。  

validates_withメソッドでコールバックを作成する。

```ruby
class MyValidator < ActiveModel::Validator
  def validate(record)
    unless record.name.starts_with? 'X'
      record.errors[:name] << '名前はXで始まる必要があります'
    end
  end
end
 
class Person
  include ActiveModel::Validations
  validates_with MyValidator
end
```

> 個別の属性を検証するためのカスタムバリデータを追加するには、ActiveModel::EachValidatorを使用するのが最も簡単で便利です。  
この場合、このカスタムバリデータクラスはvalidate_eachメソッドを実装する必要があります。  
このメソッドは、そのインスタンスに対応するレコード、バリデーションを行う属性、そして渡されたインスタンスの属性の値の3つの引数を取ります。  
  
validationのトリガーが作られる。デフォルトのvalidationと同様に `validates` の引数に渡せる。  
一番下に載せた `presence` バリデーションの実装コードでわかるように、中身はシンプルにかける。  

```ruby
class EmailValidator < ActiveModel::EachValidator
  def validate_each(record, attribute, value)
    unless value =~ /\A([^@\s]+)@((?:[-a-z0-9]+\.)+[a-z]{2,})\z/i
      record.errors[attribute] << (options[:message] || "はメールアドレスではありません")
    end
  end
end
 
class Person < ApplicationRecord
  validates :email, presence: true, email: true
end
```

## 🗒内部実装

概要:
validateメソッドがコールバックを作る。  
validationsメソッドがvalidates_withメソッドを介し、validateメソッドを呼ぶ。引数はProc。

activemodel/validations.rb

```ruby
def validate(*args, &block)
        options = args.extract_options!

        if args.all? { |arg| arg.is_a?(Symbol) }
          options.each_key do |k|
            unless VALID_OPTIONS_FOR_VALIDATE.include?(k)
              raise ArgumentError.new("Unknown key: #{k.inspect}. Valid keys are: #{VALID_OPTIONS_FOR_VALIDATE.map(&:inspect).join(', ')}. Perhaps you meant to call `validates` instead of `validate`?")
            end
          end
        end

        if options.key?(:on)
          options = options.dup
          options[:on] = Array(options[:on])
          options[:if] = Array(options[:if])
          options[:if].unshift ->(o) {
            !(options[:on] & Array(o.validation_context)).empty?
          }
        end

        set_callback(:validate, *args, options, &block)
end
```

activemodel/validations/validates.rb

```ruby
def validates(*attributes)
        defaults = attributes.extract_options!.dup
        validations = defaults.slice!(*_validates_default_keys)

        raise ArgumentError, "You need to supply at least one attribute" if attributes.empty?
        raise ArgumentError, "You need to supply at least one validation" if validations.empty?

        defaults[:attributes] = attributes

        validations.each do |key, options|
          next unless options
          key = "#{key.to_s.camelize}Validator"

          begin
            validator = key.include?("::") ? key.constantize : const_get(key)
          rescue NameError
            raise ArgumentError, "Unknown validator: '#{key}'"
          end

          validates_with(validator, defaults.merge(_parse_validates_options(options)))
        end
end
```

`key = "#{key.to_s.camelize}Validator"` ここで探しに行ってそう

activemodel/validations/with.rb

```ruby
def validates_with(*args, &block)
        options = args.extract_options!
        options[:class] = self

        args.each do |klass|
          validator = klass.new(options, &block)

          if validator.respond_to?(:attributes) && !validator.attributes.empty?
            validator.attributes.each do |attribute|
              _validators[attribute.to_sym] << validator
            end
          else
            _validators[nil] << validator
          end

          validate(validator, options)
        end
end
```

activemodel/callbacks.rb

```ruby
def set_callback(name, *filter_list, &block)
          type, filters, options = normalize_callback_params(filter_list, block)

          self_chain = get_callbacks name
          mapped = filters.map do |filter|
            Callback.build(self_chain, filter, type, options)
          end

          __update_callbacks(name) do |target, chain|
            options[:prepend] ? chain.prepend(*mapped) : chain.append(*mapped)
            target.set_callbacks name, chain
          end
end
```

presence.rb
```ruby
class PresenceValidator < EachValidator # :nodoc:
      def validate_each(record, attr_name, value)
        record.errors.add(attr_name, :blank, options) if value.blank?
      end
end
```

それぞれのValidatorは難しいことをしていない。  
validateやvalidatesでメソッドのシンボルを探し、コールバックを作成してる。  
シンボルがあれば、オブジェクトからsendメソッドなどで呼び出せる。

# 📚Relations


1. http://ruby.studio-kingdom.com/rails/guides/active_record_callbacks
2. https://railsguides.jp/active_record_validations.html
3. https://qiita.com/kasei-san/items/0392097791d3a5998216