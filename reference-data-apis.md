## API prototyping

A key part of the technology theme running through the discovery and prototyping work for the inspections service is separating system responsibilities into clear areas of data ownership, processing and storage. Along with this, ensuring each area offers access to the data it owns is key to creating an overall service in which parts collaborate and support each other.

Current industry practice for supporting automated data access and exchange between system components is via Application Programming Interfaces (APIs). This approach focuses on making data and/or functions available, accessible and understandable by other components of the system - the machine equivalent of a user interface for interacting with a system.

In order to test out this principle in practice, "code sketches" were produced to make it possible to visualise what direct system-to-system access to data could look like. These prototypes are focused on illustrating, in a simple way, what APIs could look like and how these might support other parts of the inspection service in delivering their area of responsibility.

### API sketches

At the time of writing, the following API sketches are available:

 * [Site types](https://fsa-reference-data.herokuapp.com/site-types): the types of site within an establishment, for example Red Meat Slaughterhouse (RSL)
 * [Activity codes](https://fsa-reference-data.herokuapp.com/activity-codes): The list of activities that can be performed at meat processing establishments, such as Inspection (INSP)
 * [Rate codes](https://fsa-reference-data.herokuapp.com/rate-codes): the rates at which inspection time is charged, for example Normal working hours (00)
 * [Establishment information](https://fsa-reference-data.herokuapp.com/establishments): this serves data from a csv file from the [fsadata repo on Github](https://github.com/fsadata/approved-food-establishments/tree/gh-pages/data)

### API code and data

Initially each API was built using code that read data from a CSV file embedded in the code.

This model was improved on by using a single codebase that can read multiple CSVs from an open Google Drive folder, serving each as an API. This code was developed to support a hackathon and has since been reused to serve these APIs. The code for this can be found in the [data-bear repository on Github](https://github.com/davidcarboni/data-bear).

The folder supporting the APIs above can be found at the following link: https://drive.google.com/drive/folders/1lTMzmb-N4F3nznDY5eV003O8NomPTYBg