# 一、demo中的实现步骤
### 1.faye原理介绍
faye是一个实时推送Server，在继续之前建议先了解一下[faye](https://faye.jcoglan.com/)。可以单独部署faye server也可以嵌入到rails部署，目前看来嵌入到rails中，是一种能够比较方便监控subscribe、publish、unsubscribe的方式。
### 2.安装faye，集成到rails项目中
```ruby
# 增加gem包
gem 'faye-rails'
gem 'thin'
# 执行
bundle install
```
### 3.修改配置文件`config/application.rb`
```ruby
module ProfessionalWorld
  class Application < Rails::Application

+    config.middleware.use FayeRails::Middleware, mount: '/faye', timeout: 25 do
+      map '/notify/aaa' => NotifyController
+      map default: NotifyController
+      add_extension(ClientEvent.new)
+    end
+    config.middleware.delete Rack::Lock

  end
end
```
* 这个配置相当于将faye服务集成到rails中，挂载的路径是`/faye`，路径的命名决定了js文件的命名，在demo中我们会在页面上引用一个`faye.js`文件。
* ` map '/notify/aaa' => NotifyController`表示通过`NotifyController`处理channel`'/notify/aaa'`的事物，包括`subscribe、unsubscribe、publish`。
