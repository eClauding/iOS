
- Using idevicesyslog to display logs

```ruby
idevicesyslog pidlist
```

```ruby
idevicesyslog --process 'APPLICATION NAME'
```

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

- Using frida-trace to trace class , method etc

```ruby
frida-trace --usb --file 'FULL BUNDLE ID' --include-objc-method '*[* *KEYWORD*]'
```

- Using frida to hook method

```ruby
var TargetClass = ObjC.classes.CLASSNAME;
var method = TargetClass['+ METHODNAME'];
Interceptor.attach(method.implementation, {
    onLeave: function(retval) {
        retval.replace(0x1);
    }
});
```

```ruby
frida --usb --file 'FULL BUNDLE ID' --load file.js
```

