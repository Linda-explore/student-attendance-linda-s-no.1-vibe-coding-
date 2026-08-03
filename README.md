# 学生出勤记录

一个轻量级的学生出勤管理小工具，支持老师记录每日出勤、标记小测/单词考试并上传试卷图片，家长可随时在手机上查看孩子的出勤情况。

## 功能介绍

### 老师端

- **学生管理**：添加、删除学生，为每个学生设置家长登录密码
- **出勤记录**：点击日历中的日期，标记出勤 / 缺勤 / 未记录
- **小测 & 单词标记**：在日期右上角添加"测""词"角标，标记当天有考试
- **试卷图片上传**：点击角标进入试卷页面，上传试卷照片（自动压缩），支持多图查看与删除
- **月度统计**：显示当月出勤、缺勤、小测、单词次数
- **清除月度记录**：一键清除某月所有记录

### 家长端

- **只读查看**：登录后查看自己孩子的出勤日历和统计
- **试卷查看**：点击日历角标查看老师上传的试卷图片
- **多设备访问**：手机、电脑、平板均可使用

### 数据同步

- **云端存储**：基于 Firebase Realtime Database，数据实时同步
- **多设备共享**：老师更新后，家长端自动刷新
- **离线缓存**：断网时数据保存在本地，联网后自动同步
- **图片压缩**：上传图片自动压缩至 20-40KB，确保手机端同步顺畅

## 技术栈

| 技术 | 用途 |
|------|------|
| HTML / CSS / JavaScript | 前端页面与交互逻辑（单文件，无框架） |
| Firebase Realtime Database | 云端数据存储与实时同步 |
| LocalStorage | 本地数据缓存，支持离线使用 |
| Canvas API | 图片压缩处理 |

## 快速开始

### 1. 配置 Firebase

1. 访问 [Firebase 控制台](https://console.firebase.google.com/)，创建新项目
2. 左侧菜单 → **构建** → **Realtime Database** → 创建数据库
3. 安全规则设置为：
   ```json
   {
     "rules": {
       ".read": true,
       ".write": true
     }
   }
   ```
4. 项目设置 → 添加 Web 应用 → 复制配置信息

### 2. 填入配置

打开 `index.html`，找到 `FIREBASE_CONFIG`，填入你的项目配置：

```javascript
const FIREBASE_CONFIG = {
  apiKey: '你的 apiKey',
  authDomain: '你的项目.firebaseapp.com',
  databaseURL: 'https://你的项目-default-rtdb.firebaseio.com',
  projectId: '你的项目ID',
  storageBucket: '你的项目.appspot.com',
  messagingSenderId: '你的 senderId',
  appId: '你的 appId'
};
```

### 3. 使用

直接用浏览器打开 `index.html` 即可使用，或部署到任意静态托管服务。

- **老师密码**：默认 `admin`（首次登录后建议修改）
- **家长密码**：添加学生时设置，默认统一为 `123456`

## 项目结构

```
.
├── index.html      # 全部代码（HTML + CSS + JavaScript）
├── README.md       # 项目说明
└── .gitignore      # Git 忽略文件
```

整个应用是一个单文件，无需构建工具，无需安装依赖。

## 数据结构

```javascript
{
  students: [
    { id: "s_xxx", name: "张三", parentCode: "123456" }
  ],
  attendance: {
    "s_xxx": {
      "2026-08-03": {
        status: "present",      // present | absent | none
        tags: ["小测", "单词"],  // 考试标记
        papers: {               // 试卷图片（base64）
          "小测": ["data:image/jpeg;base64,..."],
          "单词": ["data:image/jpeg;base64,..."]
        }
      }
    }
  }
}
```

## 使用场景

- 课后辅导班 / 培训机构的学生出勤管理
- 小型班级的日常考勤记录
- 需要家长随时查看孩子出勤和考试情况的场景

## 许可证

MIT License
