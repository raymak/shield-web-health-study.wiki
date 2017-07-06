The `internet-policy-study` extension collects a participant's Firefox usage data that is related to her interaction with the messages, as well as metrics that could be correlated with her receptivity to those messages. In particular, it collects:

- visits to the designated set of websites (only the top-level hostnames will be collected, e.g. www.facebook.com)
	-- the list of websites is a subset of the participants list found here: https://www.battleforthenet.com/july12/
- the participant's interaction with the notification

NOTE: no data is collected in private browsing mode

The collected data is transferred through Shield [Telemetry](https://wiki.mozilla.org/T\elemetry) pings to Mozilla along with the usual [environment ping](http://gecko.readthedocs.io/en/latest/toolkit/components/telemetry/telemetry/data/environment.html) data from Telemetry. 

The schema for messages sent to Telemetry can be found [here](https://github.com/raymak/shield-internet-policy-awareness/blob/master/schemas/schema.json).