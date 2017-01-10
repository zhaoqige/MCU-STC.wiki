C union is perfectly suitable to parse Data via any kinds of Protocols.
**(Pay special attention to Big-endian/Little-endian !)**

```
typedef union {
  unsigned char buffer[11];
  struct {
    char head[2];
    unsigned short seq;
    char pType;
    char pFlag;
    unsigned short length;
    char crc16[2];
    char tail;
  } msg;
} GC1PacketHeartbeat;
```

```
GC1PacketHeartbeat hb;
memcpy(&hb, buffer, sizeof(hb));
printf("Heartbeat Package: %d bytes, Seq: %d\n", hb.msg.length, hb.msg.seq);
```