# Introduction
This tutorial will show you how to create your first job, using QGIS to make most of the configuration of the parameters. 
We expect you to have completed the [Getting started](https://github.com/MFuglsang/Q-ETL/wiki/Getting-started) guide so that you have Q-ETL configured and running.

You are working in a Danish municipality. The national road authority has a WFS service with road data that you use. However, the WFS data is critical for your road department, so you can't rely completely on the service. Furthermore, the data needs slight refinements before they are useable in your context.
Therefor you set up a Q-ETL job, to gather the data, do processing, and save them to your database. This job will run nightly, ensuring that data is up to date every morning.

## Input service
The service that we use as input, is from Vejdirektoratet in Denmark, from their 'Vejman' service:

`https://vmgeoserver.vd.dk/geoserver/VD/wfs?service=WFS&version=1.0.0&request=GetCapabilities`

We load this as a WFS in QGIS, and examine the layers.
We are looking for the layer 'vw_mastra_noegletal_geo'

<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/tutorial/Vejman.png" width="50%" height="50%"> 

Our municipality-code is '330' - we can use that to build a filter in QGIS, we don't want to load nationwide data, when we only need one municipality.
The filter is constructed in the QGIS GUI:\

<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/tutorial/filter.png" width="50%" height="50%"> 

When the filter is build, the data loads to QGIS, filters by municipality code:

<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/tutorial/input_data.png" width="50%" height="50%"> 

We examine the attributes of the layer. We want to create two layers based on the attribute 'TRAFIKTYPE' - one with the value 'BO_ARB', and one with the rest of the values.

<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/tutorial/attributes.png" width="50%" height="50%"> 

Now we know everything we need to create our job - it's time to build our Q-ETL job.

# Creating the job
Navigate to the Q-ETL folder. In the root, you will have boilerplate.cmd. We make a copy this file, and call it mastra.cmd (Name by the data source, however it can be called whatever you want). Fill in the paths required.

<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/tutorial/cmd.png" width="50%" height="50%">

Next, we go to the python folder. Here we will find the boilerplate.py. In the same way, we make a copy of it, named masta.py

<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/tutorial/pythonfile.png" width="50%" height="50%">

This is the file we are going to start working in right now.

 

## Loading the data in Q-ETL

`pagingEnabled='default' preferCoordinatesForWfsT11='false' restrictToRequestBBOX='1' srsname='EPSG:4326' typename='VD:MASTRA_NOEGLETAL_GEO' url='https://vmgeoserver.vd.dk/geoserver/VD/wfs' url='https://vmgeoserver.vd.dk/geoserver/VD/wfs?version=1.0.0' version='auto' sql=SELECT * FROM MASTRA_NOEGLETAL_GEO WHERE MASTRA_NOEGLETAL_GEO.KOMMUNE = '330'`

## Processing the data

## Writing the data

### The target database

# Examine the output.

## The data

## The logs

