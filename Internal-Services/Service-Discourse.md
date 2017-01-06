# Location
  - Staging:
  - Production: talk/DO

# License
No license.

# Description of the service
Forum/mailing list service.

# How to access it
  - <https://talk.openmrs.org>

# How to restart it
`sudo /var/discourse/./launcher restart app`

# How to upgrade it
We use these: https://github.com/discourse/discourse_docker/ for the containers, which we have to upgade periodically.

We also have to upgrade the actual software here reasonably often (about weekly): https://talk.openmrs.org/admin/upgrade

Upgrading from the terminal
```
$ cd /var/discourse
$ sudo git pull --rebase
$ sudo ./launcher rebuild data ; sudo ./launcher rebuild web_only
```

# How to enable Automatic Badges

Discourse has a feature to assign badges based on a SQL query; however, this feature was hidden for security reasons as of version 1.6. To enable the SQL box on the badge admin screen, you must temporarily toggle the feature on.

WARNING: invalid or improperly written queries can have adverse effects on Discourse (that’s why the feature is hidden), so be careful using this feature.

Temporarily enabling the Badge Query (SQL) field:

ssh to talk.openmrs.org
$ ssh -t username@talk.openmrs.org \
      'sudo /var/discourse/launcher enter web_only'
root@talk-web-only:/var/www/discourse#  rails c
[1] pry(main)> SiteSetting.enable_badge_sql = true

(go to OpenMRS Talk admin screen for badges, select a badge or create a new one, and you will see a Badge Query (SQL) box as one of the fields)

[2] pry(main)> SiteSetting.enable_badge_sql = false
[3] pry(main)> exit
root@talk-web-only:/var/www/discourse# exit

(the SQL box should be hidden again from the badge admin UI)

For example:

/dev/2 badge is automatically assigned to users in the /dev/2 group using the following query:

with higher_groups AS (
  -- users also in groups above target are excluded
  select id from groups where name in ('dev3', 'dev4', 'dev5')
)
select user_id, created_at granted_at, NULL post_id
from group_users gu1
where group_id = (
  select g.id from groups g where g.name = 'dev2'
)
and not exists (
  select id from group_users gu2
  where gu1.user_id = gu2.user_id
  and group_id in (select * from higher_groups)
)

The query needs to return user ID, date badge was assigned (the query uses group assignment date), and a post references (not used in this example, so set to null). Once the query is entered, you should see a link beneath the field to preview the results (make sure it works as expected). You should also see a “Run revocation query” checkbox once the query field is filled in; check the revocation option to automatically remove the badge from users who are not returned by the query.

Badge updates (unless specifically designed to be triggered by something else) are run daily. Administrators can see when the daily job will run and trigger it manually from:
<https://talk.openmrs.org/sidekiq/scheduler> (the GrantBadges job).


# Logs location
?
