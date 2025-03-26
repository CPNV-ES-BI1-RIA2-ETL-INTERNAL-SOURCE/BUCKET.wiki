# Changelog  

**Version 1.1.0**  
## API
- **Updated S3 Interaction Method**  
  - Previously: Required sending the full destination URL, which was decomposed to construct the S3 provider.  
  - Now: S3 provider parameters are defined in `.env`, allowing a single configurable bucket.  

- **Simplified File Upload**  
  - Now, files are sent as form data under the key `file`.  
  - The destination bucket name is specified via URL parameters as `destination`.

## Docker
- Added support for insertable env variables and remove dependancy on .env
- Changed the image from ``python:3.13-slim`` to ``python:3.13-alpine``
- Added a test image
