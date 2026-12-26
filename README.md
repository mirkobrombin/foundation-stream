# stream

Connections for network protocols in Foundation programs: TCP, with or without TLS, and with time limits.

- `Dial` connects to a `Target`. `To` makes one without TLS, and `SecureTo` one with TLS and the usual checks of the
  certificate. A host that starts with `/` is the path of a socket on this machine. `Over` takes a connection that a
  server has accepted.
- `Line`, `Need` and `More` wait for a line, for a number of bytes, or for any. `Take`, `At` and `Skip` read what is there.
- `MoreWithin` waits only for some time. When nothing came, the stream goes on as before.
- `Write` sends bytes.
- `SecureTo` and `SecureAs` start TLS in the middle of a connection, as SMTP and PostgreSQL do. Bytes that came before are
  refused, for anybody could have sent them.
- `Rest` waits for some time, such as before the next try to connect.
- `Listen` is for protocols whose servers speak without being asked. A task can wait for the network and for its own work in
  one `select`. `ListenWith` also says how much may wait until the task takes it.

Each step takes the stream and gives it back when it worked. After an error the connection is closed, so nobody can go on
with half a message.

## Use

```
dependency octets ^0.1.0 registry foundation
dependency stream ^0.1.0 registry foundation
```

```foundation
import octets
import stream

// Asks a server for one line over TLS.
task ask($host String, port u64) Result<octets.Octets, stream.Error> {
    const dialing = stream.Dial(stream.SecureTo(host, port))
    const dialed = $dialing.wait()
    const plain = dialed else reason {
        return .Err(reason)
    }
    const writing = plain.Write(octets.FromText("hello\n"))
    const written = $writing.wait()
    const sent = written else reason {
        return .Err(reason)
    }
    const reading = sent.Line(1024)
    const found = $reading.wait()
    const line = found else reason {
        return .Err(reason)
    }
    const stream.Line { Stream Data } = line
    const closing = Stream.Close()
    $closing.wait()
    .Ok(Data)
}
```

The tests talk to servers on the same machine, with and without TLS, and check that silence, long lines and wrong
certificates end the connection. The package `tls` needs OpenSSL 3.0 or later.

## License

MIT OR Apache-2.0.
