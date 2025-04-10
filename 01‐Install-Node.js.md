## Download Node.js

1. https://nodejs.org/en/download

## Install using nvm
```
# Download and install Node.js:
nvm install 22
```

## Check Node.js and npm Versions

```
node -v # Should print "v22.14.0".
nvm current # Should print "v22.14.0".

npm -v # Should print "10.9.2".
```

## Uninstall using nvm
```
nvm uninstall 22
```

## Install using brew
```
brew list node
brew install node
```

## Uninstall using brew
```
brew list node
brew list | grep node

brew uninstall node
brew uninstall node@23

brew unlink node@23
brew cleanup
```

## Which Node?
```
% which node
/Users/zhamri/.nvm/versions/node/v22.14.0/bin/node
```
