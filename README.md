<div align="center">

# Hi，我是杨俊炼 👋

**2027 届 · 软件测试 / 测试开发** ｜ 广州理工学院 · 计算机科学与技术

<a href="mailto:yangjunlian4444@gmail.com"><img src="https://img.shields.io/badge/Email-yangjunlian4444%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://gitee.com/yjl136606"><img src="https://img.shields.io/badge/Gitee-yjl136606-C71D23?style=flat-square&logo=gitee&logoColor=white" alt="Gitee"></a>
<img src="https://img.shields.io/badge/Base-广州-2496ED?style=flat-square&logo=googlemaps&logoColor=white" alt="Location">

</div>

---

### 🧭 关于我

- 🔍 **测试主线**：功能测试 → 接口自动化 → Web / App UI 自动化 → 性能测试，每一环都有跑通并沉淀下来的项目
- 🧪 **做事方式**：先拆测试点、再设计用例、后写脚本；交付里能看到用例表、执行报告、缺陷证据和复盘
- 🛠 **关注点**：稳定的分层框架（PO、接口四层封装）、可复现的缺陷证据、能被追问到底的细节
- 📚 **持续沉淀**：踩过的坑、调过的参数、证伪过的假设，都写进仓库 README 和学习笔记

---

### 🧰 技术栈

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
</p>
<p>
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest">
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" alt="Playwright">
  <img src="https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white" alt="Selenium">
  <img src="https://img.shields.io/badge/Appium-472E97?style=for-the-badge&logo=appium&logoColor=white" alt="Appium">
  <img src="https://img.shields.io/badge/requests-3B5BDB?style=for-the-badge&logo=python&logoColor=white" alt="requests">
</p>
<p>
  <img src="https://img.shields.io/badge/JMeter-D22128?style=for-the-badge&logo=apachejmeter&logoColor=white" alt="JMeter">
  <img src="https://img.shields.io/badge/Allure-FF6B35?style=for-the-badge&logo=allure&logoColor=white" alt="Allure">
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins">
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" alt="Postman">
  <img src="https://img.shields.io/badge/ADB-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="ADB">
</p>

---

### 🚀 代表项目

#### ① Keep App 功能测试 · [`keep-android-manual-test`](https://github.com/yangjunlian4444-cyber/keep-android-manual-test)

> 对 Keep Android v9.0.10 独立完成一轮完整功能测试：从测试点、用例到真机实测、缺陷复测与报告

- **规模**：89 条功能用例 / 13 个模块，执行率 100%，通过率 96.6%；另设计 9 条性能用例 + 10 条专项用例
- **方法**：手工执行全部用例，用 **ADB + Charles + SoloPi** 取日志、抓包、留证；缺陷 22 条，复测后确认 8 条（严重 1 / 一般 3 / 轻微 4）
- **交付**：XMind 测试点导图 + Excel 用例（总表 + 13 张模块分表）+ HTML 测试报告（ECharts 图表）+ 分类归档的复测证据截图

#### ② 稳盈理财平台 · Web UI 自动化 · [`wenying-web-e2e-playwright`](https://github.com/yangjunlian4444-cyber/wenying-web-e2e-playwright)

> Playwright + PO 模式 + pytest，覆盖借贷双侧 11 个业务模块与 2 条跨端闭环链路

- **规模**：31 条用例，含 9 条已确认缺陷的回归用例（`xfail(strict=True)`）；闭环 ② 自己发标再投标，验证跨账号业务规则
- **框架**：12 类通用操作基类 + 页面对象层 + flows 业务流，用例与元素定位解耦；页面改版只动 pages
- **工程化**：pytest-xdist 并行、超时失败重试、Allure 报告、Jenkins 流水线；附带 7 份缺陷报告与截图证据

#### ③ 企客 CRM 接口自动化 · [`qike-crm-api-test`](https://github.com/yangjunlian4444-cyber/qike-crm-api-test)

> requests + pytest 四层分层，登录 / 课程 / 合同接口的稳定回归与持续集成

- **分层**：api（接口封装）→ common（统一 HTTP 入口 / 数据读取 / JSON Schema 校验 / 统一断言）→ schemas → scripts（用例）
- **覆盖**：正常 CRUD、边界值、异常参数、文件上传，数据放 JSON 做数据驱动；鉴权失败、业务失败分别断言
- **工程化**：Allure 分级标注 + Jenkins + ruff / black / pre-commit，提交前自动检查

#### ④ 优购商城 · 性能测试与调优 · [`yougou-mall-perf-test`](https://github.com/yangjunlian4444-cyber/yougou-mall-perf-test)

> JMeter 阶梯加压找容量上限，200 并发压 8 接口下单事务，定位瓶颈并用单变量对照验证扩容效果

- **结果**：1C1G → 2C2G，事务 TPS **5.73 → 10.33（+80.3%）**，平均 RT **−58.5%**，提交订单 RT **−81.3%**，错误率 0%
- **定位**：PerfMon 报 9.4% 但实测 CPU 已打满；通过三次假设与证伪排除法锁定 CPU 排队瓶颈
- **工具**：JMeter 非 GUI + `-J` 参数化、PerfMon / top / vmstat / GC 日志 / MySQL 状态变量，自研 `analyze_jtl.py` 做分位数与 TPS 分析

---

### 📦 更多仓库

| 仓库 | 内容 |
|---|---|
| [`wenying-web-e2e`](https://github.com/yangjunlian4444-cyber/wenying-web-e2e) | 同一理财业务的 Selenium + PO 初版，文末附 Selenium 与 Playwright 的取舍对比 |
| [`wangyiyanxuan-app-web`](https://github.com/yangjunlian4444-cyber/wangyiyanxuan-app-web) | Appium + PO 移动端自动化：登录、搜索、购物车、下单，Allure 报告 |
| [`bms-jmeter`](https://github.com/yangjunlian4444-cyber/bms-jmeter) | JMeter 稳定性场景脚本 + 五类性能场景设计方法与并发数估算 |
| [`testing-notes`](https://github.com/yangjunlian4444-cyber/testing-notes) | 软件测试学习路线、按月学习日志、踩坑记录、复习手册与面试话术 |

---

### 📊 GitHub 数据

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=yangjunlian4444-cyber&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" />
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=yangjunlian4444-cyber&show_icons=true&hide_border=true&include_all_commits=true" alt="GitHub Stats" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=yangjunlian4444-cyber&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=yangjunlian4444-cyber&layout=compact&hide_border=true&langs_count=8" alt="Top Languages" />
</picture>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=yangjunlian4444-cyber&theme=tokyonight&hide_border=true" />
  <img src="https://streak-stats.demolab.com?user=yangjunlian4444-cyber&hide_border=true" alt="GitHub Streak" />
</picture>

</div>

---

<div align="center">
  <sub>把每一个「测过」都写成别人能看懂、能复现的东西。</sub>
</div>
