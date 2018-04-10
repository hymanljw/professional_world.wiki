# 一、简单的Gems

### 1. gem 'audited'
* 是一个扩展组件，用于记录`model`的修改。原理是建一个`audits` 表，存储你需要记录`model`的变更。
  此**demo**已经加入了这个组件，model: `User`
* `wiki`  [https://github.com/collectiveidea/audited](https://github.com/collectiveidea/audited)
### 2. gem 'bootstrap-kaminari-views'
* 用于生成包含`bootstrap`主题的`kaminari`分页组件，需要依赖`gem 'bootstrap-sass'`。
  此**demo**已经加入了这个组件，在根路径的文章列表页
* `wiki`  [https://github.com/matenia/bootstrap-kaminari-views](https://github.com/matenia/bootstrap-kaminari-views)
### 3. gem 'carrierwave'
* 用于文件上传的组件，可以将`model`中的某个字段挂载到对应的`Uploader`。此**demo**中`User`的字段`head_img`挂载了`UserHeadUploader`，在`head_img`中存储的是图片的路径。`UserHeadUploader`会自动将文件与字段的路径关联起来，获取图片的`url`只需调用`@user.head_img_url`方法。
* `wiki` [https://github.com/carrierwaveuploader/carrierwave/wiki](https://github.com/carrierwaveuploader/carrierwave/wiki)
### 4. gem 'carrierwave-aws'
* 通过AWS-SDK组件可以将上传的文件用AWS S3 存储。
* `wiki` [https://github.com/sorentwo/carrierwave-aws](https://github.com/sorentwo/carrierwave-aws)
### 5. gem 'carrierwave_backgrounder'
* 这个gem包通过后台任务来处理文件上传/处理的问题，CCP项目中的文件是上传到AWS上的，项目中我没有看到真正使用到`carrierwave_backgrounder`
* `wiki`  [https://github.com/lardawge/carrierwave_backgrounder](https://github.com/lardawge/carrierwave_backgrounder)
### 6. gem 'chardinjs-rails'
* 一个可以搭建覆盖说明的组件，没有深入去研究，不是很重要的组件
* 没有`wiki`，只有一个[`demo`](https://github.com/felipeclopes/chardinjs-example)
### 7. gem 'charlock_holmes'
* 使用ICU的Ruby字符编码检测库,同时可以将字符转换成需要的编码。
* `检测：`在rails c 中检测字符的编码格式，`CharlockHolmes::EncodingDetector.detect('hello world')` #=> `{:type=>:text, :encoding=>"UTF-8", :ruby_encoding=>"UTF-8", :confidence=>15}`
* `转换：`在rails c 中转换字符编码，`CharlockHolmes::Converter.convert('嗨咯',"UTF-8","GBK")` #=> `"嗨咯"`
* `wiki` [https://github.com/brianmario/charlock_holmes](https://github.com/brianmario/charlock_holmes)
### 8. gem 'coffee-rails'
* 适用于Rails 的 `Coffee Script` 适配器， CoffeeScript是一套JavaScript的转译语言，语法更加的简洁。
* Coffee Script需要单独去学习，这里不做深入研究。
### 9. gem 'copy_carrierwave_file'
* 用来复制上传的文件，CCP中似乎没有用到，而且我感觉没什么用。有兴趣的话可以了解下： [https://github.com/equivalent/copy_carrierwave_file](https://github.com/equivalent/copy_carrierwave_file)
### 10. gem 'countries', require: 'countries/global'
* 关于每个国家的各种有用信息都打包成一个国家的对象，例如currency(货币),country_code
* `wiki` [https://github.com/hexorx/countries](https://github.com/hexorx/countries)
### 11. gem 'deathbycaptcha'
* 用于图片验证码识别，这是一个第三方的服务，需要注册并获取client和token,<br/>   
`client = DeathByCaptcha.new auth[:client], auth[:token], :http`
* 在CCP中主要用于亚马逊页面的图片验证码识别，具体的使用场景还在研究。
* `wiki` [https://github.com/infosimples/deathbycaptcha](https://github.com/infosimples/deathbycaptcha)
### 12. gem 'devise_token_auth'
* 为REST api 提供devise的登录注册接口，验证方式是access_token,而不是session。
* `wiki` [https://www.jianshu.com/p/8068d539a539](https://www.jianshu.com/p/8068d539a539)  `github` [https://github.com/lynndylanhurley/devise_token_auth](https://github.com/lynndylanhurley/devise_token_auth)
### 13. gem 'enumerize’
* 枚举值，可以将model的字段值设置枚举范围，这是个比较简单的gem。
* `wiki` [https://github.com/brainspec/enumerize](https://github.com/brainspec/enumerize)
### 14. gem 'gibbon'
* 封装了MailChimp api，Mailchimp是通过电子邮件订阅 RSS 的在线工具。
* `wiki` [https://github.com/amro/gibbon](https://github.com/amro/gibbon)
### 15. gem 'jquery-turbolink‘
* jQuery插件，用于修复由于引入Turbolinks引起的事件绑定问题
* `wiki` [https://github.com/kossnocorp/jquery.turbolinks](https://github.com/kossnocorp/jquery.turbolinks)
### 16. gem 'kaminari'
* 分页插件，功能非常灵活，配置简单。
* `wiki` [https://github.com/kaminari/kaminari/wiki](https://github.com/kaminari/kaminari/wiki)
### 17. gem 'le'
* Logentries 是一个实时的在线Log 收集和解析的管理平台，le 是Logentries 的ruby client。使用之前必须在Logentries上注册帐号，在配置文件中设置好token，Rails.logger = Le.new('LOGENTRIES_TOKEN')。
### 18. gem 'ledermann-rails-settings'
* 存储一些设置model实例对象的设置，在CCP中只做为用户浏览数据的分页设置。
* [https://github.com/ledermann/rails-settings](https://github.com/ledermann/rails-settings)
### 19. 