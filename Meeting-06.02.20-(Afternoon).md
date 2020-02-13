### Meeting:
06.02.20, 2pm, Boardroom

### Attendees: 
Darragh, Anthony, Marcus, Eoin, Damien, Kevin

### Overview:
A meeting was held with the hip surgeon "Kevin" present, to help clarify the design document and answer some of the questions we had in relation to the project. The main objective of the meeting was to ensure that we had a clear understanding of the features and specifications required, so that we could produce a tool that was capable of meeting the criteria needed for a surgical environment.

### Surgical Procedure
We first asked Kevin to give a brief explanation on how the procedure takes place and to describe the tools and equipment that are used.
--- Need to add more ---

### User Interface
From what we understand, Kevin wants to see a few things on the HUD. First he wants the X-Ray, that is currently displayed on a mobile X-Ray machine, displayed on the Hololens. Along with this he wants a line generated on the X-Ray showing the optimal 135 degree angle through the Femur into the Femoral Head.
--- Need to add more ---

### Voice Commands
We asked what kind of voice control Kevin would like to see implemented in the project. 
* Detect Head - This command will detect the Femoral Head.
* AP - Display the Anteroposterior (front - back) X-Ray.
* Lateral - Display the Lateral (side) X-Ray.
* Find Jig - Instruct the Hololens to detect the Jig used during the surgical process.
* Find Wire - Instruct the Hololens to detect the 2mm wire the comes out of the Jig.
* Draw Line - Instruct the Hololens to generate the 'Guide Line' at the correct angel on the X-Ray image.

### X-Ray Machine
We asked Kevin to explain in some more detail the type of data that is output from the X-Ray machine and if it is in video or image format. He said that they were in DICOM image format and they typically take about 20 images over the course of the procedure.

They do not use a live video feed as the amount of radiation produced would be harmful to the patient. We then if it was possible for him to supply us with some DICOM images that could be used to facilitate the image detection aspect of the project. He said it would be difficult as he did not have any in his possession, but also for legal reasons related to GDPR.

We then asked for a proposal on how we could get the X-Ray images from the machine to the hololens during the hip procedure in a real-time environment. He said that he didnt know the technical side of how the machine worked but did inform us that it was manufactured by Ziehm and that maybe we could investigate it.

Damien then suggested that we could use the hololens camera to take a picture of the screen that produces the output from the X-Ray machine, then use that as the input image to for the image detection. We raised a couple of concerns in relation to this as it would severely diminish the quality of the input data, due to ambient light and inconsistent viewing angles.

While we all agreed that this was true, however in the absence of any other viable source of image input at the present time, that this option should be explored until we could secure raw data directly from the X-Ray machine.


 
