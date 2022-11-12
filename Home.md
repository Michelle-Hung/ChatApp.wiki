# Chat App
## ngrok
run ngrok
```
ngrok http <FrontendLocalUrl> // expose a local https server

// if set localhost url, it may need to set host-header
ngrok http http://localhost:8080/ --host-header="localhost:8080"
```
> reference:
[ngrok](https://ngrok.com), 
[Solve the problem during publish localhost with ngrok](https://stackoverflow.com/questions/69405582/solve-the-problem-during-publish-localhost-with-ngrok), 
[打穿網路限制架設 server — ngrok](https://medium.com/@neo_kusanagi/breakthrough-network-limit-setup-server-using-ngrok-be37b8e3bc78)

## Host ASP.NET Core images with Docker over HTTPS
_<CREDENTIAL_PLACEHOLDER> replace with a password_

_< IMAGE > replace with a image name_

Generate certificate and configure local machine
```
dotnet dev-certs https -ep ${HOME}/.aspnet/https/aspnetapp.pfx -p <CREDENTIAL_PLACEHOLDER>
dotnet dev-certs https --trust
```
Run the image with Asp.net core for HTTPS
```
docker pull mcr.microsoft.com/dotnet/samples:aspnetapp
docker run --rm -it -p 8000:80 -p 8001:443 -e ASPNETCORE_URLS="https://+;http://+" -e ASPNETCORE_HTTPS_PORT=8001 -e ASPNETCORE_Kestrel__Certificates__Default__Password="<CREDENTIAL_PLACEHOLDER>" -e ASPNETCORE_Kestrel__Certificates__Default__Path=/https/aspnetapp.pfx -v ${HOME}/.aspnet/https:/https/ < IMAGE >
```
reference: [Hosting ASP.NET Core images with Docker over HTTPS - Microsoft](https://learn.microsoft.com/en-us/aspnet/core/security/docker-https?view=aspnetcore-7.0)

## How to run multiple npm scripts in difference terminal tab
`install npm-run-all ttab --save-dev`
```
{
    "scripts": {
        "start": "run-s tab:run:script1 tab:run:script2 tab:run:ngrok", // Run given npm-scripts sequentially. The shorthand of npm-run-all -s
        "script:1": "npm run-script --prefix <SubFolder> <ScriptInSubFolder>", // Run script in sub folder.
        "script:2": "npm run-script --prefix <SubFolder> <ScriptInSubFolder>", // Run script in sub folder.
        "tab:run:script1":"ttab -t '<TabTitle>' npm run script1", // tab -t Specify title for new tab.
        "tab:run:script2":"ttab -t '<TabTitle>' npm run script2", // tab -t Specify title for new tab.
        "tab:run:ngrok":"ttab -t '<TabTile>' ngrok http http://127.0.0.1:8080" // tab -t Specify title for new tab.
    }
}
```
Reference: 
[ttab](https://github.com/mklement0/ttab),
[npm-run-all](https://github.com/mysticatea/npm-run-all/blob/master/docs/run-s.md)