### Configurations
You can check the configurations section [here](https://github.com/LeandroTheDev/afk_module/wiki/Configurations), to view what each configuration does

### Using AFK Module as Server Owner
Just add the mod inside the mods folder for your server, launch one time and the configurations will be created inside the server data folder, ``ModConfig/AFKModule/config/base.json``

### Using AFK Module as Developer
Create your own mod and import the ``AFKModule.dll`` in the mod csproj
```xml
<ItemGroup>
    <Reference Include="AFKModule">
      <HintPath>$(VINTAGE_STORY)/Mods/AFKModule/AFKmModule.dll</HintPath>
      <Private>false</Private>
    </Reference>
  </ItemGroup>
```

You now have access to the [AFKModule.Modules.Events](https://github.com/LeandroTheDev/afk_module/blob/main/AFKModule/Modules/Events.cs), you can use this events to manage when a player goes afk or exit from afk