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
### 5. 