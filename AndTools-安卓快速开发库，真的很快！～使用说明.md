# 说明： AndTools快速开发框架使用说明

 * 作者： 张武
 * 日期： 2017/6/5.
 * email: jeff_zw@qq.com

##   框架包含组件及工具类（持续增加中...）
### 组件
* 图片轮播组件 BannerCircleView
* 通用标题栏组件 TitleView
* 类似头条 可滚动的标题选择栏 TabStrip
* 不可滚动的GridView NoScrollGridView
* 横向滚动的ListView HorizontalListView
### 工具类
* 位图工具类 BitmapUtils
* 网络检测工具类 NetCheckUtils
* 字符串工具类 StringUtils
* UI工具类 UIUtils

##          优点：
* 最后一张图片到第一张图片过渡自然
* 每一张图片都会显示指定延迟时间，不会因为人为滑动导致的跳页和时间错乱
* 通过ImageViewLoader加载图片可实现图片缓存，不会出现过多图片造成oor
* 通过传入url的数量动态决定轮播图的数量
 