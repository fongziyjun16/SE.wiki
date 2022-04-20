Welcome to the Gator Forum wiki!

## GF Frontend
- [Frontend API Documentation](https://github.com/fongziyjun16/SE/wiki/Frontend-Requirements).

## GF Backend
- [API Documentation](https://github.com/fongziyjun16/SE/wiki/Gator-Forum-Backend-API-Docs).

## How to run
- [Docker Deployment](https://github.com/fongziyjun16/SE/wiki/Docker-Deployment).

- Backend Server Deployment

  - Installation of Go in remote server.
  - Copy the whole **GFBackend** folder to the remote server.
  - `cd` into GFBackend, run `go build main.go`
  - After building, run `./main`, then the GFBackend Server has been started up.

- Frontend Server Deployment
  - Installation of NodeJS in remote server.
  - Copy the whole **GFfrontend** folder to the remote server.
  - `cd` into **GFfrontend** folder and run
  - `npm install`
  - `npm run build`
  - `npm run serve`
  - Frontend Server will start and the port will be displayed