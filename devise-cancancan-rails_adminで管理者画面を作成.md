## 目的
* devise/cancancan/rails_adminというgemを使って、ユーザーの権限設定や管理画面を作成する。

## gemのインストール
* Gemfileに以下を追加
```
gem 'devise'
gem 'cancancan'
gem 'rails_admin'
```
* gemをインストール
```
bundle install
```
## deviseのセットアップ
* deviseのインストールとuserモデルの作成
```
rails g devise:install
rails g devise user
rails db:migrate
```
* `<host>:3000/users/sign_up`にアクセスして、ユーザーを登録

## cancancanのセットアップ
* abilityというモデルを作成
```
rails g cancan:ability
```

## rails_adminのセットアップ
* rails_adminをインストール
```
rails g rails_admin:install

※　インストールの際にパスワードを聞かれるが、デフォルトの/adminで表示させるため、そのままenterで進む
```

* `config/initializers/rails_admin.rb`を編集（下記の部分のコメントアウトを外す）
```
# == Devise ==
config.authenticate_with do
  warden.authenticate! scope: :user
end
  config.current_user_method(&:current_user)

# == Cancan ==
config.authorize_with :cancan
```

## 管理者の権限を付与
* usersテーブルにadmin_flgというカラムを追加するmigrationを作成
```
rails g migration AddAdminFlgToUser admin_flg:boolean
      invoke  active_record
      create    db/migrate/xxxxxxxxxxxxxx_add_admin_flg_to_user.rb
```

* 上記で作成された`db/migrate/xxxxxxxxxxxxxx_add_admin_flg_to_user.rb`を編集<br>
（カラムの追加場所が一番後ろになってしまうのが気にならない人は飛ばしても良い）
```
def change
  add_column :users, :admin_flg, :boolean, :after => :remember_created_at
end
```

* テーブルにadmin_flgのカラムを追加
```
rails db:migrate
```

* 先ほど登録したユーザーに管理者権限をつける（おそらく`rails c`が早い）
```
rails c
> user = User.find(1)
> user.update_attribute(:admin_flg, true)
```

* admin_flgによってアクセス権があるかどうかを判定する処理を`app/models/ability.rb`に記述
```
class Ability
  include CanCan::Ability

  def initialize(user)
    if user && user.admin_flg?
      can :access, :rails_admin
      can :manage, :all
    end
  end
end
```

## 管理画面の確認
* `<host>:3000/admin`にアクセスし、管理画面が出れば完了

## 追記
### deviseとは

### cancancanとは

### rails_adminとは