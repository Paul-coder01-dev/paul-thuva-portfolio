# Paul Thuva — Portfolio

## Run locally on Windows

### With npm

Install Node.js (which includes npm), open PowerShell in this folder, then run:

```powershell
npm install
npm start
```

### Without npm

Open PowerShell in this folder and run:

```powershell
.\start-local.ps1
```

Open [http://localhost:8000](http://localhost:8000) in your browser. Press **Ctrl+C** in PowerShell to stop the server.

The npm setup has no package dependencies; it uses the existing Windows PowerShell and .NET local server.

The hero photo is stored locally at `assets/paul-thuva-avatar.jpg` so it loads without an external image request. Replace that file to update the portfolio picture.
