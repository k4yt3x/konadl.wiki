**This is applicable for Windows and Linux**

If you're an ordinary user and want to download images with it, here's how you can do it easily.

First, clone the project:

```bash
$ git clone https://github.com/K4YT3X/konadl.git
$ cd konadl
```

Then install python dependencies

```bash
$ pip install -r requirements.txt
```

Finally, simply execute konadl_cli.py.

Here's an example for downloading 10 pages of images including safe, questionable and explicit rated images to directory `/tmp/konachan`.

```bash
$ python3 konadl_cli.py -o /tmp/konachan -e -s -q -n 10
```

You can also set crawler and downloader threads.  
`-c 10` means 10 crawler threads, 10 by default  
`-d 20` means 20 downloader threads, 20 by default  

```bash
$ python3 konadl_cli.py -o /tmp/konachan -e -s -q -n 10 -c 10 -d 20
```

To update new images since the last download use `--update`. Download settings will follow the settings of the initial download.

```bash
$ python3 konadl_cli.py -o /tmp/konachan/ --update
```

Full usage:

```bash
usage: konadl_cli.py [-h] [-n PAGES] [-a] [-p PAGE] [-y] [-o STORAGE] [-u]
                     [-s] [-q] [-e] [-c CRAWLERS] [-d DOWNLOADERS] [-v]

optional arguments:
  -h, --help            show this help message and exit

Controls:
  -n PAGES, --pages PAGES
                        Number of pages to download
  -a, --all             Download all images
  -p PAGE, --page PAGE  Crawl a specific page
  -y, --yandere         Crawl Yande.re site
  -o STORAGE, --storage STORAGE
                        Storage directory
  -u, --update          Update new images

Ratings:
  -s, --safe            Include Safe rated images
  -q, --questionable    Include Questionable rated images
  -e, --explicit        Include Explicit rated images

Threading:
  -c CRAWLERS, --crawlers CRAWLERS
                        Number of post crawler threads
  -d DOWNLOADERS, --downloaders DOWNLOADERS
                        Number of downloader threads

Extra:
  -v, --version         Show KonaDL version and exit
```