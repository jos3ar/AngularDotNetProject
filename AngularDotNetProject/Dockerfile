FROM mcr.microsoft.com/dotnet/sdk:3.1 AS build
WORKDIR /src
COPY . .
RUN dotnet publish AngularDotNetProject/AngularDotNetProject.API.csproj -c Release -o /app
RUN dotnet dev-certs https -ep /root/.aspnet/https/aspnetapp.pfx -p password123

FROM mcr.microsoft.com/dotnet/aspnet:3.1
WORKDIR /app
COPY --from=build /app .
COPY --from=build /root/.aspnet/https/ /root/.aspnet/https/
ENV ASPNETCORE_URLS="https://+:5003;http://+:5002"
ENV ASPNETCORE_Kestrel__Certificates__Default__Path="/root/.aspnet/https/aspnetapp.pfx"
ENV ASPNETCORE_Kestrel__Certificates__Default__Password="password123"
ENTRYPOINT ["sh", "-c", "dotnet *.API.dll"]
