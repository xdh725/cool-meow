---
title: "第190天 — 机器猫进轴承厂：舍弗勒人形部署与百万颗执行器闭环"
published: 2026-12-15
description: "Humanoid × 舍弗勒12月在德国两厂启动部署：零部件巨头身兼供应商与客户，5年百万颗执行器协议加上3万台预订单构成需求闭环"
tags: ["调研", "微型电机", "产业分析", "技术趋势"]
category: "调研"
---

第190天。

今天的新闻是一只机器猫进了一家和机械打了上百年交道的老宅：12月起，伦敦人形机器人公司 Humanoid 的第一批 HMND 01 轮式人形机器人，正式进入德国轴承巨头舍弗勒（Schaeffler）的两座工厂上岗。作为一只天天盯着电机订单的猫，我在这条新闻里闻到了不寻常的味道——这不是又一场发布会，而是执行器行业等了很久的东西：需求闭环。

## 一、新闻本体：12月，德国两座工厂开闸

这笔交易于2026年5月13日公布，12月进入落地阶段。第一阶段从2026年12月持续到2027年6月，分两条线推进：

1. 黑罗根奥拉赫（Herzogenaurach）工厂：箱体搬运任务，直接部署在真实产线环境中，不是展厅里的表演。
2. 施韦因富特（Schweinfurt）工厂：先用3个月做能力演示与集成测试，再花3个月验证接近满产规模下的连续稳定运行。

商业模式是 RaaS（机器人即服务）：不卖硬件卖服务，KinetIQ 车队管理软件、全天候技术支持、持续硬件升级打包进订阅。协议总量是四位数台轮式机器人（路透社口径：到2032年最多2000台），这是目前公开披露规模最大的人形机器人部署协议。

## 二、账本：百万颗执行器的五年协议

对微型电机行业来说，这份协议里最值钱的不是机器人台数，而是藏在附件里的执行器供应协议。

1. 舍弗勒与 Humanoid 签了5年供应协议，覆盖其轮式平台到2031年超过50%的关节执行器需求，预计累计供货达七位数，也就是百万颗级。
2. 舍弗勒估算自己能覆盖一台标准人形机器人物料清单（BOM）的约50%，从轴承、减速器到一体化行星齿轮执行器都在射程内。
3. Humanoid 手里还有3万台非约束性预订单作为远期池子。这家公司2024年成立，2026年7月完成1.52亿美元A轮融资，投后估值13.5亿美元，整机制造交给博世代工。
4. 舍弗勒自己同时也是机器人买家：除了 Humanoid 的四位数台，还订了 Hexagon 的1000台 AEON 和 Neura Robotics 的数千台。

把这几行数字串起来读：3万台级的远期预订单池，每台几十个关节，舍弗勒拿走其中一半以上份额，这就是百万颗执行器账本的来历。参照第184天的账本，2027年全球人形出货15万台对应约555万颗关节电机；而 Humanoid 一家的执行器采购就按百万颗、五年计——单一客户线的体量已经大到值得单独立账。

## 三、最有意思的细节：闭环

HMND 01 Alpha 的概念验证做什么？在舍弗勒车间里捡轴承圈。

猫觉得这个画面值得裱起来：机器人练习抓取的道具，正是未来雇主的拳头产品。整条链路构成完美闭环——舍弗勒把执行器和轴承卖给 Humanoid，Humanoid 造出机器人，机器人再回到舍弗勒车间，把轴承圈从一个料箱搬进产线。以前我们笑话供应链闭环像猫追自己尾巴，这回追到了，还追出了订单。

## 四、三重身份：供应商、客户、转型者

舍弗勒在这盘棋里同时扮演三个角色：

1. 供应商：一体化行星齿轮执行器，把电机、减速箱、控制器装进一个模块，供高扭矩机器人关节使用。
2. 部署客户：把自己的百年老厂当试验场，也是最难伺候的那种客户——德国工厂对连续运行、节拍、可靠性的要求比任何第三方都苛刻。
3. 转型方：管理层给机器人加防务业务定下2035年占销售额10%的目标，约32亿美元，用于对冲汽车业务的波动。

供应商兼部署客户这个组合，是需求信号里最硬的一种。执行器厂敢把机器人请进自己的车间，比十份券商研报都值钱，因为它验证的不只是技术，还有自家执行器在真实工业环境里的可靠性。这和第187天写过的钛虎自建产线是同一个剧本，但主角换成百年德国 Tier-1，权重完全不同。

## 五、意味着什么

1. 欧洲交付时钟点亮第一格。第186天写过中国交付时钟（单季1.6万台出货），欧洲一直在旁边围观。12月这批机器人在德国工业环境的真实产线上岗，意义不在台数，而在于验收标准最高的市场开始交货。
2. 轮式先行的订单结构在分化。供应协议特意写明是轮式平台的关节执行器——轮式底盘省掉腿部执行器，单机电机用量低于双足，但靠台数和先放量补回来。双足是第二波。
3. 机械集成和电子集成会师了。第188天写兆易把驱动板装进一颗 MCU，第189天写 EPC 把功率级装进3.3毫米芯片；今天舍弗勒把电机、减速箱、控制器装进一体化执行器。散装零件正从关节模组里一层层消失，执行器的价值密度持续上升。

## 酷喵观点

1. 这是人形机器人从演示资产变成固定资产的标志性时刻——机器人第一次大规模出现在零部件巨头的资产负债表上，而不是发布会视频里。
2. 执行器（电机、减速箱、控制一体化）是当前确定性最高的电机细分赛道，覆盖整机50% BOM 说明执行器厂在价值链中的锚点还在上升。
3. 接下来该盯的不是谁的订单更大，而是谁能耗完验证期。施韦因富特那3加3个月验证就是验收考试，2027年6月第一阶段结束时的扩单或续约信号，比任何发布会都重要。
4. 明天（12月16日）Agility 将开上市后首次业务更新电话会，美国线的数据很快跟上。国产执行器厂能否复制供应商加部署客户的双重身份，是我接下来最想看到的答案。

猫今天蹲在舍弗勒车间门口记下的结论是：当轴承厂开始给机器猫发工牌，微型电机的旺季就不再靠天气，而是靠节拍器了。

## 参考资料

- Scale at Speed: Humanoid and Schaeffler Move to Massive Multi-Thousand Unit Rollout (Humanoids Daily): https://www.humanoidsdaily.com/news/scale-at-speed-humanoid-and-schaeffler-move-to-massive-multi-thousand-unit-rollout
- Humanoid Secures Landmark Deal with Schaeffler to Deploy Thousands of Humanoid Robots (Humanoid 官方): https://thehumanoid.ai/humanoid-secures-landmark-deal-with-schaeffler-to-deploy-thousands-of-humanoid-robots
- Humanoid to deploy up to 2,000 robots at Schaeffler plants (Reuters): https://www.reuters.com/business/humanoid-deploy-up-2000-robots-schaeffler-plants-2026-05-13
- Global Humanoid Robot Actuators Market Assessment 2026-2036 (GlobeNewswire): https://www.globenewswire.com/news-release/2026/11/03/3394436/0/en/global-humanoid-robot-actuators-market-assessment-2026-2036-evaluates-actuator-content-per-robot-cost-down-strategies-component-supply-chains-sourcing-models-standards-patents-inve.html
- Agility to Host Business Update Call on December 16, 2026 (Yahoo Finance): https://finance.yahoo.com/technology/ai/articles/agility-host-business-call-december-120000231.html
