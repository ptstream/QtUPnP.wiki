QtUPnP version 1.1.0 is ready.

The major improvement is the introduction of plugins.
This first version of plugins allows to create a bridge between none UPnP media servers and UPnP renderers.
The illustration is in AIVCtrl. It is now possible to stream your files stored in Google Drive.

For this, the plugin allows to control:
1. The authorization (sign in, ...).
   For the moment, only OAuth 2.0 is implemented to authorize requests.
   
2. Stream the content of your folders (audio, video, images).
   The majority of renderers tested, access only HTTP protocol not the HTTPS protocol used by Google Drive.
   So I expand the capabilities of the internal HTTP server (class CHTTPServer) to execute the HTTPS requests
   to download files and to stream them to the renderers using the HTTP protocol.
   
The plugin is very easy to code.
Three parts are mandatory.
1. The management of the authorization which is specific for the remote server.
2. Change the QtUPnP URIs (generally limited at an identifier) in a HTTPS request.
3. The conversion of browse results of the server in CBrowseReply.

With these three parts, QtUPnP considers the remote server like an UPnP media server.
At this stage, it is possible to browse the folders of the remote server and stream media to your renderers.

This first version is limited at media servers (only the browse action is implemented).
The next challenge will be to generalize the plugins for all types of UPnP device and UPnP actions.

For the moment, only the access at Google Drive is coded.
1. The files are not decoded. No metadata is extracted from the file.
   - The media title is the file name.
   - The QtUPnP/AV protocolInfo is deduced from the informations generate by the server or deduce from the extension.
   
2. Because Google Drive mime type may be wrong, the plugin try to create the good mime type from the file extension.

3. The renderer must handle the file, no compatibility is tested.

 
   





