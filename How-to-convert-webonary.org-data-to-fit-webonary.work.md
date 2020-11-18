# How to convert webonary.org data to fit webonary.work

1. Copy mysql data from webonary,org to webonorary.work
1. Run following SQL command in webonary.work's db:

    `update webonary.wp_blogs set domain = 'www.webonary.work' where domain = 'www.webonary.org';`

1. Run the follow script as sudo:

    `sudo wp eval-file updateDataLive2Work.php --allow-root --path='/var/www/webonary.work/htdocs/wp'`

1. Run [this script](https://drive.google.com/file/d/1WLfa_HHePY_o0Hui9o2OReqb7paBrUaK/view?usp=sharing) against webonary.work whenever webonary.org data is copied to .work.
This will fix all the references in the database.







