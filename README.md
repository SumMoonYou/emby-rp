# 📦 部署方式

## 创建 Cloudflare Worker

进入：

Cloudflare Dashboard

↓

Workers & Pages

↓

Create Worker

### 粘贴代码

复制：

```
_worker.js
```

全部内容，保存并部署。



### 访问方式

#### 方式一：完整URL

格式：

```
https://你的Worker域名/https://emby.example.com
```

示例：

```
https://xxx.workers.dev/https://media.example.com
```

#### 方式二：域名模式

格式：

```
https://你的Worker域名/emby.example.com
```

Worker自动判断协议：

```
443
8920
8443
```


默认：

```
HTTPS
```

其他端口：

```
HTTP
```

# 🏗️ 工作流程

```
                 用户播放器

                      |

                      ↓

             Cloudflare Worker

                      |

        +-------------+-------------+

        |                           |

        ↓                           ↓


     视频请求                 静态资源


   不缓存转发                CF缓存


        |                           |


        ↓                           ↓


       Emby                 Cloudflare Cache

```

# 📌 注意事项

## 视频不会缓存

这是刻意设计：

原因：

- 视频文件通常很大
- Range请求容易产生缓存碎片
- 视频更新需要实时同步

## Worker只是代理

流量路径：

```
用户
 ↓
Cloudflare
 ↓
Worker
 ↓
Emby
```


不会绕过源站。
