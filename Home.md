项目搭建

1、局部安装vue-cli 4.5.15

```D:\ceshi>npm i -D @vue/cli@4.5.15```
![image](https://user-images.githubusercontent.com/15632053/230032947-2e898b40-c8c4-4577-91f5-a36914862d1a.png)

2、初始化项目依赖文件

`D:\ceshi>npm init -y`

![image](https://user-images.githubusercontent.com/15632053/230032529-713a4dd7-77d1-4f71-9fdd-936ff7c5f25c.png)

3、查看vue-cli脚手架版本

```
D:\ceshi>npx vue -V
npm WARN config global `--global`, `--local` are deprecated. Use `--location=global` instead.
@vue/cli 4.5.15
```
![image](https://user-images.githubusercontent.com/15632053/230036656-12e588f8-fefb-487e-8cc2-abed2702454b.png)

4、创建项目

```
D:\ceshi>npx vue create project-v2
```
![image](https://user-images.githubusercontent.com/15632053/230039950-24415d1d-fa00-48cf-9497-c6fddefbd37d.png)

选择vue版本
这里选择vue2

![image](https://user-images.githubusercontent.com/15632053/230040344-e764a22b-5e19-447f-bebf-b5295ed22763.png)
![image](https://user-images.githubusercontent.com/15632053/230040538-83273107-836d-4bbe-977d-87e6bb556b99.png)
![image](https://user-images.githubusercontent.com/15632053/230041047-cdbf74ee-c7f5-4327-b36f-673e6543ba1e.png)

项目改造

使用yarn serve启动项目

![image](https://user-images.githubusercontent.com/15632053/230081161-16e48b6c-7021-48ca-8d8c-ec0c145f01e7.png)

启动后项目默认是不会被自动打开的，所以才需要在工程里创建vue.config.js并添加相关配置，

在工程里创建vue.config.js文件，

![image](https://user-images.githubusercontent.com/15632053/230080382-3ddb7acd-1ee2-46e6-b9e8-a28e64993877.png)

文件内容如下：
```
module.exports = {
    devServer: {
        open: true
    }
}
```

项目结构说明

当前项目使用了4.5.15版本的vue-cli，创建出来的项目结构如下，如果是旧版本的脚手架创建出的项目结构可能不太一样：

![image](https://github.com/front321/vueactionMyOwn/assets/15632053/5be5c95e-e3ff-4528-8588-27a958afc0ea)


ElementUI使用
vue2搭配elementui使用，vue3一般搭配element plus使用。
安装element-ui

![image](https://user-images.githubusercontent.com/15632053/230085415-52c09efa-282f-434d-817a-089218fa96cf.png)


以上是全部引入element ui的做法，下面看下按需引入

![image](https://user-images.githubusercontent.com/15632053/230090854-9e962ff7-39b4-4836-a2bc-e01fc8b8e682.png)

![image](https://user-images.githubusercontent.com/15632053/230090953-e38df4ed-aea2-4a2a-b12b-a04970b93dad.png)

```
PS D:\ceshi\project-v2> npm install babel-plugin-component -D
```

![image](https://user-images.githubusercontent.com/15632053/230273677-ceb59b5a-0c51-4210-8a39-b831431c4d74.png)

修改babel.config.js文件的内容，在其中添加如下内容
```
"plugins": [
    [
      "component",
      {
        "libraryName": "element-ui",
        "styleLibraryName": "theme-chalk"
      }
    ]
  ]
```
并在main.js中添加如下代码（如果只是使用Button的话）：
```
import {Button} from 'element-ui'

Vue.use(Button)
```
此时刷新页面可能会得到如下效果：

![image](https://user-images.githubusercontent.com/15632053/230274758-a6ba9d80-44c3-448f-a987-ab41826eea46.png)

即没有css样式，解决此问题只需重启项目就可以了。

模块化的思想

在src下新建plugins目录，在其内建element.js文件，并写入如下内容：
```
import Vue from 'vue'
import {Button, Tag} from 'element-ui'

Vue.use(Button)
Vue.use(Tag)
```
此时在main.js中写入如下引用语句就能实现使用Button和Tag的效果：
```
import './plugins/element.js'
```

CSS预处理器

在项目中使用CSS预处理器Sass（Scss）

安装
```
PS D:\ceshi\project-v2> npm i sass-loader@7 node-sass@4 -S  出问题了
```

![image](https://user-images.githubusercontent.com/15632053/230278888-f66ff550-ee8f-48a7-909e-638980346e98.png)

报错：
```
PS D:\ceshi\project-v2> npm i sass-loader@7 node-sass@4 -S
npm WARN read-shrinkwrap This version of npm is compatible with lockfileVersion@1, but package-lock.json was generated for lockfileVersion@2. I'll try to do my best with it!
npm WARN deprecated tar@2.2.2: This version of tar is no longer supported, and will not receive security updates. Please upgrade asap.
npm WARN deprecated fsevents@1.2.13: fsevents 1 will break on node v14+ and could be using insecure binaries. Upgrade to fsevents 2.
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@~2.3.2 (node_modules\watchpack\node_modules\chokidar\node_modules\fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@2.3.2: wanted {"os":"darwin","arch":"any"} (current: {"os":"win32","arch":"x64"})

npm ERR! code EBADPLATFORM
npm ERR! notsup Unsupported platform for fsevents@1.2.13: wanted {"os":"darwin","arch":"any"} (current: {"os":"win32","arch":"x64"})
npm ERR! notsup Valid OS:    darwin
npm ERR! notsup Valid Arch:  any
npm ERR! notsup Actual OS:   win32
npm ERR! notsup Actual Arch: x64

npm ERR! A complete log of this run can be found in:
npm ERR!     C:\Users\Administrator\AppData\Roaming\npm-cache\_logs\2023-04-06T05_43_55_904Z-debug.log
```
解决方案:
1、删除package-lock.json后,重新npm install就好了
2、也有说执行npm audit fix --force后,npm install就好了,未测试

安装Sass（CSS预处理器）时一直报错，解决不了
```
gyp verb could not find "python". checking python launcher
gyp verb could not find "python". guessing location
gyp verb ensuring that file exists: C:\Python27\python.exe
gyp ERR! configure error
gyp ERR! stack Error: Can't find Python executable "python", you can set the PYTHON env variable.
gyp ERR! stack     at PythonFinder.failNoPython (D:\ceshi\project-v2\node_modules\node-gyp\lib\configure.js:484:19)
gyp ERR! stack     at PythonFinder.<anonymous> (D:\ceshi\project-v2\node_modules\node-gyp\lib\configure.js:509:16)
gyp ERR! stack     at callback (D:\ceshi\project-v2\node_modules\graceful-fs\polyfills.js:306:20)
gyp ERR! stack     at FSReqCallback.oncomplete (fs.js:168:21)
gyp ERR! System Windows_NT 10.0.22000
gyp ERR! command "C:\\Program Files\\nodejs\\node.exe" "D:\\ceshi\\project-v2\\node_modules\\node-gyp\\bin\\node-gyp.js" "rebuild" "--verbose" "--libsass_ext=" "--libsass_cflags=" "--libsass_ldflags=" "--libsass_library="
gyp ERR! cwd D:\ceshi\project-v2\node_modules\node-sass
gyp ERR! node -v v12.22.12
gyp ERR! node-gyp -v v3.8.0
gyp ERR! not ok
Build failed with error code: 1
```
照着[npm - "Can't find Python executable "python", you can set the PYTHON env variable."](https://stackoverflow.com/questions/34372618/npm-cant-find-python-executable-python-you-can-set-the-python-env-variabl)说的做了一遍，也未能解决我的问题。无奈之下，安装了exe版的python，才解决了我的问题：
```
PS D:\ceshi\project-v2> npm i sass-loader@7 node-sass@4 -S         
npm WARN deprecated tar@2.2.2: This version of tar is no longer supported, and will not receive security updates. Please upgrade asap.

> node-sass@4.14.1 install D:\ceshi\project-v2\node_modules\node-sass
> node scripts/install.js

Cached binary found at C:\Users\Administrator\AppData\Roaming\npm-cache\node-sass\4.14.1\win32-x64-72_binding.node

> node-sass@4.14.1 postinstall D:\ceshi\project-v2\node_modules\node-sass
> node scripts/build.js

Binary found at D:\ceshi\project-v2\node_modules\node-sass\vendor\win32-x64-72\binding.node
Testing binary
Binary is fine
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@1.2.13 (node_modules\chokidar\node_modules\fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@1.2.13: wanted {"os":"darwin","arch":"any"} (current: {"os":"win32","arch":"x64"})
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@2.3.2 (node_modules\fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@2.3.2: wanted {"os":"darwin","arch":"any"} (current: {"os":"win32","arch":"x64"})

+ node-sass@4.14.1
+ sass-loader@7.3.1
updated 2 packages in 6.964s

118 packages are looking for funding
  run `npm fund` for details

PS D:\ceshi\project-v2> 
```
记录下大家的言论：

![image](https://user-images.githubusercontent.com/15632053/230399864-bd52d283-8fd7-4fbc-8c06-2d75fbfd219f.png)

less使用初体验

```
PS D:\ceshi\project-v2> npm i less@3 less-loader@7 -S
npm WARN read-shrinkwrap This version of npm is compatible with lockfileVersion@1, but package-lock.json was generated for lockfileVersion@2. I'll try to do my best with it!
```
使用
```
<style lang="less"></style>
```
使用reset.css

任何一个项目都需要做样式重置，这里我们使用官方的样式重置内容，如果需要补充可以自己手动添加。官网：[https://meyerweb.com/eric/tools/css/reset/]。我们把代码复制下来放在项目中新建的reset.css文件中，然后再app.vue的style中进行引入使用：
```
@import url('./assets/css/reset.css')
```
css样式被重置后，我们在此基础上修改样式会比较舒心。

图标库安装使用

```
PS D:\ceshi\project-v2> npm i -D font-awesome
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@1.2.13 (node_modules\chokidar\node_modules\fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@1.2.13: wanted {"os":"darwin","arch":"any"} (current: {"os":"win32","arch":"x64"})
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@2.3.2 (node_modules\fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@2.3.2: wanted {"os":"darwin","arch":"any"} (current: {"os":"win32","arch":"x64"})     

+ font-awesome@4.7.0
added 1 package from 5 contributors in 9.63s

123 packages are looking for funding
  run `npm fund` for details
```
使用字体库的例子：
```
<i class="fa fa-user"></i>
```
效果如下：
![image](https://user-images.githubusercontent.com/15632053/230730595-12f48992-d68c-49ea-924d-4b13cd1dd6be.png)

我还通过chatgpt问了一下，为啥vue中i标签不是斜体的效果：
![image](https://user-images.githubusercontent.com/15632053/230730762-8b46017e-6011-44a5-b725-7f54dd0164b4.png)

axios和路由的安装使用

```
PS D:\ceshi\project-v2> npm i axios -S
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@2.3.2 (node_modules\fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@2.3.2: wanted {"os":"darwin","arch":"any"} (current: {"os":"win32","arch":"x64"})
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@1.2.13 (node_modules\chokidar\node_modules\fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@1.2.13: wanted {"os":"darwin","arch":"any"} (current: {"os":"win32","arch":"x64"})

+ axios@1.3.5
added 3 packages from 16 contributors in 9.662s

123 packages are looking for funding
  run `npm fund` for details
```
vue2建议使用vur-router的3版本
```
PS D:\ceshi\project-v2> npm i vue-router@3.5.3 -S
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@1.2.13 (node_modules\chokidar\node_modules\fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@1.2.13: wanted {"os":"darwin","arch":"any"} (current: {"os":"win32","arch":"x64"})    
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@2.3.2 (node_modules\fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@2.3.2: wanted {"os":"darwin","arch":"any"} (current: {"os":"win32","arch":"x64"})     

+ vue-router@3.5.3
removed 1 package and updated 1 package in 5.038s

123 packages are looking for funding
  run `npm fund` for details
```

在src下建router目录，在里面建index.js文件，

![image](https://user-images.githubusercontent.com/15632053/232505829-6e01da73-a55c-4087-9885-e12bbb7b8fc3.png)

并在index.js中写入如下内容：

```
import Vue from 'vue'
import Router from 'vue-router'
import Home from '../components/Home.vue'

Vue.use(Router)

export default new Router({
    routes: [
        {
            path: '/home',
            component: Home
        }
    ],
    mode: 'history'
})
```
弹幕中有人说import Vue ...和import Router...应该形成肌肉记忆。
然后在main.js中import router from './router'，注意这样写已经能够导入目标目录下的index.js文件了，其中道理可自行搜索；然后写进new Vue中，如下：

![image](https://user-images.githubusercontent.com/15632053/232513814-caea8fdd-c993-449b-b8ca-76c2a6b8269f.png)

接下来改造App.vue，改造后的内容如下，其实就是开始使用router-view了，
```
<template>
  <div id="app">
    <router-view></router-view>
  </div>
</template>

<script>

export default {
  
}
</script>

<style lang="scss">
@import url('./assets/css/reset.css');
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
```
紧接着访问localhost:8080/home就有结果了：

![image](https://user-images.githubusercontent.com/15632053/232514845-207ab7c6-9948-43d8-b06c-7d6d001dbdba.png)

路由懒加载和异步组件

**登录页面简单验证**

侧重点表单校验、正则校验、方法封装

记录一个问题。由于初版是手工触发表单验证（即点击登录时才触发），在登录那个地方代码是这样写的：
```
<el-form-item>
  <el-button type="primary" @click="login(form)">登录</el-button>
</el-form-item>
```
即给登录触发的函数传了一个参数，这个函数在script中是这样的：
```
<script>
export default {
    data() {
        return {
            form: {
                username: '',
                password: ''
            }
        }
    },
    methods: {
        login(form) {
            this.$refs["form"].validate((valid) => {
                if (valid) {
                    console.log(this.form)
                } else {
                    console.error(this.form)
                }
            })
        }
    }
}
</script>
```
这样，在启动时会报错，error  'form' is defined but never used  no-unused-vars，为什么呢，这是 ESLint 提供的代码静态分析工具的警告信息。它表示你在代码中声明了变量 form，但是在后续的代码中没有使用到该变量。

解决办法有三个：

办法一：如果确实用不到该变量，将其移除即可，或者在方法体内把它使用起来。

办法二：在packege.json文件的eslintConfig模块中，为rules配置no-unused-vars属性并且值为off，该方法不推荐。因为ESLint的目的是帮助开发者发现潜在的问题和维护代码的一致性和可读性。它可以根据预定义的规则对代码进行静态分析，并给出相应的警告或错误。在开发过程中，你可以根据自己的需求和项目规范来配置和使用 ESLint。

![image](https://github.com/front321/vueactionMyOwn/assets/15632053/4ce72526-2144-4e29-a3a9-d45767b8c347)

方法三：在定义了却未使用的变量上添加下面一行注释，

```
// eslint-disable-next-line no-unused-vars
或
// eslint-disable-next-line
```
**登录页进阶验证**

Message的使用

在做简单登录页时使用了Message组件，刷新页面发现一直有个消息提示框，如下：

![456529e0598fd40538737174d85ca80](https://github.com/front321/vueactionMyOwn/assets/15632053/d207136e-da07-4d0b-85a3-65071730bb11)

原因是对Message的使用不对，import之后应该按如下方式把组件注册到Vue实例的原型链上

```
Vue.prototype.$message = Message;
```

关于对齐方式

通过设置 label-position 属性可以改变表单域标签的位置，可选值为 top、left，当设为 top 时标签会置于表单域的顶部。

![image](https://github.com/user-attachments/assets/e131a0fe-59dd-4bc4-809c-2a5bfebe97fd)
![image](https://github.com/user-attachments/assets/356c2510-395e-45ea-8686-b4beb1b4c022)

对应的源码：
```
<template>
    <div class="login">
        <el-card class="box-card">
            <div slot="header" class="clearfix">
                <span>通用后台管理系统</span>
            </div>

            <el-form
            :label-position="labelPosition"
            label-width="150px"
            :model="form"
            ref="form"
            >
                <el-form-item label="用户名" prop="username">
                    <el-input v-model="form.username"></el-input>
                </el-form-item>

                <el-form-item label="密码" prop="password">
                    <el-input type="password" v-model="form.password"></el-input>
                </el-form-item>

                <el-form-item label="电子邮箱地址">
                    <el-input v-model="form.email"></el-input>
                </el-form-item>

                <el-form-item>
                    <el-button type="primary" @click="login()">登录</el-button>
                </el-form-item>
            </el-form>

        </el-card>
    </div>
</template>

<script>
export default {
    //data() {
        // const validateUsername = (rule, value, callback) => {
        //     //用户名由字母（大小写）、数字、下划线和短横线组成，长度在4到16个字符之间
        //     const pattern = /^[a-zA-Z0-9_-]{4,16}$/;
        //     if (value === "") {
        //         callback(new Error("请输入用户名"));
        //     } else if (!pattern.test(value)){
        //         callback(new Error("用户名由字母（大小写）、数字、下划线和短横线组成，长度在4到16个字符之间"));
        //     } else {
        //         callback();
        //     }
        // };

        // const validatePassword = (rule, value, callback) => {
        //     //密码至少包含一个小写字母、一个大写字母和一个数字，长度至少为8个字符
        //     const pattern = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)[a-zA-Z\d]{8,}$/;
        //     if (value === "") {
        //         callback(new Error("请输入密码"));
        //     } else if (!pattern.test(value)) {
        //         callback(new Error("密码至少包含一个小写字母、一个大写字母和一个数字，长度至少为8个字符"));
        //     } else {
        //         callback();
        //     }
        // };
        data() {
        return {
            labelPosition: 'right',
            form: {
                username: '',
                password: ''
            },
            rules: {
                username: [
                    {required: true, message: '请输入用户名', trigger: 'blur'},
                    // {validator: validateUsername, trigger: 'blur'}
                ],
                password: [
                    {required: true, message: '请输入密码', trigger: 'blur'},
                    // {validator: validatePassword, trigger: 'blur'}
                ]
            }
        }
    },
    methods: {
        // //校验用户名
        // validateUsername(rule, value, callback) {
        //     //用户名由字母（大小写）、数字、下划线和短横线组成，长度在4到16个字符之间
        //     const pattern = /^[a-zA-Z0-9_-]{4,16}$/;
        //     if (!pattern.test(value)) {
        //         callback(new Error('用户名格式不正确'));
        //     } else {
        //         callback();
        //     }
        // },
        // //校验密码
        // validatePassword(rule, value, callback) {
        //     //密码至少包含一个小写字母、一个大写字母和一个数字，长度至少为8个字符
        //     const pattern = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)[a-zA-Z\d]{8,}$/;
        //     if (!pattern.test(value)) {
        //         callback(new Error('密码格式不正确'));
        //         } else {
        //             callback();
        //         }
        // },

        login() {
            this.$refs["form"].validate((valid) => {
                if(valid) {
                    console.log("有效");
                } else {
                    console.log("无效");
                }
            })
            // this.$refs["form"].validate((valid) => {
            //     if (valid) {
            //         console.log(this.form);
            //         this.axios.post('http://localhost:2002/sso/test', this.form)
            //         .then(res => {
            //             console.log(res);
            //             console.log("res.data.code" + res.data.code);
            //             if (res.data.code == 0) {
            //                 localStorage.setItem('username', res.data.username);
            //                 this.$message({message: res.data.message, type: 'success'});
            //                 this.$router.push('/home');
            //             }
            //         })
            //         .catch(err => {
            //             console.error(err);
            //         });
            //     } else {
            //         console.error(this.form)
            //     }
            // })
        }
    }
}
</script>

<style lang="scss">
  .login {
      width: 100%;
      height: 100%;
      position: absolute;
      background: #409EFF;
      .box-card {
      width: 450px;
      margin: 200px auto;
      .el-card__header {
          font-size: 34px;
      }
      .el-button {
          width: 100%;
          } 
      }
  }
  
</style>
```

关于label-position的写法

在 Vue 中使用 Element UI 的 el-form 组件时，:label-position="'right'" 和 label-position="right" 这两种写法之间的主要区别在于它们的绑定方式。

主要区别
:label-position="'right'":
这是一个动态绑定的写法。前面的冒号 : 表示这个属性的值是一个 JavaScript 表达式。在这种情况下，'right' 是一个字符串字面量，表示标签位置为右侧。
这种写法通常用于需要根据组件的状态或数据动态改变属性值的场景。
label-position="right":
这是一个静态绑定的写法。没有冒号，表示这个属性的值是一个静态字符串，直接赋值为 right。
这种写法适用于不需要动态变化的情况，直接指定标签的位置。

使用场景

如果你希望在某些条件下改变标签的位置，例如根据用户的设置或其他状态来调整布局，可以使用动态绑定的写法 :label-position="'right'"。
如果标签位置是固定的，且不需要根据任何条件变化，使用静态绑定 label-position="right" 更为简单直接。

动态绑定实例

```
<template>
  <el-form :label-position="labelPosition" :model="formData">
    <el-form-item label="用户名">
      <el-input v-model="formData.username"></el-input>
    </el-form-item>
  </el-form>
</template>

<script>
export default {
  data() {
    return {
      labelPosition: 'right', // 可以根据条件动态改变
      formData: {
        username: ''
      }
    };
  }
};
</script>

```

静态绑定示例

```
<template>
  <el-form label-position="right" :model="formData">
    <el-form-item label="用户名">
      <el-input v-model="formData.username"></el-input>
    </el-form-item>
  </el-form>
</template>

<script>
export default {
  data() {
    return {
      formData: {
        username: ''
      }
    };
  }
};
</script>
```

登录校验进阶版

如果要在输入框前都加必填星号，如下：

![image](https://github.com/front321/vueactionMyOwn/assets/15632053/249ea6fb-9048-4937-abd2-68656a7ca5c4)

代码中的required: true还是加上吧，如下：

![image](https://github.com/front321/vueactionMyOwn/assets/15632053/fc82d44e-3cf7-46df-a761-31bddc139530)


**记录一次创建项目报错的解决过程**

当创建 Vue 项目时，使用 npx vue create 命令报错 certificate has expired，并且发现之前的镜像地址可能已经无效。尝试修改全局的 npm registry 镜像地址为 https://registry.npmmirror.com，但发现创建项目时依然使用的是 https://registry.npm.taobao.org 镜像。经过排查，发现问题出在用户目录下的 .vuerc 文件中的配置。

解决问题的步骤如下：

尝试修改全局的 npm registry 镜像地址为 https://registry.npmmirror.com，使用命令 npm config set registry https://registry.npmmirror.com 进行设置。
确认镜像地址已成功修改为 https://registry.npmjs.org/，通过运行 npm config get registry 命令进行验证。
仍然遇到错误，发现存在另一个配置导致问题。在用户目录下的 .vuerc 文件中，发现属性 "useTaobaoRegistry": true，将其值修改为 false。
保存文件并重新尝试创建项目，这次成功创建了项目。

总结：在解决问题的过程中，通过修改全局的 npm registry 镜像地址和修正用户目录下的 .vuerc 文件中的配置，成功解决了使用 npx vue create 命令创建项目时的错误。这个经验提醒我们在处理类似问题时应该注意全局配置和用户配置文件的影响，以及各个配置项的优先级。

开启调试

在package.json的eslintConfig中添加"no-debugger": "off"，

```
"eslintConfig": {
    "root": true,
    "env": {
      "node": true
    },
    "extends": [
      "plugin:vue/essential",
      "eslint:recommended"
    ],
    "parserOptions": {
      "parser": "babel-eslint"
    },
    "rules": {
      "no-debugger": "off"
    }
  },
```
在vue.config.js中添加configureWebpack: {devtool:"source map"}
```
module.exports = {
    devServer: {
        open: true,
        port: 3000
    },
    configureWebpack: {
        devtool:"source map"
    }
}
```
实现支持enter键提交

在使用 Element UI 的 el-form 表单中有两个输入框，并希望通过按 Enter 键实现提交功能，可以按照以下步骤进行设置：
```
<template>
  <el-form :model="formData" @submit.native.prevent="submitForm">
    <el-form-item label="用户名">
      <el-input v-model="formData.username" @keyup.enter.native="submitForm"></el-input>
    </el-form-item>
    <el-form-item label="密码">
      <el-input type="password" v-model="formData.password" @keyup.enter.native="submitForm"></el-input>
    </el-form-item>
    <el-form-item>
      <el-button type="primary" @click="submitForm">提交</el-button>
    </el-form-item>
  </el-form>
</template>

<script>
export default {
  data() {
    return {
      formData: {
        username: '',
        password: ''
      }
    };
  },
  methods: {
    submitForm() {
      // 提交表单逻辑
      console.log('提交表单:', this.formData);
      // 这里可以添加表单验证和 API 调用等逻辑
    }
  }
};
</script>

```
说明
表单结构:
使用 el-form 组件来创建表单，并通过 :model 属性绑定表单数据。
每个输入框使用 el-input 组件，并通过 v-model 进行双向绑定。
按 Enter 键提交:
在每个 el-input 上添加 @keyup.enter.native="submitForm" 事件监听器。当用户在输入框中按下 Enter 键时，会调用 submitForm 方法。
提交按钮:
添加一个提交按钮，点击该按钮也会调用 submitForm 方法。
防止表单默认提交:
使用 @submit.native.prevent="submitForm" 在 el-form 上防止表单的默认提交行为。
注意事项
确保在 submitForm 方法中添加表单验证和 API 调用等逻辑，以处理用户输入。
你可以根据需要进一步扩展功能，比如添加表单验证、错误处理等。

js方法封装

学习模块化思想，将散落在vue组件中的逻辑封装成js文件中的方法，然后再vue组件中import而后进行使用。在import时介绍了一种新导入模块里内容的方法——@导入。
别名导入  @通常在项目中被配置为指定src目录的别名，这意味着可以使用@来简化导入路径，避免使用相对路径。示例：
```
import {setToken} from '@/utils/setToken.js'
```
这里的@代表项目的src目录，因此这个导入实际上是从src/utils/setToken.js文件导入的。

相对导入  '../'是相对路径。表示向上移动一个目录，使用相对路径时，路径是基于当前文件的位置。示例：
```
import {setToken} from '../utils/setToken.js'
```
这里的../表示从当前文件所在目录的上一级目录中查找utils/setToken.js文件。

可读性和维护性

可读性

使用 `@` 别名可以提高代码的可读性，尤其是在深层嵌套的目录结构中。相对路径可能会变得复杂且难以理解，尤其是当文件结构发生变化时。

维护性

使用 `@` 别名可以减少因文件移动而导致的导入路径错误。当你移动文件时，相对路径可能需要更新，而使用别名则不需要。

配置

`@` 别名的配置
在 Vue 项目中，通常在 `vue.config.js` 或 Webpack 配置文件中配置 `@` 别名。例如：

```javascript
const path = require('path');
module.exports = {
  configureWebpack: {
    resolve: {
      alias: {
        '@': path.resolve(__dirname, 'src')
      }
    }
  }
};
```

相对路径

相对路径不需要额外配置，JavaScript 默认支持相对路径导入。