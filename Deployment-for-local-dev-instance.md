Get DB dump from BitBucket
`git clone git@bitbucket.org:drozas/cress_website_db.git`

Get code from GitHub
`git clone https://github.com/CRESS-Surrey/cress_website_code.git`

Get files from BitBucket

    cd cress_website_code/sites
    git clone git@bitbucket.org:drozas/cress_website_files.git default

Import dump into the DB

Check permissions - https://www.drupal.org/node/244924 (Linux servers section)

    [root@localhost]cd /path_to_drupal_installation
    [root@localhost]chown -R drozas:www-data .
    [root@localhost]find . -type d -exec chmod u=rwx,g=rx,o= '{}' \;
    [root@localhost]find . -type f -exec chmod u=rw,g=r,o= '{}' \;