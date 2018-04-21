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
* `add_extension(ClientEvent.new)`增加预处理，可以在pulished之前增加验证，以确保安全，文件内容下面说明。
### 4. 增加`app/realtime/client_event.rb`
这个文件位置随意，`realtime/`是我自定义的一个文件夹，这里`ClientEvent`做的情就是在用户进行publish时进行token验证。
```ruby
class ClientEvent
  def incoming(message, callback)
    if message['channel'] !~ %r{^/meta/}
      if message['data']
        if message['data']['token'] != '123456' #Settings.faye_token
         # Setting any 'error' against the message causes Faye to not accept it.
          message['error'] = "403::Authentication required"
        else
          message['data'].delete('token')
        end
      end
    end
    callback.call(message)
  end
end
```
### 5.增加`app/realtime/notify_controller.rb`文件
```ruby
class NotifyController < FayeRails::Controller
  channel '/notify/aaa' do
    monitor :subscribe do
      puts "Client #{client_id} subscribed to #{channel}"
    end
    monitor :unsubscribe do
      puts "Client #{client_id} unsubscribed from #{channel}"
    end
    monitor :publish do
      Rails.logger.info "Client #{client_id} published #{data.inspect} to #{channel}"
    end
  end
end
```
`NotifyController`继承于`FayeRails`提供的`Controller`，匹配到`channel`后，可以在不同的事物中执行相应的操作，在demo中我只是输出日志而已。`subscribe`客户端订阅（连接）channnel，`unsubscribe`客户端取消订阅（断连接），`publish`客户端发布消息。

除了`monitor`方法来监控订阅发布动作以外，`FayeRails`还提供了`observe`和`filter`。`observe`监控模型的变化，`filter`对消息进入、发出进行监控。详细看[官方README](https://github.com/jamesotron/faye-rails)。