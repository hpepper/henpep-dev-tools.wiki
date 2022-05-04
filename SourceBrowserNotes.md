# Source Browser Notes

## opengrok

## Source Navigator

### Installing Source navigator from Source

#### Building Source navigator

1. Download from: [sourcenavigator-NG4.5.tar.bz2](https://sourceforge.net/projects/sourcenav/files/NG4.5/)
2. mkdir -p ~/sources
3. cd ~/sources
4. tar -jxf ~/Downloads/sourcenavigator-NG4.5.tar.bz2
5. cd sourcenavigator-NG4.5
6. ./configure --prefix=/opt/sourcenav
7. add 'extern ' to the front of line 57 of ./snavigator/parsers/cpp/cpplib/macro.c (to avoid a build failure)
8. make