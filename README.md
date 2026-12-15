# 生鲜果蔬社区团购系统

**项目编号** `061`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 061，生鲜果蔬社区团购系统」。具体材料以回复为准。

## 项目简介

社区生鲜团购目前靠团长在小区群里发起接龙，团员按序号跟帖报数量，截团后团长要手工汇总份数、核对地址，再报给配送方。

截团时参团件数不够最低量就只能流团，团长事先没有任何判断依据。到货后谁取走了、谁还没来取，全凭团长在群里喊，缺货和品质问题的退款也只能私聊协商。

缺货和品质退款散在聊天记录里，结算佣金时说不清哪笔该扣、扣多少。

#### 适用角色

- **社区居民**　浏览本小区开团商品、下单支付、查看自提码、申请缺货或品质售后。
- **运营专员**　审核团长入驻与开团、维护商品与团购价、审批售后、生成佣金结算单。
- 角色权限按“菜单权限 + 按钮权限 + 数据范围”三层控制：普通用户在门户只看到与本人相关的数据。
- 业务人员按本人或本部门范围查看，管理员按授权组织范围查看。前端隐藏按钮不等于授权，所有写接口必须后端复核。

#### 核心功能

开团后页面实时展示参团件数、距截团剩余时间和成团进度条，参团件数达到最低件数时标记为可成团。

业务字典（状态、类型、级别）写入 sys_dict_type 与 sys_dict_data，页面下拉统一从字典接口取。

**创新点设计：团购成团率预测与开团建议**

- 用近四周同时段参团人数、活动折扣力度、团长活跃度、剩余时间与自提点覆盖户数，在截团前估算能否达到最低成团件数，并给出可执行的推广或调整建议。
- **需推广（50至74分）**　预计件数介于最低成团件数的1.0至1.5倍，建议团长在小区群追加一次提醒，并把截团时间延后2小时。
- **流团风险（50分以下）**　预计件数不足最低成团件数，建议下调最低成团件数或替换为高需求品类，并在截团前6小时再次评估。

**统计看板**

- **看板规则**　默认展示最近 30 天，可切换本月、本季度、本年和自定义日期。筛选条件刷新后保持。
- 图表点击后跳转到带对应筛选条件的列表，统计总数必须与明细总数一致。首页按 1440×900 一屏设计，不出现横向滚动。

生鲜社区风格，主色偏深绿，门户以活动卡片和进度条为主，后台沿用同一主色的紧凑管理台布局，不使用大面积插画。

状态不能只靠颜色表达，必须同时显示中文标签或图标。图表颜色从主色、辅助色、强调色和中性灰派生，同一含义跨页面保持一致。

- **开团页**　单列表单，商品与自提点选择置顶，最低成团件数与截团时间并排，提交前展示同时段冲突校验结果。

#### 业务流程与规则

**业务流程与状态机**

- **主流程**　待支付→待成团→待自提→已核销。待成团→已退款。待自提→售后中→已退款。
- 状态流转统一由后端 transition 服务校验：先判断当前状态是否允许目标状态，再校验操作人、数据范围和必填原因。
- 最后在同一事务内更新业务表、写状态流水和站内消息。禁止前端直接提交 status 字段绕过流转。

#### 系统设计

**技术选型与运行环境**

- **数据库**　MySQL 8.0，库名 new_061，字符集 utf8mb4，排序规则 utf8mb4_general_ci。
- **文件存储**　本地磁盘 uploads/ 目录，按业务类型分目录，数据库只存相对路径。
- **构建**　Maven 3.9 构建后端，npm 构建前端。JDK 必须为 17。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/061/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 061」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
