# 1. Build Stage
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy the csproj file and restore dependencies
COPY ["movieAPI/movieAPI.csproj", "movieAPI/"]
RUN dotnet restore "movieAPI/movieAPI.csproj"

# Copy the rest of the source code
COPY . .
WORKDIR "/src/movieAPI"

# Build and publish the app
RUN dotnet publish "movieAPI.csproj" -c Release -o /app/publish /p:UseAppHost=false

# 2. Runtime Stage
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app

# Install the Microsoft SQL Server ODBC driver (REQUIRED for Entity Framework Core)
RUN apt-get update && \
    apt-get install -y curl gnupg2 unixodbc-dev && \
    curl https://packages.microsoft.com/keys/microsoft.asc | apt-key add - && \
    curl https://packages.microsoft.com/config/debian/12/prod.list > /etc/apt/sources.list.d/mssql-release.list && \
    apt-get update && \
    ACCEPT_EULA=Y apt-get install -y msodbcsql18 && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

COPY --from=build /app/publish .

# Render dynamically assigns a port, but .NET defaults to 8080
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080

# Start the application
ENTRYPOINT ["dotnet", "movieAPI.dll"]