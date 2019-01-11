Hi Sam and David,

Events in your database will need to be edited to a properly formatted start-times and end-times. They need to look like: 2:00 (05:00 PM may work--command line will show the errors if there are any.)

I changed CharField to TimeField so that when businesses are adding their events, it will be in a consistent and searchable format. (Not 5-6, for example.)
