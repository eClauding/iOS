- Using ipsw to see debugging enable

```ruby
ipsw macho info --ent NAME
```

```ruby
<dict>
        <key>application-identifier</key>
        <string>NAME</string>
        <key>com.apple.developer.team-identifier</key>
        <string>ID</string>
        <key>get-task-allow</key>
        <true/>
</dict>
```

- Running debugserver  on your iphone

```ruby
debugserver 'I.P.v.4:PORT' --attach 'NAME'
```

- Using lldb to connect to debuggserver

```ruby
lldb
```

```ruby
gdb-remote I.P.v.4:PORT
```

- Using lldb to get the base offset address

```ruby
lldb
```

```ruby
gdb-remote I.P.v.4:PORT
```

```ruby
image list --offset --fullpath
```


- Using lldb to disassembling address

```ruby
lldb
```

```ruby
gdb-remote I.P.v.4:PORT
```

```ruby
disassemble --address 0xBASE-OFFSET+GHIDRA-OFFSET
```

- Using lldb to read registers

```ruby
lldb
```


```ruby
gdb-remote I.P.v.4:PORT
```


```ruby
register read
```

- Using lldb to set breakpoints based on address

```ruby
lldb
```


```ruby
gdb-remote I.P.v.4:PORT
```


```ruby
breakpoint set --address 0xBASE-OFFSET+GHIDRA-OFFSET
```

```ruby
continue
```

- Using lldb to overwrite register

```ruby
lldb
```


```ruby
gdb-remote I.P.v.4:PORT
```


```ruby
register write x0 VALUE
```

```ruby
continue
```

- Using lldb to set breakpoints based on name and return NO 


```ruby
lldb
```


```ruby
gdb-remote I.P.v.4:PORT
```


```ruby
breakpoint set --name '+[CLASS METHOD]'
```

```ruby
thread return NO
```

```ruby
continue
```


- Using lldb to disassembling method and overwrite x0


```ruby
lldb
```


```ruby
gdb-remote I.P.v.4:PORT
```


```ruby
disassemble --name '+[CLASS METHOD]'
```

```
breakpoint set --address 0xRET-ADDRESS
```

```ruby
register write x0 VALUE
```

```ruby
continue
```