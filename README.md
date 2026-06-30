# Unity 面试题库小程序

基于个人简历定制的 Unity 客户端开发面试题库，支持面试记录与命中率分析。

## 功能说明

### 1. 面试题库
- 预设 28 道针对简历的面试题，覆盖 C#、Lua、Unity 基础、网络同步、AI 行为树、性能优化、UI 系统、编辑器拓展、项目经验等方向
- 每道题附带详细标准答案
- **答案默认收起**，点击题目可展开/收起答案
- 支持**一键展开/一键回缩**全部答案
- 支持按分类筛选和关键词搜索

### 2. 面试记录
- 记录每场面试的公司、岗位、日期、轮次
- 从题库中勾选面试官问到的题目
- 补充面试官问到的新题（可后续添加到题库）
- 实时计算**命中率**（题库命中数 / 总问题数）
- 记录面试反馈和备注
- 统计面板：面试场次、平均命中率、题库总量

### 3. 题库扩充
- 面试中遇到的新题可随时补充到题库
- 支持为新题添加分类和答案

## 使用方式

1. 下载安装 [微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)
2. 打开微信开发者工具，选择「导入项目」
3. 选择本文件夹路径
4. 填写自己的 AppID（测试号也可以）
5. 点击编译即可预览

## 文件结构

```
unity-interview-wxapp/
├── app.js                  # 全局逻辑，初始化题库数据
├── app.json                # 全局配置
├── app.wxss                # 全局样式
├── sitemap.json            # 站点地图
├── project.config.json     # 项目配置
├── pages/
│   ├── index/              # 面试题库页
│   │   ├── index.js
│   │   ├── index.wxml
│   │   └── index.wxss
│   ├── record/             # 面试记录列表页
│   │   ├── record.js
│   │   ├── record.wxml
│   │   └── record.wxss
│   └── recordDetail/       # 新增/编辑面试记录页
│       ├── recordDetail.js
│       ├── recordDetail.wxml
│       └── recordDetail.wxss
```

## 数据存储

所有数据保存在微信小程序本地存储中：
- `interviewQuestions`：面试题库
- `interviewRecords`：面试记录

如需重置题库，可在微信开发者工具中清除缓存，或修改 `app.js` 中的初始化逻辑。

## 后续可扩展

- 接入云开发实现数据同步和备份
- 添加面试题收藏功能
- 按公司维度统计高频题目
- 添加面试倒计时/提醒功能# custom_mianshi_project
