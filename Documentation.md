## Getting Started
There are a lot of neat things you can do with Ringo. Here are some of the API endpoints that will help you get started with harnessing the power of Xcode:
* [GET /get-secure-tunnel](#get-get-secure-tunnel)
* [POST /build-sandbox](#post-build-sandbox)
* [POST /create-project](#post-create-project)
* [POST /build-project](#[post-build-project)
* [GET /download-project/:id](#get-download-projectid)
* [POST /upload-project-zip](#post-upload-project-zip)
* [POST /clone-git-project](#post-clone-git-project)
* [POST /update-project-contents](#post-update-project-contents)
* [POST /get-project-contents](#post-get-project-contents)
* [POST /add-image-xcasset](#post-add-image-xcasset)
* [POST /get-image-xcassets](#post-get-image-xcassets)
* [POST /add-file](#post-add-file)
* [POST /delete-file](#post-delete-file)
* [GET /get-project-details/:id](#get-get-project-detailsid)
* [POST /create-ipa](#post-create-ipa)

=======
#### GET /get-secure-tunnel
Get the URL of the ngrok tunnel created by the build server.

|Parameters        |Details|
|:------------- |:-------------| 
| None      | No body necessary. |

Example Request:
```shell
curl localhost:3000/get-secure-tunnel
```
Response:
```javascript
{"tunnel_url":"http://61329946.ngrok.com"}
```

=======
#### POST /build-sandbox
Run Swift code.

|Parameters        |Details|
|:------------- |:-------------| 
| code (required)     | The Swift code you would like to be executed by the build server. |

Example Request:
```shell
curl -H "Content-Type: application/json" -X POST -d '{"code":"print(2+2);"}' http://localhost:3000/build-sandbox
```
Response:
```javascript
4
```

======
#### POST /create-project
Create a new Xcode project from a [SpriteKit Game](https://github.com/useringo/ringoTemplate), [Master Detail Application](https://github.com/useringo/ringoMDATemplate), [Single View Application](https://github.com/useringo/ringoSVATemplate), [Page-based Application](https://github.com/useringo/ringoPBATemplate), or [Tabbed Application](https://github.com/useringo/ringoTATemplate) template. Returns a unique project ID string which can be used later on to make changes or build the project.

|Parameters        |Details|
|:------------- |:-------------| 
| projectName (required)     | What would you like to call your project? |
| template (required)   | Set to either game, mda, sva, pba, or ta | 

Example Request:
```shell
curl -H "Content-Type: application/json" -X POST -d '{"projectName":"TestProject", "template":"game"}' http://localhost:3000/create-project
```
Response:
```javascript
{"uid":"K37PLSW5-7SxmTfsSDo"}
```

======
#### POST /build-project
Builds projects through Xcode and returns an Appetize simulator URL upon a successful, error-free build. If there is an error in the code, the API will return build errors to aid with debugging.

|Parameters        |Details|
|:------------- |:-------------| 
| id (required)     | Unique project ID generated returned by [/create-project](#post-create-project) |

Example Request:
```shell
curl -H "Content-Type: application/json" -X POST -d '{"id":"K37PLSW5-7SxmTfsSDo"}' http://localhost:3000/build-project
```
Response:
```javascript
{
  "simulatorURL":"https://appetize.io/app/q3nc2ccxw35ct0gkm9ucvvmt38",
  "screenOnlyEmbedCode":"<iframe src=\"https://appetize.io/embed/q3nc2ccxw35ct0gkm9ucvvmt38?device=iphone6&scale=75&autoplay=false&orientation=portrait&deviceColor=black&screenOnly=true&xdocMsg=true&osVersion=9.0\" width=\"282px\" height=\"501px\" frameborder=\"0\" scrolling=\"no\"></iframe>",
  "fullDeviceEmbedCode":"<iframe src=\"https://appetize.io/embed/q3nc2ccxw35ct0gkm9ucvvmt38?device=iphone6&scale=75&autoplay=true&orientation=portrait&deviceColor=black&xdocMsg=true&osVersion=9.0\" width=\"312px\" height=\"653px\" frameborder=\"0\" scrolling=\"no\"></iframe>",
  "console":""
}
```

======
#### GET /download-project/:id
"On the other hand, we denounce with righteous indignation and dislike men who are so beguiled and demoralized by the charms of pleasure of the moment, so blinded by desire, that they cannot foresee the pain and trouble that are bound to ensue; and equal blame belongs to those who fail in their duty through weakness of will, which is the same as saying through shrinking from toil and pain. These cases are perfectly simple and easy to distinguish. In a free hour, when our power of choice is untrammelled and when nothing prevents our being able to do what we like best, every pleasure is to be welcomed and every pain avoided. But in certain circumstances and owing to the claims of duty or the obligations of business it will frequently occur that pleasures have to be repudiated and annoyances accepted. The wise man therefore always holds in these matters to this principle of selection: he rejects pleasures to secure other greater pleasures, or else he endures pains to avoid worse pains."

======
#### POST /upload-project-zip
"On the other hand, we denounce with righteous indignation and dislike men who are so beguiled and demoralized by the charms of pleasure of the moment, so blinded by desire, that they cannot foresee the pain and trouble that are bound to ensue; and equal blame belongs to those who fail in their duty through weakness of will, which is the same as saying through shrinking from toil and pain. These cases are perfectly simple and easy to distinguish. In a free hour, when our power of choice is untrammelled and when nothing prevents our being able to do what we like best, every pleasure is to be welcomed and every pain avoided. But in certain circumstances and owing to the claims of duty or the obligations of business it will frequently occur that pleasures have to be repudiated and annoyances accepted. The wise man therefore always holds in these matters to this principle of selection: he rejects pleasures to secure other greater pleasures, or else he endures pains to avoid worse pains."

=======
#### POST /clone-git-project
"On the other hand, we denounce with righteous indignation and dislike men who are so beguiled and demoralized by the charms of pleasure of the moment, so blinded by desire, that they cannot foresee the pain and trouble that are bound to ensue; and equal blame belongs to those who fail in their duty through weakness of will, which is the same as saying through shrinking from toil and pain. These cases are perfectly simple and easy to distinguish. In a free hour, when our power of choice is untrammelled and when nothing prevents our being able to do what we like best, every pleasure is to be welcomed and every pain avoided. But in certain circumstances and owing to the claims of duty or the obligations of business it will frequently occur that pleasures have to be repudiated and annoyances accepted. The wise man therefore always holds in these matters to this principle of selection: he rejects pleasures to secure other greater pleasures, or else he endures pains to avoid worse pains."

=======
#### POST /update-project-contents
"On the other hand, we denounce with righteous indignation and dislike men who are so beguiled and demoralized by the charms of pleasure of the moment, so blinded by desire, that they cannot foresee the pain and trouble that are bound to ensue; and equal blame belongs to those who fail in their duty through weakness of will, which is the same as saying through shrinking from toil and pain. These cases are perfectly simple and easy to distinguish. In a free hour, when our power of choice is untrammelled and when nothing prevents our being able to do what we like best, every pleasure is to be welcomed and every pain avoided. But in certain circumstances and owing to the claims of duty or the obligations of business it will frequently occur that pleasures have to be repudiated and annoyances accepted. The wise man therefore always holds in these matters to this principle of selection: he rejects pleasures to secure other greater pleasures, or else he endures pains to avoid worse pains."

========
#### POST /get-project-contents
"On the other hand, we denounce with righteous indignation and dislike men who are so beguiled and demoralized by the charms of pleasure of the moment, so blinded by desire, that they cannot foresee the pain and trouble that are bound to ensue; and equal blame belongs to those who fail in their duty through weakness of will, which is the same as saying through shrinking from toil and pain. These cases are perfectly simple and easy to distinguish. In a free hour, when our power of choice is untrammelled and when nothing prevents our being able to do what we like best, every pleasure is to be welcomed and every pain avoided. But in certain circumstances and owing to the claims of duty or the obligations of business it will frequently occur that pleasures have to be repudiated and annoyances accepted. The wise man therefore always holds in these matters to this principle of selection: he rejects pleasures to secure other greater pleasures, or else he endures pains to avoid worse pains."

=======
#### POST /add-image-xcasset
"On the other hand, we denounce with righteous indignation and dislike men who are so beguiled and demoralized by the charms of pleasure of the moment, so blinded by desire, that they cannot foresee the pain and trouble that are bound to ensue; and equal blame belongs to those who fail in their duty through weakness of will, which is the same as saying through shrinking from toil and pain. These cases are perfectly simple and easy to distinguish. In a free hour, when our power of choice is untrammelled and when nothing prevents our being able to do what we like best, every pleasure is to be welcomed and every pain avoided. But in certain circumstances and owing to the claims of duty or the obligations of business it will frequently occur that pleasures have to be repudiated and annoyances accepted. The wise man therefore always holds in these matters to this principle of selection: he rejects pleasures to secure other greater pleasures, or else he endures pains to avoid worse pains."

========
#### POST /get-image-xcassets
"On the other hand, we denounce with righteous indignation and dislike men who are so beguiled and demoralized by the charms of pleasure of the moment, so blinded by desire, that they cannot foresee the pain and trouble that are bound to ensue; and equal blame belongs to those who fail in their duty through weakness of will, which is the same as saying through shrinking from toil and pain. These cases are perfectly simple and easy to distinguish. In a free hour, when our power of choice is untrammelled and when nothing prevents our being able to do what we like best, every pleasure is to be welcomed and every pain avoided. But in certain circumstances and owing to the claims of duty or the obligations of business it will frequently occur that pleasures have to be repudiated and annoyances accepted. The wise man therefore always holds in these matters to this principle of selection: he rejects pleasures to secure other greater pleasures, or else he endures pains to avoid worse pains."

=======
#### POST /add-file
"On the other hand, we denounce with righteous indignation and dislike men who are so beguiled and demoralized by the charms of pleasure of the moment, so blinded by desire, that they cannot foresee the pain and trouble that are bound to ensue; and equal blame belongs to those who fail in their duty through weakness of will, which is the same as saying through shrinking from toil and pain. These cases are perfectly simple and easy to distinguish. In a free hour, when our power of choice is untrammelled and when nothing prevents our being able to do what we like best, every pleasure is to be welcomed and every pain avoided. But in certain circumstances and owing to the claims of duty or the obligations of business it will frequently occur that pleasures have to be repudiated and annoyances accepted. The wise man therefore always holds in these matters to this principle of selection: he rejects pleasures to secure other greater pleasures, or else he endures pains to avoid worse pains."

========
#### POST /delete-file
"On the other hand, we denounce with righteous indignation and dislike men who are so beguiled and demoralized by the charms of pleasure of the moment, so blinded by desire, that they cannot foresee the pain and trouble that are bound to ensue; and equal blame belongs to those who fail in their duty through weakness of will, which is the same as saying through shrinking from toil and pain. These cases are perfectly simple and easy to distinguish. In a free hour, when our power of choice is untrammelled and when nothing prevents our being able to do what we like best, every pleasure is to be welcomed and every pain avoided. But in certain circumstances and owing to the claims of duty or the obligations of business it will frequently occur that pleasures have to be repudiated and annoyances accepted. The wise man therefore always holds in these matters to this principle of selection: he rejects pleasures to secure other greater pleasures, or else he endures pains to avoid worse pains."

=======
#### GET /get-project-details/:id
"On the other hand, we denounce with righteous indignation and dislike men who are so beguiled and demoralized by the charms of pleasure of the moment, so blinded by desire, that they cannot foresee the pain and trouble that are bound to ensue; and equal blame belongs to those who fail in their duty through weakness of will, which is the same as saying through shrinking from toil and pain. These cases are perfectly simple and easy to distinguish. In a free hour, when our power of choice is untrammelled and when nothing prevents our being able to do what we like best, every pleasure is to be welcomed and every pain avoided. But in certain circumstances and owing to the claims of duty or the obligations of business it will frequently occur that pleasures have to be repudiated and annoyances accepted. The wise man therefore always holds in these matters to this principle of selection: he rejects pleasures to secure other greater pleasures, or else he endures pains to avoid worse pains."

=======
#### POST /create-ipa
"On the other hand, we denounce with righteous indignation and dislike men who are so beguiled and demoralized by the charms of pleasure of the moment, so blinded by desire, that they cannot foresee the pain and trouble that are bound to ensue; and equal blame belongs to those who fail in their duty through weakness of will, which is the same as saying through shrinking from toil and pain. These cases are perfectly simple and easy to distinguish. In a free hour, when our power of choice is untrammelled and when nothing prevents our being able to do what we like best, every pleasure is to be welcomed and every pain avoided. But in certain circumstances and owing to the claims of duty or the obligations of business it will frequently occur that pleasures have to be repudiated and annoyances accepted. The wise man therefore always holds in these matters to this principle of selection: he rejects pleasures to secure other greater pleasures, or else he endures pains to avoid worse pains."