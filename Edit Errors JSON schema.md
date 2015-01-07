```json
{
    "syntactical": {
        "identifier": {               // S100, etc
            "scope": "...",           // One of hmdaFile, ts, lar
            "explanation": "...",
            "description": "...",
            "errors": [{
                "properties": {
                    "property": "value"
                },
                "loanNumber": "...",  // If applicable (LAR)
                "lineNumber": "..."   // If applicable (TS/HMDA File)
            }]
        }
    },
    "validity": {
      
    },
    "quality": {
      
    },
    "macro": {
      
    }
}
```
Originally defined here: https://gist.github.com/stevejameskent/87439cd3e2abfcec702e