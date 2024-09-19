# 161. Assignment - Game Data Parser - Adding details to JsonException

```
try
{
    videoGames = JsonSerializer.Deserizlize<List<VideoGame>>(fileContents);
}
catch (JsonException ex)
{
    throw new JsonException($"{ex.Message} The file is: {fileName}", ex);
}
```

The original exception did not state the fileName, so we can throw a new JsonException.
We cannot edit ex.Message, so can put the exception as a second argument -> to become the inner exception

Throwing a brand new exception will result in restting the stack trace

# 162. Assignment - Game Data Parser - Custom logger

Loggers available: log4net, Serilog