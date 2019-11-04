This page is for discussing performance considerations.

[This paper](files/epics-ui-performance.pdf) was an attempt to measure
performance of different EPICS UIs.
That paper used a Soft IOC with 500 PVs iterating from 0-99 at 10 Hz. The IOC was run locally on the machine to remove the effects of network variations.
Other resources from the paper can be found here: http://accelconf.web.cern.ch/AccelConf/ICALEPCS2013/html/sessi0n.htm (**TUMIB10**).

It would be interesting to replicate this setup with CS-Studio and CS-Web-Proto, first using local PVs and then PVAccess. At a later date, CA could be used but this has not yet been implemented for CS-Web-Proto. This probably precludes EDM for the time being (?)