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


# How do I set it all up?

## Install 

Install from the apps page and click the new icon in the header.

## Settings

Click the "settings" button on the bottom left.

Fill in "_max send per day_". Your SMTP host will get suspicious if 
you send loads and you might want to keep it low during testing to 
ensure you don't spam everybody. I'm using 70.

### SMTP 

Fill in "_smtp host_" and username and password and port.

We use a separate SMTP settings to your main server because this is list mail, not transactional male, and your main Nextcloud service may be with a provider that only allows transactional mail. You can always set it up to use the same one in the case where you want the same one.

Host is something like "smtp.yourprovider.example.com"

Port is probably 465

User and pass you should know.

Setting "_SMTP Secure_" is to know which encryption scheme to use? I dunno really, the code just passes these details onto the mailer library. Mine is "ssl" but "tls" is allowed.

Click "Save settings". Which maybe ought to acknowledge they're saved but it doesn't. Reload the page to double check they worked if you want.

## Create A List 

Click "new list" in the  top left. You will give it: 

* Name - The name of the list, it will be included in subject headers 
* Description - Tell anyone looking at the subscribe page what they'll get
* "From" name - Will appear as the sender in emails sent 
* "From" email - Email address, your SMTP provider probably forces you to use one you have registered with them.
* Action Text - Three or fewer buttons appear at the bottom of every email sent. One is "subscribe" and one is "share" and the other one can be whatever you write here. "Homepage" maybe? What ever you want
* Url for Share - Where to go when your readers hit the share button. Leave it blank to have a link to the email online.
* Url for subscribe - Where to go when your readers hit subscribe. Leave it blank to link to this list's subscribe page.
* Url for action - Where to go when they click the Action button, a homepage maybe. Leave blank for no button.

You can skip all the URLs entirely, but a list needs a name and a from-email.

Click "save list details"

## Compose a message

Click the name of the list in the left sidebar. The four buttons then on the right hand header are tabs that will let you view the settings to edit them, the list of members, the list of messages and the tab showing the embed for putting a subscribe button on a web page.

Click "members" first and add yourself with "New Member", typing your name and email address, subscription status and hit save. 

`Is there a bug here where you can't see the member you just saved? Maybe. Reload the page to check it's there.

Click the "show messages" tab at the top, then click "new message"

We deliberately use just text in the body of the email, helps ensure we send reasonable text as well as HTML mail, which is important to me since I read in Mutt.

There are however some markup commands. Starting with a / at the beginning of a new line:

New paragraphs at blank lines.

`/h1 Headline`
Headline. You can also use /h2 to /h6

`/img https://image.example.com/apicture.jpg`
Include an image. It'll be centered and half page width in the HTML email, and markdown in the text one.

`/link https://www.example.com/somelink.html Text Of The Link `
Include a link. It'll be blue underlined like normal in a HTML email and markdown syntax in the text one.

Note that we don't create a newline in the output email for a link, so  
```
This is a 
/link https://example.com/ very nice
email.
```
will produce an email like "this is a [very nice](https://example.com/) email"


`/*link https://www.example.com/somelink.html Text Of The Bullet Point Link`
We also allow links which start with a bullet point, for lists of links.

'"
Enclose blockquote text between lines containing only a quote 
```
This is normal text
"
 And then this is block text
"
And this is back to normal
```

When the message is composed, you should hit the "save" button (and do that often when composing a long mail too). 

```
Is there a bug here where you can't see the message you first save and have to reload the page? Maybe. Reload the page.
```

### Preview The Email 

Then you can hit the "web view" button to proof read the email. You should definitely proof read. You can also view what the message looks like in Markdown, useful for copy/paste into a blog maybe? 

### Stats Button

The emails contain react emojis, and the stats button will let you see how many there have been. Should already be a "read" count since you viewed the web page for the email. Which is all that does. It does NOT have any notification when the email is just read in the email client. We don't do tracking images here.

### Widget Button
 
If you want to include those react-buttons elsewhere you can paste the HTML from this shows into a web page.


## Send The Email

Click "Send To All". The numbers next to that button are the number remaining in the send-queue, the number actually sent, and the total number of people to whom we'll send. Mouseover them for tooltip.

The emails are sent in the nextcloud background cron. Every five minutes it should trigger. It will first send one email, then next time two, then next time four etc. Slowly building up the send-rate but a slow start to give you time to check the receipt and maybe correct it before it's sent to everyone if the first users report some horrible issue.

Are the [background crons set up](https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/background_jobs_configuration.html) on your system?

You can run the background jobs manually with OCC from the command line. 

This may also be useful in debugging if something goes wrong:

`sudo -u www-data php cron.php`

You can run just the listman part manually:

`sudo -u www-data php occ background-job:list   #Get the job ID`

`sudo -u www-data php occ background-job:execute {JOBID}`

# Debugging

The settings page contains a "last warning" box at the bottom. If there's been a issue that might tell you why. Copy paste it somewhere to read it.

## View The Logs 

`sudo -u www-data php occ log:watch`


`sudo -u www-data php occ log:tail`


## already passed sending limits

We are careful not to spam, so we limit to sending just one email to an address per day.

This is pretty frustrating when something is wrong and you're trying to debug it.
 
You can delete the record of sending to a user so that it will try again.

### Delete all sending record for a given message
In mysql:

Get the message ID:
```
select id,list_id, subject from oc_listman_message;
'''

Delete all records of sending that message
```
delete from oc_listman_sendjob where message_id = {MESSAGEID};
```

### Delete all records of sending to a particular user: 

Find the user ID, note that memebers may have multiple entries if they are subscribed to multiple lists.

```
select id,list_id,name,state from oc_listman_member where email="XXX@example.com";
```

Delete all records of sending to that member 
```
delete from oc_listman_sendjob where member_id = {MEMBERID};
```

### Per-member limits

Each member has a "lastsend" field in the member table. Reset that too.

```
update oc_listman_member set lastsend="1970-01-01" where email="XXX@emample.com"
```

