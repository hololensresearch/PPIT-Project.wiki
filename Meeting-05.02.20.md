### Meeting:
05.02.20, 10am, Canteen

### Attendees: 
Darragh, Anthony, Marcus, Damien

### Overview:
A meeting was held in advance of our appointment with the orthopedic surgeon on Thursday the 6th. We updated Damien on the status the project and highlighted some of the technical issues we needed to overcome.

### Hololens Deployment: 
We had successfully figured out a way to deploy our Unity project to the hololens. However, there were a few bugs and issues that were impeding our progress. Visual Studio was having difficulty detecting the hololens via USB which made deploying rather difficult. We did find a work around by deploying it over wifi, using the same process as connecting to the hololens via windows device portal.

While this made the process of deploying rather slow it seems to be the only workable solution at this time. The restrictions on the college network also means that we need to create a mobile hotspot using our phone to facilitate this when on the college campus. We agreed to send Damien a screenshot of error report taken from when the USB deployment fails, as he may be able to help resolve the issue.

We also discussed trying to make a UWP executable so that we can have multiple versions of the project installed on the on hololens, as deploying the Unity project using the debug tool will override the previous installation. Again this will help speed up the development process and enable us to work in parallel more efficiently.

### GitHub
We will setup a test repo to practice working on the project in parallel, as we only had one hololens available to the team. Seen as nobody in the team had any experience working with Unity via GitHub, we decided it was not a good idea to use the main project repo until we had established a better understanding of the possible issues that may occur and established a good workflow. Once we were confident that all of the problems had been ironed out we will start pushing to the main project repo.