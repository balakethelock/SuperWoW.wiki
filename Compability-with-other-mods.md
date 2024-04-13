## VanillaTweaks:
SuperWoW is compatible with VanillaTweaks, though some features will overwrite each other.
- VanillaTweaks' hardcoded background sound and fov tweaks will be overwritten by SuperWoW's background sound and fov CVars (which can be changed ingame by typing /run SetCVar("cvarname", "newvalue").
- SuperWoW's autoloot mode lua function will be reversed by VanillaTweaks' reverse shift autoloot tweak.

## VanillaFixes:
To launch the game with both VanillaFixes and SuperWoW, follow one of two solutions:
### Fast solution:
Rename `"SuperWoWhook.dll"` to "nampower.dll" and launch the game from `"VanillaFixes.exe"`. You will get an error message every time, and you lose the ability to use nampower together with them, but SuperWoW will be loaded correctly and all of its features will be functional.
### Clean solution:
- Open `VanillaFixes source files>src>launcher>"launcher.c"` in a text editor.
- At line 37 under `LPWSTR pNamPowerPath` declaration, add the line:
 `LPWSTR pSuperWoWPath = UtilGetPath(pWowDirectory, L"SuperWoWhook.dll");`
- At line 74 under `int injectError` declaration, add the block:
```
if (GetFileAttributes(pSuperWoWPath) != INVALID_FILE_ATTRIBUTES)`
{
	injectError = injectError || RemoteLoadLibrary(pSuperWoWPath, processInfo.hProcess);
}
```
- The final product should look like [this](https://github.com/balakethelock/SuperWoW/assets/111737968/317d5e55-1870-4329-bcb4-19074932b368). Pepopo has a precompiled compatible version of VanillaFixes [here](https://github.com/pepopo978/vanillafixes/releases/tag/superwow).

## wowreeb launcher:
- Add this line to the <Realm> section of the wowreeb config file (editing the path appropriately):

`<DLL Path="path\to\SuperWoW\SuperWoWhook.dll" />`
- You can leave the <DLL /> tags for VfPatcher and/or nampower if you're using them, as SuperWoW won't conflict.