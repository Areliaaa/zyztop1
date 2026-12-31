/* 禹你同行 · 网宣年度总结 —— 数据层
 * 题库、人格数据、计分逻辑独立文件（Vue3 CDN 方案，无构建工具）
 * 所有题目/答案/素材严格取自《张泽禹2026网宣年终总结.wps》
 */

var DIMENSIONS = [
  { key: 'X', name: '小小禹', full: '纯真好奇', desc: '对世界永远睁大眼睛的少年感', color: '#57C08A' },
  { key: 'J', name: '米兰禹', full: '时尚态度', desc: '把舞台走成秀场的主角', color: '#2E8B5B' },
  { key: 'D', name: '攀岩禹', full: '向上生长', desc: '永不言弃、向上攀登的少年', color: '#1A1A1A' },
  { key: 'N', name: '想你禹', full: '情感共鸣', desc: '把心意唱进每个人耳朵里', color: '#8B8B8B' }
];

/* 人格：4 种，第三个字为禹，2 个意象有张力，3 字，照片作标识 */
var PERSONALITIES = [
  {
    code: 'XXXX', key: 'X', name: '小小禹', emoji: './avatars/xiaoxiao.jpg',
    tag: '纯真好奇 · 少年感',
    quote: '你是不是听不懂好赖话',
    scoreLabel: '少年指数',
    intro: [
      '你像刚睁开眼的清晨，对一切都保持好奇。挥着手和世界打招呼的样子，就是最珍贵的少年感。',
      '你记得每一次直播里的睡衣小狗，记得「地库小子」的由来，记得那些细碎又闪光的瞬间。这份认真，让你和这一年靠得更近。',
      '保持这份好奇吧——它让你总能在 ordinary 的日子里，发现不 ordinary 的光。'
    ],
    dims: { X: 92, J: 68, D: 60, N: 74 }
  },
  {
    code: 'MMMM', key: 'J', name: '米兰禹', emoji: './avatars/jita.jpg',
    tag: '时尚态度 · 主角',
    quote: '哥们不吃甜食',
    scoreLabel: '才华指数',
    intro: [
      '你天生属于聚光灯。从米兰时装周到每一次登场，你把每一步都走成自己的秀场。',
      '唯一登上 X 官方词条 3 条热门，双平台活粉量位列第一——你的光芒，藏都藏不住。',
      '你的态度不是刻意的高冷，而是认真对待每一次亮相的从容。继续走下去，世界都会看你。'
    ],
    dims: { X: 64, J: 95, D: 82, N: 70 }
  },
  {
    code: 'PPPP', key: 'D', name: '攀岩禹', emoji: './avatars/diku.jpg',
    tag: '向上生长 · 攀登者',
    quote: '一山不容二虎，那二山呢？二三得六。',
    scoreLabel: '舞台指数',
    intro: [
      '你一直在向上攀登。岩壁、峭壁、人生的每一道陡坡，都挡不住你往上走的脚步。',
      '攀岩 16 秒冲上热榜，「半裸野攀」登上文娱 TOP3——你用行动证明：困难，是用来翻越的。',
      '你的韧劲是会传染的。看着向上的你，所有人都有了继续攀登的勇气。'
    ],
    dims: { X: 58, J: 80, D: 96, N: 76 }
  },
  {
    code: 'NNNN', key: 'N', name: '想你禹', emoji: './avatars/xiangni.jpg',
    tag: '情感共鸣 · 治愈系',
    quote: '还有谁要哭',
    scoreLabel: '共情指数',
    intro: [
      '你听懂了那些没说出口的话。你的歌声有一种能力，把思念、感谢、道歉都轻轻放进旋律里，送到每个人心上。',
      '《想你的夜》被原唱认证，笨小孩的道歉信让全场落泪——你最动人的时刻，恰恰是你最真诚的时刻。',
      '你让喜欢变成了一件有回声的事。这份共鸣，是所有热爱里最温柔的那一部分。'
    ],
    dims: { X: 72, J: 78, D: 66, N: 94 }
  }
];

/* 题库：12 道，全部来自文档原题；每题选项映射到 4 个维度之一
 * ans 为文档中正确答案的索引；map 为每个选项对应的维度 key
 */
var QUESTION_BANK = [
  { q: '直播里出现的睡衣小狗，是什么时候出现的？',
    opts: ['一周年直播', '5O', '出道500天直播'], ans: 2,
    map: ['N', 'X', 'D'], dim: 'N', tag: '直播', photo: './assets/photos/q1.jpg' },
  { q: '1.22《两三句》发布，泽禹因此获得的称号是？',
    opts: ['地库小子', '摇滚主理人', '地库战神'], ans: 0,
    map: ['D', 'J', 'X'], dim: 'D', tag: '称号' },
  { q: '《背水一战》八小时直播，宝老师宣布了什么事儿？',
    opts: ['宝老师收到领导的课表安排', '宝老师的晚饭菜单', '宝老师的攀岩日记'], ans: 0,
    map: ['X', 'N', 'D'], dim: 'X', tag: '直播' },
  { q: '下面这个妆造出自哪次演出或视频？',
    opts: ['荣耀之战', '重', '万有引力'], ans: 0,
    map: ['D', 'J', 'N'], dim: 'D', tag: '妆造', photo: './assets/photos/photo_5.jpg' },
  { q: '张泽禹回家第一条微博，给我们分享了谁？',
    opts: ['老蔫', '复制', '粘贴'], ans: 0,
    map: ['X', 'N', 'J'], dim: 'X', tag: '宠物' },
  { q: '「一山不容二虎，那二山呢？」下一句是？',
    opts: ['二三得六', '二山不容四虎', '一山不容二虎'], ans: 0,
    map: ['X', 'D', 'N'], dim: 'X', tag: '梗王' },
  { q: '3月16日发生了一件大事，是什么？',
    opts: ['黑发回归', '绿发亮相', '红发舞台'], ans: 0,
    map: ['J', 'D', 'N'], dim: 'J', tag: '发色' },
  { q: '「管他外面是洪水滔天，我只关心锅里七分熟的泡面」下一句是？',
    opts: ['略略略略略', '咯咯咯咯咯', '张泽禹C位'], ans: 2,
    map: ['X', 'N', 'D'], dim: 'X', tag: '接梗' },
  { q: '7.8 空降无畏契约直播，张泽禹打瓦的 ID 是？',
    opts: ['先瞄准再马枪', '拿下五杀', '超强脑力上线'], ans: 0,
    map: ['D', 'J', 'X'], dim: 'D', tag: '游戏' },
  { q: '2026 TF家族运动会上，张泽禹获得了什么奖项？',
    opts: ['登高望远奖', '攀岩16秒', '完全楼内太阳'], ans: 0,
    map: ['D', 'J', 'N'], dim: 'D', tag: '运动会' },
  { q: '「梦寐以求」演唱会上，泽禹展示了新学的乐器是？',
    opts: ['唢呐', '吉他', '清唱'], ans: 0,
    map: ['J', 'J', 'N'], dim: 'J', tag: '乐器', photo: './assets/photos/q11.jpg' },
  { q: '在《重》演唱会上，泽禹演唱的原创歌曲是？',
    opts: ['《我》', '《你》', '《他》'], ans: 0,
    map: ['J', 'N', 'D'], dim: 'J', tag: '原创' },
  { q: '泽禹19岁生日企划的主题是什么？',
    opts: ['雪的背面是春天', '人类研究发现', '孩子气'], ans: 0,
    map: ['X', 'N', 'D'], dim: 'X', tag: '生日企划', photo: './assets/photos/q_birthday_theme.jpg' },
  { q: '泽禹19岁生日纪录片里有一个特别的舞台合作嘉宾是谁？',
    opts: ['泽禹妈妈', '泽禹爸爸', '张朗'], ans: 1,
    map: ['N', 'X', 'D'], dim: 'N', tag: '生日纪录片' }
];

/* 题目与时间线事件的对应（索引对应 QUESTION_BANK，值为 timeline 索引）
 * 用于在年度总结中按时间线交错展示：一条成就 → 相关测试题 */
var QUESTION_TL_MAP = [3, 2, 4, 5, 8, 15, 9, 15, 18, 18, 16, 16, 12, 12];

/* 年度总结一览：严格取自文档（数据 + 每月大事件） */
var YEAR_SUMMARY = {
  stats: [
    { n: '150+', t: '微博热搜' },
    { n: '40+', t: '小红书热点' },
    { n: '25+', t: '快手热点' },
    { n: '35', t: '抖音热点' }
  ],
  timeline: [
    { date: '2026', title: '年度战报', kind: 'report',
      lead: '2026 年我们取得了很多漂亮的成绩，接下来跟着小宣一起来回顾一下吧！',
      report: [
        { n: '150+', t: '微博热搜' }, { n: '40+', t: '小红书热点' },
        { n: '25+', t: '快手热点' }, { n: '35+', t: '抖音热点' },
        { n: '15+', t: 'B站百万播放' }, { n: '10+', t: 'B站热门' }
      ] },
    { date: '1月', title: '新年开篇', lead: '在新年的开篇，我们收到了两个好消息和一串漂亮的成绩～', text: '', part: 'title' },
    { date: '', title: '', lead: '', text: 'QQ音乐2025年度巅峰热议单曲《Newboy+Lose control》。', part: 'body' },
    { date: '1月', title: '', lead: '', headLines: ['微博：', '抖音:'],
      text: '微博：\n总榜：#张泽禹唱两三句 TOP38\n文娱榜：#张泽禹唱两三句 TOP7\n抖音:\n视频总点赞145w\n抖音热榜TOP14 娱乐榜TOP2 在榜近36h' },
    { date: '1月', title: '最具话题', text: '#2025年度最具话题人物盘点TOP2\n#张泽禹2025最具话题人物第二 微博文娱TOP30', lead: '' },
    { date: '1月', title: '单人清唱', text: '微博总榜：\n#张泽禹课表 TOP17\n#张泽禹直播粉丝点歌清唱 TOP27\n文娱榜：\n#张泽禹直播粉丝点歌清唱 TOP10\n#张泽禹课表 TOP8', lead: '', headLines: ['微博总榜：', '文娱榜：'] },
    { date: '1–2月', title: '荣耀之战', text: '微博：\n文娱榜：#张泽禹心似狂潮声压 TOP20\n张泽禹爱丫爱丫弹唱 TOP45', lead: '一月末的荣耀之战，舞台一个比一个炸。', headLines: ['微博：'] },
    { date: '2月', title: '抖音手势舞翻跳 (2.2&2.4)', text: '#张泽禹今天是吉他宝\n抖音热榜TOP23 娱乐榜TOP6\n快手文娱榜\n#张泽禹萌商在我之上\n抖音热榜TOP37 娱乐榜TOP10\n#张泽禹米糕摇\n快手文娱榜TOP11', lead: '' },
    { date: '2月', title: '东北博主上线', text: '云游哈尔滨、东北大盒饭、大雪人、豆包糖三角。', lead: '2月11日，张泽禹又带我们云游哈尔滨，吃上了东北大盒饭！' },
    { date: '2月', title: '米兰时装周', text: '-唯一登上 X 官方词条 3 条热门\n-2 条单人大名词条在品牌及团体相关话题讨论中跻身 Top 4\n-Instagram 唯一与品牌关联词条发帖量突破万\n-X 与 Instagram 双平台活粉量均位列第一\n微博:#张泽禹的手镯 TOP40', lead: '二月还没结束，时装周的好消息就先来了。' },
    { date: '3月', title: '黑发回归', text: '3.16 黑发回归，文娱 TOP8。', lead: '' },
    { date: '3月', title: '浪漫主义演唱会', text: '#场馆外好多张泽禹粉丝 微博热榜', lead: '比演唱会先来的是我们宝丝的战绩!' },
    { date: '3月', title: 'beautiful things', headLines: ['快手', '微博', '抖音', 'B站'],
      text: '快手\n#张泽禹摇滚主理人 文娱榜TOP2\n抖音上升热点\n#张泽禹神的孩子在唱歌\n#张泽禹绿发幻视小精灵\n微博\n#张泽禹绿发 文娱TOP6\n#张泽禹solo被原唱认证 文娱top20\n抖音\n万赞视频150+ 20w一条10w5条 5w14条\nB站\nB站百万直拍beautiful things\nB站音乐区热门61beautiful things\nB站舞蹈区热门47 worth it\nB站音乐区热门4 beautiful things（day2）', lead: '' },
    { date: '4月', title: '19岁生日', lead: '我们迎来了泽禹的19岁生日', headLines: ['微博', '快手', '抖音'],
      text: '微博\n#张泽禹19岁生贺照 文娱TOP30\n#张泽禹直播 文娱TOP10 主榜\n#张泽禹 一款肯为你花3小时拼豆的爱豆 主榜\n#张泽禹生日营业 文娱TOP13\n快手\n#张泽禹19岁生日快乐\n#张泽禹再唱迷宫 文娱TOP\n#就这个张泽禹随舞爽\n#张泽禹我愿意一直唱歌给你们听 娱乐榜TOP30\n#张泽禹可以用声母唱歌 娱乐榜TOP8\n#张泽禹唱歌是不是吃了cd 娱乐榜TOP19\n#张泽禹东北话味儿太正了\n#张泽禹直播 热榜TOP7 娱乐榜TOP4\n抖音\n#张泽禹生日快乐 娱乐榜TOP20\n#张泽禹每次流泪都是因为粉丝的爱' },
    { date: '5月', title: '歌手举荐榜第一', text: '博文阅读量 550w、互动量 10w，互动量包揽前3。', lead: '五月，他的声音被更多人听见，也拿到了第一。' },
    { date: '6月', title: '略略略略略', text: '6.20「略略略略略」发布，#张泽禹少年音 文娱 TOP20。', lead: '张泽禹大主唱惊艳全场，略略略略略展现扎实唱功。', crop: true },
    { date: '7月', title: '梦寐以求', lead: '七月的舞台，他又给我们准备了新惊喜。',
      headLines: ['微博', '小红书', '抖音', '快手热榜', '快手文娱榜', 'B站百万直拍'],
      text: '微博\n#张泽禹道歉 主榜TOP4\n#张泽禹唇环 主榜TOP18\n#张泽禹想你的夜高音 主榜TOP8\n#张泽禹唢呐一响头皮发麻 主榜TOP15\n#申请查看张泽禹和豆包的聊天记录 主榜TOP36\n#张泽禹带皇冠 主榜TOP42\n#张泽禹我们不是一个人在战斗 文娱TOP48\n#张泽禹绿海 文娱TOP7\n#张泽禹想你的夜被茜拉认证 主榜TOP43\n#张泽禹笨小孩的道歉信副歌\n（张泽禹张极对唱春泥 49）\n（朱志鑫张泽禹给黄誉博比心 39）\n小红书\n张泽禹唱想你的夜\n张泽禹想你的夜舞台\n张泽禹音乐治愈力\n张泽禹带皇冠唱歌\n抖音\n张泽禹想你的夜高音好绝\n张泽禹个人solo吹唢呐夯爆了\n快手热榜\n张泽禹想你的夜怒音\n张泽禹粉丝场外灯牌应援\n张泽禹唢呐\n快手文娱榜\n张泽禹唢呐\n张泽禹象人\n张泽禹粉丝场外灯牌应援\n张泽禹想你的夜怒音\nB站百万直拍\n象人\n想你的夜\n竞速游戏\n春泥\nB站音乐区热门58 象人\n音乐区热门 58 想你的夜\n音乐区热门46 想你的夜（day2）' },
    { date: '8月', title: '《重》演唱会', text: '', lead: '这个夏天，「重」演唱会把我们紧紧连在了一起。' },
    { date: '8月', title: '', lead: '', headLines: ['抖音热点', '快手热点', '小红书热点', '微博热搜', 'B站百万直拍'],
      text: '抖音热点\n张泽禹连震高音太绝了\n快手热点\n张泽禹借过一下\n张泽禹WhatayaWantfromMe\n小红书热点\n张泽禹唱不完美小孩\n张泽禹翻唱歌曲开口跪\n张泽禹绿发造型亮相\n张泽禹带皇冠唱歌\n张泽禹户外演唱会C位唱跳\n张泽禹演唱会抹泥巴耍帅穿帮\n张泽禹演唱会舞台直拍\n张泽禹飙高音\n把张泽禹抬上音综\n张泽禹对我饭撒了\n张泽禹舞台动情落泪\n张泽禹太争气了\n张泽禹红发舞台直拍\n张泽禹演唱会厕所攻略\n张泽禹跳舞露腹肌\n微博热搜\n#张泽禹徐州演唱会人气 文娱Top23\n#张泽禹绿海 文娱Top20\n#张泽禹连震高音 总榜19 文娱Top14\n#张泽禹舞台总数最少 文娱Top23\n#张泽禹Aaaaa爱你的小宝 文娱Top39\n#张泽禹青苹果发带 总榜Top42 文娱Top30\n#张泽禹原唱solo我 总榜Top40 文娱Top30\n#张泽禹漂亮成这样 文娱Top20\n#张泽禹只拍到牙齿 总榜Top19 文娱Top20\n#张泽禹哭了 总榜Top10 文娱Top7\n#张泽禹红发 文娱Top48\nB站百万直拍\nwhataya want from me\n我&借过一下\nGirls\nB站音乐区热门45 whataya want from me\nB站音乐区热门15 我+借过一下' },
    { date: '8月', title: '一路向海', text: '综艺感名场面获前辈认可。', lead: '一路向海的少年，贡献了太多精彩的名场面，连前辈都忍不住夸。' },
    { date: '8月', title: '', lead: '', headLines: ['微博', '快手热榜', '小红书热点'],
      text: '微博\n#张泽禹一路向海剪辑争议 文娱Top23 主榜Top35\n#张泽禹视力能不能分我一半 文娱Top22\n#张泽禹诸葛亮特效 文娱Top35\n快手热榜\n张泽禹超强脑力上线\n张泽禹摆盘完全米其林级别\n张泽禹强者计算时刻\n小红书热点\n张泽禹徒步物资竟是娃娃和枕头\n张泽禹也逃不掉甜咸之争\n张泽禹策略型选手\n张泽禹你比划我猜连对8题\n陆虎得知张泽禹07年破防了\n张泽禹骑骆驼\n张泽禹哥们爱吃甜食\n张泽禹吐槽这届学生太难带\n张泽禹婴儿般的胆量\n张泽禹主持节目这一块\n张泽禹弱小无助但好笑\n张泽禹离了你谁逗我笑\n张泽禹想吃正宗过桥米线\n张泽禹按摩挑战疼到脸通红\n泽禹刚睡醒炸毛太可爱\n张泽禹小台湾腔太萌了\n张泽禹的嘴又开始发力\n告诉你了别惹张泽禹\n张泽禹超强预判能力' },
    { date: '9月', title: '', lead: '', text: '#张泽禹放假plog 主榜TOP41' },
    { date: '9月', title: '', lead: '', text: '张泽禹日常plog 主榜TOP18' },
    { date: '10月', title: '', lead: '', text: '10.12\n主榜\n张泽禹粉丝要爱张泽禹一辈子了 TOP44\n张泽禹拍了5只恐龙 TOP20\n张泽禹穿xlg队服 TOP39\n张泽禹给每张图都配了碎碎念 TOP38\n张泽禹攀岩已经厉害到这种程度了吗 TOP10\n张泽禹假期plog放送 TOP42' },
    { date: '10月', title: '', lead: '', text: '10.19\n张泽禹假期plog放送2.0 主榜TOP39' },
    { date: '10月', title: '', lead: '', text: '10.31\n张泽禹看到甜食的表情 文娱TOP13\n张泽禹漂流把嗓子都喊哑了 文娱TOP14\n张泽禹粉丝这次真吃国宴了 文娱TOP12' },
    { date: '11月', title: '出道800天', text: '11.7 出道800天。\n张泽禹这个导入听了不烧心 主榜45', lead: '一转眼，800天了。这一路，谢谢有你。' },
    { date: '11月', title: '张泽禹太大方了', text: '文娱榜\n张泽禹半裸野攀 3\n张泽禹太大方了 28\n张泽禹害羞但照做 29\n张泽禹正面vs背面 39\n张泽禹妈粉变质中 41\n对张泽禹的腰细有实感 47', lead: '' }
  ],
  /* 与 timeline 一一对应：空串表示该页不配图 */
  photos: [
    '', './assets/photos/newyear_offwhite.jpg', './assets/photos/photo_1.jpg', './assets/photos/photo_data.jpg',
    './assets/photos/photo_2.jpg', './assets/photos/single_sing.jpg', './assets/photos/rongyao.jpg',
    './assets/photos/guitar_dance.jpg', './assets/photos/photo_4.jpg', './assets/photos/milan_coat.jpg',
    './assets/photos/blackhair.jpg', './assets/photos/romantic_fans.jpg', './assets/photos/beautiful_things.jpg',
    './assets/photos/photo_7.jpg', './assets/photos/photo_8.jpg', './assets/photos/lue.jpg',
    './assets/photos/mengmei.jpg', './assets/photos/chong_concert.jpg', '', './assets/photos/yiluxianghai.jpg',
    '', './assets/photos/plog_holiday.jpg', './assets/photos/plog_daily.jpg',
    './assets/photos/plog_1012.jpg', './assets/photos/plog_1019.jpg', './assets/photos/plog_1031.jpg',
    './assets/photos/person3.jpg', './assets/photos/zhang_generous.jpg'
  ]
};

/* 计分：统计每题所选选项映射到的维度，取最高维度为结果 */
function calculateResult(answers) {
  var score = { X: 0, J: 0, D: 0, N: 0 };
  for (var i = 0; i < answers.length; i++) {
    var q = QUESTION_BANK[i];
    var pick = answers[i];
    var dim = q.map[pick];
    if (dim) score[dim] += 1;
  }
  var best = 'X', bestN = -1;
  for (var k in score) {
    if (score[k] > bestN) { bestN = score[k]; best = k; }
  }
  var person = null;
  for (var p = 0; p < PERSONALITIES.length; p++) {
    if (PERSONALITIES[p].key === best) { person = PERSONALITIES[p]; break; }
  }
  var total = answers.length || 1;
  var index = Math.round(60 + (bestN / total) * 36);
  return { key: best, person: person, score: score, index: index };
}

/* 最佳拍档：按维度互补（非同维度）取前 3 */
function bestMatches(key) {
  return PERSONALITIES.filter(function(p) { return p.key !== key; }).slice(0, 3);
}

/* 质量评分卡：4 维度均对应文档时间段 → 理论覆盖率 100% */
var QUALITY = {
  theory: 100,
  validity: 100,
  theoryName: '宝老师说的',
  reference: '宝老师说的'
};


