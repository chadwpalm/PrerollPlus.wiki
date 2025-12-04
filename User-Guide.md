## Installation

If you haven't installed Preroll Plus yet, head over to the [installation](https://github.com/chadwpalm/PrerollPlus/wiki/Installation) page.

## Setting Up Webhooks

Preroll Plus is dependent on the use of webhooks coming from a Plex Media Server to function.

> Currently, the use of webhooks requires a Plex Pass

You must be a Plex Media Server admin to access the webhooks setting on the server. From you Plex settings under your account name, select the **Webhooks** menu item to open up the webhooks page. Click the **Add Webhook** button. You will be prompted to enter a URL. The format for the URL is as follows:

    http://<ip_address>:<port>/webhook

The IP address will be the address where Preroll Plus is running. The port number will depend on whether Preroll Plus is running natively or within a Docker container. If running natively, the default port will be 4949. If running in a Docker container, the port will be what was set as the _external_ port when the Docker container was initiated. Unless changed this will probably also be port 4949.

It is also important that the URL has /webhook included as that is the landing URL where webhooks are processed within Preroll Plus.

Once changes are saved all webhooks will be sent to Preroll Plus and will start processing client profiles.

### Troubleshooting

If webhooks are set up but still not working for you, users have pointed out two settings in the Plex Media Server that have allowed them to work.

 1. In Settings/Network (Show Advanced must be active) make sure Webhooks is checked. This allows webhooks to go to external services.
 2. In Settings/General try checking Push Notifications. One user noted that this needed to be checked in order for their webhooks to work.

### Webhooks to Nowhere

Plex webhooks are synchronous in nature and will pause all future webhooks with a timeout period if you have set a webhook URL in your Plex settings that does not go to a valid URL, which is a URL that elicits a response. If you are seeing odd delays between your client's actions, this is most likely the reason why and you should remove any unused webhook URLs.

## First Time Start-Up

### User Interface

To view the Preroll Plus user interface, navigate to http://<ip_address_of_server>:4949

> The port may be different if you are using Docker and have reassigned it either in the "Docker run" command or in the Docker Compose file.

### Plex Login

When the application starts up for the first time a new settings file will be created and you will be prompted to sign in with your Plex account.

> The reason for logging into your Plex account is to retreive information about the location of your Plex server as well as obtain a unique Plex token for Preroll Plus to use while accessing your Plex Server.

## Settings Page

The settings page is where the Plex server and preroll locations are configured.

### Plex Server

To get a list of available Plex server locations, click the circle-arrows on the right size of the Server pulldown bar. Once complete, you can use the pulldown bar to select the Plex server you wish to use.

There are up to four options:

1. Insecure Local IP/Port
2. Secure Local IP/Port
3. Insecure Remote IP/Port
4. Secure Remote IP/Port

Whether you want your connection to be secure or not is up to you. This will encrypt packets sent to your Plex server from Preroll Plus. The only information Preroll Plus sends to your Plex server is the completed preroll string.

You can also manually enter IP/Port/SSL information as well if you are familiar with what they are supposed to be, but most of the time you'll be able to use one of the loaded options.

#### Location of preroll media

This is the root location of your Plex preroll media files based on where Preroll Plus sees them. This option is only editable when running the application natively.

If running from Docker, it will be grayed out and you can set your root location through mounting the internal /prerolls directory to the directory of your choosing on your host system. (See [Docker installation](https://github.com/chadwpalm/PrerollPlus/wiki/Installation#docker))

When creating buckets, this is the directory that Preroll Plus will look for preroll media, so make sure the root location of your media matches this location. This location is preset within the Docker container, so you will not need to edit it, hence why it is grayed out when running Preroll Plus in Docker.

#### Plex location of preroll media

This is the location of your Plex prerolls as the Plex media server sees them. In other words, this is the path that will be in front of the preroll file names when generating the string.

> Note: You will not be able to start configuring Buckets or Sequences until the Settings page is completed.

#### File Monitor Polling (Advanced Setting)

This setting changes backend file monitoring from using "inotify" to a polling method.

If you are connecting to your prerolls directory using an SMB (or similar) share, it is more than likely that the file system's ability to be notified of file changes will not work.

If you are finding that renaming, moving, or removing files in your preroll directory isn't automatically working, set this to "On" and Preroll Plus will monitor file changes using a constant polling of the file system.

> If everything is already working correctly, it is recommended to keep this setting off.

### Holidays

This is where you will enter the API key if you wish to use the Calendarific API for retrieving holiday dates.

> You can find your API key on your account dashboard toward the bottom of the page. You can obtain your API key at [https://calendarific.com](https://calendarific.com). The free tier allows up to 500 API calls per month. Preroll Plus caches calendars locally to reduce API calls to the website, so it is unlikely you will need to upgrade to a paid tier.

#### Clear Calendar Cache (Advanced Setting)

Click "Clear Calendar Cache" to delete all of the calendar cache files and Preroll Plus will re-pull the needed calendar and cache it on the next API call. A new calendar will be automatically pulled after the new year, so you won't need to worry about the upcoming year's dates on holidays with dates that change each year.

## Buckets

A **Bucket** in Preroll Plus is a container that holds a list of preroll media files. A bucket is equivalent to the semi-colon delimited list of prerolls in Plex. A file is chosen from random from the list and played where it is located in the sequence (see next section on Sequences). A bucket can contain one file which will always be played in that location in the sequence, or as many files as you desire which one will be picked at random.

### Bucket creation

To create a new bucket, click the card with a plus sign in the middle. This will open a new dialogue section where you can start adding media from the host into the bucket.

You must give the bucket a name (ideally a unique one, though they all have a unique UUID).

There are two ways to add files to a bucket:

1. **Manual**

   Files can be added by clicking on them (multiple can be selected) and clicking the left-arrow between the boxes. They can be removed using the remove button above the file list "Files in bucket" box. You can add the same file multiple times. This adds "weight" to to file and increases the likelihood that file will be used. The percentage indicator will show the likelihood of use.

   You can also preview the prerolls by selecting one or more prerolls and clicking "Preview". If more than one is selected it will play them one by one.

   Pros: With Manual you can add weights to files if you want one to show up more often, and you can mix and match files from different directories.
   Cons: Any time you add or delete a file from your file system you will need to manually add or delete them from a bucket.

2. **Directory**

   You can select an entire directory to be used as a source for your bucket.

   Pros: This can be advantageous if you plan to add or remove files from a directory on the file system and you don't have to go back and add or delete a file from a bucket that you've added or deleted from the directory.
   Cons: You cannot use files from multiple directories when using the Directory option nor can you add weights to any files.

Buckets can be edited or deleted by clicking the pen icon or X icon in the bucket card respectively (when not currently creating or editing a bucket).

## Sequences

A **Sequence** in Preroll Plus is a container that holds a list of buckets (see above).  A sequence of buckets is played in the order it was created. Each bucket will play a random preroll then move on to the next bucket.

### Sequence creation

To create a new sequence, click the card with a plus sign in the middle. This will open a new dialogue section where you can start adding buckets from the list of buckets.

#### Name of sequence

You must give the sequence a name (ideally a unique one, though they all have a unique ID internally).

#### Sequence Priority

Here you can assign a sequence priority. This is for when two or more sequences fall on the same day, it will choose the sequence with the higher priority.

> Lower numbers are a higher priority with 1 being the highest and 100 being the lowest.

#### Schedule

There are three options for how to schedule a sequence:

1. **Schedule**
   You can choose to schedule a sequence to only occur between a start day and end day inclusively. If the current date falls between the start and end dates then that sequence will be a candidate for use depending on priority.

2. **No schedule**
   This will set the sequence to be a candidate for use any day of the year depending on priority. There is no longer a rule that there can only be one sequence with no schedule, however if there is more than one, only the one with the highest priority will be used. This can be useful if you want one or more to be a placeholder where you can easily swap priorities between them to make one of them dominate.

3. **Holiday**
   This option lets you set a specific holiday to use for your sequence schedule. This even support holidays that change dates from year to year. There are two sources you can use:

   a. Legacy (Neger.Date): This is the online calendar API that has been in use since before v1.2.0. It is a completely free API and does not require a login or API key to use. The drawback is that it only supports public/federal holidays, so holidays like Valentine's Day or Mother's Day cannot be used.
   
   b. Premier (Calendarific): This new API option (since v1.2.0) has a larger database of holidays to choose from (100's of holidays across over 200 countries). This API does require an account in order to obtain an API key (placed in Settings). The free tier for this API allows up to 500 API calls per month. Preroll Plus caches calendars locally to reduce API calls to the website, so it is unlikely you will need to upgrade to a paid tier.

   Holiday Type: This option chooses different types of holidays based on how Calendarific categorizes them.

   Sorting: You can use the sorting buttons to sort the holiday list by name or by date.

There is only one rule when using schedules:

1. Two schedules cannot have the same priority. Since only one sequence can be chosen at a time, it does not make sense for two sequences to share a priority. The string creation algorithm would not know which one to chose.

The previous rules that said two schedules or no-schedule sequences cannot overlap is now obsolete. Priority numbers will now be the deciding factor on choosing sequences. For example, you may have a sequence scheduled for the entire month of February, but also have a holiday set for Valentine's Day (February 14th). If your holiday is give a priority of 1 and your month-long schedule a priority of 2, then when February 14th arrives it will choose the Valentine's bucket over the monthly one.

#### Adding buckets to sequence

To add a bucket to the sequence, click on a bucket to highlight it and press the left arrow to move it to the sequence. You can also remove buckets from the sequence or reorder a bucket in the sequence using the buttons below the sequence list.

> There is no reason why you can't add the same Bucket multiple times in a Sequence. This is perfectly okay and Preroll Plus will not play the same preroll twice.

Sequences can be edited or deleted by clicking the pen icon or X icon in the bucket card respectively (when not currently creating or editing a sequence).

## The Sequence String

Sequences are turned into preroll strings that are automatically added to your Plex server settings (Settings -> Extras -> Movie pre-roll video) from Preroll Plus's backend server. The update to the preroll string occurs in one of three occasions:

1. When a movie is started after prerolls finish. More specifically, when the actual movie file starts playing, not when you press play to watch a movie before the trailers/prerolls start playing.
2. Whenever you create/edit a Sequence or Bucket and save it. This is because your edits can affect which prerolls play.
3. Whenever you click Save on the settings page regardless of if you actually changed any settings or not. This is a good way to test the changing of the prerolls in Plex.
3. Every day at midnight so that day's sequence is ready to go.

When the string is updated in one of these three methods, it is checked against all existing sequences to see if the current time falls into a specific schedule and then will choose the one with the highest priority. If there are no matched sequences (including ones without a schedule), the preroll string will be left blank an no prerolls will run.

> The logs should always show with a timestamp when the prerolls change.