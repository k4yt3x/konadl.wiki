# Getting Started with libkonadl

Here's a simple example of how to use libkonadl library.

```
from libkonadl import konadl  # Import library

""" Sample crawling

Crawls safe images off of konachan.com
when called directly as a standalone program
for demonstration.
"""
kona = konadl()  # Create crawler object

# Set storage directory
# Note that there's a "/" and the end
kona.storage = '/tmp/konachan/'
if not os.path.isdir(kona.storage):  # Quit if storage directory not found
    print('Error: storage directory not found')
    exit(1)

# Set this to True If you want to crawl yande.re
kona.yandere = False

# Download images by ratings
kona.safe = True            # Include safe rated images
kona.questionable = False   # Include questionable rated images
kona.explicit = False       # Include explicit rated images

# Set crawler and downloader threads
kona.post_crawler_threads_amount = 10
kona.downloader_threads_amount = 20
kona.pages = 3  # Crawl 3 pages
if os.path.isfile(kona.progress_file):
    print('Loading downloading progress')
    kona.load_progress = True

# Execute
kona.crawl()
print('\nMain thread exited without errors')
print('Time taken: {} seconds'.format(round((time.time() - kona.begin_time), 5)))
```

If you want to crawl all images:

```
kona.crawl_all_pages()
```

Here's how you can overwrite a method:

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

# Create an object off of the modified class
kona = konadl_avalon()
```