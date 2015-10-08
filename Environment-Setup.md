# Environment Setup

##Checkout Repository:
```
$ git clone https://akush@bitbucket.org/akush/chanakya.git
```

## Development

Install NodeJS 0.12

```
git clone <repo url>
sudo npm install
bower install
sudo npm install -g express-generator
export NODE_ENV=development
npm start
```

## Production
```
cd ../chanakya
sudo sh start_server.sh
```
The script ```start_server.sh``` takes care of building/minifying js and css, setting production environment

--------------------------------------------------------------------------------------------------------------------------------------------

## Other commands

Start Server: ```npm start```

Run Build Commands: ```gulp build```

Minify JS: ```gulp js```

Minify CSS: ```gulp css```

--------------------------------------------------------------------------------------------------------------------------------------------

## Git commands

Pull: ```git pull```

Push: ```git push```

Status: ```git status```

Add files: ```git add ./```

Commit ```git commit -m "<Message>"```

Hard Reset: ```git reset HEAD@{<INDEX 1, 2, ..>}```

Soft Reset: ```git reset --soft HEAD~<INDEX 1, 2...>```

Rebase: ```git rebase <Branch to rebase>```

--------------------------------------------------------------------------------------------------------------------------------------------
