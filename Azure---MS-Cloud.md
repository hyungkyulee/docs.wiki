# Azure Fundamentals
## Core Azure services
### Storage Services
#### Files Fundamental
- fully managed file shares via industry **standards server message block** and **NFS**(Network File System)
- file shares mounted **concurrently** on Cloud, Windows, Linux, and MacOS.
- VMs and Roles mounted and accessible to the file storage share **simultaneously**
- files to have each end-point URL to public access or SAS(Shared Access Signature) tokens to access a private asset (for a specific amount of time)
- data encryption **in transit** with SMB protocol, and **at rest** between two geographical locations
- use-cases
  - makes file shares easier to migrate those applications' data to Azure
  - a file share and access from multiple VMs, Tools and Utilities used by multiple developers in a group
  - a process or analysis later with the stored data

