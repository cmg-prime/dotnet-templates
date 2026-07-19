1. Create the template folder.
2. Populate the template folder with the template file(s).
3. Create the .template.config directory in the root of the template folder.
4. Create the template.json file in the .template.config directory.
    - For more information, see:
        - learn.microsoft.com/en-us/dotnet/core/tutorials/cli-templates-create-item-template
        - github.com/dotnet/templating/wiki/Reference-for-template.json
5. Install the template with 'dotnet new install <relative-path-to-template-folder-root>'
    - NB: dotnet new uninstall <relative-path-to-template-folder-root> works the way you'd expect.
6. Enter the testing directory to test the template with 'dotnet new <template-name>'