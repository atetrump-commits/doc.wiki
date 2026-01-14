Welcome to the doc wiki!
# 多APP功能模块动态配置系统使用指南

## 📖 概述

本系统支持一个服务端为多个不同的APP提供独立的功能模块配置，每个APP可以拥有不同的功能特性组合。

### 核心特性

- ✅ **多租户支持**：通过 `app_id` 区分不同应用
- ✅ **向后兼容**：现有系统无需改动，默认使用 `default` app_id
- ✅ **灵活配置**：每个APP可独立配置16+功能模块
- ✅ **状态控制**：支持禁用(0)、可选(1)、必选(2)三种状态

---

## 🚀 快速开始

### 1. 数据库升级

执行以下SQL脚本升级数据库：

```bash
# 步骤1: 升级表结构（增加 app_id 字段）
mysql -u root -p tsdd < modules/common/sql/common-20250114-01.sql

# 步骤2: 初始化多APP数据（可选）
mysql -u root -p tsdd < modules/common/sql/init_multi_app_modules.sql
```

**重要**: 现有数据会自动迁移到 `app_id = 'default'`，无需手动处理。

### 2. 编译部署

```bash
# 编译服务端
go build -o yydsServer

# 重启服务
./restart.sh
```

### 3. 验证部署

```bash
# 检查默认APP的模块配置
curl -X GET "http://127.0.0.1:8090/v1/common/appmodule" \
  -H "token: YOUR_TOKEN"

# 检查特定APP的模块配置
curl -X GET "http://127.0.0.1:8090/v1/common/appmodule?app_id=enterprise" \
  -H "token: YOUR_TOKEN"
```

---

## 📱 客户端接入

### Android 接入方式

#### 方法1: 通过 Header 传递 app_id（推荐）

修改网络请求拦截器，添加 `X-App-ID` header：

```kotlin
// NetworkInterceptor.kt
class AppIDInterceptor : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val originalRequest = chain.request()
        val newRequest = originalRequest.newBuilder()
            .header("X-App-ID", BuildConfig.APP_ID) // 从构建配置读取
            .build()
        return chain.proceed(newRequest)
    }
}

// 在 OkHttpClient 中添加拦截器
val client = OkHttpClient.Builder()
    .addInterceptor(AppIDInterceptor())
    .build()
```

#### 方法2: 通过 Query 参数传递

```kotlin
// WKCommonService.java
@GET("/v1/common/appmodule")
fun getAppModule(@Query("app_id") appId: String): Call<List<AppModule>>

// 调用时传入
WKCommonModel.getInstance().getAppModule("enterprise") { code, msg, list ->
    // 处理结果
}
```

#### 方法3: 在 build.gradle 中配置不同版本

```gradle
android {
    flavorDimensions "version"
    productFlavors {
        lite {
            dimension "version"
            applicationId "com.example.chat.lite"
            buildConfigField "String", "APP_ID", '"lite"'
        }
        enterprise {
            dimension "version"
            applicationId "com.example.chat.enterprise"
            buildConfigField "String", "APP_ID", '"enterprise"'
        }
        premium {
            dimension "version"
            applicationId "com.example.chat.premium"
            buildConfigField "String", "APP_ID", '"premium"'
        }
    }
}
```

---

## 🔧 API 使用详解

### 客户端API

#### 1. 获取模块配置

**接口**: `GET /v1/common/appmodule`

**请求参数**:
- `app_id` (可选，query参数): APP标识，不传默认为 `default`
- `X-App-ID` (可选，header): APP标识，优先级低于query参数

**示例**:

```bash
# 方式1: Query参数
curl "http://127.0.0.1:8090/v1/common/appmodule?app_id=enterprise" \
  -H "token: YOUR_TOKEN"

# 方式2: Header
curl "http://127.0.0.1:8090/v1/common/appmodule" \
  -H "token: YOUR_TOKEN" \
  -H "X-App-ID: enterprise"

# 方式3: 默认（不传参数，返回default配置）
curl "http://127.0.0.1:8090/v1/common/appmodule" \
  -H "token: YOUR_TOKEN"
```

**响应示例**:

```json
[
  {
    "sid": "base",
    "name": "基础模块",
    "desc": "app基础模块，包含基本的文本消息...",
    "status": 2
  },
  {
    "sid": "rtc",
    "name": "音视频模块",
    "desc": "聊天中支持个人音视频通话...",
    "status": 1
  }
]
```

### 管理后台API

#### 1. 查询模块列表

**接口**: `GET /v1/manager/common/appmodule`

**权限**: 管理员

**请求参数**:
- `app_id` (可选): APP标识，不传默认查询 `default`

**示例**:

```bash
curl "http://127.0.0.1:8090/v1/manager/common/appmodule?app_id=enterprise" \
  -H "token: ADMIN_TOKEN"
```

**响应**:

```json
[
  {
    "app_id": "enterprise",
    "sid": "base",
    "name": "基础模块",
    "desc": "app基础模块...",
    "status": 2
  }
]
```

#### 2. 新增模块

**接口**: `POST /v1/manager/common/appmodule`

**权限**: 超级管理员

**请求体**:

```json
{
  "app_id": "custom_app",
  "sid": "custom_feature",
  "name": "自定义功能",
  "desc": "这是一个自定义功能模块",
  "status": 1
}
```

**注意**: `app_id` 不传时默认为 `default`

#### 3. 更新模块

**接口**: `PUT /v1/manager/common/appmodule`

**权限**: 超级管理员

**请求体**:

```json
{
  "app_id": "enterprise",
  "sid": "rtc",
  "name": "音视频模块（企业版）",
  "desc": "企业级音视频通话功能",
  "status": 2
}
```

#### 4. 删除模块

**接口**: `DELETE /v1/manager/common/:sid/appmodule?app_id=xxx`

**权限**: 超级管理员

**示例**:

```bash
# 删除 enterprise 应用的 moment 模块
curl -X DELETE \
  "http://127.0.0.1:8090/v1/manager/common/moment/appmodule?app_id=enterprise" \
  -H "token: ADMIN_TOKEN"

# 删除 default 应用的模块（向后兼容，不传 app_id）
curl -X DELETE \
  "http://127.0.0.1:8090/v1/manager/common/moment/appmodule" \
  -H "token: ADMIN_TOKEN"
```

---

## 🎯 典型场景

### 场景1: 企业版禁用朋友圈

```bash
# 将 enterprise 应用的 moment 模块状态设为 0
curl -X PUT "http://127.0.0.1:8090/v1/manager/common/appmodule" \
  -H "token: ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "app_id": "enterprise",
    "sid": "moment",
    "name": "朋友圈模块",
    "desc": "发布朋友圈...",
    "status": 0
  }'
```

### 场景2: 精简版只保留基础功能

```bash
# 批量为 lite 应用配置模块（使用脚本）
for module in base login scan groupManager sticker; do
  curl -X POST "http://127.0.0.1:8090/v1/manager/common/appmodule" \
    -H "token: ADMIN_TOKEN" \
    -H "Content-Type: application/json" \
    -d "{
      \"app_id\": \"lite\",
      \"sid\": \"$module\",
      \"name\": \"...\",
      \"desc\": \"...\",
      \"status\": 2
    }"
done
```

### 场景3: 灰度发布新功能

```bash
# 1. 为测试APP开启新功能
curl -X POST "http://127.0.0.1:8090/v1/manager/common/appmodule" \
  -H "token: ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "app_id": "beta",
    "sid": "new_feature",
    "name": "新功能",
    "desc": "测试中的新功能",
    "status": 1
  }'

# 2. 测试通过后，为正式APP开启
curl -X POST "http://127.0.0.1:8090/v1/manager/common/appmodule" \
  -H "token: ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "app_id": "default",
    "sid": "new_feature",
    "name": "新功能",
    "desc": "正式发布的新功能",
    "status": 1
  }'
```

---

## 🧪 测试验证

### 测试脚本

创建测试脚本 `test_multi_app.sh`:

```bash
#!/bin/bash

# 配置
BASE_URL="http://127.0.0.1:8090"
ADMIN_TOKEN="YOUR_ADMIN_TOKEN"
USER_TOKEN="YOUR_USER_TOKEN"

echo "=== 测试1: 查询default应用模块 ==="
curl -s "$BASE_URL/v1/common/appmodule" \
  -H "token: $USER_TOKEN" | jq

echo "\n=== 测试2: 查询enterprise应用模块 ==="
curl -s "$BASE_URL/v1/common/appmodule?app_id=enterprise" \
  -H "token: $USER_TOKEN" | jq

echo "\n=== 测试3: 管理后台查询 ==="
curl -s "$BASE_URL/v1/manager/common/appmodule?app_id=enterprise" \
  -H "token: $ADMIN_TOKEN" | jq

echo "\n=== 测试4: 新增测试模块 ==="
curl -s -X POST "$BASE_URL/v1/manager/common/appmodule" \
  -H "token: $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "app_id": "test",
    "sid": "test_module",
    "name": "测试模块",
    "desc": "这是一个测试模块",
    "status": 1
  }' | jq

echo "\n=== 测试5: 验证test应用模块 ==="
curl -s "$BASE_URL/v1/common/appmodule?app_id=test" \
  -H "token: $USER_TOKEN" | jq

echo "\n=== 测试6: 删除测试模块 ==="
curl -s -X DELETE "$BASE_URL/v1/manager/common/test_module/appmodule?app_id=test" \
  -H "token: $ADMIN_TOKEN" | jq
```

### 执行测试

```bash
chmod +x test_multi_app.sh
./test_multi_app.sh
```

---

## 🔍 数据库查询

### 查看所有APP的配置

```sql
-- 统计每个APP的模块数量
SELECT app_id, COUNT(*) as module_count
FROM app_module
GROUP BY app_id;

-- 查看所有APP的详细配置
SELECT app_id, sid, name, status
FROM app_module
ORDER BY app_id, sid;

-- 查看某个APP的必选模块
SELECT sid, name
FROM app_module
WHERE app_id = 'enterprise' AND status = 2;
```

---

## ⚠️ 注意事项

### 1. 向后兼容性

- **现有系统无需改动**：不传 `app_id` 时自动使用 `default`
- **现有数据自动迁移**：执行迁移SQL后，原数据自动设置为 `default`
- **Android端无需修改**：如果不传 `app_id`，仍返回 `default` 配置

### 2. app_id 命名规范

- 使用小写字母、数字、下划线
- 推荐格式：`{product}_{version}` 如 `chat_lite`, `chat_enterprise`
- 保留关键字：`default`（默认应用）

### 3. 数据一致性

- 同一个 `app_id` 下，`sid` 必须唯一（数据库唯一索引保证）
- 删除APP时，需要手动删除该APP的所有模块配置
- 建议在生产环境禁止直接删除 `default` 应用的配置

### 4. 性能优化

- `app_id` 和 `sid` 已建立联合索引，查询性能高
- 客户端应缓存模块配置，减少API调用频率
- 建议使用Redis缓存热点APP的配置（如 `default`）

---

## 📊 架构设计

```
┌─────────────┐
│   Android   │ app_id = "lite"
│   Lite App  │
└──────┬──────┘
       │ X-App-ID: lite
       │
┌──────┴───────┐
│   Android    │ app_id = "enterprise"
│ Enterprise   │
└──────┬───────┘
       │ X-App-ID: enterprise
       │
┌──────┴────────┐
│    Server     │
│               │
│  ┌──────────┐ │
│  │ app_id   │ │
│  │ filter   │ │
│  └────┬─────┘ │
│       │       │
│  ┌────┴─────┐ │
│  │ Database │ │
│  │          │ │
│  │ app_id   │ │
│  │   ├ default (16 modules)
│  │   ├ lite (7 modules)
│  │   ├ enterprise (13 modules)
│  │   └ premium (16 modules)
│  └──────────┘ │
└───────────────┘
```

---

## 🚧 未来扩展

### 1. 动态模块加载

客户端根据配置动态加载模块代码，减少APK体积。

### 2. 模块依赖管理

定义模块间依赖关系，如 `rtc` 依赖 `base`。

### 3. 版本控制

为模块配置增加版本号，支持灰度发布和回滚。

### 4. 多租户隔离

增加租户(tenant)层级，支持 `tenant -> app -> module` 三级隔离。

---

## 📞 技术支持

- 问题反馈：[GitHub Issues](https://github.com/your-repo/issues)
- 文档更新：`docs/multi_app_module_guide.md`
- 数据库脚本：`modules/common/sql/`
