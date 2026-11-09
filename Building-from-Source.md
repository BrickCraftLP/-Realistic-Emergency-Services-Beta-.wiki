# Building from Source

## Requirements

- The Cities: Skylines II modding toolchain
- .NET Framework 4.8 target
- Node.js (for the UI in `RealisticEMS/UI`)

## Build

```
dotnet build RealisticEMS/RealisticEMS.csproj -c Release
```

## Contributing

1. Fork the repository and create a branch.
2. Build and test in a throwaway save with **Debug logging** on.
3. Open a pull request describing which feature toggle your change touches.
