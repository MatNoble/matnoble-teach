---
layout: doc
title: Java程序设计 (2026秋季)
breadcrumb: Java程序设计 (2026秋季)
description: 高校计算机与软件工程专业《Java程序设计》（2026秋季学期）完整教学大纲与授课资源中心。全面涵盖 Java 核心语法基础、面向对象三大特性与类设计、异常处理与常用工具类、JVM 内存结构模型与多线程并发编程，以及 Socket 网络通信与物联网边缘网关工业项目实操。支持各讲高清课件下载与随堂任务自测。
head:
  - - meta
    - name: keywords
      content: Java程序设计, 语法基础, 面向对象, Socket通信, 多线程并发, 异常处理, 物联网网关, Java课件, 课件下载, MatNoble
prev: false
next: false
---

<script setup>
const CDN_BASE = '/pdf/java/2026_fall'

const part1Lectures = [
  { chap: '1.1', topic: 'Java 语言入门与开发环境搭建', filename: 'lec01-java-intro.pdf' },
  { chap: '1.2', topic: '数据类型、变量、常量与运算表达式', filename: 'lec02-data-types.pdf' },
  { chap: '1.3', topic: '控制台交互、格式化 I/O 与 Math 库', filename: 'lec03-console-io.pdf' },
  { chap: '1.4', topic: '流程控制与分支结构（if-else 与 switch）', filename: 'lec04-flow-control.pdf' },
  { chap: '1.5', topic: '循环结构与算法控制（for, while 与转向控制）', filename: 'lec05-loops.pdf' },
  { chap: '1.6', topic: '方法设计、JVM 栈帧与参数值传递机制', filename: 'lec06-methods.pdf' },
  { chap: '1.7', topic: '数组、矩阵操作与 Arrays 工具库', filename: 'lec07-arrays.pdf' },
  { chap: '1.8', topic: '经典排序算法与 ArrayList 动态列表', filename: 'lec08-sort-arraylist.pdf' }
]

const part2Lectures = [
  { chap: '2.1', topic: '类、对象与封装性', filename: 'lec09-oop-class.pdf' },
  { chap: '2.2', topic: 'static 静态成员与单例设计模式', filename: 'lec10-static-singleton.pdf' },
  { chap: '2.3', topic: '类的继承、方法重写与 super 关键字', filename: 'lec11-inheritance.pdf' },
  { chap: '2.4', topic: '多态性、动态绑定与类型转换', filename: 'lec12-polymorphism.pdf' },
  { chap: '2.5', topic: '接口与策略模式', filename: 'lec13-interface-strategy.pdf' },
  { chap: '2.6', topic: '期中综合实操——面向对象设计与排错', filename: 'lec14-midterm-practice.pdf' }
]

const part3Lectures = [
  { chap: '3.1', topic: '字节流 I/O、十六进制编码与通信数据序列化', lesson: 'lec15' },
  { chap: '3.2', topic: '网络编程基础与 TCP Socket 通信', lesson: 'lec16' },
  { chap: '3.3', topic: 'UDP 数据报通信与自定义二进制帧结构', lesson: 'lec17' },
  { chap: '3.4', topic: 'UDP 遥测的连续接收与逐包处理', lesson: 'lec18' },
  { chap: '3.5', topic: '多设备遥测与 Map 最新状态', lesson: 'lec19' },
  { chap: '3.6', topic: '线程与阻塞队列：接收和处理的交接', lesson: 'lec20' },
  { chap: '3.7', topic: '心跳、设备超时与状态恢复', lesson: 'lec21' }
]

const part4Lectures = [
  { chap: '4.1', topic: '遥测告警、CSV 保存与轨迹核对', lesson: 'lec22' },
  { chap: '4.2', topic: '多设备遥测系统整合与联调', lesson: 'lec23' },
  { chap: '4.3', topic: '面向对象实践与课程设计成果整理', lesson: 'lec24' }
]
</script>

# Java程序设计 <span class="subtitle">2026 秋季学期</span>

《Java程序设计》是面向通信工程及相关专业的实践课程，内容涵盖语法基础、面向对象世界观、网络通信与并发底座，以及物联网综合实战。本页面提供 2026 秋季学期授课课件下载，随教学进度逐步开放更新。

<p class="mobile-desktop-hint">建议使用电脑桌面端访问，以获得更佳的课件浏览与下载体验。</p>

---

## 章节大纲与课件下载

### 第一篇：语法基础篇

<table class="academic-table">
  <thead>
    <tr>
      <th style="width: 10%">章节</th>
      <th style="width: 60%">知识要点</th>
      <th style="width: 30%; text-align: center;">授课课件</th>
    </tr>
  </thead>
  <tbody>
    <tr v-for="item in part1Lectures" :key="item.chap">
      <td class="chap-num">{{ item.chap }}</td>
      <td class="chap-title">{{ item.topic }}</td>
      <td class="download-cell">
        <a :href="CDN_BASE + '/' + item.filename" target="_blank" rel="noopener" class="btn-dl">PDF 📂</a>
      </td>
    </tr>
  </tbody>
</table>

### 第二篇：面向对象篇

<table class="academic-table">
  <thead>
    <tr>
      <th style="width: 10%">章节</th>
      <th style="width: 60%">知识要点</th>
      <th style="width: 30%; text-align: center;">授课课件</th>
    </tr>
  </thead>
  <tbody>
    <tr v-for="item in part2Lectures" :key="item.chap">
      <td class="chap-num">{{ item.chap }}</td>
      <td class="chap-title">{{ item.topic }}</td>
      <td class="download-cell">
        <a :href="CDN_BASE + '/' + item.filename" target="_blank" rel="noopener" class="btn-dl">PDF 📂</a>
      </td>
    </tr>
    <tr class="bundle-row">
      <td class="chap-num">合辑</td>
      <td class="chap-title font-bundle">第二篇合辑总册 (第 9 ~ 14 讲总控)</td>
      <td class="download-cell">
        <a :href="CDN_BASE + '/part2-oop-comm.pdf'" target="_blank" rel="noopener" class="btn-dl btn-bundle">总册 📚</a>
      </td>
    </tr>
  </tbody>
</table>

### 第三篇：通信底座与并发篇

<table class="academic-table">
  <thead>
    <tr>
      <th style="width: 10%">章节</th>
      <th style="width: 60%">知识要点</th>
      <th style="width: 30%; text-align: center;">授课课件</th>
    </tr>
  </thead>
  <tbody>
    <tr v-for="item in part3Lectures" :key="item.chap">
      <td class="chap-num">{{ item.chap }}</td>
      <td class="chap-title">{{ item.topic }}</td>
      <td class="download-cell"><template v-if="item.lesson"><a :href="'/courseware/java/2026-fall/' + item.lesson + '/index.html'" target="_blank" rel="noopener" class="btn-dl">在线课件</a> <a :href="'/courseware/java/2026-fall/' + item.lesson + '/index.html'" :download="'java-2026-fall-' + item.lesson + '.html'" class="btn-dl">离线下载</a></template><span v-else class="btn-lock">待更新 🔒</span></td>
    </tr>
  </tbody>
</table>

### 第四篇：综合实战与系统集成篇

<table class="academic-table">
  <thead>
    <tr>
      <th style="width: 10%">章节</th>
      <th style="width: 60%">知识要点</th>
      <th style="width: 30%; text-align: center;">授课课件</th>
    </tr>
  </thead>
  <tbody>
    <tr v-for="item in part4Lectures" :key="item.chap">
      <td class="chap-num">{{ item.chap }}</td>
      <td class="chap-title">{{ item.topic }}</td>
      <td class="download-cell"><template v-if="item.lesson"><a :href="'/courseware/java/2026-fall/' + item.lesson + '/index.html'" target="_blank" rel="noopener" class="btn-dl">在线课件</a> <a :href="'/courseware/java/2026-fall/' + item.lesson + '/index.html'" :download="'java-2026-fall-' + item.lesson + '.html'" class="btn-dl">离线下载</a></template><span v-else class="btn-lock">待更新 🔒</span></td>
    </tr>
  </tbody>
</table>

第 22、23 讲使用的<a href="/courseware/java/2026-fall/lec22/trajectory.html" target="_blank" rel="noopener">轨迹核对页</a>可<a href="/courseware/java/2026-fall/lec22/trajectory.html" download="trajectory.html">单独下载</a>。离线使用时，请直接打开下载的轨迹页面并导入 CSV；课件内的相对链接需要保留原有目录结构。

---

## 开发环境配置

课程实践推荐统一配置 JDK 21+ 与相关构建工具。关于标准化安装路径规划（避免空格路径陷阱）、Windows / Linux / macOS 环境变量配置、`JAVA_HOME` 多版本切换及国内镜像加速，可参考专属图文教程：

::: tip 📖 推荐阅读
👉 **[开发环境配置备忘录：Java / JVM 生态安装与配置指南](https://blog.matnoble.top/tech/programming/dev-env/#1-java--jvm-%e7%94%9f%e6%80%81)**
- **目录规范**：避开系统盘与路径空格隐患，统一管理 JDK 8 / 17 / 21
- **环境配置**：Windows 系统属性图形化配置、`JAVA_HOME` 与 `Path` 正确设置
- **验证调试**：`java --version`、`javac` 与 `jshell` 交互式测试
:::

<style scoped>


/* 高颜值学术表格样式 */
.academic-table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  margin: 16px 0 32px;
  background: var(--vp-c-bg-soft);
  border: 1px solid rgba(0, 0, 0, 0.05);
  border-radius: 12px;
  overflow: hidden;
  box-shadow: var(--shadow-sm);
  transition: border-color 0.3s;
}

.dark .academic-table {
  background: rgba(22, 27, 34, 0.2);
  border-color: rgba(255, 255, 255, 0.04);
}

.academic-table th {
  background: rgba(56, 189, 248, 0.05) !important;
  color: var(--mn-text) !important;
  font-size: 0.88rem !important;
  font-weight: 700 !important;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  padding: 14px 18px !important;
  border-bottom: 1.5px solid rgba(56, 189, 248, 0.15) !important;
}

.dark .academic-table th {
  background: rgba(56, 189, 248, 0.02) !important;
  border-bottom-color: rgba(56, 189, 248, 0.1) !important;
}

.academic-table td {
  padding: 14px 18px !important;
  border-bottom: 1px solid rgba(0, 0, 0, 0.03) !important;
  color: var(--mn-text-soft);
  font-size: 0.95rem !important;
  vertical-align: middle;
  transition: all 0.2s ease;
}

.dark .academic-table td {
  border-bottom-color: rgba(255, 255, 255, 0.02) !important;
}

.academic-table tr:last-child td {
  border-bottom: none !important;
}

.academic-table tr:hover td {
  background: rgba(56, 189, 248, 0.03);
  color: var(--mn-text);
}

.dark .academic-table tr:hover td {
  background: rgba(255, 255, 255, 0.01);
}

/* 章节号强调 */
.chap-num {
  font-family: var(--vp-font-family-mono);
  font-weight: 700;
  color: var(--mn-primary) !important;
}

.chap-title {
  font-weight: 500;
}

/* 高颜值下载徽章 */
.download-cell {
  text-align: center !important;
  padding: 8px 18px !important;
}

.btn-dl {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 4px 12px;
  font-size: 0.85rem;
  font-weight: 600;
  border-radius: 20px;
  background: var(--mn-primary-soft);
  color: var(--mn-primary) !important;
  border: 1px solid var(--mn-primary-ring);
  text-decoration: none !important;
  transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 1px 2px rgba(56, 189, 248, 0.05);
  white-space: nowrap;
}

.btn-dl:hover {
  background: var(--mn-primary);
  color: #ffffff !important;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px var(--mn-primary-ring);
}

/* 合辑总册特殊行样式 */
.bundle-row td {
  background: rgba(56, 189, 248, 0.04);
}

.dark .bundle-row td {
  background: rgba(56, 189, 248, 0.02);
}

.font-bundle {
  font-weight: 600;
  color: var(--mn-text);
}

.bundle-row .chap-num {
  color: var(--mn-accent) !important;
}

.btn-bundle {
  background: rgba(14, 165, 233, 0.1);
  color: #0284c7 !important;
  border-color: rgba(14, 165, 233, 0.3);
}

.btn-bundle:hover {
  background: #0284c7;
  color: #ffffff !important;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(14, 165, 233, 0.3);
}

.dark .btn-bundle {
  background: rgba(56, 189, 248, 0.12);
  color: #38bdf8 !important;
  border-color: rgba(56, 189, 248, 0.3);
}

.dark .btn-bundle:hover {
  background: #0284c7;
  color: #ffffff !important;
  box-shadow: 0 4px 14px rgba(56, 189, 248, 0.4);
}

/* 暂未开放状态样式 */
.btn-lock {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 4px 12px;
  font-size: 0.82rem;
  font-weight: 500;
  color: var(--mn-text-muted);
  border: 1px dashed rgba(0, 0, 0, 0.12);
  border-radius: 20px;
  background: transparent;
  white-space: nowrap;
}

.dark .btn-lock {
  border-color: rgba(255, 255, 255, 0.08);
}
</style>
