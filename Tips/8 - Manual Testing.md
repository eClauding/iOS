
### Permissions

- Using plistutil to display Info.plist content

```ruby
plistutil --infile Info.plist --outfile Info.plist.xml 
```

- Using text editor to read Info.plist.xml content

```ruby
<key>NSMicrophoneUsageDescription</key>
<string>Description</string>
```

```ruby
_NSCameraUsageDescription_
_NSLocationWhenInUseUsageDescription_
_NSLocationAlwaysUsageDescription_
_NSMicrophoneUsageDescription_
_NSPhotoLibraryUsageDescription_
_NSContactsUsageDescription_
_NSBluetoothPeripheralUsageDescription_
_NSCalendarsUsageDescription_
_NSRemindersUsageDescription_
_NSHealthShareUsageDescription_
_NSHealthUpdateUsageDescription_
_NSMotionUsageDescription_
```

### Deep Link

- Using plistutil to display Info.plist content

```ruby
plistutil --infile Info.plist --outfile Info.plist.xml 
```

- Using text editor to read Info.plist.xml content

```ruby
<key>com.apple.security.system-groups</key>
<array>
  <string>NAME</string>
</array>
```


- Using plistutil to display Info.plist content

```ruby
plistutil --infile Info.plist --outfile Info.plist.xml 
```

- Using text editor to read Info.plist.xml content

```ruby
<key>CFBundleURLTypes</key>
	<array>
		<dict>
			<key>CFBundleURLName</key>
			<string>NAME</string>
			<key>CFBundleURLSchemes</key>
			<array>
				<string>SCHEME</string>
			</array>
		</dict>
</array>
```


### Group Container

- Using plistutil to display Info.plist content

```ruby
plistutil --infile Info.plist --outfile Info.plist.xml 
```

- Using text editor to read Info.plist.xml content

```ruby
<key>com.apple.security.system-groups</key>
<array>
  <string>NAME</string>
</array>
```

### Bonjour Services

- Using plistutil to display Info.plist content

```ruby
plistutil --infile Info.plist --outfile Info.plist.xml 
```

- Using text editor to read Info.plist.xml content

```ruby
<key>NSBonjourServices</key>
<array>
	<string>_NAME._tcp</string>
	<string>_NAME._udp</string>
</array>
```