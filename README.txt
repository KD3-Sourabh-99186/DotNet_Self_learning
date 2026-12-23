.NET self study - implementation questions
Folder names: S<session>_Q<question number>

Need: .NET 8 SDK (or Visual Studio 2022). Node.js 18+ for React.
Open DotNetSelfStudy.sln, right click a project > Set as Startup Project > Ctrl+F5
Or from a terminal:  dotnet run --project Session04/S04_Q1_Constructors

Food ordering (Sessions 13-22):
  Terminal 1:  dotnet run --project Sessions13_22/S13_Q2_FoodApi
  Terminal 2:  cd Sessions13_22/S13_Q4_ReactApp ; npm install ; npm run dev
  Open http://localhost:5173
  IIS: see Sessions13_22/S13_Q3_DeployIIS/Steps.txt
First build needs internet to download the NuGet packages.
