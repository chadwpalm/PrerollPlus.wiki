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

There are four options:

1. Insecure Local IP/Port
2. Secure Local IP/Port

Whether you want your connection to be secure or not is up to you. This will encrypt packets sent to your Plex server from Preroll Plus. The only information Preroll Plus sends to your Plex server is the completed preroll string.

You can also manually enter IP/Port/SSL information as well if you are familiar with what they are supposed to be, but most of the time you'll be able to use one of the loaded options.

#### Location of preroll media

This is the root location of your Plex preroll media files based on where Preroll Plus sees them. This option is only editable when running the application natively.

If running from Docker, it will be grayed out and you can set your root location through mounting the internal /prerolls directory to the directory of your choosing on your host system. (See [Docker installation](https://github.com/chadwpalm/PrerollPlus/wiki/Installation#docker))

When creating buckets, this is the directory that Preroll Plus will look for preroll media, so make sure the root location of your media matches this location. This location is preset within the Docker container, so you will not need to edit it, hence why it is grayed out when running Preroll Plus in Docker.

#### Plex location of preroll media

This is the location of your Plex prerolls as the Plex media server sees them. In other words, this is the path that will be in front of the preroll file names when generating the string 

This option is only available when running the application in a Docker container. If running natively, it will be grayed out and you can set your root location through the option above.

The reason for this is because when running in a Docker container the internal location in the container of your media is /prerolls. You will determine the location on the host based on how you mount the /prerolls volume when starting the container. Because of that, you will need to place the location that Plex sees the preroll media here. Most of the time this will match the host location of the volume mount when starting the container. (See [Docker installation](https://github.com/chadwpalm/PrerollPlus/wiki/Installation#docker))

> Note: You will not be able to start configuring Buckets or Sequences until the Settings page is completed.

## Buckets

A **Bucket** in Preroll Plus is a container that holds a list of preroll media files. A bucket is equivalent to the semi-colon delimited list of prerolls in Plex. A file is chosen from random from the list and played where it is located in the sequence (see next section on Sequences). A bucket can contain one file which will always be played in that location in the sequence, or as many files as you desire which one will be picked at random.

### Bucket creation

To create a new bucket, click the card with a plus sign in the middle. This will open a new dialogue section where you can start adding media from the host into the bucket.

You must give the bucket a name (ideally a unique one, though they all have a unique ID).

Files can be added or removed using the buttons above the file list boxes. You can add the same file multiple times. This adds "weight" to to file and increases the likelihood that file will be used. The percentage indicator will show the likelihood of use.

Buckets can be edited or deleted by clicking the pen icon or X icon in the bucket card respectively (when not currently creating or editing a bucket).

## Sequences

A **Sequence** in Preroll Plus is a container that holds a list of buckets (see above).  A sequence of buckets is played in the order it was created. Each bucket will play a random preroll then move on to the next bucket.

### Sequence creation

To create a new sequence, click the card with a plus sign in the middle. This will open a new dialogue section where you can start adding buckets from the list of buckets.

You must give the sequence a name (ideally a unique one, though they all have a unique ID).

#### Schedule

You can choose to schedule a sequence to only occur between a start day and end day inclusively. If the current date falls between the start and end dates then that sequence will be chosen to use.

There are three rules to using schedules:

1. Two schedules cannot overlap. If you try to create a schedule that falls within the timeframe of an existing sequence, an error dialogue box will occur and you will need to use a different timeframe.
2. You can only have one sequence designated as having no schedule. If you try to create more than one, an error dialogue box will occur and you will need to add a schedule or cancel the creation of the current sequence.
3. If there is no scheduled sequence and you do not have a "No Schedule" sequence, Preroll Plus will leave the preroll string empty and no prerolls will be played.

> There can only be one sequence used by Plex at a given time which is why schedules cannot overlap and why there cannot be more than one sequence without a schedule.

#### Adding buckets to sequence

To add a bucket to the sequence, click on a bucket to highlight it and press the left arrow to move it to the sequence. You can also remove buckets from the sequence or reorder a bucket in the sequence using the buttons below the sequence list.

Buckets can be edited or deleted by clicking the pen icon or X icon in the bucket card respectively (when not currently creating or editing a sequence).

## The Sequence String

Sequences are turned into preroll strings that are automatically added to your Plex settings from Preroll Plus's backend server. The update to the preroll string occurs in one of three occasions:

1. When a movie is started after prerolls finish.
2. Whenever you create/edit a sequence and save it.
3. At midnight of the first day in a sequence schedule.

When the string is updated in one of these three methods, it is checked against all existing sequences to see if the current time falls into a specific schedule. If the current time does not fall into an existing schedule, it will fallback to the unscheduled sequence. If there are no unscheduled sequences, the preroll string will be left blank an no prerolls will run.