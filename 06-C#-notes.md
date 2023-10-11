# README for building and compiling C# Console applications

# Visual Studio Code

In the Session6 Folder, please find the Program.cs file (cs for C Sharp) in which there is a Main method alongside the exercise instructions. Also ensure that you have a .csproj (C Sharp Project) file which specifies the .NET version (7.0 is the latest, as of 2023) in the XML tags <TargetFramework>.

First, it's advisable to check that you have .NET installed on your device. Open a new Terminal in VSC and check which version of .NET you have installed. Type the following into the Terminal window:

`dotnet --list-sdks`

If your <TargetFramework> value in the .csproj file specifies a different version number, then you'll need to update this to match:

`<TargetFramework> net7.0 </TargetFramework>`

Then, attempt to build the application with the following command: 

`dotnet build `

If the build is unsuccessful, check to see whether there is a C# syntax issue you need to fix. The red error messages should specify a line number which you can review. Save and rebuild.

Once the build is successful and an exe has been built, you can then 'run' the compiled program with the following command:

`dotnet run` 




# Visual Studio 2022

Providing you have the C# package installed, Visual Studio 2022 will provide with the option to create a Solution (.sln) file which is a container for C# Projects. It will build a Program.cs and an appropriate .csproj file depending on the names provided.

