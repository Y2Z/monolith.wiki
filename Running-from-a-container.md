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
3. make it executable (`chmod +x`) and put include your `PATH`
4. then use it like this: `monolith -I https://github.com > document.html`
