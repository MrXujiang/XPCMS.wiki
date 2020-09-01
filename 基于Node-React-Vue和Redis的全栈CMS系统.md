作为一名前端开发工程师，我们平时除了对javascript，css，html的积累之外，还需要对http，浏览器渲染原理甚至后端的一些知识有所了解，这样对自己职业发展才会更有帮助。

![](https://user-gold-cdn.xitu.io/2019/9/25/16d66d537ece5e76?w=1778&h=748&f=png&s=460718)

### 项目背景
由于本人对前端领域非常感兴趣，接触到前端的时间也比较早，所以平时会用前端技术做一些有趣的东西，包括H5游戏，一些简单框架的封装，脚手架的设计等等，在我之前的文章中也有比较详细的介绍。最近由于希望对node服务端技术，vue，react hooks这些技术实践做一次总结，也希望自己能做出一些比较实用的项目，把它开源出来可以一起完善，优化，迭代。

所以基于这样的想法，我想到了CMS，我们是不是可以做一个这样的系统，通过一些配置，生成自己的博客网站呢？虽然目前也有很多比较好的博客系统可以使用，比如hexo等，大家也可以参考这些优秀开源的源码，也会收获满满。

### 技术架构

我采用前后端分离的方式开发，具体技术栈有：

* 服务端：NodeJs + Koa + redis + Json-Schema
* 管理后台：Vue-cli3 + vue + vuex + typescript + axios + antd
* 前台页面：WP（自己基于webpack开发的脚手架） + React + axios + antd
* 部署上线：pm2 + nginx
* 代码管理： git

react我们会用到最新的react-hooks基础，也会教一些基本的用法。技术架构图：

![](https://user-gold-cdn.xitu.io/2019/9/25/16d67404763738cf?w=1682&h=1118&f=png&s=114991)
（本图使用adobeXD绘制，更多技巧多交流哈）

### 实现效果和关键技术点介绍
#### 1.node服务端搭建
这里我们采用node社区比较轻量的服务端框架Koa，然后服务端中间件有：

* **ramda** 函数式库，提供优雅的调用方式来实现业务逻辑，地址[ramda](http://ramda.cn/)
* **koa-static** 提供静态资源访问，具体用途在项目实现细节里面会详细介绍
* **koa-logger** 控制台输出请求日志，方便开发中进行调试
* **koa-body** 处理请求报文，让koa可以方便的拿到post/put的数据
* **koa-session** 处理session相关操作
* **koa2-cors** 本地联调时通过cors方式处理跨域问题
* **ioredis** 基于nodejs的redis客户端，性能和操作方式都非常优秀
* **jsonschema** 校验json数据格式，这里我用来封装redis形式的schema
* **multer** 用来处理文件上传
* **koa-router** 用来编写服务端路由和api
* **bcrypt** 对用户密码进行加密

上面就是我们web服务端主要使用的中间件，对于每一块如何去组织和架构，包括自己实现错误校验中间件，我会在后面一一介绍，由于写服务端的过程中也查阅了很多资料，如有不足或需要优化的地方，欢迎交流。

服务端大致分为如下几层：

![](https://user-gold-cdn.xitu.io/2019/9/25/16d675a10cadbf6c?w=654&h=1506&f=png&s=165765)
主要分为数据层，服务层和底层框架层等。

#### 2.后台管理系统
后台管理系统主要采用vue相关生态，我会采用typescript和vuex来组织管理代码及项目状态，主要模块有登录模块，权限控制，博客配置页面，文章编写修改页面，数据统计页面等，第三方UI采用antd，效果如下：

登录模块：
![](https://user-gold-cdn.xitu.io/2019/9/25/16d6762f7bdfec49?w=2558&h=1212&f=png&s=1654595)

主页模块：

![](https://user-gold-cdn.xitu.io/2019/9/25/16d6765d81c86924?w=2576&h=1148&f=png&s=364974)

![](https://user-gold-cdn.xitu.io/2019/9/25/16d67669cb3600c1?w=2420&h=1054&f=png&s=204341)


![](https://user-gold-cdn.xitu.io/2019/9/25/16d6767c11370e3b?w=2078&h=1072&f=png&s=111026)

预览页面：支持pc端移动端预览

![](https://user-gold-cdn.xitu.io/2019/9/25/16d67686a2299215?w=2866&h=1176&f=png&s=1092669)

![](https://user-gold-cdn.xitu.io/2019/9/25/16d67690f0bddd2a?w=1154&h=1112&f=png&s=484952)

然后关键点在于如何去维护配置的数据和config的数据结构的设计，因为考虑到预览功能和编辑设计到的状态既有同步状态也有异步，所以我们80%的业务是在vuex里做的。
文章编辑这块用的wangeditor，你也可以采用其他更优秀的富文本编辑器实现跟强大的功能。效果图如下：

![](https://user-gold-cdn.xitu.io/2019/9/25/16d676d3c76feb25?w=2480&h=1564&f=png&s=120876)

总体来说，vue做的后台管理系统主要用到了vuex，vue-router，antd，axios，wangeditor这几个核心库，类型检验主要用的typescript，主要涉及到接口类型的定义，第一版不会涉及更多诸如泛型的知识，不过会涉及到一点接口的继承。页面中的组件的使用，自定义组件的封装也会在后期详细介绍，如果有更好的思考，经验，可以多多交流。

#### 3.CMS前台实现
前台实现我主要采用react相关生态去实现，这块用vue也是可以的，主要是本人想复习和进一步使用react hooks去实现一些有趣的东西。用到的技术主要有：react-router-dom，antd，axios，react-hooks，如果大家想尝试使用redux，也可以使用，后期我也会总结相关的文章和技术技巧。

理论上这块是要涉及到服务端渲染的，因为C端产品一个重要的点就是seo，所以后面也会增加ssr相关的技术实现。目前是采用骨架屏来实现伪ssr技术。

然后项目的脚手架我们有采用create-react-app，而是自己总结开发的基于webpack的脚手架，如果对webpack有兴趣的，可以一起探索一下webpack的奥妙。
因为每个人配置的页面都不一样，这里我展示一个通过我们管理系统配置的一个博客网站：


![](https://user-gold-cdn.xitu.io/2019/9/25/16d679008a770548?w=2868&h=1552&f=png&s=1732202)

![](https://user-gold-cdn.xitu.io/2019/9/25/16d678e1414a15b1?w=2070&h=1264&f=png&s=1006888)


接下来给大家介绍的主要是我们全栈CMS系统的后台部分，由于后台部分涉及的点比较多，我会拆解成几部分来讲解.

这里除了会涉及node的知识，还会涉及到redis（一个高性能的key-value数据库），前端领域的javascript大部分高级技巧以及ES6语法，所以在学习之前希望大家对其有所了解。

![](https://user-gold-cdn.xitu.io/2019/9/26/16d6cd74ee5f0555?w=1778&h=728&f=png&s=748825)

### 摘要
接下来主要介绍CMS服务端部分的实现，具体包括如下内容：

* 如何使用babel7让node支持更多es6+语法以及nodemon实现项目文件热更新和自动重启
* node项目的目录结构设计和思想
* 如何基于ioredis和json-schema自己实现一个类schema的基础库
* 基于koa-session封装一个sessionStore库
* 基于koa/multer封装文件处理的工具类
* 实现自定义的koa中间件和restful API
* 模版引擎pug的基本使用及技巧

由于每一个技术点实现的细节很多，建议先学习相关内容，如果不懂的可以和我交流。

### 正文
#### 1.如何使用babel7让node支持更多es6+语法以及nodemon实现项目文件热更新和自动重启
最新的node虽然已经支持大部分es6+语法，但是对于import，export这些模块化导入导出的API还没有彻底支持，所以我们可以通过babel去编译支持，如果你习惯使用commonjs的方式，也可以直接使用。这里我直接写出我的配置：
1. package.json安装babel模块和nodemon热重启
``` js
"devDependencies": {
    "@babel/cli": "^7.5.5",
    "@babel/core": "^7.5.5",
    "@babel/node": "^7.5.5",
    "@babel/plugin-proposal-class-properties": "^7.5.5",
    "@babel/plugin-proposal-decorators": "^7.4.4",
    "@babel/preset-env": "^7.5.5",
    "nodemon": "^1.19.1"
  },
```
2. 配置.babelrc文件，让node支持import，export，class以及装饰器：
``` js
// .babelrc
{
    "presets": [
      [
        "@babel/preset-env",
        {
          "targets": {
            "node": "current"
          }
        }
      ]
    ],
    "plugins": [
      ["@babel/plugin-proposal-decorators", { "legacy": true }],
      ["@babel/plugin-proposal-class-properties", { "loose" : true }]
    ]
  }
```

3. 配置启动脚本。为了使用npm的方式启动项目，我们在package.json里配置如下脚本：
``` js
"scripts": {
    "start": "export NODE_ENV=development && nodemon -w src --exec \"babel-node src\"",
    "build": "babel src --out-dir dist",
    "run-build": "node dist",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
```
有关babel7和nodemon以及npm的一些配置问题和使用方式，不过有不懂的可以在文章末尾和我交流。这里提供几个学习链接：
* [babel7文档教程](https://babeljs.io/docs)
* [nodemon管方文档](https://nodemon.io/)
* [用 webpack 4.0 撸单页/多页脚手架 (jquery, react, vue, typescript)](https://juejin.im/post/6844903869923737607)

至此，我们node项目的基础设施基本搭建完成了，接下来我们继续深入服务端设计底层。

#### 2.node项目的目录结构设计和思想
首先来看看我们完成后的目录设计：

![](https://user-gold-cdn.xitu.io/2019/9/27/16d71ee82661346a?w=1870&h=1124&f=png&s=214195)
项目参考了很多经典资料和MDN的文档，采用经典的MVC模式，为了方便理解，笔者特意做了一个大致的导图：

![](https://user-gold-cdn.xitu.io/2019/9/27/16d71f93879eaaa7?w=1146&h=970&f=png&s=110977)
这种模式用于应用程序的分层开发，方便后期的管理和扩展，并提供了清晰的设计架构。
* Model层我们管理数据对象，它也可以带有逻辑，在数据变化时更新控制器。
* View层主要用来展示数据的视图。
* Controller控制器作用于模型和视图上。它控制数据流向模型对象，并在数据变化时更新视图，使视图与模型分离开。

#### 3.基于ioredis和json-schema自己实现一个类schema的基础库
在项目开发前，我们需要根据业务结构和内容设计数据模型，数据库部分我这里采用的是redis+json-schema，本来想使用mongodb来实现主数据的存储，但是考虑到自己对新方案的研究和想自己通过二次封装redis实现类mongoose的客户端管理框架，所以这里会采用此方案，关于mongoDB的实现，我之前也有项目案例，感兴趣可以一起交流优化。

我们来先看看CMS设计的视图和内容，我们分管理端和客户端，管理端主要的模块有：
1. 登录模块

![](https://user-gold-cdn.xitu.io/2019/9/27/16d720236ca04327?w=2576&h=1244&f=png&s=2815756)
2. 首页配置管理模块


![](https://user-gold-cdn.xitu.io/2019/9/27/16d7207918a87d76?w=1820&h=1142&f=png&s=193627)

![](https://user-gold-cdn.xitu.io/2019/9/27/16d720812d7da18f?w=2466&h=1238&f=png&s=179071)

![](https://user-gold-cdn.xitu.io/2019/9/27/16d72086b1aa78e9?w=2084&h=1232&f=png&s=149149)

![](https://user-gold-cdn.xitu.io/2019/9/27/16d7208d08b80897?w=2230&h=1092&f=png&s=142825)
配置页主要包括header头部，banner位，bannerSider侧边栏和文章赞赏设置，我们对对它做一个单独的config数据库。
3. 文章管理模块

![](https://user-gold-cdn.xitu.io/2019/9/27/16d720b4eb469a4d?w=2490&h=1168&f=png&s=226674)

![](https://user-gold-cdn.xitu.io/2019/9/27/16d720bc8f627c23?w=2428&h=1524&f=png&s=115179)
这里我们需要对文章数据进行存储，包括文章分类，文章首图，文章内容等信息，如下：
![](https://user-gold-cdn.xitu.io/2019/9/27/16d720ed1faee21b?w=1042&h=634&f=png&s=52231)
4. 图片管理

![](https://user-gold-cdn.xitu.io/2019/9/27/16d720fc4d97c39e?w=2762&h=1428&f=png&s=1757688)
图片管理主要是方便博主管理图片信息，定位图片的来源，方便后期做埋点跟踪。

5. 网站统计

![](https://user-gold-cdn.xitu.io/2019/9/27/16d72114225486ab?w=1726&h=1068&f=png&s=102892)
网站统计只是一个雏形，博主可以根据自己需求做统计分析，提高更大的自定义。

6. 管理员模块

![](https://user-gold-cdn.xitu.io/2019/9/27/16d7212baceb7b9f?w=1986&h=790&f=png&s=55493)

![](https://user-gold-cdn.xitu.io/2019/9/27/16d721311dc3b433?w=1956&h=1110&f=png&s=93940)
这里用来管理系统的管理员，可以分配管理员权限等。关于权限的设计，可以有更复杂的模式，后面有需要也可以相互交流。

根据以上的展示，我们大致知道了我们需要设计哪些数据库模型，接下来我先带大家封装redis-schema,也是我们用到的数据库的底层工具：
``` js
// lib/schema.js
import { validate } from 'jsonschema'
import Redis from 'ioredis'

const redis = new Redis()

class RedisSchema {
    constructor(schemaName, schema) {
        this.schemaName = schemaName
        this.schema = schema
        this.redis = redis
    }

    validate(value, schema, cb) {
        const { valid, errors } = validate(value, schema);
        if(valid) {
            return cb()
        }else {
            return errors.map(item => item.stack)
        }
    }

    get() {
        return this.redis.get(this.schemaName)
    }

    // 获取整个hash对象
    hgetall() {
        return this.redis.hgetall(this.schemaName)
    }

    // 获取指定hash对象的属性值
    hget(key) {
        return this.redis.hget(this.schemaName, key)
    }

    //  通过索引获取列表中的元素
    lindex(index) {
        return this.redis.lindex(this.schemaName, index)
    }

    //  获取列表中指定范围的元素
    lrange(start, end) {
        return this.redis.lrange(this.schemaName, start, end)
    }

    // 获取列表的长度
    llen() {
        return this.redis.llen(this.schemaName)
    }

    // 检测某个schemaName是否存在
    exists() {
        return this.redis.exists(this.schemaName)
    }

    // 给某个schemaName设置过期时间,单位为秒
    expire(time) {
        return this.redis.expire(this.schemaName, time)
    }

    // 移除某个schemaName的过期时间
    persist() {
        return this.redis.persist(this.schemaName)
    }

    // 修改schemaName名
    rename(new_schemaName) {
        return this.redis.rename(this.schemaName, new_schemaName)
    }


    set(value, time) {
        return this.validate(value, this.schema, () => {
            if(time) {
                return this.redis.set(this.schemaName, value, "EX", time)
            }else {
                return this.redis.set(this.schemaName, value)
            }
        })
    }

    // 将某个schema的值自增指定数量的值
    incrby(num) {
        return this.redis.incrby(this.schemaName, num)
    }

    // 将某个schema的值自增指定数量的值
    decrby(num) {
        return this.redis.decrby(this.schemaName, num)
    }

    hmset(key, value) {
        if(key) {
            if(this.schema.properties){
                return this.validate(value, this.schema.properties[key], () => {
                    return this.redis.hmset(this.schemaName, key, JSON.stringify(value))
                })
            }else {
                return this.validate(value, this.schema.patternProperties["^[a-z0-9]+$"], () => {
                    return this.redis.hmset(this.schemaName, key, JSON.stringify(value))
                })
            }
            
        }else {
            return this.validate(value, this.schema, () => {
                // 将第一层键值json化，以便redis能正确存储键值为引用类型的值
                for(key in value) {
                    let v = value[key];
                    value[key] = JSON.stringify(v);
                }
                return this.redis.hmset(this.schemaName, value)
            })
        }
    }

    hincrby(key, num) {
        return this.redis.hincrby(this.schemaName, key, num)
    }

    lpush(value) {
        return this.validate(value, this.schema, () => {
            return this.redis.lpush(this.schemaName, JSON.stringify(value))
        })
    }

    lset(index, value) {
        return this.redis.lset(this.schemaName, index, JSON.stringify(value))
    }

    lrem(count, value) {
        return this.redis.lrem(this.schemaName, count, value)
    }

    del() {
        return this.redis.del(this.schemaName)
    }

    hdel(key) {
        return this.redis.hdel(this.schemaName, key)
    }
}

export default RedisSchema
```
这个笔者自己封装的库还有跟多可扩展的地方，比如增加类事物处理，保存前拦截器等等，我会在第二版改进，这里只供参考。关于json-schema更多的知识，如有不懂，可以在我们的交流区沟通学习。
我们定义一个管理员的schema：
``` js
/db/schema/admin.js
import RedisSchema from '../../lib/schema'

// 存放管理员数据
const adminSchema = new RedisSchema('admin', {
    id: "/admin",
    type: "object",
    properties: {
        username: {type: "string"},
        pwd: {type: "string"},
        role: {type: "number"}   // 0 超级管理员 1 普通管理员
      }
  })

export default adminSchema
```
由上可以知道，管理员实体包含username用户名，密码pwd，角色role，对于其他的数据库设计，也可以参考此方式。
#### 4.基于koa-session封装一个sessionStore库
由于session的知识网上很多资料，这里就不耽误时间了，这里列出我的方案：
``` js
function getSession(sid) {
    return `session:${sid}`
}

class sessionStore {
    constructor (client) {
        this.client = client
    }

    async get (sid) {
        let id = getSession(sid)
        let result = await this.client.get(id)
        if (!result) {
            return null
        } else {
            try{
                return JSON.parse(result)
            }catch (err) {
                console.error(err)
            }
        }
    }

    async set (sid, value, ttl) {
        let id = getSession(sid)

        try {
            let sessStr = JSON.stringify(value)
            if(ttl && typeof ttl === 'number') {
                await this.client.set(id, sessStr, "EX", ttl)
            } else {
                await this.client.set(id, sessStr)
            }
        } catch (err) {
            console.log('session-store', err)
        }
    }

    async destroy (sid) {
        let id = getSession(sid)
        await this.client.del(id)
    }
}

module.exports = sessionStore
```
这里主要实现了session的get，set，del操作，我们主要用来处理用户的登录信息。
#### 5.基于koa/multer封装文件处理的工具类
文件上传的方案我是在github上看的koa/multer，基于它封装文件上传的库，但凡涉及到文件上传的操作都会使用它。
``` js
import multer from '@koa/multer'
import { resolve } from 'path'
import fs from 'fs'

const rootImages = resolve(__dirname, '../../public/uploads')
//上传文件存放路径、及文件命名
const storage = multer.diskStorage({
    destination: function (req, file, cb) {
        cb(null, rootImages)
    },
    filename: function (req, file, cb) {
        let [name, type] = file.originalname.split('.');
        cb(null, `${name}_${Date.now().toString(16)}.${type}`)
    }
})
//文件上传限制
const limits = {
    fields: 10,//非文件字段的数量
    fileSize: 1024 * 1024 * 2,//文件大小 单位 b
    files: 1//文件数量
}

export const upload = multer({storage,limits})

// 删除文件
export const delFile = (path) => {
    return new Promise((resolve, reject) => {
        fs.unlink(path, (err) => {
            if(err) {
                reject(err)
            }else {
                resolve(null)
            }
        })
    }) 
}

// 删除文件夹
export function deleteFolder(path) {
    var files = [];
    if(fs.existsSync(path)) {
        files = fs.readdirSync(path);
        files.forEach(function(file,index){
            var curPath = path + "/" + file;
            if(fs.statSync(curPath).isDirectory()) { // recurse
                deleteFolder(curPath);
            } else { // delete file
                fs.unlinkSync(curPath);
            }
        });
        fs.rmdirSync(path);
    }
}

export function writeFile(path, data, encode) {
    return new Promise((resolve, reject) => {
        fs.writeFile(path, data, encode, (err) => {
            if(err) {
                reject(err)
            }else {
                resolve(null)
            }
        })
    })
}
```
这套方案包含了上传文件，删除文件，删除目录的工具方法，可以拿来当轮子使用到其他项目，也可以基于我的轮子做二次扩展。

关于实现自定义的koa中间件和restful API和模版引擎pug的基本使用及技巧部分，我会在接下来的部分讲解。

本文将主要介绍如下内容：

* 实现自定义的koa中间件和restful API
* koa路由和service层实现
* 模版引擎pug的基本使用及技巧
* vue管理后台页面的实现及源码分享
* react客户端前台的具体实现及源码分享
* pm2部署以及nginx服务器配置

由于每一个技术点实现的细节很多，建议先学习相关内容，不懂的可以和我交流。如果只想了解vue或react相关的内容，可以直接跳到文章的第4部分。

### 正文
#### 1.实现自定义的koa中间件和restful API
Koa 应用程序是一个包含一组中间件函数的对象，它是按照类似堆栈的方式组织和执行的。我们可以使用koa提供的use接口和async函数去自定义一些中间件。一个用来实现打印log的中间件如下：
``` js
// logger
app.use(async (ctx, next) => {
  await next();
  const rt = ctx.response.get('X-Response-Time');
  console.log(`${ctx.method} ${ctx.url} - ${rt}`);
});
```
有关koa的更多介绍可以去官网学习，我们开始正式进入实现中间件的环节。

在我第一章介绍CMS时剖出了目录结构和层级，我们在源码中找到middlewares目录，首先我们来看看common.js,这个文件是存放我们通用中间件的地方，一共定义了如下中间件：

![](https://user-gold-cdn.xitu.io/2019/9/29/16d7c4a5e9220ece?w=1232&h=516&f=png&s=56437)

源码如下：
``` js
import logger from 'koa-logger';
import koaBody from 'koa-body';
import session from 'koa-session';
import cors from 'koa2-cors';
import sessionStore from '../lib/sessionStore';
import redis from '../db/redis';
import statisticsSchema from '../db/schema/statistics';

// 设置日志
export const Logger = app => app.use(logger())
// 处理请求体
export const KoaBody = app => app.use(koaBody())

// 配置跨域资源共享
export const Cors = app => app.use(cors({
    origin: function(ctx) {
      if (ctx.url.indexOf('/api') > -1) {
        return false;
      }
      return '*';
    },
    exposeHeaders: ['WWW-Authenticate', 'Server-Authorization'],
    maxAge: 5,
    credentials: true,
    allowMethods: ['GET'],
    allowHeaders: ['Content-Type', 'Authorization', 'Accept', 'X-Requested-With'],
  })
)

// 设置session
export const Session = app => {
    app.keys = ['xujiang']
    const SESSION_CONFIG = {
        key: 'zxzkCMS',
        maxAge: 12 * 60 * 60 * 1000,   // session的失效时间,设置为半天
        store: new sessionStore(redis),
        signed: true
    }

    app.use(session(SESSION_CONFIG, app));
}

// 统计网站数据
export const siteStatistics = app => app.use(async (ctx, next) => {
  if(ctx.url.indexOf('articleList?iSaJAx=isAjax') > -1) {
    const views = await statisticsSchema.hget('views')
    statisticsSchema.hmset('views', +views + 1)
  }
  await next()
})
```
其实实现一个中间件很简单，我们只需要在app.use的参数中创建自己的async业务函数就好了，比如siteStatistics，可以参考此方法去做自定义的中间件。

关于restful API的实现，我们在基础架构层来实现。可以看源码的lib下的descorator.js文件。大致分为几块内容：

![](https://user-gold-cdn.xitu.io/2019/9/29/16d7c553a961572c?w=1762&h=952&f=png&s=103123)

这块实现会涉及到更多的es6+知识，包括修饰器，symbol等，如有不懂的可以和我交流沟通。

#### 2.koa路由和service层实现
这一块主要采用MVC模式，我们在之前定义了基础的路由类，这样我们就可以正式处理服务端业务，我们可以按模块定义不同的业务接口，通过路由控制器统一管理。

![](https://user-gold-cdn.xitu.io/2019/9/29/16d7c61bfd28833b?w=1664&h=1156&f=png&s=156915)
我们实现router和service分离的模式如上图，在api router下我们只会定义请求相应相关的内容，具体的业务逻辑和数据操作统一在service层处理，这样做的好处是方便后期扩展和管理业务逻辑，让代码更可读。当然也可以把数据操作和http统一放在router里，但是这样会造成代码耦合度过高，不利于项目管理。我们来看看具体的实现方式：

1. router层
``` js
// router/statistics
import { controller, get } from '../lib/decorator'
import {
    getSiteStatistics
} from '../service/statistics'

@controller('/api/v0/siteStatistics')
class statisticsController {
    /**
     * 获取所有统计数据
     * @param {*} ctx 
     * @param {*} next 
     */
    @get('/all')
    async getSiteStatistics(ctx, next) {
        const res = await getSiteStatistics()
        if(res && !Array.isArray(res)) {
            ctx.status = 200
            ctx.body = {
                data: res,
                state: 200
            }
        }else {
            ctx.status = 500
            ctx.body = {
                data: res ? res.join(',') : '服务器错误',
                state: 500
            }
        }
    }
}

export default statisticsController
```
2. service层
``` js
// service用来处理业务逻辑和数据库操作
import statisticsSchema from '../db/schema/statistics'

export const getSiteStatistics = async () => {
    const result = await statisticsSchema.hgetall()
    return result
}
```
这里我们举了个简单的例子方便大家理解，至于admin和config等模块的开发也类似，可以结合自己的业务需要去处理。其他模块的代码已写好，可以在我的github中找到。如有不懂，可以和我交流。
#### 3.模版引擎pug的基本使用及技巧
模版引擎这块不是项目中的重点，在项目中也没有涉及到诸如jade，ejs这些模版引擎，但是作为前端，这些多了解还是很好的。我在这里简单介绍一下pug（也就是jade的升级版）。

为了在koa项目中使用模版引擎，我们可以使用koa-views来做渲染，具体使用方式如下：
``` js
/***** koa-view基本使用 *****/
 import views from 'koa-views';
 app.use(views(resolve(__dirname, './views'), { extension: 'pug' }));
 app.use(async (ctx, next) => {
     await ctx.render('index', {
         name: 'xujiang',
         years: '248岁'
     })
 });
```
具体页面的pug文件：

1. index.pug

![](https://user-gold-cdn.xitu.io/2019/9/29/16d7c73f6f75168a?w=758&h=1250&f=png&s=102792)

2. layout/default



![](https://user-gold-cdn.xitu.io/2019/9/29/16d7c7cc0bffc4bf?w=1698&h=542&f=png&s=96616)

pug采用缩进的方式来规定代码层级，可以使用继承等语法，感兴趣可以参考pug官网学习。这里不做详细介绍。
#### 4.vue管理后台页面的实现及源码分享
首先我们看看vue管理后台的组织架构：

![](https://user-gold-cdn.xitu.io/2019/9/29/16d7c867744fff2c?w=1268&h=546&f=png&s=70425)
![](https://user-gold-cdn.xitu.io/2019/9/29/16d7c863b541d45a?w=730&h=1686&f=png&s=198077)
由于后台大部分是动态配置的数据，而且还会有预览功能，所以涉及到大量数据共享的情况，这里我们统一采用vuex来管理状态，vuex的模型如下：

![](https://user-gold-cdn.xitu.io/2019/9/29/16d7d52871a52b06?w=1030&h=270&f=png&s=26182)
state用来定义初始化store，mutation主要用来处理同步action，action用来处理异步action，type是用来定义state类型的接口文件，如下：
``` js
// type.ts
export interface State {
    name: string;
    isLogin: boolean;
    config: Config;
    [propName: string]: any;  // 用来定义可选的额外属性
}

export interface Config {
    header: HeaderType,
    banner: Banner,
    bannerSider: BannerSider,
    supportPay: SupportPay
}

export interface HeaderType {
    columns: string[],
    height: string,
    backgroundColor: string,
    logo: string
}

export interface Banner {
    type: string,
    label: string[],
    bgUrl: string,
    bannerList: any[]
}

export interface BannerSider {
    tit: string,
    imgUrl: string,
    desc: string
}

export interface SupportPay {
    tit: string,
    imgUrl: string
}

// 处理相应的类型
export interface Response {
    [propName: string]: any;
}
```
mutation内容如下：

![](https://user-gold-cdn.xitu.io/2019/9/29/16d7d574567137fd?w=1290&h=1216&f=png&s=186371)
action如下：
``` js
//action.ts
import { 
    HeaderType,
    Banner,
    BannerSider,
    SupportPay,
    Response
 } from './type'
import http from '../utils/http'
import { uuid, formatTime } from '../utils/common'
import { message } from 'ant-design-vue'

export default {
    /**配置 */
    setConfig(context: any, paylod: HeaderType) {
        http.get('/config/all').then((res:Response) => {
            context.commit('setConfig', res.data)
        }).catch((err:any) => {
            message.error(err.data)
        })
    },

    /**header */
    saveHeader(context: any, paylod: HeaderType) {
        http.post('/config/setHeader', paylod).then((res:Response) => {
            message.success(res.data)
            context.commit('saveHeader', paylod)
        }).catch((err:any) => {
            message.error(err.data)
        })  
    },

    /**banner */
    saveBanner(context: any, paylod: Banner) {
        http.post('/config/setBanner', paylod).then((res:Response) => {
            message.success(res.data)
        }).catch((err:any) => {
            message.error(err.data)
        })  
    },

    /**文章列表 */
    getArticles(context: any) {
        http.get('article/all').then((res:Response) => {
            context.commit('getArticles', res.data);
        }).catch((err:any)=>{
            message.error(err.data)
        })
    },

    addArticle(context: any, paylod: any) {
        paylod.id = uuid(8, 10);
        paylod.time = formatTime(Date.now(), '/');
        paylod.views = 0;
        paylod.flover = 0;
        return new Promise((resolve:any, reject:any) => {
            http.post('/article/saveArticle', paylod).then((res:Response) => {
                context.commit('addArticle', paylod)
                message.success(res.data)
                resolve()
            }).catch((err:any) => {
                message.error(err.data)
                reject()
            })
        })  
    }
    // ...
};
```
这里大致列举了几个典型的action，方便大家学习和理解，再进一步的化，我们可以基于它去封装baseAction，这要可以减少大部分复用信息，这里大家可以试试做封装一波。
最后我们统一在index里统一引入：
``` js
import Vue from 'vue';
import Vuex from 'vuex';
import { state } from './state';
import mutations from './mutation';
import actions from './action';

Vue.use(Vuex);

export default new Vuex.Store({
  state,
  mutations,
  actions,
});
```
通过这种方式管理vuex，对于后期可扩展性和可维护性，也有一定的帮助。

vue页面部分大家根据之前node篇的用例和数据模型可以知道大致的页面模块和功能点，这里就不在细谈。我们来看看几个关键点：

* 如何保证页面刷新导航可以正确定位
* 如何切换页面时做自定义缓存
* 如何实现模拟pc端，移动端预览
* 如何使用vuex高级api实现数据监听机制
* 如何做登录鉴权

接下来我直接剖出我的方案，大家可以参考。

##### 1.如何保证页面刷新导航可以正确定位
``` js
// layout.vue
// 页面路由表
const routeMap: any = {
    '/': '1',
    '/banner': '2',
    '/bannerSider': '3',
    '/article': '4',
    '/addArticle': '4',
    '/support': '5',
    '/imgManage': '6',
    '/videoManage': '7',
    '/websiteAnalysis': '8',
    '/admin': '9',
};

// 监听路由变化，匹配当前选中导航
@Watch('$route')
private routeChange(val: Route, oldVal: Route) {
  //  do something
  if(val.path.indexOf('/preview') < 0) {
    this.curSelected = routeMap[val.path] || routeMap[oldVal.path];
  }
}
```
##### 2.如何切换页面时做自定义缓存
我们使用keep-alive做缓存，被他包裹的路由视图下传递key值来确定下次是否被走缓存：
``` js
<template>
  <div id="app">
    <keep-alive>
      <router-view :key="key" />
    </keep-alive>
  </div>
</template>

<script lang="ts">
import { Vue } from 'vue-property-decorator';
import Component from 'vue-class-component';

@Component
export default class App extends Vue {
  get key() {
    // 缓存除预览页面之外的其他页面
    console.log(this.$route.path)
    if(this.$route.path.indexOf('/preview') > -1) {
      return '0'
    }else if(this.$route.path === '/login') {
      return '1'
    }else {
      return '2'
    }
  }
}
</script>
```
由于我们的业务是预览和管理页面切换的时候要更新到最新数据，所以我们在这两个模块切换时不走缓存，调用最新数据。登录同理，通过设置不同的key来做分布式缓存。

![](https://user-gold-cdn.xitu.io/2019/9/29/16d7d6b9f25616b1?w=2284&h=1476&f=png&s=191517)

![](https://user-gold-cdn.xitu.io/2019/9/29/16d7d6c4ef2b0827?w=2288&h=1512&f=png&s=1047379)

![](https://user-gold-cdn.xitu.io/2019/9/29/16d7d6cc86dd28ca?w=2092&h=1312&f=png&s=1422759)

##### 3.如何实现模拟pc端，移动端预览
实现预览主要我采用基于宽度来做的模拟，通过定义预览路由，来定义pc和移动的屏幕。如果有不懂的，可以和我交流，当然你们也可以采用iframe用模拟。

##### 4.如何使用vuex高级api实现数据监听机制
这里直接剖代码：
``` js
public created() {
    let { id, label } = this.$route.query;
    this.type = id ? 1 : 0;
    if(id) {
        // 监听vuex中文章数据的变化，变化则触发action显示文章数据
        // 注：这里这么做是为了防止页面刷新数据丢失
        let watcher = this.$store.watch(
            (state,getter) => {
                return state.articles
            },
            () => {
                this.getDetail(id, label, watcher)
            }
        )

        if(Object.keys(this.$store.state.articles).length) {
            this.getDetail(id, label, watcher)
        }
    }
  }
```
我们使用vuex的watch去监听store的变化，然后去做相应的处理，watch API接受两个回调参数，第一个回调返回一个值，如果值变化了，就会触发第二个参数的回调，这有点类似与react hooks的memo和callback。
##### 5.如何做登录鉴权
登录鉴权主要是和后端服务协商一套规则，后台通过校验是否登录或者是否有权限操作某个模块，一般通过response的相应数据通知给前端，这里我们主要讲一下登录鉴权的，如果当前用户没登录或者session过期，node服务端会返回401，这样前端就可以去做重定向操作了：
``` js
//http模块封装
import axios from 'axios'
import qs from 'qs'

axios.interceptors.request.use(config => {
  // loading
  return config
}, error => {
  return Promise.reject(error)
})

axios.interceptors.response.use(response => {
  return response
}, error => {
  return Promise.resolve(error.response)
})

function checkStatus (response) {
  // loading
  // 如果http状态码正常，则直接返回数据
  if(response) {
    if (response.status === 200 || response.status === 304) {
      return response.data
      // 如果不需要除了data之外的数据，可以直接 return response.data
    } else if (response.status === 401) {
      location.href = '/login';
    } else {
      throw response.data
    }
  } else {
    throw {data:'网络错误'}
  }
  
}

// axios默认参数配置
axios.defaults.baseURL = '/api/v0';
axios.defaults.timeout = 10000;

export default {
  post (url, data) {
    return axios({
      method: 'post',
      url,
      data: qs.stringify(data),
      headers: {
        'X-Requested-With': 'XMLHttpRequest',
        'Content-Type': 'application/x-www-form-urlencoded; charset=UTF-8'
      }
    }).then(
      (res) => {
        return checkStatus(res)
      }
    )
  },
  get (url, params) {
    return axios({
      method: 'get',
      url,
      params, // get 请求时带的参数
      headers: {
        'X-Requested-With': 'XMLHttpRequest'
      }
    }).then(
      (res) => {
        return checkStatus(res)
      }
    )
  },
  del (url, params) {
    return axios({
      method: 'delete',
      url,
      params, // get 请求时带的参数
      headers: {
        'X-Requested-With': 'XMLHttpRequest'
      }
    }).then(
      (res) => {
        return checkStatus(res)
      }
    )
  }
}
```
至于具体的axios请求拦截器和响应拦截器的设置，我们可以根据具体业务来操作和添加自定义逻辑。
#### 5.react客户端前台的具体实现及源码分享
react部分我主要采用自己搭建的webpack做模块打包，想学习webpack的可以参考我的webpack配置，目前打包文件可以兼容到ie9+。
react前台主要有：

![](https://user-gold-cdn.xitu.io/2019/9/29/16d7d79607bbe297?w=2856&h=1530&f=png&s=2344952)

![](https://user-gold-cdn.xitu.io/2019/9/29/16d7d79ca3d8358b?w=2856&h=1534&f=png&s=553678)

![](https://user-gold-cdn.xitu.io/2019/9/29/16d7d7a5e9bd8710?w=2056&h=1456&f=png&s=226205)
这几部分都是通过vue后台配置出来的，大家也可以配置符合自己风格的网站。
react前台我们主要使用react hooks来搭建，没有采用redux等状态管理库，如果想学习redux相关知识，可以进入我们的学习群一起学习。
首页代码如下：
``` js
import React, { useState, useEffect } from "react"
import { Carousel } from 'antd'
import ArticleItem from '../../components/ArticleItem'
import { isPC, ajax, unparam } from 'utils/common'

import './index.less'

function Home(props) {
    let [articles, setArticles] = useState([])
    let { search } = props.location

    function getArticles(cate = '', num = 10, page = 0) {
        ajax({
            url: '/article/articleList',
            method: 'get',
            data: { cate, num, page }
        }).then(res => {
            setArticles(res.data || [])
        }).catch(err => console.log(err))
    }

    if(search && sessionStorage.getItem('prevCate') !== search) {
        getArticles(unparam(search).cate)
        sessionStorage.setItem('prevCate', search)
    }

    useEffect(() => {
        getArticles()
        return () => {
            sessionStorage.removeItem('prevCate')
        }
    }, [])
    return <div className="home-wrap">
        <div className="banner-wrap">
            {
                isPC ?
                <React.Fragment>
                    <div className="banner-sider">
                        <div className="tit">{ props.bannerSider.tit }</div>
                        <img src={props.bannerSider.imgUrl} alt="" />
                        <div className="desc">{ props.bannerSider.desc }</div>
                    </div>
                    {
                        +props.banner.type ?
                        <Carousel autoplay className="banner">
                            {
                                props.banner.bannerList.map((item, i) => (
                                    <div key={i}>
                                        <a className="banner-img" href="" style={{ backgroundImage: 'url('+ item.imgUrl +')'}}>
                                            <p className="tit">{ item.tit }</p>
                                        </a>
                                    </div>
                                ))
                            }
                        </Carousel>
                        :
                        <div className="banner">
                            <div className="banner-img" style={{backgroundImage: 'url('+ props.banner.bgUrl +')'}}>
                                {
                                    props.banner.label.map((item, i) => (
                                        <span className="banner-label" style={{left: 80*(i+1) + 'px'}} key={i}>
                                            { item }
                                        </span>
                                    ))
                                }
                            </div>
                        </div>
                    }
                </React.Fragment>
                :
                <Carousel autoplay className="banner">
                    {
                        props.banner.bannerList.map((item, i) => (
                            <a className="banner-img" href="" key={i} style={{ backgroundImage: 'url('+ item.imgUrl +')'}}>
                                <p className="tit">{ item.tit }</p>
                            </a>
                        ))
                    }
                </Carousel>
            }
        </div>
        <div className="article-list">
            <div className="tit">最新文章</div>
            {
                articles.map((item, i) => (
                    <ArticleItem {...item} key={i} />
                ))
            }
        </div>
    </div>
}

export default Home
```
文章详情：
``` js
import React, { useState, useEffect } from "react"
import { Button, Modal, Skeleton, Icon } from 'antd'
import { ajax, unparam } from 'utils/common'
import QTQD from 'images/logo.png'
import './index.less'

function ArticleDetail(props) {
    let [isPayShow, setIsPayShow] = useState(false)
    let [detail, setDetail] = useState(null)
    let [likeNum, setLikeNum] = useState(0)
    let [articleContent, setArticleContent] = useState(null)
    let [isShowLike, setShowLike] = useState(false)

    function toggleModal(flag) {
        setIsPayShow(flag)
    }

    function getcontent(url) {
        ajax({
            url
        }).then(res => {
            setArticleContent(res.content)
            
        })
    }

    function showLike() {
        if(!isShowLike) {
            ajax({
                url: `/article/likeArticle/${unparam(props.location.search).id}`,
                method: 'post'
            }).then(res => {
                setShowLike(true)
                setLikeNum(prev => prev + 1)
            })
        }
    }

    useEffect(() => {
        ajax({
            url: `/article/${unparam(props.location.search).id}`
        }).then(res => {
            setDetail(res.data)
            setLikeNum(res.data.flover)
            getcontent(res.data.articleUrl)
        })
        return () => {
            
        };
    }, [])

    return !detail ? <Skeleton active /> 
        :
    <div className="article-wrap">
        <div className="article">
            <div className="tit">{ detail.tit }</div>
            <div className="article-info">
                <span className="article-type">{ detail.label }</span>
                <span className="article-time">{ detail.time }</span>
                <span className="article-views"><Icon type="eye" />&nbsp;{ detail.views }</span>
                <span className="article-flover"><Icon type="fire" />&nbsp;{ likeNum }</span>
            </div>
            <div className="article-content" dangerouslySetInnerHTML={{__html: articleContent}}></div>
            <div className="article-ft">
                <div className="article-label">

                </div>
                <div className="support-author">
                    <p>给作者打赏，鼓励TA抓紧创作！</p>
                    <div className="support-wrap">
                        <Button className="btn-pay" type="danger" ghost onClick={() => toggleModal(true)}>赞赏</Button>
                        <Button className="btn-flover" type="primary" onClick={showLike} disabled={isShowLike}>{ !isShowLike ? '点赞' : '已赞'}({likeNum})</Button>
                        {
                            isShowLike && <Icon type="like" className="like-animation" />
                        }
                    </div>
                </div>
            </div>
        </div>
        <div className="sider-bar">
            <h2>友情赞助</h2>
            <div className="sider-item">
                <img src={QTQD} alt=""/>
                <p>公众号《趣谈前端》</p>
            </div>
        </div>
        <Modal 
            visible={isPayShow} 
            onCancel={() => toggleModal(false)} 
            width="300px"
            footer={null}
        >
            <div className="img-wrap">
                <img src={props.supportPay.imgUrl} alt={props.supportPay.tit} />
                <p>{ props.supportPay.tit }</p>
            </div>
        </Modal>
    </div>
}

export default ArticleDetail
```
由于前台实现起来比较简单，至于如何定义router，如何使用骨架屏，我都在代码里写了完整注释，感兴趣的可以和我交流。
#### 6.pm2部署以及nginx服务器配置
pm2做服务器持久化以及nginx做多站点的配置以及如何优化代码的内容我会用整篇文件做一个详细的介绍，希望大家有所收获，如果想学习项目源码，可以关注公众号《趣谈前端》加入我们一起学习讨论。



![](https://user-gold-cdn.xitu.io/2019/6/30/16ba43b87c513610?w=344&h=344&f=jpeg&s=8927)
