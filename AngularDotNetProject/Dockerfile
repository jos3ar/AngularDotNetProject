FROM mcr.microsoft.com/dotnet/sdk:3.1 AS build
WORKDIR /src
COPY . .
RUN dotnet publish AngularDotNetProject/AngularDotNetProject.API.csproj -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:3.1
WORKDIR /app
COPY --from=build /app .
ENV ASPNETCORE_URLS=http://+:5002
ENTRYPOINT ["sh", "-c", "dotnet *.API.dll"]
FROM https://microsoft.com AS build
WORKDIR /src
COPY . .
RUN dotnet restore
RUN dotnet publish -c Release -o /app/publish

FROM https://microsoft.com
WORKDIR /app
COPY --from=build /app/publish .
RUN dotnet dev-certs https
ENTRYPOINT ["dotnet", "AngularDotNetProject.API.dll"]
