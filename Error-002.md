### Error:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787205/c6af0f6e-1a07-11e4-93ae-cc58aed47f0b.png)
### Translation:
Degenerate faces are faces in which 3 or more vertices of a face lie along the same line. Degenerate faces have zero area because the area cannot be calculated for the face.  CryEngine does not like degenerate faces and will generate this error if any are present.
### Solution:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787283/6da1f944-1a0d-11e4-85be-dc2bb627d33c.png)
![pic](https://cloud.githubusercontent.com/assets/6201009/3787284/6da3186a-1a0d-11e4-8d94-891fdd6ee8a0.png)

### Error:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787207/c6bfcb42-1a07-11e4-974a-5c214a10ec28.png)
### Translation:
You haven't yet added your object to a CryExportNode!  A CryExportNode is a way of grouping several objects under one asset.  For instance, a house might consist of many objects - a door, several windows, etc. - but all these objects grouped under one CryExportNode will export as one asset.
### Solution:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787305/83979960-1a0e-11e4-8977-79fd46cc347e.png)
![pic](https://cloud.githubusercontent.com/assets/6201009/3787306/8397ba44-1a0e-11e4-9013-90f5166422db.png)