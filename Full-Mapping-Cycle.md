# Online Accounts

## Github

* organization and/or team account to host the repository
* repository (e.g. matera-gtfs) *TODO:* suggest labels (OSM, timetables, tickets)

## Open Street Map

* maintainer needs account
* contributors using JOSM need accounts

## CKAN

* maintainer needs account to upload releases of GTFS feed

# Other Tools

## EtherCalc, Dataxplorer Explorer
* https://ethercalc.net/
* http://explorer.okfnlabs.org/#start


## JOSM
https://josm.openstreetmap.de/

### OSM Tracker
http://wiki.openstreetmap.org/wiki/OSMtracker

# Workflow

## Spacial (Map)

Repeat for each line

1. collect gpx track (OSM Tracker)
2. upload gpx files to gh repo
3. edit OSM with JOSM
 1. create Master Route
 2. create Routes
 3. add Master Route ID to gh repo

## Temporal (Calendar)
 1. upload timetables sources to gh repo (PDF, XLSX etc.)
 2. edit intermediate file with EtherCalc, Libre/Open Office etc.
 3. upload intermediate CSV to gh repo

## Economic (Tickets)

*TODO*