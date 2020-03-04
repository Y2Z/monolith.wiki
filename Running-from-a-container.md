1. run `docker build -t y2z/monolith .`

2. create a file named `monolith` which contains:
```sh
#!/bin/sh

docker run --rm \
    -v $(pwd):/data \
    --user $(id --user) \
    y2z/monolith \
    monolith \
    "$@"
```
3. make the file executable (`chmod +x`) and make sure to include it into your `PATH`
4. now you're able to run monolith like this: `monolith -I https://github.com > document.html`
