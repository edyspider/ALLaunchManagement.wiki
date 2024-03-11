# AL Launch Configuration Examples

## Normal Launch.json

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Local Machine",
	    "request": "launch",
            "type": "al",
            "environmentType": "OnPrem",
            "server": "http://localhost",
            "serverInstance": "BC",
            "authentication": "Windows",
            "tenant": "default",
            "breakOnError": true,
            "launchBrowser": true,
            "enableLongRunningSqlStatements": true,
            "enableSqlInformationDebugger": true,
            "usePublicURLFromServer": true
        }
    ]
}
```

## Sandbox Launch.json

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Sandbox",
            "request": "launch",
            "type": "al",
            "environmentType": "Sandbox",
            "environmentName": "Sandbox",
            "tenant": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "breakOnError": true,
            "breakOnRecordWrite": "None",
            "launchBrowser": true,
            "enableLongRunningSqlStatements": true,
            "longRunningSqlStatementsThreshold": 500,
            "numberOfSqlStatements": 10
        }
    ]
}
```

## Debugging a Sandbox API

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug API",
            "request": "snapshotInitialize",
            "type": "al",
            "environmentType": "Sandbox",
            "environmentName": "Sandbox",
            "tenant": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "breakOnNext": "WebServiceClient"
        }
    ]
}
```

## Debugging a Sandbox Job Queue

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug Job Queue",
            "request": "attach",
            "type": "al",
            "environmentType": "Sandbox",
            "environmentName": "Sandbox",
            "tenant": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "breakOnNext": "Background",
            "enableLongRunningSqlStatements": true,
            "enableSqlInformationDebugger": true,
            "longRunningSqlStatementsThreshold": 500,
            "numberOfSqlStatements": 10
        }
    ]
}
```

## Sandbox Snapshot Debugging

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Snapshot",
            "request": "snapshotInitialize",
            "type": "al",
            "environmentType": "Sandbox",
            "environmentName": "Sandbox",
            "tenant": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "breakOnNext": "WebServiceClient",
            "snapshotVerbosity": "Full",
            "executionContext": "DebugAndProfile",
            "profilingType": "Instrumentation"
        }
    ]
}
```