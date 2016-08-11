Welcome to the libook wiki!
注 * 为必填
http://www.libooc.com/libooc/search/default   
默认搜索
参数  *search  
      *page
      *pagesize

接口例子
http://www.libooc.com/libooc/search/default?search=jams&page=1&pagesize=2

{"indexs":[{"author":"Dave Celentano","e_id":"239430","title":"Modal Jams and Theory"}],
"maxIndexs":13,"nextPageUrl":"search/default?search=jams&page=2&pagesize=21","page":"1",
"pagesize":"2","prviousPageUrl":"search/default?search=jams&page=0&pagesize=21"}

indexs 为当前检索到的最合适的数据在当前page pagesize下的数据集合
	indexs 内为index条目
             index条目中
			author 为作者
			title为标题
			e_id为唯一标识字段key

maxIndex 为当能够检索到的最多的数据量（只受search影响）
nextPageUrl 为下一页地址需加上接口连接头www.libooc.com/libooc
prviousPageUrl  为上一页其他同上  注意page一定为大于0 的数  


http://www.libooc.com/libooc/ebook/detail
查看指定ebid的书籍详细信息

参数为 *ebid

接口用例
http://www.libooc.com/libooc/ebook/detail?ebid=6
{"delegato":{"author":"Leslie C. Grammer, Paul A. Greenberger","edition":"Sixth","extension":"pdf",
"imgurl":"http://gen.lib.rus.ec/covers/0/c086e2244ad712fe683c37c0e677b79b-d.jpg",
"language":"English","mD5":"C086E2244AD712FE683C37C0E677B79B",
"page":"509","publisher":"Lippincott Williams & Wilkins",
"size":"12.702448844909668m","title":"Patterson's Allergic Diseases","topic":"B_Biology/","volume":"","year":"2002"}}

delegato 为json名无意义  它所包含的数据才拥有意义
        
          主要讲解几个可能会有误解的字段
	edition : 发行的版本号
	publisher:为发行书商
	volume:为系列
	topic:为类目（可能会有子类目例如  aaa/bbb意义为aaa大类目下的bbb子类目 目前最多为2层）
	size:为书的大小以m为单位
	extension:为书的格式



