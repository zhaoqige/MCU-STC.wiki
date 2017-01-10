C enum is perfectly suitable to be used as function return value.

```
enum GC1ERR {
  GC1_OK = 0,
  GC1_PKT = 1,
  GC1_MSG,
  GC1_PARSE,
  GC1_FORMAT,
  GC1_DISCONNECTED,
  GC1_CLOSED
};
```

```
function GC1PktHb(char *pBuffer)
{
  return GC1_OK;
}
```