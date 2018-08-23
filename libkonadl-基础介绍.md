以下是 libkonadl 简单使用介绍。

```
from libkonadl import konadl  # 导入konadl库

""" 爬虫示例

最基本地从 konachan.com 下载图片。
"""
kona = konadl()  # 创建爬虫对象

# 设置存储位置
# 注意在尾部有一个 “/”
kona.storage = '/tmp/konachan/'
if not os.path.isdir(kona.storage):  # 如果目标路径不存在则退出
    print('Error: storage directory not found')
    exit(1)

# 如果您想从 yande.re 下载图片则设置此项为 True
kona.yandere = False

# 根据评级下载图片
kona.safe = True            # 包含 Safe 评级别图片
kona.questionable = False   # 包含 Questionable 评级别图片
kona.explicit = False       # 包含 Explicit 评级别图片

# 设置页面爬虫和下载器线程数量
kona.post_crawler_threads_amount = 10
kona.downloader_threads_amount = 20
kona.pages = 3  # 爬前三页
if os.path.isfile(kona.progress_file):
    print('Loading downloading progress')
    kona.load_progress = True

# 执行
kona.crawl()
print('\nMain thread exited without errors')
print('Time taken: {} seconds'.format(round((time.time() - kona.begin_time), 5)))
```

如果您想下载所有页面

```
kona.crawl_all_pages()
```

您可以用以下格式覆写 method

```
class konadl_avalon(konadl):
    """ Overwrite original methods for better
    appearance and readability.
    """

    def print_retrieval(self, url):
        avalon.dbgInfo("Retrieving: {}".format(url))

    def print_crawling_page(self, page):
        avalon.info('Crawling page: {}{}#{}'.format(avalon.FM.BD, avalon.FG.W, page))

    def print_thread_exit(self, name):
        avalon.dbgInfo('[libkonadl] {} thread exiting'.format(name))

# 从覆写过的类创建对象
kona = konadl_avalon()
```