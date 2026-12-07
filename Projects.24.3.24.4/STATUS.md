# C# projects 6–10 — status

Source trees live under this folder (from public starter `timkin-vn/CSharpCollege` → `Projects.24.3.24.4/`). **Not pushed** anywhere.

Open on Windows with Visual Studio 2022 (.NET Framework 4.x / WPF / ASP.NET). Restore NuGet packages before build. WPF / WinForms / IIS Express do not run on Linux.

## 6. GraphEditor

- **Path:** `6. GraphEditor/GraphEditor/GraphEditor.sln`
- **What:** WinForms rectangle graph editor — create / move / resize (all 8 handles), fill color, z-order («Ближе»), XML open/save, PNG export.
- **Layers:** `GraphEditor.Business` (models + `PictureService` / `FileService`) + UI (`PictureViewService`, `Painter`).
- **Run:** F5 on the `GraphEditor` WinForms project.
- **Done here:** full resize modes for all markers; clear filename on «Новый»; UI control refresh after create/mousedown; unused import removed.

## 7. Game WPF

- **Path:** `7. Game WPF/FifteenGame/FifteenGame.sln`
- **What:** Fifteen puzzle — `FifteenGame.Business` (`GameService`: init / shuffle / move / game-over) + WPF MVVM (`MainWindowViewModel`, clickable cells).
- **Run:** F5 on `FifteenGame.Wpf`.
- **Done here:** typo fix «Игра окончена» (was «Ира»).

## 8. Game Web

- **Path:** `8. Game Web/FifteenGame/FifteenGame.sln`
- **What:** ASP.NET MVC session-based Fifteen game; tile images under `Content/img`; reuses **project 7** `FifteenGame.Business` via project reference.
- **Run:** F5 on `FifteenGame.Web` (IIS Express). Keep folder layout next to `7. Game WPF` so the relative reference resolves.
- **TODOs:** none in source; needs packages restore + Windows/IIS Express.

## 9. Game DB

Two variants:

| Variant | Path | Persistence |
|---------|------|-------------|
| ADO.NET | `9. Game DB/ADO.NET/FifteenGame/FifteenGame.sln` | Npgsql + raw SQL repos |
| EF6 | `9. Game DB/EF/FifteenGame/FifteenGame.sln` | EF6 + Npgsql + migrations |

- **What:** Fifteen with login, persisted games/cells/users, Ninject DI, unit tests.
- **Run:** Create empty PostgreSQL DBs matching `App.config` (`Main` / `EFMain`), restore packages, for EF run `Update-Database` (Default project = `FifteenGame.DataAccess.EF`), then F5 on WPF.
- **Notes:** see each `FifteenGame.Wpf/Notes.txt` (Npgsql version caps, EF package alignment).
- **Done here:** typo fix in both WPF main windows. Repositories / services / EF entities+migrations already implemented in the starter.

## 10. Game Client-Server

- **Paths:**  
  - Server: `10. Game Client-Server/FifteenGame/FifteenGame.Server.sln` (`FifteenGame.WebApi`)  
  - Client: `10. Game Client-Server/FifteenGame/FifteenGame.Client.sln` (WPF + `BusinessProxy`)
- **What:** Web API over EF business stack from **project 9 EF**; WPF client talks HTTP via `UserServiceProxy` / `GameServiceProxy` (`ServerConnection` in `App.config`, default `https://localhost:44387/`).
- **Run:** start Server (IIS Express), then Client. Keep `9. Game DB/EF` beside this folder for shared project refs.
- **Done here:** removed broken local refs to missing `FifteenGame.Business` / `FifteenGame.DataAccess(.EF)` under project 10 (client now references Common + BusinessProxy only; unit tests reference project 9 EF projects); typo fix in WPF.

## Environment TODOs (shared)

- NuGet restore for every solution (`packages` folders are not in the public repo).
- PostgreSQL for projects 9–10; adjust connection strings / passwords locally.
- SSL cert trust for `https://localhost:44387` when running the client against Web API.
- No builds verified on this Linux agent (WPF / .NET Framework WinForms / ASP.NET System.Web).
