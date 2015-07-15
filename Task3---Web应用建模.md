# 一、目的
1.降低Web应用开发的风险
2.保证Web应用的质量
3.提供详细的规格说明用以指导具体的实现和编码过程。
4.给出可读的系统结构和功能描述。
5.对系统进行可视化。
# 二、建模方法
将Web应用模型分为领域模型、导航模型和展示模型，经过概念建模、逻辑建模、物理建模和实现四个过程完成Web应用开发。
1.领域模型：描述Web应用中领域对象及其关系，是导航模型的基础。
2.导航模型：描述Web应用的导航特性，衔接领域模型和展示模型。
3.展示模型：描述Web页面展示形式，是导航对象和导航行为的最终体现。
# 三、建模工具
 MagicUWE（UML_based Web Engineering）

#四、功能需求建模
（一）UML用例图对全局功能建模
![用例图](https://cloud.githubusercontent.com/assets/12514873/8646826/91846ea4-2985-11e5-9131-48c2b7b1d958.png)
（二）通过UML activity对部分负责业务逻辑的用例进行精化

![Modify goods information](http://img-storage.qiniudn.com/15-7-15/7339362.jpg)

![register](http://img-storage.qiniudn.com/15-7-15/68962642.jpg)

![make comments](http://img-storage.qiniudn.com/15-7-15/42682357.jpg)

![maintain database](http://img-storage.qiniudn.com/15-7-15/98644881.jpg)

![maintain webpages](http://img-storage.qiniudn.com/15-7-15/4051756.jpg)

#五、内容建模
##1.静态建模------类图
![类图](http://img-storage.qiniudn.com/15-7-13/18475998.jpg)
##2.动态建模------状态图
![状态图](http://img-storage.qiniudn.com/15-7-13/30572224.jpg)
#七、展示建模
对Web页面的结构和行为进行建模，显示Web页面的层次组织，包含展示元素。
1.静态展示模型
通过建模页面中的通用元素产生一致的展示概念，并且展示每个页面的组成以及其中包含的字段、文本、图片、表单等内容。

网站首页
![网站首页](http://img-storage.qiniudn.com/15-7-13/56125978.jpg)

注册店铺
![注册店铺](http://img-storage.qiniudn.com/15-7-13/4892053.jpg)

物品展示
![物品展示](http://img-storage.qiniudn.com/15-7-13/95261837.jpg)

商品详尽信息页面
![商品详尽信息页面](http://img-storage.qiniudn.com/15-7-13/66598637.jpg)

##2.动态建模------序列图（选取部分活动为例）
###2.1 注册店铺
![注册店铺序列图](http://img-storage.qiniudn.com/15-7-13/65997092.jpg)
###2.2 获取订单信息
![获取订单信息序列图](http://img-storage.qiniudn.com/15-7-13/24247526.jpg)
###2.3 处理订单
![处理订单序列图](http://img-storage.qiniudn.com/15-7-13/51687320.jpg)
###2.4 管理商品信息
![管理商品信息序列图](http://img-storage.qiniudn.com/15-7-13/51687320.jpg)
#八、适应性建模
根据用户上下文特性，给用户提供合适的展示
##1.静态建模------不同上下文不同模型
![静态建模](https://cloud.githubusercontent.com/assets/12514899/8648700/572d6980-2995-11e5-8dfe-4ea5f9589753.png)
##2.动态建模------一个模型加适应性规则
例如可以根据顾客的交易历史来为其推荐店铺。
 ![动态建模]( https://cloud.githubusercontent.com/assets/12514899/8648678/20e11b6a-2995-11e5-905d-a735844d0c25.png)


#九、总结
本文通过UWE综合建模工具，给出了本系统在层、方面、阶段和适应性4个方面的简化的、
易于理解的模型，描述了系统的主要功能和可视化的组织结构，符合模型驱动开发策略，进一步地指导了下一步的系统开发。