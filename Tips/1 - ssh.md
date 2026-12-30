- Using ssh to connect to your iphone

```ruby
ssh mobile@I.P.v.4
```

- You can change to root user after sshing

```ruby
sudo -i
```

- You can find the bundle application directory

```ruby
find /private/var/containers/Bundle/Application/ -name "*.app"
```

- You can download the bundle application directory

```ruby
scp -r root@I.P.v.4:/private/var/containers/Bundle/Application/UUID ~/UUID
```
