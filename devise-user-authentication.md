# devise登录模块
### 1.加入gem包
```ruby
gem 'devise'
bundle install
```
### 2.生成必要的配置文件
```shell
rails g devise:install
#create config/initializers/devise.rb
#create config/locales/devise.en.yml

修改config/environments/development.rb文件：
config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }
```
### 3.生成用户的model
```shell
rails g devise user
# 会生成 models/user.rb 和 db/migrate/20180413060449_devise_create_users.rb文件,
# 同时将devise_for :users加入到routes.rb文件里，用来生成devise相关的路由
# 可以在db/migrate/20180413060449_devise_create_users.rb迁移文件里加入你自定义的字段，然后迁移数据库：
rake db:migrate
```
### 4.将登录动作加到需要的地方去
这个时候已经生成了devise用户认证所需要的资源，在此demo中home_controller的访问需要先登录，那么加入如下代码：
```ruby
class HomeController < ApplicationController
  before_action authenticate_user!
```
* home_controller的所有action时会预先执行`authenticate_user!`以判断是否登录，否则重定向到登录页。在action里我们可以使用`current_user`方法获取当前登录用户，在此demo中我将`authenticate_user!`封装到`auth_current_user`方法中，用实例变量`@current_user`存储`current_user`的用户，这样在action和页面上都好使用。<br>
* 访问`home#index`,对应的url: `127.0.0.1:3000`,页面跳转到了登录页。<br>
* devise 已经自带了 controller 和 views，所以登录的认证代码和页面我们都不需要写，但是devise自带的页面非常简单，我们可以进行定制。
先生成devise的所有页面：<br>
`rails g devise:views`<br>
会在views下生成devise文件夹。
### 5.devise可以自定义controller的动作
* 如果我们要自定义登录动作，新建一个sessions_controller.rb,继承自Devise::SessionsController，重写new方法，
```ruby
class SessionsController < Devise::SessionsController
  def create
    # do someting
    super
  end
end
```
在这个controller里还有一个destroy方法，是登出动作，我们同样可以重写它。
* 类似的，注册相关的动作所在的controller为 Devise::RegistrationsController，注册表单填写动作为new，注册提交动作为create。
* devise找回密码的方式是邮件确认，邮件中的url是重置密码的链接，链接中包含了验证token，点击链接便可设置新的密码，这些devise都已经为我们做好了，CCP中也是用的这个机制。在CCP中，已经登录之后想要修改密码，需要输入旧密码确认，这是自定义的动作，与devise无关。

# pretender + rolify 创建管理员角色，并管理用户数据
### 1.pretender原理
devise浏览器登录的原理是将用户信息（user_id）存储在session中，pretender的原理就是将session用户信息替换成伪装的用户。
### 2.rolify原理
rolify的原理就是在数据库中生成一个角色表，并将角色与用户关联起来，其实省的事仅仅是少了角色的插入与查询代码。
### 3.加入gem 
```ruby
gem 'pretender'
gem 'rolify'
```
### 4.生成角色表，并与用户表关联起来
```ruby
rails g rolify Role User  
# Role为角色表的model，User为用户的model（devise登录使用的model）
然后迁移数据库
rake db:migrate
# 这个时候user.rb文件会多了一行代码：
class User < ApplicationRecord
  rolify
# 用户已经与角色关联起来，查看某个用户是否有某个角色：
u1 = User.first
u1.has_role? :admin

# =>  Role Load (0.9ms)  SELECT `roles`.* FROM `roles` INNER JOIN `users_roles` ON `roles`.`id` = `users_roles`.`role_id` WHERE `users_roles`.`user_id` = 1 AND (((roles.name = 'admin') AND (roles.resource_type IS NULL) AND (roles.resource_id IS NULL)))

# 为用户添加角色（角色名可以随便定义）
u1.add_role :admin
```
### 5.使用pretender伪装用户
* 添加三个action，一个用来获取用户列表，一个用来执行伪装动作，还有一个用来停止伪装。我将这个三个action放在personals_controller.rb文件里。
```ruby
  def identity
 # 获取用户列表
    @users = User.page(params[:page]).per(20)
  end

  def impersonate
   # 执行伪装动作
    user = User.find(params[:id])
    impersonate_user(user)
    redirect_to root_path
  end

  def stop_impersonating
    # 结束伪装
    stop_impersonating_user
    redirect_to root_path
  end

# 同时需要配置好相应的路由
```
### 6. 结合用户角色控制权限
查看其它用户数据的权利只有admin角色的用户才有，我们需要在代码上做角色判断，在personals_controller.rb文件中加入代码：
```ruby
before_action :require_admin!,only: [:impersonate,:stop_impersonating]

  def require_admin!
    render 'forbidden/index', status: :forbidden unless @current_user.has_role?(:admin) || true_user.present?
  end
```
