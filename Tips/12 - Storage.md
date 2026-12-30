
- Running frida server on your iphone

```ruby
nano /var/jb/Library/LaunchDaemons/re.frida.server.plist
```

```ruby
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
        <key>ExecuteAllowed</key>
        <true/>
        <key>KeepAlive</key>
        <true/>
        <key>Label</key>
        <string>re.frida.server</string>
        <key>POSIXSpawnType</key>
        <string>Interactive</string>
        <key>Program</key>
        <string>/var/containers/Bundle/Application/.jbroot-018BF8B46FDB0B79/var/jb/usr/sbin/frida-server</string>
        <key>ProgramArguments</key>
        <array>
                <string>/var/jb/usr/sbin/frida-server</string>
                <string>--listen</string>
                <string>0.0.0.0</string>
        </array>
        <key>RunAtLoad</key>
        <true/>
        <key>ThrottleInterval</key>
        <integer>5</integer>
        <key>UserName</key>
        <string>root</string>
        <key>__Patched</key>
        <true/>
</dict>
</plist>
```

```ruby
launchctl unload /var/jb/Library/LaunchDaemons/re.frida.server.plist
```

```ruby
launchctl load /var/jb/Library/LaunchDaemons/re.frida.server.plist
```

- Stopping frida server on your iphone

```ruby
nano /var/jb/Library/LaunchDaemons/re.frida.server.plist
```

```ruby
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
        <key>ExecuteAllowed</key>
        <true/>
        <key>KeepAlive</key>
        <false/>
        <key>Label</key>
        <string>re.frida.server</string>
        <key>POSIXSpawnType</key>
        <string>Interactive</string>
        <key>Program</key>
        <string>/var/containers/Bundle/Application/.jbroot-018BF8B46FDB0B79/var/jb/usr/sbin/frida-server</string>
        <key>ProgramArguments</key>
        <array>
                <string>/var/jb/usr/sbin/frida-server</string>
                <string>--listen</string>
                <string>0.0.0.0</string>
        </array>
        <key>RunAtLoad</key>
        <false/>
        <key>ThrottleInterval</key>
        <integer>5</integer>
        <key>UserName</key>
        <string>root</string>
        <key>__Patched</key>
        <true/>
</dict>
</plist>
```

```ruby
launchctl unload /var/jb/Library/LaunchDaemons/re.frida.server.plist
```

```ruby
launchctl load /var/jb/Library/LaunchDaemons/re.frida.server.plist
```


- Using ideviceinstaller to get the application name

```ruby
ideviceinstaller list --user
```

- Using objection to list application container

```ruby
objection --name "APPLICATION NAME" start
```

```ruby
env
```

- Using fsmon to monitor data directory

```ruby
fsmon -t -b /var/BACKUP /var/mobile/Containers/Data/Application/UUIDv4
```

- Using scp to download all data container

```ruby
scp -r mobile@I.P.v.4:/var/mobile/Containers/Data/Application/UUIDv4 OUTPUT-DIR
```

- Using ipsw to fingerprint keychain using

```ruby
ipsw macho info NAME | grep 'Security'
```

- Using objection to dump keychain storage

```ruby
objection --name "APPLICATION NAME" start
```

```ruby
ios keychain dump
```