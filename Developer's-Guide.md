# Build
- You need to switch Core's build target to Library when building GUI.
- Use Xcode 13 to build iOS because [the framework doesn't support Xcode 14](https://github.com/xamarin/xamarin-macios/issues/15954).

# Test
- You cannot pick files on iOS simulator because [FilePicker doesn't work on it](https://github.com/dotnet/maui/issues/9953).