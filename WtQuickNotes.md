
See: https://redmine.webtoolkit.eu/boards/2/topics/6831

The docroot is for resources that need to be available to the browser; the approot is for 'resources' which are not published.

In this case, you need to move your resources folder to doc_root. Also, you shouldn't put your application in doc_root (because then a user can 'download' it). We usually keep this directory structure as you describe and put the application in the 'root' of it.

Internal paths have no equivalent on the filesystem -- they are entirely 'virtual' and should be handled in code instead.