# 黄油堡 · 午餐高峰

一个独立运行的汉堡店经营小游戏，打开 `index.html` 即可游玩，不需要安装依赖或启动服务。

## 玩法

1. 每天经营一班 5 分钟午餐高峰（游戏时钟 11:30–14:00），订单会持续到来。
2. 选择等候订单，按配方顺序点选配料；库存会实际减少，误放后清空也不会退回原料。
3. 按时出餐收取营业收入和小费；顾客超时离开会拉低评分与连击。
4. 用 ¥35 采购一箱补充库存；达到 ¥90 可升级煎台，后续顾客耐心增加。
5. 资金、库存、服务累计和升级会保存在当前浏览器，跨天继续经营。

- 启动资金 ¥80；旧版无版本号存档迁移到新存档格式时，用 ¥80 初始资金避免历史零余额锁死。
- 顾客耐心时间为 90 秒，升级后 110 秒；页头显示营业时间推进和进度条。
- 资金余额与当日营业额分开显示，手机窄屏下页头缩小时钟条避免横向溢出。

- 营业场景加入 Joke Bear 主理形象、Pug 与 Mogura Croquette 朋友角色，并让角色作为可见顾客轮流下单。

- 顾客切换订单会保留各自制作进度；刷新/重开页面可续上当班剩余时间、订单和手上配料。
- 汉堡预览按实际上下层方向竖向堆叠；清空按钮明确提示已消耗配料不退回。

## 本地 Joke Bear 素材

按项目本地素材目录接入了透明 PNG 贴图：

- 源目录：[M-projects/CC/小红书/jokebear-ref](../../CC/小红书/jokebear-ref)
- 主理熊来源：`line-stickers/custom16024/253818607.png`，提取其中不含文字的熊形象为 `assets/jokebear-local.png`。
- 后厨装饰来源：`bears/custom16024/253818624.png`，裁切为 `assets/jokebear-nap.png`。
- 旧版官方商品照仍保留在 `assets/joke-bear-original.jpg`、`assets/pug-original.jpg`、`assets/mogura-original.jpg` 作为对照；当前游戏主理熊与 Joke Bear 顾客头像改用本地贴图。

## Joke Bear 与朋友主题

餐厅主理熊及来访顾客使用从 **Nagano Characters 官方商店**取得的常规款商品照片裁切：Joke Bear、Pug、Mogura Croquette。来源产品页：[Joke Bear](https://nagano-market.jp/en/products/4571609406938)、[Pug](https://nagano-market.jp/en/products/4582662915008)、[Mogura Croquette](https://nagano-market.jp/en/products/4582662942820)；角色分类见 [官方角色分类](https://nagano-market.jp/en/collections)。

- 顾客头像统一为官方商店的常规版商品照片，不使用粉色特别版。
- 原图来源为 Nagano Characters 商品照（©nagano ©Gray Parka Service），本地裁切仅供原型展示，不构成授权；公开发布、商用或二次分发前仍须取得版权方许可。

## 素材与费用记录

- 来源：[汉堡包_64×64 条目](https://www.aigei.com/item/han_bao_bao_349.html)，作品编号 A153978471，供稿者页面名为 `Null_mutation`，位于“像素风平面元素游戏背景素材”专辑。
- 通过 OpenCLI 选择 PNG 原图下载：256×256、4,918 字节。原下载文件：`汉堡包_64×64_爱给网_aigei_com.png`；项目副本：`assets/burger-64.png`。
- SHA-256：`693773e4c1b6831a2cdee5022ea4b6230ac47deb1816f4c82cda5788ecd79f9d`。
- 爱给网铜币明细确认本次从“免费铜币”扣 8 枚，余额从 42 降至 34；未购买 VIP 或现金授权。
- 条目页列出普通原图下载，没有在本轮读到该条目的明确商用许可文本。此图已用于本地游戏原型；对外发布或商业使用前，应先向爱给网确认该条目的许可范围。

其他游戏图形由本项目 CSS 与 emoji 绘制；Joke Bear 与朋友使用上述官方商品原图裁切，没有从搜索结果搬运其他粉丝图或表情包。
