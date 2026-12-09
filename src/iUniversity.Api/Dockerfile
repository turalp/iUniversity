# Build context is the repository root (see docker-compose.yml), so paths below are repo-relative.

FROM mcr.microsoft.com/dotnet/sdk:11.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src

# Restore first so the layer is cached until a project file changes.
COPY src/iUniversity.Api/iUniversity.Api.csproj src/iUniversity.Api/
RUN dotnet restore src/iUniversity.Api/iUniversity.Api.csproj

COPY src/ src/
RUN dotnet publish src/iUniversity.Api/iUniversity.Api.csproj \
    -c $BUILD_CONFIGURATION -o /app/publish --no-restore /p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:11.0 AS final
WORKDIR /app
ENV ASPNETCORE_HTTP_PORTS=8080
EXPOSE 8080
USER $APP_UID
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "iUniversity.Api.dll"]
