# Gazebo WebSocket 服务器

## 快速开始

### 1. 准备模型文件

```bash
# 复制模型文件到 assets 目录
mkdir -p assets
cp -r /home/xinyu/Projects/HKU/factory2_ws/src/factory_description/models/obj assets/
cp -r /home/xinyu/Projects/HKU/factory2_ws/src/factory_description/models/* assets/
```

### 2. 启动 WebSocket 服务器

```bash
# 终端1: 启动 Gazebo 仿真
gz sim 你的场景.sdf -v 4

# 终端2: 启动 WebSocket 服务器
gz launch /path/to/websocket.gzlaunch -v 4

# 终端3: 启动 HTTP 服务器
cd /home/xinyu/Data/ros2/gazebo_harmonic_ws/src/gz-launch/plugins/websocket_server
python3 -m http.server 8008 --bind 0.0.0.0
```

### 3. 访问 Web 界面
打开浏览器访问: `http://localhost:8008`

## 配置说明

### 客户端连接

```javascript
var gz = new Gazebo({
  url: 'ws://localhost:9002',
  // key: "auth_key"  // 如需认证
});

// 基本使用
gz.on('connection', () => {
  console.log('已连接到 Gazebo WebSocket 服务器');  
  
  // 请求场景信息
gz.on('worlds', (worlds) => {
  console.log('可用世界:', worlds);
  gz.socket.send(buildMsg(['scene', 'factory_world', '', '']));
});
```

## 开发参考

### 主题订阅
```javascript
new Topic({
  gz: gz,
  name: '/world/factory_world/pose/info',
  messageType: 'gz.msgs.Pose_V'
});
```

### 常见问题

#### 连接失败
- 确保 Gazebo 和 WebSocket 服务器正在运行
- 检查防火墙设置，确保端口 8008 和 9002 开放
- 验证认证密钥（如启用）

#### 模型加载问题
- 确认模型文件已复制到正确目录
- 检查浏览器控制台是否有 404 错误
- 确保模型文件权限正确
```

### 2. 验证软链接

```bash
# 检查软链接是否正确
ls -la assets/models

# 应该显示类似:
# models -> /home/xinyu/Projects/HKU/factory2_ws/src/factory_description/models

# 检查模型文件是否可访问
ls assets/models/obj/
```

### 3. 启动 HTTP 服务器

```bash
# 在 websocket_server 目录下启动服务器
python3 -m http.server 8008 --bind 0.0.0.0 --directory .
```

### 4. 测试访问

在浏览器中访问以下URL测试:

```
http://localhost:8008/assets/models/obj/AGV_backup.obj
http://localhost:8008/assets/models/obj/cleanroom.obj
```

## 常见问题

### 问题 1: 404 错误

**症状:** `GET http://localhost:8008/assets/models/obj/xxx.obj 404 (File not found)`

**解决方案:**
1. 检查软链接是否正确: `ls -la assets/models`
2. 确认源路径存在: `ls /home/xinyu/Projects/HKU/factory2_ws/src/factory_description/models/obj`
3. 重新创建软链接

### 问题 2: 双斜杠问题

**症状:** URL中出现 `assets//models/obj/`

**解决方案:** 
- 这是代码问题，已在 index.html 中修复
- 确保 `modelUri = uriPath + modelName` (不是 `uriPath + '/' + modelName`)

### 问题 3: 权限问题

**症状:** 无法访问模型文件

**解决方案:**
```bash
# 检查文件权限
ls -la /home/xinyu/Projects/HKU/factory2_ws/src/factory_description/models/obj/

# 如果需要，修改权限
chmod -R 755 /home/xinyu/Projects/HKU/factory2_ws/src/factory_description/models/
```

## 模型文件说明

### OBJ/MTL 文件

- **OBJ文件**: 包含几何体数据
- **MTL文件**: 包含材质定义 (当前为空，使用PBR材质)

### PBR 材质

材质信息通过 Gazebo 的 PBR 标签定义，包含:
- `albedo_color`: 基础颜色
- `metalness`: 金属度
- `roughness`: 粗糙度
- `metalness_map`: 金属度贴图
- `roughness_map`: 粗糙度贴图
- `normal_map`: 法线贴图

## 维护

### 更新模型

当模型文件更新时，软链接会自动反映更改，无需重新配置。

### 添加新模型

新模型添加到源目录后会自动可用:
```
/home/xinyu/Projects/HKU/factory2_ws/src/factory_description/models/obj/new_model.obj
```

访问URL: `http://localhost:8008/assets/models/obj/new_model.obj`

## 相关文件

- `index.html`: 主要的3D可视化页面
- `gz.js`: Gazebo WebSocket 连接库
- `gz3d.js`: 3D渲染和模型加载库

---

**最后更新:** 2026-01-28  
**维护者:** Gazebo WebSocket Server Project
