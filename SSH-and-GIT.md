@ Acquia Git:
baladecoco@svn-4140.devcloud.hosting.acquia.com:baladecoco.git

@ Acquia SSH:
baladecoco.dev@free-4143.devcloud.hosting.acquia.com

@ Acquia Workflow:
https://insight.acquia.com/cloud/workflow?s=2522036

@ Sync database:
ssh baladecoco.dev@free-4143.devcloud.hosting.acquia.com 'drush -r /var/www/html/baladecoco.dev/docroot/ sql-dump|gzip -c'|gzip -dc| drush sqlc

@ Sync files:
rsync -avHP baladecoco.dev@free-4143.devcloud.hosting.acquia.com:/var/www/html/baladecoco.dev/docroot/sites/default/files/ .