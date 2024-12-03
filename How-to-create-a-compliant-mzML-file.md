For now, the only known way to get an mzML containing all required signals is using [ThermoRawFileParser](https://github.com/compomics/ThermoRawFileParser).

The generic command we recommend to use is:

```bash
mono ThermoRawFileParser.exe -d PathToDirectoryContainingRawFiles --allDetectors --ignoreInstrumentErrors --excludeExceptionData
```

This might need to be adapted according to specific settings.