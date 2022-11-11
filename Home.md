# Chat App
## ngrok
run backend and frontend project
> // todo: try to use http-server run frontend
```
dotnet run
nom run serve
```
run ngrok
```
ngrok http http://localhost:8080/ --host-header="localhost:8080"
```
> reference:
https://stackoverflow.com/questions/69405582/solve-the-problem-during-publish-localhost-with-ngrok
https://medium.com/@neo_kusanagi/breakthrough-network-limit-setup-server-using-ngrok-be37b8e3bc78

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
reference: https://learn.microsoft.com/en-us/aspnet/core/security/docker-https?view=aspnetcore-7.0