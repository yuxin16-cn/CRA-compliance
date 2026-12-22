
 >**先声明**：笔者本人不是律师，本文不属于法律意见。我是一个做网络安全合规的工程师，日常工作是把法规翻译成客户（制造商）能执行的流程。这篇文章写的不是"法条怎么解释"，而是"**我作为一个要给客户搭 CRA 报告以及合规流程体系的人，从罚则条款里读出的五个 operational facts**"。每个事实后面，我会附上它对应的工作含义（so what）。
>
> 本文所引法条均以 EUR-Lex 公布的 Regulation (EU) 2024/2847 正式文本为准；对于法规文本的解释，主要是基于目前的主流解读以及个人理解做出，并非判例结论——CRA Article 14 至今我没有看到任何司法判例。

---

## 背景：为什么现在谈罚则

我发现在CRA Article 14 报告义务适用之后，制造商表达最多的问题是同一个：**"CRA的报告义务 2026 年 9 月 11 日就适用了，那如果我现在超时了，到底罚不罚？会罚多少？"**

中文圈不少文章直接说"不报最高罚 1500 万欧元"——这个说法在严格的法律读法下站不住——但它指向的反方向"那现在就是不用管咯"也同样是错的。真实情况比这两者都复杂，我把它拆成五个事实。

主要观点是："罚则上限是欧盟给的尺子，但尺子怎么落地、谁来量、量完谁执行，是各国自己的法。CRA （部分义务）开始适用不等于各国都能马上开罚单。"

## Fact 1：罚款条款在睡觉，而且是"双重休眠"

CRA 有三个适用日期[^1]：

- **2026 年 6 月 11 日**：Chapter IV (Article 35-51)（合格评定机构的通报程序）适用；
- **2026 年 9 月 11 日**：Article 14（制造商的报告义务）适用；
- **2027 年 12 月 11 日**：其余全部条款开始适用——**包括第七章的 Article 64（罚则）**。

立法者把报告义务单独提前，理由是Recital（126）里写的：产品的安全要求规定需要给市场主体留足改造时间，但报告义务不必等[^2]。我个人的理解是，欧盟的态度可以归纳为：**产品可以慢慢改，但是安全问题必须尽早管控。**

而罚款要真正落地，需要两个条件：

1. **CRA Article 64 本身**，2027 年 12 月 11 日才适用；
2. **成员国的国内执行（或者叫“实施”）法**——以德国为例，其 CRA 执行法案（Durchführungsgesetzes zum Cyber Resilience Act[^3]）2026 年 10 月 15 日才在联邦议院通过[^4]，尚未正式颁布[^5][^6]，且其罚则条款同样定在 2027 年 12 月11日生效[^7]。

也就是说，从纯文本读法看，制造商在2026 年 9 月到 2027 年 12 月之间漏报，CRA的Article 64的1500 万欧元/2.5% 营业额的顶格罚款确实够不着。

需要补充的是：这目前是主流解释（包括德国 IT 法律界的专业分析[^8]）。但是我参考了德国律所的解读，他们提出也存在基于"有效性原则"的相反观点，认为CRA Article 64可以提前适用[^8]。但是目前没有任何判例[^8]——最终解释权在欧盟法院。

> **So what**：制造商如果问"现在不报会不会被罚"，标准答案是——"按主流解释，CRA自己的罚款框架 2027 年底才适用；但企业依然需要尽快动作，具体请看Fact 4。"


## Fact 2：小企业豁免是个"陷阱式豁免"

CRA Article 64(10)(a) 规定：对微型和小型企业[^10]，**免除因错过 24 小时预警时限而产生的行政罚款**[^9]。 

我个人认为，该豁免条款，从文本本身来看，既不免罚，也不免义务，它仅仅说的是——如果一个经济运营者——落在2003/361/EC定义的小型或微型企业范围内——如果未能在知悉被利用漏洞或严重安全事件后的24小时内及时上报，可以不对其进行行政罚款的处罚。
它免的只是对于符合要求的小微企业的24 小时报告时限那一档的**罚款**——报告义务本身、72 小时通知、终报，一样不少。把这个条款简化转述成"小企业免罚"或者“小企业义务豁免”都是不对的——免的是针对个别义务的单项罚款，不是义务。

这里还有一个很少被提及的"勘误改命"故事：2025 年 7 月的官方勘误（2025/90555）把 CRA Article 64(10) 的豁免范围从"第 3 至 9 款"改为"第 2 至 9 款"[^11]，而 CRA Article 14 恰好位于第 2 款。**如果立法者没改这一笔，小企业和开源管理者就享受不到这个豁免。** 当然开源管理者因为有限义务，所以被免除罚款负担，但这依然不代表义务本身的免除。

> **So what**：不要拿罚款豁免当不建流程的理由——豁免只影响"罚多少钱"，不影响"监管问起来你答不答得上"， 更不影响合规义务的履行要求。

## Fact 3：存量产品没有祖父条款

这是CRA Article 69整个过渡条款里让众多存量制造商头疼的一句话：CRA Article 69(2) 把 2027 年 12 月 11 日之前投放市场的产品从**其余要求**中豁免了[^12]，但 CRA Article 69(3) 紧接着把 **Article 14 单独捞了回来**。

所以出现了让很多存量制造商头疼的一点——本来以为已经履行完合规程序打标上市的产品，也需要开始针对组件和漏洞进行管理，并在后续的维护中履行上报义务。对于长生命周期产品的制造商来说，这是最棘手的一条：新产品线可以从头设计合规流程，存量产品的组件清单、漏洞处置责任链却往往是历史欠账。

> **So what**：SBOM 排查的范围，漏洞管理流程的设计，产品上市后监控等管控措施均不能只覆盖在售新品。在之前[php2shell 复盘稿](从php2shell后的72小时看制造商的CRA准备度.md)里"EOL 分支无官方补丁"的问题，在存量设备上会被放大——漏洞照出，报告义务照在，补丁没有。

## Fact 4：罚款睡着了，市场醒着
CRA Article 64(1) , (7), (8) 规定：罚谁、怎么罚、罚款决定和程序、主管机关指定，均属于成员国自己的自主裁量权范围。目前就我了解，各成员国在这一方面的推进节奏和罚款原则也都不太一样——对于出口欧盟的制造商来说，主要经营场所或授权代表所在成员国的不同也会为制造商的罚款风险带来不确定性。

窗口期内，企业面临的CRA风险可能不（仅）来源于监管机构，更主要的是来源于**客户、合同和交易对手**：

- **供应链传导**：受 NIS2 管辖的欧盟客户必须管理供应链安全，他们会把这个要求合同化地压给供应商——"证明你有可用的漏洞报告流程"已经开始出现在采购问卷里；
- **合同保证**：软件/供货合同里常见的"遵守适用法律"条款，从 2026 年 9 月 11 日起就自动包含CRA Article 14——**未履行报告义务的风险不仅在于CRA的罚则是否生效，还有合同上的违约**；
- **并购尽调**：缺位的合规报告流程在交易尽调里是压价项；
- **并行框架**：同一事件若同时构成 NIS2 事件或 GDPR 数据泄露，那些框架的罚则**当下即可采用**——CRA 罚不到，不代表别的框架罚不到。

德国律所 ITMR 对这一方面的概括很精辟：**压力来自客户，不来自 BSI**[^13]。

> **So what**：窗口期内"合规"的回报形式不一定是免于罚款，而是赢得问卷、保住合同、过得了尽调，从而占据市场主动权。

## Fact 5：窗口期的正确用法

综合前四条，窗口期不是"免责期"，而是"**建仓期**"——用没有罚款压力的十五个月，把报告能力跑通并流程化，从而内化成制造商的肌肉记忆：

1. **把报告链路搭出来**：触发判断（什么算"被主动利用"/怎么确认“知悉”/时间戳证据怎么留等等）→ 升级路径 → 24/72 小时时限控制 → 审批 → 对外沟通。这套组织流程，2027 年年底之后可以直接复用于CRA 附件 I 第二部分的漏洞处理义务；
2. **把证据留存做成默认动作**：SRP 平台不替制造商记录内部的关键时间点，制造商自己内部的时间戳笔记才是尽职证据（详见[上一篇](<9.2 分 ≠ 需要报告：CRA Article 14 报告义务触发门槛思考.md>)）；
3. **一个实操细节**：ENISA 目前建议制造商"有报告需求时再注册 SRP 账号"，以减轻 CSIRT 的审核压力[^14]——但这意味着账号注册会发生在一次正在进行的攻击的头几个小时里——**建议在流程演练时把注册步骤实测一遍**，知道要准备什么材料（指定代表选择、欧盟登录 EU-Login 等），尽量不要等到要提交报告了才第一次点开SRP的网页；
4. **留好历史记录**：2027 年底之后监管做市场监督时，2026–2027 年的履约历史就是现成的尽职档案。那时的问题不会是"你被罚过吗"，而是"**那一年里你一次都没报过——是真的没有被利用的漏洞，还是没发现？**"

## 结语

之前php2shell 的72小时复盘稿里，我写过一句话：CRA 合规不是报告动作，是持续能力。这篇从另一个方向得到了同一个结论：
**罚则的生效日期写在 2027 年，但能力的检验从 2026 年 9 月就已经开始了——而且第一次大考（php2shell）已经过去。**
窗口期会关上的。关上那天，历史记录开始算数。


**参考来源**

[^1]: CRA Article 71 (2) 
[^2]: CRA Recital (126)，作者简单转述。
[^3]: 我也看到写作“CRA-Durchführungsgesetz”的，此处采用德国BSI写法：[BSI - Presse - Bundestag stärkt Cybersicherheit: CRA-Durchführungsgesetz verabschiedet](https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2026/261020_CRA-Durchf%C3%BChrungsgesetz.html) 
[^4]: [Bundestag stimmt Gesetzentwurf zur Cybersicherheit zu - Deutscher Bundestag](https://www.bundestag.de/dokumente/textarchiv/2026/kw42-de-cyberresilienz-1224508)
[^5]: 目前没看到在《联邦法律公报》上颁布。==2026/11/17日19:32 搜索，显示403== https://www.recht.bund.de/
[^6]: [DIP - Gesetz zur Durchführung der Verordnung (EU) 2024/2847 über horizontale Cybersicherheitsanforderungen für Produkte mit digitalen Elementen (Cyberresilienz-Verordnung)](https://dip.bundestag.de/vorgang/gesetz-zur-durchf%C3%BChrung-der-verordnung-eu-2024-2847-%C3%BCber-horizontale-cybersicherheitsanforderungen/334566)
[^7]: [Deutscher Bundestag Drucksache 21/6134 Gesetzentwurf der Bundesregierung Entwurf eines Gesetzes zur Durchführung der Verordnung (EU) 2024/2847 über horizontale Cybersicherheitsanforderungen für Produkte mit digitalen Elementen (Cyberresilienz-Verordnung)](https://dserver.bundestag.de/btd/21/061/2106134.pdf) ==Artikle 4 Absatz 4==
[^8]: [CRA-Meldepflichten nach Art. 14 gelten seit 11.09.2026](https://itmr-legal.de/blog/cra-meldepflicht-art-14)
[^9]: CRA Article 64(10)(a)，经勘误 2025/90555 修订
[^10]: 企业所属类别的确定需要参考2003/361/EC, i.V.m CRA Recital(4)ff.
[^11]: [EUR-Lex - 32024R2847R(02) - EN - EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32024R2847R%2802%29&qid=1797839919356)
[^12]: 存量产品的认证有效性受限于其风险评估范围，不能直接推定已在欧盟上市的产品仅需履行CRA的附加报告义务。
[^13]: [CRA-Meldepflichten nach Art. 14 gelten seit 11.09.2026](https://itmr-legal.de/blog/cra-meldepflicht-art-14)
[^14]: [Frequently Asked Questions | ENISA](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/frequently-asked-questions) Nr.9 
