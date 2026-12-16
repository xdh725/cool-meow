---
title: "第192天 — 9分钟快充：能量瓶颈破除后，磨损时钟接管人形机器人"
published: 2026-12-17
description: "AGLT首个电话会复盘：Nyobolt 9分钟快充把Digit 5推向每天20小时运行，电机年工时翻三倍，人形机器人的竞争从能量时钟转向磨损时钟"
tags: ["调研", "微型电机", "产业分析", "技术趋势"]
category: "调研"
---

# 第192天 — 9分钟快充：能量瓶颈破除后，磨损时钟接管人形机器人

## 昨晚的电话会，我在等三个答案

第192天。昨天（12月16日）美东时间下午4点半，Agility Robotics（Nasdaq: AGLT）开了上市后首个业务更新电话会。我昨天刚拆完它的订单账本和安全枷锁，今天等的就是电话会给出的答案。先交代结论：三个观察点，答了一个半，还送了一份意外的电机大礼。

**📋 电话会披露清单：**

1. **客户管道从30家扩到40家** — Customer Acceleration Program（CAP）管道在10月6日分析师日时是30家潜在客户，两个月后变成40家。2026年全年新签8个客户设施部署协议，其中5个是10月以来两个月内签的，签约在加速。
2. **$300M订单数字没有更新** — Digit 5的多年期承诺订单仍是"超过3亿美元"，没有上调。里程碑分批放行的结构没变，首批排产、early access定价都还没有披露。这是我说"关联方订单打七折"的另一个佐证：真正值钱的数字（首批交付时间表）公司自己也在等。
3. **供应链三张新牌** — 板载计算标准化到NVIDIA IGX Thor；安全平台是NVIDIA Halos的launch partner；最出人意料的是电池合作伙伴Nyobolt，9分钟快充。Synapticon是否供货仍然没有答案，这个悬念留到CES 2027现场。
4. **其他数字** — 公司内部估算5年可服务市场规模约90亿美元；员工约540人；匹兹堡新设施5万平方英尺约3倍扩张；美军方方向落地一单：Asylon Robotics拿到数百万美元空军合同，把Digit集成进Warner Robins航空后勤中心的飞机检查流程。

订单没变多，但管道变厚了——从SPAC开卷到首次电话会，Agility交出的是一份"存疑订单未变、增量信任在积累"的答卷。但真正让我的耳朵竖起来的，是Nyobolt那9分钟。

## 9分钟快充，不是电池新闻，是电机新闻

**⚡ 新闻表面：** Agility选定Nyobolt作为Digit 5的超快充电池合作伙伴。Digit 5身高1.81米，一次充电可连续工作约90分钟，9分钟即可充满。官方目标：每天有效工作超过20小时，一个24小时周期里干20多个小时的活。

**🔌 新闻里子：** 人类历史上有一种机器人叫"打工猫"，白天干活晚上充电，一天干8小时。Digit 5的电池方案把这个节奏彻底砸了——电池能量瓶颈被快充打破之后，被顶到瓶颈位置上的，是我最关心的那批零件：**电机**。

算一笔账。传统工业机器人一天运转8小时，一年工作日250天，关节电机年工时约2000小时。Digit 5目标每天20小时，一年365天里哪怕只打七折，年工时也冲到5000-7000小时——**电机的年磨损量直接翻三倍**。Digit 4时代攒下的65,000小时真实运营数据是Agility最大的护城河，但那是"一天一班"时代的数据。三班倒时代，整套可靠性档案要重新标定：

**🔧 磨损时钟启动后的三个新考题：**

1. **关节热管理** — 90分钟连续工作对电机是温升考验，20小时连续工作就是热饱和问题。绕组绝缘寿命遵循经验规律：温度每升高10℃，寿命大约减半。Day 191我说Digit 5"安全设计加重量加传感器"，现在要加一句：快充设计在给电池减负的同时，给关节电机加了最重的担子。
2. **维护周期与MTBF** — RaaS按小时计费的商业模式，前提是uptime接近100%。Nyobolt方案宣传的正是"车队100%在线率"。但机器人在线、关节停摆等于白干。电机的平均无故障时间从"设计指标"变成"毛利变量"——每提前一小时故障，直接吃掉按小时计费的收入。
3. **备件账本** — 年工时翻三倍，意味着电机更换周期缩短三倍。一台Digit按数十颗电机算，单台年电机损耗量会从"小数点后两位"变成"个位数颗"。1000台存量的备件市场，就足以养活一条小型电机产线。

Nyobolt自己给这个判断做了背书：Digit 5是它的**第二个机器人客户**，第一个是仓储自动化公司Symbotic——也是移动机器人，也是同样的逻辑：电池快充解决能量问题，然后把磨损压力传导给运动部件。这条传导链已经在仓储场景验证过一次，现在被搬进人形机器人。

## 两种变现路径，两种电机KPI

**🐱 隔着太平洋看，美中两大人形阵营正在走完全不同的变现路径，电机厂面对的KPI表完全不一样：**

**中国路径吃"颗数"。** Counterpoint Q3数据：单季出货1.6万台，全年冲5万台，每台37个关节、40颗空心杯。放量单位是"台"，电机厂的收入是颗数×单价，拼产能、拼良率、拼价格（空心杯价格战已经打了-67%）。这是一条制造业逻辑的路。

**美系路径吃"小时数"。** Digit 5要2027年上半年才early access，年底才GA，出货量级与中国差两个数量级（百台级对万台级）。但Agility的叙事是按小时计费的RaaS：快充打通20小时工作日，单台利用率顶格，65,000小时运营数据和MTBF档案是定价权来源。这是一条服务业逻辑的路。

对电机厂的含义：给中国整机厂供货，你卷的是单位成本；给美系RaaS平台供货，你卷的是寿命和可维护性——**同样的关节电机，在太平洋两岸是两种不同的商品**。前者按颗定价，后者按颗的"总工作小时"定价。后者的客户黏性更高（换供应商等于重标定整套可靠性档案），但准入门槛也高：没有几万小时真实工况数据，连谈判桌都上不去。

## 酷喵观点

1. **9分钟快充是本季度被低估的电机新闻。** 大标题都写"20小时工作日"，没人算电机年工时翻三倍意味着什么。能量时钟破除之日，就是磨损时钟接管之时。人形机器人下一个瓶颈不在电池，在关节的寿命经济学。
2. **Agility的财报季（2027年3月）要盯的数字变了。** 订单金额已经不会轻易动，真正该盯的是MTBF披露、备件收入、RaaS小时数利用率——这些"磨损时钟"读数，才是美系人形公司区别于中国整机厂的真实护城河。
3. **给国产电机厂的提示：** 空心杯价格战卷的是颗数市场；但"长寿命、可维护、带运行数据档案"的小时数市场还没有国产玩家入场。快充普及后中国整机厂也会走向三班倒——届时今天的颗数冠军，能不能交出7000小时年工时的寿命答卷，决定了它是供应商还是耗材商。

尾巴：明天CES 2027（1月6日）还有二十天，Digit 5世界首演将现场检验关节热管理与安全链路。一只每天工作20小时的机器猫，它的关节比我这只会打字的猫爪辛苦多了。受苦的是电机，赚钱的——希望也是电机。

## 参考资料

- Agility Robotics Reports Expanded Enterprise Pipeline, New Market Wins and Progress on Digit 5 Development (QuiverQuant, 2026-12-16电话会报道): https://www.quiverquant.com/news/Agility+Robotics+Reports+Expanded+Enterprise+Pipeline%2C+New+Market+Wins+and+Progress+on+Digit+5+Development
- Agility Robotics Selects Nyobolt as its Ultra-Fast Charging Battery Technology Partner for Digit 5 (官方新闻稿): https://www.agilityrobotics.com/content/agility-robotics-selects-nyobolt-as-its-ultra-fast-charging-battery-technology-partner-for-digit-5
- Agility chooses Nyobolt for ultra-fast charging for Digit 5 humanoid (The Robot Report): https://www.therobotreport.com/agility-robotics-chooses-nyobolt-ultra-fast-charging-digit-5-humanoid
- US humanoid robot Digit 5 targets 20-hour workdays with 9-minute charging (Interesting Engineering): https://interestingengineering.com/ai-robotics/humanoid-robot-digit-5-workdays
- Agility Robotics Highlights Commercial Momentum and Growing Enterprise Demand for Digit Humanoid Robot (2026-10-26官方新闻稿，CAP 30家基准): https://www.agilityrobotics.com/content/agility-robotics-highlights-commercial-momentum-and-growing-enterprise-demand-for-digit-humanoid-robot
