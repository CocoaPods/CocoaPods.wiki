Your Pods are stored at:

```
cd ~/.cocoapods/repos/master
```

You can edit them safely and add new pods. This is the quickest way to change a repo to a newer version which isn't yet supported by the official release. (Edge versions, or yet to be tagged releases).

An example of an edge version of a repo is this:

```
  s.source   = { :git => 'https://github.com/RestKit/RestKit.git' }
```