The `internet-policy-study` extension collects a participant's Firefox usage data that is related to her interaction with the messages, as well as metrics that could be correlated with her receptivity to those messages. In particular, it collects:

- when the participant visits one of the websites from a pre-defined set.
- the hostname (e.g. facebook.com, maps.google.com) of the website that the participant visits should a notification be shown
- the participant's interaction with the notification
- Firefox usage metrics that are likely to be correlated with the participant's receptivity to the notifications, including:
	-- profile age
	-- number of open tabs
	-- number of open windows
	-- number of active extensions and themes
	-- if Firefox is the default browser
	-- whether or not the Do Not Track feature is on


NOTE: no data is collected in private browsing mode

The collected data is transferred through Shield [Telemetry](https://wiki.mozilla.org/T\elemetry) pings to Mozilla along with the usual [environment ping](http://gecko.readthedocs.io/en/latest/toolkit/components/telemetry/telemetry/data/environment.html) data from Telemetry. 

The schema for messages sent to Telemetry can be found [here](https://github.com/raymak/shield-internet-policy-awareness/blob/master/schemas/schema.json).