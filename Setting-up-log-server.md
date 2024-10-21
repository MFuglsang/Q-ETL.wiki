# Log server installation

To enable remote access to logs, it is possible to configure a logfile server from Q-ETL.
This makes it possible to access job logs from remote locations, to verify that jobs have run and completed without logging onto the server.

## Configuration
The configuration of the logserver is in the server folder\
<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/server/server.png" > \
<br/><br/>
To set up the server, make a compy of the template file, and call it server.cmd\

<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/server/server_template.png" > 
<br/><br/>
It requires two elements: The path to python.exe - located in the QGIS install folder and the full path to the server.py file.\
When this file is created, you are ready to install the server. 
<br/><br/>
Navigate to the server\bin folder:
<br/><br/>
<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/server/server_bin.png" > 
<br/><br/>
Run install_service.cmd to install the windows service:
<br/><br/>
<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/server/install.png" > 
<br/><br/>
The system will prompt for elevation, the install needs administrative privileges to run. If all goes well, the message will tell you that the service is installed. Now you can open Windows services, to locate the new service:
 <br/><br/>
<img src="https://github.com/MFuglsang/Q-ETL/blob/ressources/images/server/service.png" > 




