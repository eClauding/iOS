- Using ideviceinstaller to get the application name

```ruby
ideviceinstaller list --user
```

- Running fridump3 to dump memory

```ruby
fridump3 --usb --strings --out OUTPUT-DIR 'APPLICATION NAME'
```