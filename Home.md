# How do I clear the app to reinstall from scratch?

```
sudo -u www-data php occ app:remove listman`
sudo rm -rf apps/listman`

```
And in mysql, drop the tables and Nexcloud's migration and cron settings:

```
drop table oc_listman_list, oc_listman_member , oc_listman_message, oc_listman_react, oc_listman_sendjob, oc_listman_settings;
DELETE FROM oc_migrations WHERE app='listman';
DELETE FROM oc_jobs WHERE class LIKE '%listman%';
```

You may then reinstall from scratch.
