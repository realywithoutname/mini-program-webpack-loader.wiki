loader 主要做了以下几件事情：
- 解析 wxss，wxml，wxs 依赖，添加到打包任务（**会对注释中的依赖进行解析，所以不要注释**）
- 解析 json 中的自定义组件，添加到打包任务
- 计算依赖的相对路径，回写相对路径到代码

#### loader 能力
  - 支持 wxss，wxml，wxs 小程序格式文件的转换
  - 支持 wxss，wxml，wxs 文件中以项目根目录为绝对路径根目录查找依赖（**对老代码支持**）
  - 支持 wxss，wxml，wxs 中使用 webpack resolve.alias

#### 注意点
  - app.json（或其他入口）文件在打包过程中添加 page 时，需要先创建对应的文件，否则不会打包新的 page
  - 为了减小包体积，使用 css 预处理的脚本必须以 `.scss` 结尾，如果同时需要引入其他 wxss 文件，最好在 wxss 文件内 `import` wxss 和 scss
  - 由于 sass-loader 不支持 resolve.alias，所以 `.scss` 文件必须使用相对路径
  - 由于 sass-loader 会把 import 的内容直接打包到一个文件，所以不要在 `.scss` 文件中 import `.wxss`

  使用示例：
  ~~~ css
    /* a.wxss */
    @import "a/b.wxss";
    @import "a/c.scss"; /* 这里 a/c.scss 将被转换为 a/c.wxss */

    /* a/c.scss 使用 sass-loader 处理后需要使用 file-loader 处理文件名为 [name].wxss */
    @import "./variables.scss"
    .class {
      border: $border solid #000;
    }
  ~~~