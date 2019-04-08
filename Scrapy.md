## Spider
### 创建工程
```
cd project_name（进入项目目录）

scrapy genspider 应用名称 爬取网页的起始url （例如：scrapy genspider xxx www.xxx.com）
```
### 执行顺序
spiders的yield将request发送给engine

engine不做任何处理发送给scheduler(url调度器)

scheduler生成request交给engine

engine拿到request，通过middleware进行过滤发送给donwnloader

downloader在网上获取到response数据后，经过middleware进行过滤发送给engine
 
engine获取到response数据后，返回给spiders,spiders的parse方法对获取到的response数据进行处理，解析出items或者requests

将解析出来的items或者requests发送给engine

engine获取到items或者requests，将items发送给item pipelines，将requests发送给scheduler

extract转码并提取内容返回值为列表

### Item Pipeline
作用
* 清理HTML数据
* 验证爬取的数据（检验item包含某些字段）
* 查重（并丢弃）
* 将爬取结果保存到数据库中

**核心方法**
```
open_spider(spider)

close_spider(spider)

from_crawler(cls,crawler)

process_item(item,spider)
```




## CrawlSpider
```
创建Scrapy工程  
scrapy startproject <工程名称>
创建爬虫文件
scrapy genspider -t crawl spider <爬虫名称> www.xxx.com
```

```
class ChoutidemoSpider(CrawlSpider):
    name = 'choutiDemo'
    # allowed_domains = ['www.chouti.com']

    # 起始url
    start_urls = ['http://www.chouti.com/']

    # 提取动作，可包含多个Rule
    rules = (
             # 链接提取器，提取response中符合规则的链接
        Rule(LinkExtractor(allow=r'Items/'), callback='parse_item', follow=True),
    )

    def parse_item(self, response):
        i = {}
        #i['domain_id'] = response.xpath('//input[@id="sid"]/@value').extract()
        #i['name'] = response.xpath('//div[@id="name"]').extract()
        #i['description'] = response.xpath('//div[@id="description"]').extract()
        return i
```
CrawlSpider整体爬取流程
1. 爬虫文件首先根据起始url，获取该url的网页内容  
2. 链接提取器会根据指定提取规则将步骤a中网页内容中的链接进行提取
3. 规则解析器会根据指定解析规则将链接提取器中提取到的链接中的网页内容根据指定的规则进行解析
4. 将解析数据封装到item中，然后提交给管道进行持久化存储