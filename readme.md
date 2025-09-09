# Download API Files

The `DownloadFile` action for API files in base64 or binary format. 

# Version 

1.0 Initial

# Global Script Setup
1. Create a Global Script called "DownloadAPIFile"
2. Add the input parameters below to the Global Script
   1. Action
   2. FileContents
   3. FileName
4. Drag a *JavaScript* action into the script
5. Add the Javascript below unchanged into the JavaScript code property
```javascript
/* Stadium Script v1.0 https://github.com/stadium-software/download-api-file */
let action = ~.Parameters.Input.Action;
let data = ~.Parameters.Input.FileContents;
let fileName = ~.Parameters.Input.FileName || (Math.random() + 1).toString(36).substring(2);
if (!data) {
    console.error("The 'FileContents' parameter is required");
    return false;
}
if (action) action = action.toLowerCase();
let isBase64 = /^([0-9a-zA-Z+/]{4})*(([0-9a-zA-Z+/]{2}==)|([0-9a-zA-Z+/]{3}=))?$/.test(data), content;
if (isBase64) {
    content = bytesArrayFromBase64(data);
} else {
    content = bytesArrayFromBinaryString(data);
}
let mimeType = getMimeType(fileName) || {"type": "application/octet-stream"};
let file = new Blob([content], { type: mimeType.type });
let url = URL.createObjectURL(file);
createLink(fileName, url, action, mimeType.ext);

function createLink(fn, u, a, m) {
    let link = document.createElement('a');
    link.href = u;
    if (m && a == "open") {
        link.setAttribute('target', '_self');
    } else if (m && a == "openinnewwindow" || a == "newwindow") {
        link.setAttribute('target', '_blank');
    } else {
        link.setAttribute('download', fn);
    }
    document.body.appendChild(link);
    link.click();
    URL.revokeObjectURL(u);
    document.body.removeChild(link);
}
function bytesArrayFromBase64(base64Str) {
    return bytesArrayFromBinaryString(atob(base64Str));
}
function bytesArrayFromBinaryString(binaryString) {
    let len = binaryString.length;
    let bytes = new Uint8Array(len);
    for (let i = 0; i < len; i++) {
        bytes[i] = binaryString.charCodeAt(i);
    }
    return bytes;
}
function getMimeType(filename) {
    let ext = filename.split(".").at(-1);
    let mimeTypes = [{"ext":"3g2","type":"video/3gpp2"},{"ext":"3gp","type":"video/3gpp"},{"ext":"3gpp","type":"audio/3gpp"},{"ext":"aac","type":"audio/aac"},{"ext":"adp","type":"audio/adpcm"},{"ext":"adts","type":"audio/aac"},{"ext":"appcache","type":"text/cache-manifest"},{"ext":"bmp","type":"image/bmp"},{"ext":"conf","type":"text/plain"},{"ext":"css","type":"text/css"},{"ext":"csv","type":"text/csv"},{"ext":"def","type":"text/plain"},{"ext":"dib","type":"image/bmp"},{"ext":"gif","type":"image/gif"},{"ext":"htm","type":"text/html"},{"ext":"html","type":"text/html"},{"ext":"in","type":"text/plain"},{"ext":"ini","type":"text/plain"},{"ext":"jpe","type":"image/jpeg"},{"ext":"jpeg","type":"image/jpeg"},{"ext":"jpg","type":"image/jpeg"},{"ext":"js","type":"application/javascript"},{"ext":"json","type":"application/json"},{"ext":"list","type":"text/plain"},{"ext":"log","type":"text/plain"},{"ext":"m1v","type":"video/mpeg"},{"ext":"m2a","type":"audio/mpeg"},{"ext":"map","type":"application/json"},{"ext":"mjs","type":"text/javascript"},{"ext":"mp2","type":"audio/mpeg"},{"ext":"mp2a","type":"audio/mpeg"},{"ext":"mp3","type":"audio/mp3"},{"ext":"mp4","type":"video/mp4"},{"ext":"mp4a","type":"audio/mp4"},{"ext":"mp4v","type":"video/mp4"},{"ext":"mpg4","type":"video/mp4"},{"ext":"mpga","type":"audio/mpeg"},{"ext":"oga","type":"audio/ogg"},{"ext":"ogg","type":"audio/ogg"},{"ext":"ogv","type":"video/ogg"},{"ext":"pdf","type":"application/pdf"},{"ext":"png","type":"image/png"},{"ext":"rng","type":"application/xml"},{"ext":"shtml","type":"text/html"},{"ext":"spx","type":"audio/ogg"},{"ext":"svg","type":"image/svg+xml"},{"ext":"svgz","type":"image/svg+xml"},{"ext":"text","type":"text/plain"},{"ext":"txt","type":"text/plain"},{"ext":"wav","type":"audio/wav"},{"ext":"weba","type":"audio/webm"},{"ext":"webm","type":"video/webm"},{"ext":"webp","type":"image/webp"},{"ext":"xhtml","type":"application/xhtml+xml"},{"ext":"xml","type":"application/xml"},{"ext":"xsd","type":"application/xml"},{"ext":"xslt","type":"application/xslt+xml"},{"ext":"yaml","type":"text/yaml"},{"ext":"yml","type":"text/yaml"}];
    let ob = mimeTypes.find(item => item.ext === ext);
    return ob;
}
```

## Usage
1. Drag the global script called "DownloadAPIFile" into a script or event handler
2. Enter values for the script input parameters
   1. Action: Supported file actions are 'Download' (default), 'Open', 'OpenInNewWindow'
   2. FileContents: The binary or base64 string returned from a REST API call
   3. FileName: The name of file