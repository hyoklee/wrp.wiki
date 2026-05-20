To use Globus on the ALCF Polaris system,
utilize the endpoint for high-speed data transfers via
Data Transfer Nodes (DTNs).
Log in to app.globus.org (https://app.globus.org/) using your ALCF credentials
(with OTP), activate the endpoint,
and transfer files between your project/scratch directories and other systems.
[1, 2, 3]

## Steps to Use Globus on Polaris 

  1. Access Globus: Go to the Globus Web App and log in. Select "Argonne Leadership Computing Facility" as your organization. 
  2. Authenticate: Use your ALCF username and OTP (from CryptoCard/MobilePass) to authenticate when prompted. 
  3. Find the Endpoint: Search for the Polaris DTN endpoint: . 
  4. Activate Endpoint: You may need to activate the endpoint, which requires authenticating with your ALCF credentials again. 
  5. Transfer Data: 
    Select  in one panel of the file manager. 
    * Navigate to your home () or scratch () directory. 
    * Select your destination endpoint in the other panel (e.g., your local computer via Globus Connect Personal (https://www.globus.org/globus-connect-personal) or another facility). 
    * Start the transfer. [1, 3, 4, 5, 6]  

## Key Information 

*  DTN Endpoint: is designed for high-performance, parallel data transfer, separating data movement from compute nodes. 
* Alternative (Compute Nodes): For smaller transfers or scripts, you can use standard grid-ftp tools, but DTNs are preferred. 
* Credentials: Your ALCF credentials (PIN+OTP) are required to activate the endpoint. 
* Sharing: You can share project data directly from ALCF filesystems using Globus Sharing. [1, 6, 7, 8]  


## Reference

  1. https://docs.alcf.anl.gov/data-management/data-transfer/using-globus/
  2. https://www.youtube.com/watch?v=_hofkPU-1zo
  3. https://docs.alcf.anl.gov/data-management/acdc/eagle-data-sharing/
  4. https://www.youtube.com/watch?v=x9qLwzroUPE
  5. https://globus-compute.readthedocs.io/en/3.16.0/endpoints/endpoint_examples.html
  6. https://www.anl.gov/nexus-connect/nexus-services
  7. https://it.lbl.gov/service/scienceit/data-management-and-storage/data-transfer-node-with-globus/
  8. https://docs.rdhpcs.noaa.gov/data/transfers.html

