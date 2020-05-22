In addition to the performance constraints on the React side, the application also needs to satisfy use cases which involve displaying large amounts of quickly updating data. There are sensors and detectors which produce relatively high quality images which update at around 10 Hz. To show this information in the browser requires moving it across the network from some kind of backend which communicates with EPICS. Currently, that backend is [Coniql](https://github.com/dls-controls/coniql).

This page specifies the methodology and some results around the questions:

- what is the maximum data transfer rate we can achieve with our GraphQL setup?
  - what is the biggest waveform we can send at an update rate of 10Hz?
- how many subscriptions can we support without dropping the update rate?
  - how does this change with the size of each subscription?
- what data rate can the client handle and how does this compare to server performance?
  - where is our overall bottleneck likely to be?

There are many different axes to test along and neither this page nor our work is likely to cover all of them; it is important to understand *what* we are testing and *how we are testing it* so that we can improve and make decisions in the future.

# Description of test clients

## Limitations

## Improvements

# Methodology for testing

## Setup

- Check out the git repository for [Coniql](https://github.com/dls-controls/coniql)
- Check out the `benchmarking` or `benchmarking-tartiflette` branch depending on which version of the server you would like to test
- Install the python environment - `pipenv install --dev`
- Install [node.js](https://nodejs.org/en/) on your machine and install the necessary packages - `npm install --dev`

## Run

- Start the server running with `pipenv run python -m coniql.server` or `pipenv run python -m coniql` for tartiflette
- Open a new terminal in which to run the clients
- JS Client - `node benchmark/jsThroughput.js`
- Python Client - `pipenv run python benchmark/asyncClient.py`

## Measure

At the end of the run, the client will print the measured frequency of messages to the terminal.
This can be easily imported into a spreadsheet program.
I would recommend running the client 3 times and taking the average, as this is a good proxy for our use case, although there are also good arguments for taking the fastest time (highest frequency) only.

It should be straightforward to change the client code to test different wavelength sizes and frequencies.

# Results

## Original vs Tartiflette